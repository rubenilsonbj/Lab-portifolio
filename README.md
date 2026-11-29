# Arquitetura Web de Três Camadas da AWS
Esse é um Lab. de portifólio de Projeto AWS.

## Descrição: 
Este e um Lab é um passo a passo prático de uma arquitetura web de três camadas na AWS. Criaremos manualmente os componentes e configurações necessários de rede, segurança, aplicação e banco de dados para executar essa arquitetura de forma disponível e escalável.


## Visão geral da arquitetura
![AWS Architecture - DrawIO](https://github.com/pandacloud1/AWS_Project1/assets/134182273/3e46931f-0802-48a7-b044-22cd2afde467)

Nessa arquitetura, um Application Load Balancer público encaminha o tráfego do cliente para nossas instâncias EC2 da camada web. A camada da web executa servidores da web Nginx configurados para servir um site React.js e redireciona nossas chamadas de API para o balanceador de carga interno da camada do aplicativo. O balanceador de carga interno encaminha esse tráfego para a camada do aplicativo, que é escrito em Node.js. A camada de aplicação manipula dados em um banco de dados Aurora MySQL multi-AZ e os retorna para nossa camada da web. Balanceamento de carga, verificações de integridade e grupos de escalonamento automático são criados em cada camada para manter a disponibilidade dessa arquitetura.

