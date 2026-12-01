# Data Lake serverless orientado a eventos

**Natureza:** Composição conceitual independente com Lambda, DynamoDB, Glue, S3 e Athena conhecidos na prática.

## Contexto e requisitos

Uma operação fictícia recebe arquivos em horários imprevisíveis. Hipótese: volume variável de 1–100 GB/dia, disponibilidade em até uma hora após lote válido, tolerância a eventos duplicados e recuperação de falha. Valores hipotéticos, não SLAs medidos.

## Arquitetura ponta a ponta

Setas contínuas representam fluxos de dados ou comandos; tracejadas representam vínculos de controle, metadados ou telemetria. Controles transversais aplicam-se ao pipeline, não apenas aos vínculos exemplificados.

```mermaid
flowchart TB
 subgraph Control["Plano de controle"]
 S0[S3 Landing] --> EV[EventBridge]
 EV --> SQ[SQS]
 SQ --> L[Lambda: validação de evento]
 SQ --> DLQ[DLQ / falhas de consumo]
 L --> D[(DynamoDB: reserva condicional e estado)]
 L --> SF[Step Functions: orquestração]
 SF --> J[Glue Jobs]
 SF --> U[Atualização condicionada de estado]
 U --> D
 R[EventBridge Scheduler] --> RC[Lambda: reconciliação de estados]
 RC --> D
 end
 subgraph Data["Plano de dados"]
 F[Fontes] --> S0
 S0 --> B[(S3 Bronze)]
 B --> P[Glue Spark: normalização]
 P --> S[(S3 Silver)]
 S --> Q[Glue Spark: qualidade e publicação]
 Q -->|Aprovado| G[(S3 Gold / Parquet)]
 Q -->|Rejeitado| X[(Quarentena)]
 G -. Registro Gold .-> C[Glue Data Catalog / Crawler]
 G --> A[Athena workgroup]
 C -. Metadados .-> A
 A --> BI[Consumo]
 end
 J -. Executa .-> P
 J -. Executa .-> Q
 Q -. Resultado .-> SF
 subgraph Ops["Controles transversais"]
 H[CloudWatch: métricas e logs] --> N[SNS / alertas]
 AU[(Auditoria de lote)]
 K[IAM / KMS / Secrets Manager]
 Z[Budgets / Cost Explorer / tags]
 Y[S3 Lifecycle]
 end
 L -. Telemetria .-> H
 J -. Telemetria .-> H
 DLQ -. Alerta .-> N
 D -. Eventos de estado .-> AU
 K -. Acesso restrito .-> G
 Z -. Custos .-> J
 Y -. Retenção .-> B
```

## Fluxo e decisões técnicas

S3 notifica EventBridge, SQS desacopla picos e Lambda valida o evento. DynamoDB reserva identidade estável por escrita condicional, com estados e lease; Step Functions coordena jobs Glue que copiam/validam Bronze e transformam Silver/Gold. Eventos podem repetir ou chegar fora de ordem. Despacho precisa de identidade idempotente e reconciliação, pois reserva DynamoDB e início do workflow não são uma transação única. Crawler ou registro explícito da Gold precede disponibilização Athena.

## Escalabilidade e dimensionamento

Controlar concorrência Lambda e Glue, backlog SQS, taxa da origem, capacidade DynamoDB e quotas Step Functions. Agrupar arquivos pequenos para evitar job por objeto; chave DynamoDB distribui acesso sem partições quentes. Lambda é controle curto, não motor ETL pesado; Glue dimensionado por workers, memória e shuffle. Serverless não significa escala ilimitada.

## FinOps

Avaliar invocações, transições de estado, mensagens, capacidade DynamoDB, DPU-horas, armazenamento e bytes Athena. Custo variável pode superar batch consolidado quando eventos são muito frequentes; microbatch e limites de concorrência evitam amplificação. TTL para retenção de estados, não garantia de expiração de locks. Alertar sobre retries e filas crescentes.

## Qualidade, rastreabilidade, observabilidade e recuperação

Deduplicação por identidade de lote/objeto; leases e transições condicionais; reconciliação de reservas órfãs. DLQ para falhas de consumo da fila e tratamento separado de falhas de entrega ao destino quando aplicável. Reprocessamento controlado sem sobrescrever publicação válida. Auditar versões, contagens e rejeições. Monitorar idade de mensagens, latência, erros, estados presos e frescor Gold.

## Segurança e governança

IAM por função e job; S3 privado, KMS, TLS, segredos gerenciados, controle de acesso à fila e tabela. Evitar gatilhos recursivos restringindo prefixos; consumidores só leem Gold autorizada.

## Provisionamento, infraestrutura e CI/CD

Terraform para fila e DLQ, regras EventBridge, funções, DynamoDB, máquina de estados, Glue, S3, alarmes e políticas. Configurar timeouts, visibilidade de mensagens, limites de concorrência e capacidade com testes. CI/CD valida handlers, transições, contratos e integração sob duplicação e falhas; versionar funções e workflows.

## Capacidade técnica e operacional da equipe

Menor gestão de servidores não significa menor complexidade lógica. Exige conhecimento de eventos, concorrência, idempotência, Spark e operação distribuída. Time generalista pode preferir batch simples se latência não justificar eventos. Cobertura de incidentes deve acompanhar criticidade.

## Modelagem e disponibilização

Gold em Parquet para SQL sob demanda; produtos por domínio podem usar fatos/dimensões ou OBT. Se atualizações concorrentes exigirem transações, avaliar Iceberg; se BI recorrente exigir DW, avaliar Redshift.

## Trade-offs e viabilidade

| Aspecto | Avaliação |
| --- | --- |
| Vantagens | Resposta a demandas variáveis, desacoplamento, capacidade sob demanda e menor gestão de clusters. |
| Desvantagens | Mais integrações, semântica de entrega e reconciliação complexas, quotas e amplificação de custos por eventos. |
| Cenário recomendado | Chegadas imprevisíveis, processamento assíncrono e exigência de disponibilidade menor que janela diária. |
| Cenário não recomendado | Fluxos previsíveis e grandes em que batch é suficiente; equipe sem experiência em falhas distribuídas; exigência de streaming contínuo de baixa latência. |
| Alternativas | EMR batch para consolidar custo; Glue agendado para simplicidade; CDC com DMS quando origem e requisitos de latência justificarem captura de log. |

## Evolução proposta

Validar identidade e estados, testar duplicação e falhas após reserva; medir backlog e custo; introduzir microbatch se necessário e ampliar domínios.

## Referências

- [Referência técnica 1](https://docs.aws.amazon.com/lambda/latest/dg/concepts-application-design.html)
- [Referência técnica 2](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [Referência técnica 3](https://docs.aws.amazon.com/step-functions/latest/dg/connect-glue.html)
- [AWS Well-Architected — Data Analytics Lens](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html)

[Voltar ao portfólio](../../README.md)
