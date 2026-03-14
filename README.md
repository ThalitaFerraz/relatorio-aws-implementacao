# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 14/03/2026  
Empresa: Abstergo Industries  
Responsável: Thalita Ferraz  

## Introdução
Este relatório apresenta o processo de implementação de ferramentas em cloud na empresa Abstergo Industries, realizado por Thalita Ferraz. O objetivo do projeto foi identificar e implementar três serviços da plataforma Amazon Web Services (AWS) com foco na redução imediata de custos operacionais, otimização da infraestrutura tecnológica e melhoria da eficiência dos processos internos da empresa.

A adoção de soluções em nuvem permite reduzir gastos com servidores físicos, manutenção de infraestrutura local, consumo de energia e custos com armazenamento de dados, além de oferecer maior flexibilidade e escalabilidade para os sistemas da organização.

## Descrição do Projeto
O projeto de implementação foi dividido em três etapas, cada uma utilizando um serviço AWS capaz de gerar economia financeira e otimizar processos tecnológicos dentro de uma indústria farmacêutica.

### Etapa 1
**Nome da ferramenta:** Amazon S3 (Simple Storage Service)  

**Foco da ferramenta:** Armazenamento de dados e documentos com baixo custo.  

**Descrição do caso de uso:**  
A indústria farmacêutica produz grande quantidade de documentos digitais, como registros de produção, relatórios de testes laboratoriais, documentação regulatória e backups de sistemas.  
Antes da implementação da nuvem, esses dados eram armazenados em servidores locais, gerando custos com hardware, manutenção, energia e espaço físico.  
Com a implementação do Amazon S3, a empresa passa a armazenar esses arquivos em um ambiente altamente durável e escalável, pagando apenas pelo armazenamento utilizado. Além disso, a utilização da classe de armazenamento S3 Glacier permite arquivar dados antigos com custo extremamente reduzido, diminuindo significativamente as despesas com armazenamento de longo prazo.  
Essa solução reduz custos com infraestrutura física e aumenta a segurança e disponibilidade dos dados.

### Etapa 2
**Nome da ferramenta:** Amazon RDS (Relational Database Service)  

**Foco da ferramenta:** Redução de custos de administração e manutenção de bancos de dados.  

**Descrição do caso de uso:**  
Os sistemas internos da empresa utilizam bancos de dados para armazenar informações críticas, como controle de estoque, rastreabilidade de medicamentos, dados de produção e informações de pesquisas farmacêuticas.  
Tradicionalmente, a gestão desses bancos de dados exige servidores dedicados, licenças de software, manutenção constante e equipe especializada para administração da infraestrutura.  
Com a implementação do Amazon RDS, a empresa passa a utilizar um banco de dados gerenciado pela AWS, que automatiza tarefas como backups, atualizações, monitoramento e recuperação de falhas.  
Isso reduz a necessidade de manutenção manual, diminui custos com infraestrutura local e permite que a equipe de TI foque em atividades mais estratégicas.

### Etapa 3
**Nome da ferramenta:** Amazon EC2 (Elastic Compute Cloud)  

**Foco da ferramenta:** Redução de custos com servidores físicos e melhor utilização de recursos computacionais.  

**Descrição do caso de uso:**  
Os sistemas utilizados pela empresa para gestão de produção, controle de qualidade e análise de dados laboratoriais dependem de servidores para funcionamento.  
Antes da migração para a nuvem, era necessário investir em servidores físicos que muitas vezes permaneciam subutilizados, gerando desperdício de recursos e custos elevados com manutenção e energia elétrica.  
Com o uso do Amazon EC2, a empresa passa a utilizar servidores virtuais sob demanda, pagando apenas pelos recursos computacionais utilizados. Além disso, é possível ajustar rapidamente a capacidade dos servidores de acordo com a demanda, evitando gastos com infraestrutura ociosa.  
Essa abordagem permite maior eficiência no uso de recursos e redução significativa dos custos operacionais de TI.

## Conclusão
A implementação dos serviços Amazon S3, Amazon RDS e Amazon EC2 na empresa Abstergo Industries possibilita uma redução significativa dos custos com infraestrutura de TI, ao substituir servidores físicos por soluções escaláveis em nuvem.

Além da economia financeira, as ferramentas implementadas também aumentam a segurança, disponibilidade e eficiência dos sistemas corporativos. A utilização de serviços gerenciados reduz a necessidade de manutenção manual e melhora a gestão dos recursos tecnológicos da empresa.

Recomenda-se a continuidade da utilização das soluções AWS implementadas, bem como a análise futura de outras ferramentas em nuvem que possam ampliar ainda mais a redução de custos e a eficiência operacional da empresa.

## Anexos
Os documentos a seguir estão disponíveis na pasta `anexos/` deste projeto.

- [Documentação oficial dos serviços AWS utilizados](anexos/documentacao-aws.md)
- [Plano de migração de infraestrutura para cloud](anexos/plano-migracao-cloud.md)
- [Estimativa de redução de custos com infraestrutura local](anexos/estimativa-reducao-custos.md)
- [Guia de boas práticas de segurança em AWS](anexos/guia-seguranca-aws.md)

Assinatura do Responsável pelo Projeto  

Thalita Ferraz
