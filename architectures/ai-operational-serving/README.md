# Plataforma de dados para IA e consumo operacional

**Natureza:** proposta arquitetural independente de mercado, com cenário fictício. Não implica experiência de implantação dos componentes de IA.

## Contexto e requisitos

Uma plataforma de serviços digitais precisa disponibilizar informações em um portal, sincronizar sistemas de atendimento, acionar automações e alimentar aplicações de IA. Hipóteses ilustrativas: 200 GB/dia, pico de 1.000 requisições/s, p95 de 200 ms para leituras simples e frescor de cinco minutos para projeções críticas. São metas a validar, não resultados medidos. Inferência e RAG possuem SLOs próprios. Operações transacionais permanecem no sistema de registro.

## Arquitetura ponta a ponta

Os caminhos de consumo são alternativas combináveis, não uma obrigação de provisionar todos os serviços.

```mermaid
flowchart TB
 subgraph SOURCE["Origens e ingestão"]
 DB[(Bancos transacionais)] --> DMS[DMS CDC quando compatível]
 DB --> BAT[Glue batch]
 DOC[Documentos e APIs] --> BAT
 DOM[Eventos de domínio] --> EV[EventBridge]
 end
 subgraph CONTROL["Orquestração e estado"]
 EV --> SF[Step Functions]
 SCH[EventBridge Scheduler] --> SF
 SF --> ST[(DynamoDB: checkpoints e estados)]
 end
 subgraph LAKE["Plataforma histórica"]
 DMS --> B[(S3 Bronze)]
 BAT --> B
 B --> P[Glue ou EMR Spark]
 P --> S[(S3 Silver)]
 S --> Q[Transformação, qualidade e contratos]
 Q -->|Aprovado| G[(S3 Gold versionada)]
 Q -->|Rejeitado| X[(Quarentena)]
 G -. Metadados .-> CAT[Glue Data Catalog]
 end
 SF -. Coordena .-> BAT
 SF -. Coordena .-> P
 SF -. Coordena .-> Q
 subgraph PUB["Ativação e publicação"]
 G --> OUT[Publicador: manifesto e versão]
 OUT --> BUS[EventBridge]
 BUS --> QUE[SQS: filas por destino]
 QUE --> WK[Workers Lambda ou jobs de carga]
 QUE --> DLQ[DLQ]
 OUT -. Estado .-> ST
 end
 subgraph SERVE["Projeções especializadas"]
 WK --> DD[(DynamoDB: leitura por chave)]
 WK --> EMB[Bedrock: embeddings]
 EMB --> IDX[(OpenSearch: texto e vetores)]
 WK --> INT[Conectores / reverse ETL]
 G --> OFF[(S3: features históricas)]
 OFF --> FS[SageMaker Feature Store online]
 end
 subgraph APP["Consumo operacional e IA"]
 SITE[Site e aplicativo] --> API[API Gateway / autenticação]
 API --> FN[Lambda ou serviço de aplicação]
 FN --> DD
 FN --> IDX
 API --> RAG[Serviço RAG]
 RAG --> IDX
 RAG --> GEN[Bedrock: geração]
 OFF --> ML[SageMaker: treinamento e inferência]
 FS --> ML
 API --> ML
 INT --> OPS[CRM / ERP / automações]
 OPS -. Eventos de retorno .-> DOM
 end
 subgraph OPSCTRL["Controles transversais"]
 IAM[IAM / KMS / Secrets Manager / rede]
 OBS[CloudWatch / métricas e traces] --> ALERT[SNS / incidentes]
 AUD[(Auditoria: lote, versão e destino)]
 COST[Budgets / Cost Explorer / tags]
 end
 IAM -. Autorização .-> API
 IAM -. Governança .-> CAT
 IAM -. Escopo de acesso .-> IDX
 WK -. Telemetria .-> OBS
 FN -. Telemetria .-> OBS
 RAG -. Telemetria .-> OBS
 ML -. Telemetria .-> OBS
 DLQ --> ALERT
 OUT -. Registro .-> AUD
 WK -. Confirmação .-> AUD
 COST -. Custos .-> GEN
 COST -. Custos .-> ML
 COST -. Custos .-> IDX
```

## Fluxo e decisões

Batch preserva snapshots e referências; CDC captura mudanças quando origem, logs e endpoint suportam. Não presumir ordem global de arquivos CDC no S3. Eventos de domínio acionam processamento ou reconciliação, mas não substituem o registro transacional. Glue ou EMR processam Bronze, Silver e Gold conforme volume, janela e competências. Publicação valida contrato, qualidade e versão antes de emitir evento; reconciliar falhas entre publicação e emissão. Filas desacoplam destinos e permitem backpressure.

| Consumidor | Projeção | Decisão |
| --- | --- | --- |
| Sites e aplicativos | DynamoDB + API | Chaves orientadas a acesso, resposta previsível e leitura fora do caminho Spark |
| IA generativa | OpenSearch + Bedrock | Recuperação autorizada de documentos e geração com evidências |
| ML preditivo | S3 histórico + feature store + SageMaker | Features temporais, consistência treino/inferência e versionamento |
| CRM, ERP e automações | Conectores, APIs e eventos | Reverse ETL com idempotência e reconciliação |

DynamoDB não substitui banco relacional quando joins ou transações relacionais dominam. RAG não é treinamento de modelo: indexa conteúdo e recupera evidências na requisição. Feature store atende ML quando compartilhamento e consistência justificam sua operação. APIs de escrita encaminham comandos ao sistema de registro, não à Gold.

