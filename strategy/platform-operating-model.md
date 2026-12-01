# Infraestrutura, entrega e capacidade operacional

## Provisionamento e dimensionamento

Infraestrutura como código com Terraform permite versionamento, revisão e repetibilidade. Separar ambientes e contas conforme risco; proteger estado remoto, restringir acesso e usar locking suportado pelo backend. Revisar planos e drift, fixar versões de providers e módulos, evitar segredos em código/estado sempre que possível. Recursos efêmeros de execução precisam de ciclo de vida próprio.

Dimensionamento considera workload e não apenas volume bruto: CPU, memória, disco temporário, throughput, rede, concorrência, skew, shuffle, arquivos, latência de origem e quotas. Para Spark, observar spill, GC, duração por stage e utilização; para DW, filas, planos SQL, distribuição e concorrência; para serverless, limites de execução, mensagens e taxas. Selecionar famílias e capacidade após validação representativa. Nenhuma configuração de máquina é prescrita sem evidência.

## CI/CD e ambientes

Versionar código, contratos, SQL e IaC. Validação inclui lint, testes unitários, integração, segurança de dependências e plano de infraestrutura. Usar credenciais de curta duração via identidade federada quando suportado, permissões mínimas e aprovação de produção. Artefatos imutáveis e migrações compatíveis permitem reversão planejada. Rollback de código não reverte automaticamente dados ou schema; snapshots, versões e recuperação precisam ser avaliados.

## Capacidade e maturidade do time

| Contexto | Decisão arquitetural | Risco a considerar |
| --- | --- | --- |
| Time enxuto, generalista | Reduzir motores e componentes; automatizar tarefas repetitivas | Dependência de poucas pessoas, capacidade de suporte |
| Time com especialistas em Spark e infraestrutura | EMR pode ser viável quando controle adicional traz benefício | Custo de sustentação, plantão e dependência de especialistas |
| Time com domínio SQL e BI | DW e marts podem facilitar ownership semântico | Gargalos de modelagem e coordenação de domínios |
| Time com experiência em sistemas distribuídos | Eventos e estados podem atender SLAs menores | Complexidade de retries, concorrência e incidentes |
| Time em evolução para formatos abertos | Adoção gradual de Iceberg, com formação e validação | Compatibilidade e manutenção operacional |

Quantidade de profissionais não é determinada por tecnologia isoladamente. Avaliar simultaneamente demanda de evolução, volume de incidentes, disponibilidade, criticidade, cobertura de férias e competências. Responsabilidades incluem engenharia de dados, infraestrutura e segurança, qualidade e negócio; uma pessoa pode acumular funções se capacidade e segregação permitirem. Não confundir maturidade técnica com número de integrantes.

## Operação e evolução

Produtos de dados têm responsáveis, contratos, SLOs de frescor e qualidade, observabilidade e estratégia de recuperação. Incidentes precisam de escalonamento e diagnóstico por lote. FinOps integra tags, atribuição de custos, limites, revisão de ociosidade e capacidade. Budgets e alertas não são, por padrão, tetos rígidos de gasto. A decisão de evoluir deve considerar benefício, risco, esforço, capacidade e reversibilidade.

A publicação apresenta conclusões de engenharia, não questionários, rubricas, planilhas de esforço ou metodologia comercial de assessment.

## Referências

- [Terraform — documentação](https://developer.hashicorp.com/terraform/docs)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Cloud Financial Management](https://aws.amazon.com/aws-cost-management/)

[Voltar](../README.md)
