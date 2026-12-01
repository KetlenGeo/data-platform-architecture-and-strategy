# Data Lake integrado ao Data Warehouse

**Natureza:** Referência independente baseada em padrões de ingestão, Spark, Glue e modelagem Redshift conhecidos na prática.

## Contexto e requisitos

Uma empresa fictícia integra vendas e pagamentos para BI corporativo. Hipótese: 50–300 GB/dia, janela de quatro horas e consultas recorrentes simultâneas; dimensões históricas e indicadores reconciliados. Valores hipotéticos, não SLAs medidos.

## Arquitetura ponta a ponta

Setas contínuas representam fluxos de dados ou comandos; tracejadas representam vínculos de controle, metadados ou telemetria. Controles transversais aplicam-se ao pipeline, não apenas aos vínculos exemplificados.

```mermaid
flowchart TB
 subgraph Control["Plano de controle"]
 W[Glue Workflows / triggers] --> L[Controle de lote e watermark]
 L --> E[Job de integração: submeter e acompanhar EMR]
 L --> J[Glue Job de carga SQL]
 R[EventBridge Scheduler] --> M[Lambda fiscal de clusters]
 M --> T[Encerramento condicionado]
 E --> T
 end
 subgraph Data["Plano de dados"]
 F[Bancos e APIs] --> I[Glue Jobs: full ou incremental]
 I --> B[(S3 Bronze)]
 B --> P[EMR Spark: Bronze para Silver]
 P --> Q[Validação e deduplicação]
 Q -->|Aprovado| S[(S3 Silver)]
 Q -->|Rejeitado| X[(Quarentena)]
 S --> C[Glue Job / COPY]
 C --> ST[(Redshift Staging)]
 ST --> SQL[SQL: MERGE e modelagem dimensional]
 SQL --> G[(Redshift Gold)]
 G --> DM[Data marts / views]
 DM --> BI[BI corporativo]
 S -. Registro técnico .-> CAT[Glue Data Catalog]
 end
 W -. Dispara .-> I
 E -. Executa .-> P
 J -. Executa .-> C
 SQL -. Reconciliação .-> L
 subgraph Ops["Controles transversais"]
 H[CloudWatch / métricas SQL] --> N[SNS / alertas]
 A[(Auditoria e checkpoints)]
 K[IAM / KMS / Secrets Manager]
 Z[Budgets / Cost Explorer / tags]
 Y[S3 Lifecycle]
 end
 I -. Logs .-> H
 P -. Logs .-> H
 SQL -. Métricas .-> H
 L -. Registro .-> A
 M -. Registro .-> A
 K -. Papéis SQL .-> G
 Z -. Custos .-> E
 Z -. Custos .-> G
 Y -. Retenção .-> B
```

## Fluxo e decisões técnicas

Glue extrai por snapshot ou janela incremental e confirma cursor após validação da extração. Glue Workflows orquestra jobs e triggers; job integrador submete e acompanha EMR até término, não apenas submissão. EMR transforma Bronze→Silver. COPY carrega staging Redshift; SQL deduplica, integra dimensões e fatos e publica Gold em transação compatível. Marts expõem semântica por domínio; auditoria distingue ingestão e publicação.

## Escalabilidade e dimensionamento

Medir shuffle, memória e skew no EMR; no Redshift medir filas, distribuição, ordenação, concorrência e latência p95. Comparar capacidade provisionada e Serverless por utilização real. Controlar cargas simultâneas e avaliar workload management quando suportado. Mais capacidade não resolve SQL mal modelado.

## FinOps

EMR temporário com auto-termination e fiscal Lambda restrito a clusters elegíveis. Comparar custo de DW provisionado versus Serverless, incluindo armazenamento e consultas recorrentes. Materializar somente quando benefício observado compensa atualização; evitar duplicação desnecessária e ajustar lifecycle.

## Qualidade, rastreabilidade, observabilidade e recuperação

Reconciliar Bronze, Silver, staging e Gold. Validar chaves antes de MERGE, vigências SCD2, integridade referencial e dupla contagem em bridges. Redshift não impõe PK/FK como integridade física. Falha crítica impede publicação; rollback transacional ou republicação controlada. Métricas de frescor, filas, latência, duração e rejeições vinculadas ao lote e versão.

## Segurança e governança

IAM, KMS, TLS, Secrets Manager, rede privada conforme requisitos. Papéis SQL e grants por schema, staging restrito, acesso aos marts e controles de linha/coluna quando aplicáveis. Evitar dados sensíveis em logs.

## Provisionamento, infraestrutura e CI/CD

Terraform para rede, políticas, S3, Glue, configuração EMR, Redshift e alarmes; estado protegido, ambientes separados e planos revisados. Dimensionar DW e cluster com carga representativa, quotas, conexões e janelas. CI/CD testa Spark, SQL, contratos e migrações; rollback de código não implica reversão dos dados.

## Capacidade técnica e operacional da equipe

Exige Spark, SQL/modelagem, operação de DW e infraestrutura; responsáveis por indicadores incluem domínio de negócio. Time pequeno pode simplificar motores ou adotar serviços gerenciados. Especialização só se justifica quando volume de demandas, concorrência e SLA sustentam custo operacional.

## Modelagem e disponibilização

Star schema com grão de fato explícito, dimensões conformadas e SCD2 quando histórico é exigido. Bridge N:N exige regra de agregação ou rateio. Snowflake e OBT podem atender necessidades específicas. Marts publicados por domínio com contrato de indicadores.

## Trade-offs e viabilidade

| Aspecto | Avaliação |
| --- | --- |
| Vantagens | Semântica centralizada, integração de domínios, BI recorrente, segregação entre preparação e consumo. |
| Desvantagens | Mais motores e cópias, custo de DW, sincronização, manutenção de modelos e maior carga operacional. |
| Cenário recomendado | BI corporativo, indicadores estáveis, concorrência de consultas e integração dimensional. |
| Cenário não recomendado | Exploração esporádica de baixo volume ou falta de capacidade para operar duas plataformas. |
| Alternativas | Athena diretamente na Gold para consultas esporádicas; Iceberg para tabelas compartilhadas; Glue em vez de EMR se compatível. |

## Evolução proposta

Entregar um domínio, medir reconciliação e concorrência; expandir dimensões conformadas e marts; revisar capacidade e custo por workload.

## Referências

- [Referência técnica 1](https://docs.aws.amazon.com/glue/latest/dg/workflows_overview.html)
- [Referência técnica 2](https://docs.aws.amazon.com/redshift/latest/dg/c_loading-data-best-practices.html)
- [Referência técnica 3](https://docs.aws.amazon.com/redshift/latest/dg/t_Defining_constraints.html)
- [AWS Well-Architected — Data Analytics Lens](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html)

[Voltar ao portfólio](../../README.md)
