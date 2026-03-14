# Plano de migração de infraestrutura para cloud

Este documento apresenta um plano simplificado para migrar serviços de TI de uma infraestrutura on-premises para a nuvem AWS.

## 1. Levantamento de ativos
- Identificar servidores, aplicações, bancos de dados e dependências existentes.
- Listar volumes de dados, requisitos de performance e horários de maior uso.

## 2. Classificação de prioridades
- Separar serviços críticos (produção) de ambientes de teste/desenvolvimento.
- Definir quais serviços migrar primeiro, priorizando aplicações com menor risco e maior ganho.

## 3. Escolha de serviços AWS
- Armazenamento: Amazon S3 para arquivos estáticos e backups.
- Banco de dados: Amazon RDS para banco de dados gerenciados.
- Computação: Amazon EC2 para aplicações que rodavam em servidores físicos ou VMs.

## 4. Migração gradual
- Criar ambiente na nuvem em paralelo (rede, VPC, sub-redes, segurança).
- Sincronizar dados iniciais e testar funcionamento.
- Redirecionar tráfego incrementalmente, monitorando desempenho.

## 5. Validação e otimização
- Monitorar custo e desempenho com CloudWatch e Billing.
- Ajustar tamanho de instâncias, políticas de retenção e armazenamento em camadas.
- Desativar infraestrutura física antiga após validação.
