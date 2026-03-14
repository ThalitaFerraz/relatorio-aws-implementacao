# Documentação oficial dos serviços AWS utilizados

## Objetivo
Este anexo apresenta as referências oficiais da AWS utilizadas como base teórica e prática para o desenvolvimento do projeto. Cada serviço descrito foi aplicado de forma a demonstrar conceitos fundamentais de computação em nuvem, como disponibilidade, escalabilidade, resiliência e economia de custos.

---

## Amazon S3 (Simple Storage Service)

- **Link oficial:** https://docs.aws.amazon.com/s3/

### Descrição
O Amazon S3 é um serviço de armazenamento de objetos que oferece durabilidade de 99,999999999% (11 noves) e alta disponibilidade. Por ser um serviço gerenciado, dispensa a manutenção de hardware e permite o armazenamento de grandes volumes de dados com custos proporcionais ao uso.

### Aplicação no projeto
No contexto do desafio, o S3 representa a camada de armazenamento de dados não-estruturados, sendo indicado para guardar documentos, logs, backups e demais artefatos de forma econômica e segura.

---

## Amazon RDS (Relational Database Service)

- **Link oficial:** https://docs.aws.amazon.com/rds/

### Descrição
O Amazon RDS é um serviço gerenciado para bancos de dados relacionais, que automatiza tarefas como provisionamento, patching, backups, replicação e recovery. Suporta diversos mecanismos (MySQL, PostgreSQL, SQL Server, etc.) e permite configurar escalabilidade vertical e horizontal conforme a demanda.

### Aplicação no projeto
No projeto, o RDS representa a camada de persistência de dados estruturados, reduzindo a necessidade de administração manual do banco e garantindo disponibilidade e consistência através de backups automáticos e monitoramento integrado.

---

## Amazon EC2 (Elastic Compute Cloud)

- **Link oficial:** https://docs.aws.amazon.com/ec2/

### Descrição
O Amazon EC2 fornece instâncias de máquinas virtuais elásticas, permitindo ajuste fino de CPU, memória, armazenamento e rede. Com ele, é possível iniciar, parar e redimensionar servidores conforme a carga de trabalho, otimizando custos e desempenho.

### Aplicação no projeto
No contexto do desafio, o EC2 representa a camada de computação, demonstrando como servidores virtuais podem substituir datacenters físicos, fornecer elasticidade e permitir o provisionamento rápido de ambientes de produção.
