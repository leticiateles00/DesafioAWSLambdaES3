# DesafioAWSLambdaES3
# Desafio DIO — Executando Tarefas Automatizadas com AWS Lambda e S3

## Objetivo
O objetivo deste desafio é aplicar os conceitos aprendidos sobre **automação de tarefas em ambientes AWS**, utilizando os serviços **Amazon S3**, **AWS Lambda** e **CloudFormation**.

A proposta consiste em criar uma infraestrutura automatizada capaz de **executar funções automaticamente** a partir de **eventos de upload** em um bucket S3.  
Toda a configuração é feita **como código (IaC)**, garantindo reprodutibilidade, escalabilidade e versionamento da infraestrutura.

---

## Desenvolvimento do Projeto

Durante o desenvolvimento, foi criado um **template CloudFormation em YAML** que:
- Cria um **bucket S3** com **versionamento habilitado**;
- Cria uma **função Lambda** escrita em **Python 3.9**;
- Configura o **gatilho de evento** do S3 (`ObjectCreated`) para invocar a Lambda;
- Define uma **IAM Role** para a Lambda com permissões restritas (S3 e CloudWatch);
- Cria automaticamente todas as dependências e permissões necessárias.

A função Lambda é responsável por:
- Ler o arquivo recém-enviado ao S3;
- Fazer uma cópia do mesmo arquivo para a pasta `processed/` dentro do bucket;
- Registrar logs de execução e sucesso no **CloudWatch Logs**.

---
<img width="443" height="504" alt="AWS" src="https://github.com/user-attachments/assets/8bc03f4a-2c6c-4fc6-9927-06173ec71c90" />

---
## Insights e Aprendizados
Durante o desafio, vários conceitos fundamentais foram aplicados e consolidados:

- Automação com CloudFormation

Aprender a descrever toda a infraestrutura como código (IaC) em YAML trouxe clareza, reprodutibilidade e versionamento.
O uso do CloudFormation elimina configurações manuais e permite recriar ambientes idênticos com um único comando.

- Integração Event-driven (S3 → Lambda)

O modelo event-driven elimina a necessidade de agendamentos ou scripts externos.
O S3 se comunica diretamente com a Lambda, tornando o sistema reativo e eficiente.

- Segurança com IAM

O uso do princípio do menor privilégio garantiu que a Lambda tenha acesso apenas ao necessário, reduzindo riscos.

- Observabilidade

O CloudWatch Logs foi essencial para monitorar a execução da Lambda, permitindo análise de falhas e auditoria de eventos.

- Versionamento no S3

O versionamento permite restaurar arquivos antigos e acompanhar o histórico de alterações, o que é essencial em pipelines automatizados e ambientes de produção.

- Escalabilidade e Custo

A arquitetura serverless escala automaticamente conforme o volume de uploads, e cobra apenas pelo uso efetivo — sem necessidade de servidores dedicados.
