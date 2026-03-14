# Guia de boas práticas de segurança em AWS

Este guia reúne práticas recomendadas para melhorar a segurança de ambientes na AWS.

## 1. Uso de IAM com princípio do menor privilégio
- Crie usuários/grupos/roles com permissões mínimas necessárias.
- Evite usar a conta root para tarefas do dia a dia.
- Utilize IAM Roles para serviços (EC2, Lambda, etc.) em vez de chaves estáticas.

## 2. Autenticação forte e MFA
- Ative MFA (autenticação multifator) para todos os usuários.
- Utilize senhas fortes e políticas de rotação de credenciais.

## 3. Criptografia
- Ative criptografia em repouso para S3, EBS e RDS.
- Utilize TLS/SSL para criptografar dados em trânsito.

## 4. Network Security
- Use VPCs e sub-redes para isolar ambientes (produção, homologação, dev).
- Configure grupos de segurança e ACLs para permitir apenas o tráfego necessário.

## 5. Monitoramento e auditoria
- Ative o AWS CloudTrail para registrar ações na conta.
- Use CloudWatch e AWS Config para monitorar recursos e detectar mudanças.

## 6. Backups e recuperação
- Configure backups automatizados (RDS, EBS, S3 versioning).
- Teste rotinas de restauração periodicamente.

## 7. Atualizações e manutenção
- Mantenha sistemas operacionais e softwares atualizados.
- Acompanhe avisos de segurança e patches da AWS.
