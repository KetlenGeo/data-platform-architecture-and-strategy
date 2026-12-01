# Decisões e trade-offs de plataforma

A arquitetura adequada depende de requisitos, custo total de propriedade, capacidade operacional e crescimento. Nenhuma solução é universalmente superior. As avaliações abaixo são qualitativas, não benchmarks.

| Solução | Custo e elasticidade | Limites de escala | Sustentação | Indicação |
| --- | --- | --- | --- | --- |
| EMR batch | Computação concentrada na janela; ociosidade evitável | Inicialização, origem, shuffle, quotas | Spark e ciclo de vida de clusters | Grandes lotes periódicos |
| Lake + DW | Capacidade analítica dedicada ou variável; cópias adicionais | Concorrência SQL, cargas, distribuição | Spark, SQL e modelagem | BI corporativo recorrente |
| Lakehouse | Computação e armazenamento desacoplados; manutenção de tabelas | Commits, arquivos pequenos, metadados, compatibilidade | Spark, catálogo e formato de tabela | Atualizações e histórico em armazenamento aberto |
| Serverless por eventos | Custo por uso; pode crescer por invocação e orquestração | Quotas, backlog, partições quentes, concorrência | Estados, idempotência e falhas distribuídas | Chegadas variáveis e resposta assíncrona |
| IA e serving operacional | Capacidade online, armazenamento derivado, APIs e inferência | Latência de cauda, chaves quentes, atualização de índices, quotas | Dados, APIs, integração e ML conforme escopo | Produtos digitais, automações e IA |

## Decisões condicionais

- EMR versus Glue: controle fino de runtime e configuração versus menor gestão de infraestrutura. Comparar versões, tempo de inicialização, volume, paralelismo e capacidade do time.
- Athena versus Redshift: consulta sob demanda por bytes versus capacidade analítica dedicada ou serverless; comparar frequência, concorrência, latência e modelagem.
- Parquet versus Iceberg: formato de arquivo simples versus gerenciamento de tabela com snapshots e commits; não são formatos mutuamente excludentes.
- Batch versus eventos: consolidar trabalho para reduzir overhead versus disponibilizar dados após chegada; avaliar SLA, volume e amplificação de custos.
- Batch incremental versus CDC: cursor adequado quando mudanças são identificáveis; CDC pode capturar exclusões e reduzir atraso, mas exige retenção de logs, compatibilidade e reconciliação.
- Serviços gerenciados versus operação própria: reduzir tarefas de infraestrutura pode aumentar dependência do serviço, restrições de configuração e custo variável.

- Consulta analítica versus serving online: separar processamento histórico do caminho crítico de requisição; avaliar custo de projeções e defasagem.
- RAG versus ML preditivo: recuperação de documentos autorizados versus atributos versionados e inferência; adotar conforme requisito.

Escala deve ser avaliada em diferentes dimensões: volume de dados, quantidade de fontes, concorrência de execução, consumidores, diversidade de modelos e capacidade de sustentação. Custo deve incluir operação humana, reprocessamento, indisponibilidade, transferência, retenção e manutenção. A comparação financeira requer região, preços e workload reais; não há valores absolutos estimados aqui.

[Voltar](../README.md)
