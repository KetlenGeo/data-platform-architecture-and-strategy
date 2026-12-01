# Lakehouse com Apache Iceberg

**Natureza:** Proposta de evolução a partir de experiência com Parquet; implantação Iceberg não alegada.

## Contexto e requisitos

Uma plataforma fictícia mantém arquivos Parquet analíticos e passa a exigir atualizações por chave, evolução de schema, histórico e interoperabilidade. Hipótese: 200 GB/dia, publicação horária, múltiplos consumidores e escritores coordenados. Valores hipotéticos, não SLAs medidos.

## Arquitetura ponta a ponta

Setas contínuas representam fluxos de dados ou comandos; tracejadas representam vínculos de controle, metadados ou telemetria. Controles transversais aplicam-se ao pipeline, não apenas aos vínculos exemplificados.

```mermaid
flowchart TB
 subgraph Control["Plano de controle"]
 O[Orquestração / Glue Workflows] --> L[Controle de lote e estados]
 L --> E[EMR Spark + Iceberg]
 L --> M[Jobs de manutenção programados]
 M --> V[Compactação e retenção de snapshots]
 end
 subgraph Data["Plano de dados"]
 F[Fontes batch] --> I[Glue / extração incremental]
 I --> B[(S3 Bronze / Parquet)]
 B --> P[Spark: padronização e MERGE]
 P --> Q[Qualidade e reconciliação]
 Q -->|Aprovado| S[(S3 Silver / Iceberg)]
 Q -->|Rejeitado| X[(Quarentena)]
 S --> GJ[Spark: modelagem e publicação]
 GJ --> G[(S3 Gold / Iceberg)]
 S -. Metadados .-> C[Glue Data Catalog]
 G -. Metadados .-> C
 G --> A[Athena / engine compatível]
 C -. Catálogo .-> A
 A --> BI[BI e analytics]
 end
 E -. Executa .-> P
 E -. Executa .-> GJ
 V -. Manutenção .-> S
 V -. Manutenção .-> G
 subgraph Ops["Controles transversais"]
 H[CloudWatch] --> N[SNS / alertas]
 U[(Auditoria: lote e snapshot)]
 K[IAM / KMS / Lake Formation quando aplicável]
 Z[Budgets / Cost Explorer / tags]
 end
 P -. Métricas .-> H
 GJ -. Métricas .-> H
 L -. Registro .-> U
 GJ -. Snapshot .-> U
 K -. Governança .-> C
 Z -. Custos .-> E
 Z -. Custos .-> M
```

## Fluxo e decisões técnicas

Bronze preserva arquivos recebidos. Spark prepara e valida alterações antes do commit na Silver Iceberg; Gold é publicada em commits separados. Catálogo registra tabelas por APIs compatíveis, não por crawler que coordene commits. Athena consulta versão suportada. Iceberg é formato de tabela, não substituto do Parquet: gerencia metadados, manifests e snapshots sobre arquivos de dados. Parquet isolado não garante ACID. Validar interoperabilidade e mecanismo de commit entre engines.

## Escalabilidade e dimensionamento

Separar capacidade de ingestão e manutenção; medir arquivos pequenos, manifests, conflitos de commits, skew e latência. Evolução de partições e compactação ajudam quando alinhadas ao workload. Controle otimista de concorrência depende de catálogo e engines compatíveis; não presumir transação entre tabelas nem ausência de conflitos.

## FinOps

Comparar custo de leitura, reescrita, metadados, manutenção e retenção de snapshots com Parquet simples. Programar compactação com benefício observado; expirar snapshots conforme recuperação e retenção. Remover órfãos apenas com política segura para escritores e leitores ativos. Limitar recursos Spark e consultas Athena; medir custo por produto.

## Qualidade, rastreabilidade, observabilidade e recuperação

Reconciliar alterações, operações de exclusão e chaves; deduplicar antes de MERGE. Registrar snapshot, versão da regra e lote; validar schema e invariantes. Falhas críticas impedem avanço da versão de consumo. Testar rollback por tabela e coordenação de publicações entre tabelas; acompanhar conflitos, atraso, tamanho de arquivos e falhas de manutenção.

## Segurança e governança

Papéis por camada, S3 privado, KMS e IAM; Lake Formation quando engines e recursos suportarem autorização necessária. Separar credenciais e permissões de manutenção das de leitura; políticas de retenção e acesso a snapshots.

## Provisionamento, infraestrutura e CI/CD

Terraform provisiona catálogo, armazenamento, IAM, rede e configuração de engines; criação/evolução de tabelas via migrations versionadas. Fixar versões Spark/Iceberg e validar compatibilidade Athena. CI/CD testa schema, MERGE, concorrência, rollback e migração de amostra; capacidade de EMR e jobs de manutenção dimensionada por métricas.

## Capacidade técnica e operacional da equipe

Requer domínio de Spark, formatos de tabela, catálogo e manutenção. Equipe pequena sem experiência pode manter Parquet para workloads simples enquanto capacita responsáveis. Adoção amplia responsabilidades; avaliar disponibilidade de especialistas e cobertura de incidentes.

## Modelagem e disponibilização

Lakehouse permite produtos dimensionais, OBT e tabelas detalhadas na mesma base de armazenamento. Data marts podem ser derivados da Gold; camada semântica permanece necessária para métricas consistentes.

## Trade-offs e viabilidade

| Aspecto | Avaliação |
| --- | --- |
| Vantagens | ACID por tabela, snapshots, evolução de schema/partição, interoperabilidade potencial e menor dependência de cópia para alguns casos. |
| Desvantagens | Complexidade de manutenção, compatibilidade entre engines, conflitos de commits, custo de reescrita e metadados. |
| Cenário recomendado | Atualizações por chave, histórico e múltiplos engines com requisitos transacionais por tabela. |
| Cenário não recomendado | Cargas append-only simples sem necessidade de snapshots; time sem capacidade de sustentação; engines incompatíveis. |
| Alternativas | Parquet com publicação controlada para batch simples; Delta Lake ou Hudi conforme ecossistema; DW dedicado para requisitos específicos de BI. |

## Evolução proposta

Começar com tabela de baixo risco, medir leitura/escrita/manutenção, testar migração e rollback; expandir por domínio após validar interoperabilidade.

## Referências

- [Referência técnica 1](https://docs.aws.amazon.com/prescriptive-guidance/latest/apache-iceberg-on-aws/iceberg-emr.html)
- [Referência técnica 2](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html)
- [Referência técnica 3](https://iceberg.apache.org/docs/latest/)
- [AWS Well-Architected — Data Analytics Lens](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html)

[Voltar ao portfólio](../../README.md)
