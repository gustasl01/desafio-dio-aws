# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 14 de fevereiro de 2025
Empresa: Abstergo Industries
Responsável: Gustavo Santos Leite

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Gustavo Santos Leite. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar diminuição de custos imediatos, considerando que a empresa atua como distribuidora farmacêutica no modelo B2B, revendendo produtos para farmácias e revendedores que atendem o cliente final, e ainda não possui nenhum serviço em nuvem implementado.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1:
- Amazon EC2 com Savings Plans
- Migração da infraestrutura de servidores locais para computação em nuvem com plano de economia
- A Abstergo Industries mantém servidores físicos para rodar seu ERP e sistema de gestão de pedidos, que permanecem ligados 24 horas mesmo em períodos de baixo uso, gerando custo fixo elevado. Com a migração para instâncias EC2 e a contratação de um Savings Plan de 1 ano, a empresa obtém descontos de até 72% em relação ao preço sob demanda, elimina os custos com hardware físico, energia e manutenção, e garante alta disponibilidade com SLA de 99,99% para os sistemas que atendem os pedidos dos clientes B2B.

Etapa 2:
- Amazon RDS (Relational Database Service)
- Banco de dados gerenciado em nuvem com alta disponibilidade e backup automatizado
- A distribuidora lida diariamente com dados críticos de estoque de medicamentos, pedidos de farmácias, histórico de clientes e movimentações financeiras, hoje armazenados em um servidor local sem backup automatizado confiável. Com o Amazon RDS, o banco de dados migra para um ambiente gerenciado onde a AWS cuida de backups diários, atualizações e replicação entre zonas de disponibilidade. Utilizando instâncias Reserved de 1 ano, a economia chega a 69% em relação ao modelo on-demand, além de liberar a equipe de TI da manutenção manual do banco de dados.

Etapa 3:
- Amazon S3 com Intelligent-Tiering
- Armazenamento inteligente de documentos regulatórios, fiscais e catálogos de produtos
- O setor farmacêutico exige a guarda de grandes volumes de documentos obrigatórios como notas fiscais eletrônicas, laudos de qualidade, certificados de conformidade com a ANVISA e contratos com fornecedores. Com o Amazon S3 Intelligent-Tiering, esses arquivos são movidos automaticamente entre camadas de custo conforme o padrão de acesso, sem intervenção manual. Documentos recentes ficam na camada frequente e os mais antigos são migrados para camadas mais baratas automaticamente, gerando uma redução de até 80% no custo de armazenamento em relação aos servidores locais. Adicionalmente, farmácias e revendedores parceiros podem receber links seguros para baixar catálogos e fichas técnicas diretamente do S3.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução significativa de custos operacionais e de infraestrutura de TI, maior disponibilidade dos sistemas de gestão de pedidos, conformidade com as exigências regulatórias do setor farmacêutico e capacidade de escalar a operação de distribuição sem investimento em hardware adicional, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

- Planilha de comparativo de custos: infraestrutura local vs. AWS (fev/2025)
- Manual de configuração do Amazon EC2 com Savings Plans — Abstergo Industries
- Documentação de arquitetura AWS — Diagrama de fluxo dos serviços implementados
- Política de retenção de documentos regulatórios no Amazon S3

Assinatura do Responsável pelo Projeto:

Gustavo Santos Leite