## Escalabilidade e performance

Separar escalabilidade offline e online. Spark dimensionado por CPU, memória, shuffle, spill e volume; filas por backlog e idade; Lambda por concorrência e limites de destino; DynamoDB por distribuição de chaves e capacidade; OpenSearch por tamanho de índice, shards, memória e concorrência; inferência por tokens, quotas e latência. Testar p95/p99, saturação e falhas parciais. Evitar acesso direto ao lake no caminho crítico da API. Cache somente quando defasagem e isolamento de autorização forem aceitáveis. Definir degradação controlada, limites e timeouts; não confundir frescor de dados com latência da API.

## FinOps

Comparar custo total de computação batch/CDC, filas, API, armazenamento derivado, índices, embeddings, tokens de geração, endpoints e operação humana. Reutilizar embeddings quando conteúdo e versão não mudarem; evitar reindexação integral sem necessidade. Escolher modelos e capacidade por avaliação de qualidade e demanda; endpoints permanentes podem gerar ociosidade. Avaliar on-demand, provisionado e opções serverless conforme perfil. Limitar concorrência, consultas, tamanho de contexto e retries. Monitorar custo por produto, requisição e resposta útil, sem prometer economia não medida. Aplicar lifecycle respeitando recuperação e retenção.

## Qualidade, rastreabilidade e observabilidade

Validar schema, chaves, completude, exclusões, versão e frescor antes da ativação. Consumidores idempotentes usam identidade estável, controle de versão e operações condicionais para evitar regressão por eventos atrasados. Confirmar cada destino separadamente; não há transação distribuída automática. Reconciliação detecta publicação sem evento, destinos desatualizados e falhas de sincronização. DLQ, retries limitados e replay controlado. Auditoria vincula lote, versão do produto, destino, modelo e índice quando pertinente. Monitorar backlog, atraso CDC, frescor, p95/p99, erros, throttling e custo. RAG exige avaliação de recuperação, fidelidade às evidências e respostas inadequadas; ML exige métricas de desempenho, drift e qualidade das features. Não registrar prompts ou dados sensíveis indiscriminadamente.

## Segurança e governança

IAM mínimo por serviço, KMS, TLS, segredos gerenciados e rede conforme requisitos. API autenticada, autorização por entidade/tenant e limites por consumidor. Aplicar autorização também na recuperação de documentos, antes de fornecer contexto ao modelo; filtros não substituem isolamento quando necessário. Tratar documentos recuperados como conteúdo não confiável, não instruções. Propagar exclusões e revogações a índices, caches e features. Classificar conteúdo enviado a modelos e evitar exposição de dados sensíveis. Ações operacionais de IA precisam de autorização independente, validação e aprovação humana conforme risco.

## Infraestrutura, provisionamento e CI/CD

Terraform versiona rede, IAM, S3, filas, estados, funções, APIs, índices e infraestrutura de ML conforme serviços escolhidos. Estado protegido, ambientes segregados e revisão de planos. Dimensionar máquinas e workers por métricas representativas; avaliar quotas e capacidade online antes de disponibilizar. CI/CD testa contratos, idempotência, autorização, carga, integração, recuperação e migrações de índices. Versionar modelos, prompts, embeddings e features quando aplicável; promover versões avaliadas e planejar rollback das projeções. Separar deploy de aplicação, dados e modelos para reduzir impacto de mudanças.

## Capacidade técnica e operacional do time

Exige competências de engenharia de dados, backend/APIs, infraestrutura, segurança e integração. Busca vetorial, RAG e ML introduzem especializações adicionais quando adotados. Time pequeno pode começar com API e uma projeção operacional, sem incorporar IA ou CDC prematuramente. Considerar quantidade de produtos, demanda de evolução, cobertura de incidentes, SLA e dependência de especialistas; não inferir headcount fixo. Responsabilidades pelo sistema de origem, produtos de dados e aplicação precisam estar claras.

## Modelagem e disponibilização

Gold representa produtos versionados com identidade, contratos e semântica. Projeções online podem ser desnormalizadas por padrão de acesso; índices usam documentos e metadados; features usam chave de entidade e tempo de evento para evitar vazamento temporal. Reverse ETL usa chaves de destino e regras de integração. Data marts e DW são opcionais e não compõem o caminho crítico de serving.

## Trade-offs e viabilidade

| Aspecto | Avaliação |
| --- | --- |
| Vantagens | Ativação direta dos dados, isolamento da carga online, diferentes canais de consumo, escala independente |
| Desvantagens | Duplicação de dados, consistência eventual, custo de índices e inferência, mais integrações e responsabilidades |
| Cenário recomendado | Produtos digitais com requisitos de latência, dados derivados para operação e IA com fontes governadas |
| Cenário não recomendado | BI exclusivamente batch, equipe sem capacidade de sustentação online ou demanda que não justifique múltiplas projeções |
| Alternativas | API sobre banco operacional para casos simples; RDS/Aurora para acesso relacional; batch de sincronização quando frescor permitir; busca textual sem IA quando suficiente |

## Evolução proposta

Priorizar um produto e uma projeção operacional, validar latência, frescor e custo; ampliar integrações conforme necessidade. Introduzir RAG ou ML somente com problema de negócio, dados autorizados e avaliação de qualidade. Testar recuperação, exclusão, segurança e capacidade antes de expansão.

## Referências

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS DMS CDC](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html)
- [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [SageMaker Feature Store](https://docs.aws.amazon.com/sagemaker/latest/dg/feature-store.html)

[Voltar ao portfólio](../../README.md)
