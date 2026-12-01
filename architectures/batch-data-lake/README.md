# Data Lake batch orientado a FinOps

**Natureza:** Referência independente baseada em contato prático com S3, EMR, Spark, execução batch e Athena.

## Contexto e requisitos

Uma operação fictícia consolida dados diariamente para análise de produtividade e indicadores operacionais. Hipótese: 100–500 GB por dia, janela noturna de seis horas, recuperação de um lote sem duplicação. Não há necessidade de resposta em tempo real. Valores hipotéticos, não SLAs medidos.

## Arquitetura ponta a ponta

Setas contínuas representam fluxos de dados ou comandos; tracejadas representam vínculos de controle, metadados ou telemetria. Controles transversais aplicam-se ao pipeline, não apenas aos vínculos exemplificados.

```mermaid
flowchart TB
 subgraph Control["Plano de controle"]
 O[Orquestrador externo] --> L[Estado do lote e watermark]
 L --> E[EMR temporário]
 E --> T[Encerramento normal e auto-termination]
 R[EventBridge Scheduler] --> W[Lambda fiscal de clusters]
 W --> V[Tags, idade, steps e estado]
 V -->|Elegível| T
 V -->|Ambíguo| N[SNS / alerta]
 end
 subgraph Data["Plano de dados"]
 F[Fontes] --> I[Extração full ou incremental]
 I --> B[(S3 Bronze)]
 B --> P[EMR Spark: padronização]
 P --> S[(S3 Silver)]
 S --> Q[EMR Spark: qualidade e agregação]
 Q -->|Aprovado| G[(S3 Gold / Parquet)]
 Q -->|Rejeitado| X[(S3 quarentena)]
 G --> A[Athena workgroup]
 A --> BI[Consumo analítico]
 G -. Somente Gold .-> C[Glue Crawler]
 C --> D[Glue Data Catalog Gold]
 D -. Metadados .-> A
 end
 E -. Executa .-> P
 E -. Executa .-> Q
 L -. Identidade do lote .-> I
 Q -. Resultado .-> L
 subgraph Ops["Controles transversais"]
 H[CloudWatch: logs e métricas] --> N
 U[(Auditoria de execução)]
 K[IAM / KMS / Secrets Manager]
 Z[Budgets / Cost Explorer / tags]
 Y[S3 Lifecycle]
 end
 P -. Telemetria .-> H
 Q -. Telemetria .-> H
 L -. Registro .-> U
 W -. Registro .-> U
 K -. Acesso restrito .-> G
 Z -. Custos .-> E
 Y -. Retenção .-> B
```

## Fluxo e decisões técnicas

O orquestrador abre execução com identidade estável. Extração por snapshot ou cursor composto registra arquivos imutáveis na Bronze. EMR processa Bronze→Silver e Silver→Gold; publicação ocorre após reconciliação. Glue Crawler aponta exclusivamente para a Gold; Athena consulta apenas produtos autorizados, com IAM, políticas de bucket e catálogo restritos e prefixo separado para resultados. Catálogo não substitui controle de acesso. Checkpoint de extração e estado de publicação são distintos.

## Escalabilidade e dimensionamento

Dimensionar vCPU, memória, EBS, executores, partições e paralelismo a partir de shuffle, spill, skew e duração de inicialização. Managed Scaling com limites e quotas testados. Avaliar Spot para nós de tarefa tolerantes a interrupções e capacidade estável para coordenação. O pico de origem e a janela são limites; mais máquinas não corrigem um gargalo de I/O ou skew.

## FinOps

EMR efêmero e auto-termination como primeira defesa; Lambda agendada como proteção adicional. A fiscalização consulta tags de propriedade, idade e steps antes de encerrar somente clusters elegíveis; em caso ambíguo alerta e não encerra indiscriminadamente. Registrar ações e reconciliar falhas do monitor. Medir custo por lote, tempo ocioso e reexecuções. Crawler restrito à Gold, Parquet particionado e limites de bytes por consulta em Athena; lifecycle conforme retenção e recuperação.

## Qualidade, rastreabilidade, observabilidade e recuperação

Auditar run_id, lote, cursor, versão de código, manifesto, contagens, totais e rejeições. Regras críticas bloqueiam publicação; quarentena tem acesso restrito. Reprocessamento por lote isolado com confirmação explícita; não presumir transação multiobjeto em S3. CloudWatch acompanha duração, atraso, falha de steps, volume, rejeições e clusters fora da janela; SNS direciona alertas para responsáveis.

## Segurança e governança

Papéis distintos de ingestão, Spark, crawler, consumo e fiscal de clusters; IAM mínimo, KMS, TLS, credenciais gerenciadas, buckets privados, rede conforme origem. Restringir a função de consumo à Gold mesmo se um usuário tentar registrar tabela sobre outro prefixo.

## Provisionamento, infraestrutura e CI/CD

Terraform para rede, S3, IAM, KMS, configuração de lançamento, workgroups e alarmes; clusters efêmeros pertencem ao ciclo de execução, não ao estado durável de IaC. Validar famílias EC2, EBS, sub-redes, quotas e conectividade. CI/CD testa Spark, contratos e integração em ambiente isolado; plano Terraform revisado, artefato versionado e rollback de publicação.

## Capacidade técnica e operacional da equipe

Equipe enxuta com domínio Spark pode operar esta solução quando alertas e automação reduzem intervenções. É necessária cobertura de infraestrutura/IAM, engenharia, qualidade e incidentes; funções podem ser compartilhadas. Sem domínio de clusters, avaliar Glue ou EMR Serverless. Não fixar quantidade de pessoas sem demanda, SLA e cobertura de suporte.

## Modelagem e disponibilização

Gold com produtos de dados por domínio, fatos/dimensões ou OBT quando justificado. Athena entrega SQL sob demanda; data marts podem ser conjuntos curados, sem DW dedicado.

## Trade-offs e viabilidade

| Aspecto | Avaliação |
| --- | --- |
| Vantagens | Capacidade desligada fora da janela; flexibilidade Spark; armazenamento e computação separados; SQL sem cluster permanente. |
| Desvantagens | Inicialização, configuração e falhas de clusters; atraso batch; publicação Parquet exige disciplina; consultas frequentes podem elevar custo Athena. |
| Cenário recomendado | Grandes cargas periódicas, consumo moderado, janela flexível e equipe Spark. |
| Cenário não recomendado | Baixa latência contínua, janela incompatível com inicialização, concorrência SQL intensa ou equipe sem sustentação. |
| Alternativas | Glue ou EMR Serverless para reduzir gestão; Redshift para BI recorrente; Iceberg para atualizações transacionais. |

## Evolução proposta

Validar carga representativa e janela; implantar publicação controlada; testar falhas/replay e encerramento; habilitar Gold e acompanhar custo por lote.

## Referências

- [Referência técnica 1](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-auto-termination-policy.html)
- [Referência técnica 2](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-managed-scaling.html)
- [Referência técnica 3](https://docs.aws.amazon.com/athena/latest/ug/workgroups-manage-queries-control-costs.html)
- [AWS Well-Architected — Data Analytics Lens](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html)

[Voltar ao portfólio](../../README.md)
