# Disponibilização e modelagem de dados

## Modelos de plataforma e consumo

| Modelo | Finalidade | Vantagens | Limitações e indicação |
| --- | --- | --- | --- |
| Data Lake | Armazenamento flexível de dados em múltiplos formatos | Desacopla computação e armazenamento | Requer catálogo, governança e disciplina de publicação; adequado a ingestão e exploração |
| Data Warehouse | Integração estruturada e consumo analítico | SQL, consistência semântica e desempenho conforme workload | Modelagem, capacidade e manutenção; indicado a BI recorrente |
| Data Mart | Produto analítico orientado a um domínio | Semântica focada e acesso controlado | Pode duplicar definições; dimensões e métricas devem ser coordenadas |
| Lakehouse | Dados em armazenamento aberto com capacidades de gerenciamento de tabelas e analytics | Interoperabilidade, snapshots e atualização quando suportados | Complexidade de catálogo, engines e manutenção; adequado a necessidades compartilhadas |

Não são categorias excludentes. Marts podem existir em DW ou lakehouse. Medallion organiza maturidade dos dados, não determina tecnologia ou modelagem. Parquet é formato de arquivo; sozinho não estabelece capacidades lakehouse.

## Estratégias de modelagem

| Modelo ou técnica | Quando usar | Trade-off |
| --- | --- | --- |
| Star schema | BI com fatos de grão definido e dimensões conformadas | Consultas simples; requer integração e regras de negócio |
| Snowflake schema | Hierarquias e normalização dimensional justificadas | Menos redundância; mais joins |
| Data Vault | Integração histórica e auditável de múltiplas fontes | Hubs, links e satellites; exige camada de consumo e conhecimento especializado |
| 3NF | Integridade relacional e integração normalizada | Menos redundância; consultas analíticas mais complexas |
| OBT | Consumo focado em consultas previsíveis | Menos joins; redundância e risco de dupla contagem |
| SCD1 | Atributo com estado atual, sem necessidade de histórico | Simplicidade; perda de histórico anterior |
| SCD2 | Histórico de atributos necessário à análise temporal | Mais versões, controle de vigências e chaves substitutas |
| Bridge tables | Relacionamentos muitos-para-muitos | Exige semântica de agregação, rateio ou contagem distinta |

SCD e bridge são técnicas de modelagem, não arquiteturas autônomas. A escolha depende do grão, cardinalidade, temporalidade, aditividade das medidas e contratos de consumo.

## Exemplo independente: análise de vendas

Um fato de venda pode ter grão de item de pedido, dimensões de produto, cliente e data. O preço e a quantidade pertencem ao fato; atributos históricos de cliente podem exigir SCD2. Uma relação N:N entre produto e categoria exige bridge e cuidado com somas. Para um mart mensal, agregar somente medidas compatíveis com o grão. Uma OBT pode atender consulta específica, sem substituir a definição de métricas corporativas.

A camada semântica documenta indicadores, regras de acesso, periodicidade, proprietário e critérios de qualidade. Consumo direto da Bronze não é o padrão para BI; exploração técnica tem papéis separados e autorização explícita.

## Consumo operacional e ativação de dados

| Padrão | Finalidade | Decisão de modelagem |
| --- | --- | --- |
| API de dados | Servir aplicações e sites | Projeção por chave e contrato de resposta |
| Read model operacional | Consultas de baixa latência | Desnormalização segundo padrões de acesso |
| Busca textual ou vetorial | Recuperação de conteúdo para aplicações e RAG | Documentos, metadados de autorização, embeddings e versão |
| Feature store | Atributos para ML | Chave de entidade, tempo do evento e consistência treino/inferência |
| Reverse ETL | Sincronizar dados derivados com CRM e ERP | Identidade de destino, upsert idempotente e reconciliação |
| Eventos de domínio | Acionar sistemas e automações | Contrato versionado e semântica de entrega |

A Gold não precisa ser consultada diretamente por sites ou IA: bancos operacionais, índices e feature stores são projeções reconstruíveis com requisitos próprios. Alterações transacionais passam pelas interfaces autorizadas do sistema de registro.

[Estudo completo](../architectures/ai-operational-serving/README.md)

[Voltar](../README.md)
