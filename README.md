# Arquitetura Web de Três Camadas da AWS
Esse é um Lab. de portifólio de Projeto AWS.

## Descrição: 
Este e um Lab é um passo a passo prático de uma arquitetura web de três camadas na AWS. Criaremos manualmente os componentes e configurações necessários de rede, segurança, aplicação e banco de dados para executar essa arquitetura de forma disponível e escalável.


## Visão geral da arquitetura
![AWS Architecture - DrawIO](https://github.com/pandacloud1/AWS_Project1/assets/134182273/3e46931f-0802-48a7-b044-22cd2afde467)

Nessa arquitetura, um Application Load Balancer público encaminha o tráfego do cliente para nossas instâncias EC2 da camada web. A camada da web executa servidores da web Nginx configurados para servir um site React.js e redireciona nossas chamadas de API para o balanceador de carga interno da camada do aplicativo. O balanceador de carga interno encaminha esse tráfego para a camada do aplicativo, que é escrito em Node.js. A camada de aplicação manipula dados em um banco de dados Aurora MySQL multi-AZ e os retorna para nossa camada da web. Balanceamento de carga, verificações de integridade e grupos de escalonamento automático são criados em cada camada para manter a disponibilidade dessa arquitetura.

### PROJETO AWS
---

# Criando uma arquitetura de 3 camadas e integrando outros recursos da AWS

## Passo 1: Criar dois buckets S3 
- Crie um bucket S3 para armazenar o código do servidor web e do servidor de aplicativos.
- Faça o upload do código para o seu bucket S3 a partir do seu sistema local.
- Crie outro bucket S3 para os logs de fluxo da VPC.

## Etapa 2: Criar função do IAM com políticas 
- S3 somente leitura.
- - Instância principal gerenciada pelo SSM.

## Etapa 3: 
Criar VPC, sub-redes, IGW, NAT-GW e RT 
- Habilitar a atribuição automática de IP público para sub-redes públicas da camada web.
- Criar logs de fluxo para a VPC e usar o bucket S3 criado anteriormente.

## Etapa 4: 
Criar Grupos de Segurança 
1. **External-Load-Balancer-SG** --> HTTP (80): 0.0.0.0/0.
2. **Web-Tier-SG** --> HTTP --> Ext-LB-SG.
3. **Internal-Load-Balancer-SG** --> HTTP --> Web-Tier-SG.
4. **App-Tier-SG** --> Porta 4000 --> Internal-LB-SG.
5. **DB-Tier-SG** --> MySQL (3306) --> App-Tier-SG.

## Etapa 5: Criar grupo de sub-redes de banco de dados e RDS 
- Crie um grupo de sub-redes de banco de dados.
- Crie um RDS - Multi-AZ. -
-  Coloque-os no grupo de sub-redes de banco de dados criado acima.

## Etapa 6: Criar servidor de Aplicativos de teste, instalar pacotes e testar conexões 
- Criar AMI.
- Criar modelo de inicialização usando a AMI.
- Criar grupo de destino. - Criar balanceador de carga interno.
- Criar grupo de escalonamento automático.
- Editar o arquivo `nginx.conf` no sistema local, adicionando `Internal-LB-DNS` e fazer o upload do arquivo para o S3.

## Etapa 7: Criar servidor wWb de teste, instalar pacotes (Nginx, Node.js (React)), testar conexões 
- Criar AMI.
- Criar modelo de inicialização usando a AMI.
- Criar grupo de destino. - Criar balanceador de carga externo.
- Criar grupo de escalonamento automático.

## Step 8: Add External-ALB-DNS Record in Route 53

## Step 9: Create CloudWatch Alarms Along with SNS

## Step 10: Create CloudTrail
