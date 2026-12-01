# Data Platform Architecture & Strategy

Portfólio de decisões de arquitetura de dados, com foco em adequação ao negócio, escalabilidade, FinOps, governança e capacidade operacional.

## Estudos de solução

| Solução | Contexto de escolha | Natureza |
| --- | --- | --- |
| [Data Lake batch com EMR](architectures/batch-data-lake/README.md) | Processamento periódico e controle de ociosidade | Referência baseada em padrões de experiência prática |
| [Data Lake + Data Warehouse](architectures/data-lake-warehouse/README.md) | BI corporativo, integração e modelagem dimensional | Referência baseada em padrões de experiência prática |
| [Lakehouse com Iceberg](architectures/lakehouse/README.md) | Evolução de Parquet para gerenciamento transacional | Proposta de evolução |
| [Data Lake serverless](architectures/serverless-data-lake/README.md) | Demanda variável e acionamento por eventos | Referência conceitual com serviços conhecidos na prática |
| [Plataforma de dados para IA e operação](architectures/ai-operational-serving/README.md) | APIs, aplicações, IA e ativação operacional | Proposta arquitetural independente |

## Visão estratégica

- [Comparativo de soluções e trade-offs](strategy/architecture-tradeoffs.md)
- [Modelagem e disponibilização ao negócio](strategy/data-serving-and-modeling.md)
- [Infraestrutura, entrega e capacidade operacional](strategy/platform-operating-model.md)

Os estudos representam cenários fictícios elaborados independentemente. O contato profissional com serviços e padrões não significa que a composição apresentada foi implantada. Volumes, SLAs e hipóteses de equipe são ilustrativos; não representam medições, estimativas comerciais ou clientes reais.

A documentação apresenta decisões e seus fundamentos, sem disponibilizar instrumentos de diagnóstico, materiais internos ou metodologia comercial. Não há infraestrutura provisionada.

Referência: [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) e [Data Analytics Lens](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html).

## Portfólio complementar

[Estudos de serviços AWS](https://github.com/KetlenGeo/aws-data-architecture-portfolio) · [Pipeline integrado demonstrativo](https://github.com/KetlenGeo/end-to-end-data-pipeline)

