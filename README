# 🚀 Gerenciamento de Ambientes Serverless: AWS Lambda Aliases + API Gateway Stages

## ⚠️ O Problema: A bagunça dos ambientes
Imagine que você tem um aplicativo no ar (em Produção) que as pessoas usam todo dia. Você quer criar uma funcionalidade nova ou corrigir um bug.

Você não pode simplesmente mexer no código que está rodando ao vivo, porque se você errar uma linha, o aplicativo de todo mundo cai. Então, você precisa de um ambiente de Desenvolvimento (Dev) para testar as coisas com segurança.

A forma "ingênua" de resolver isso seria criar duas funções Lambda totalmente separadas (uma chamada `minha-funcao-dev` e outra `minha-funcao-prod`) e duas APIs diferentes no API Gateway. Mas isso dá um trabalho gigante para manter e escalonar.

---

## 🎯 O Objetivo do Exercício
Este laboratório resolve esse problema de forma inteligente e elegante: usando a mesma função Lambda e a mesma API, mas separando os caminhos.

O objetivo é fazer com que:
* Se o usuário acessar `meusite.com/dev/recurso`, ele acione o código novo que está sendo testado.
* Se o usuário acessar `meusite.com/prod/recurso`, ele acione o código antigo e estável que os clientes usam.

---

## 🛠️ Como o laboratório resolve isso? (As ferramentas)
O segredo está em usar duas funcionalidades específicas da AWS:

### 1. Lambda Aliases (Apelidos do Lambda)
Uma função Lambda tem "versões" (como se fossem fotos do seu código no tempo: Versão 1, Versão 2, Versão 3).
Os Aliases são como etiquetas ou ponteiros que você cria. Você pode criar um alias chamado `dev` e apontá-lo para a versão mais recente do código (Versão 1). E pode criar um alias chamado `prod` e apontá-lo para a versão antiga que está funcionando perfeitamente (Versão 2).

### 2. API Gateway Stages (Estágios da API)
O API Gateway permite que você crie "ambientes" (Stages) para a sua API. Neste exercício, foram criados dois estágios: um chamado `Desenvolvimento` e outro chamado `Produção`.

> **A mágica acontece aqui:** O API Gateway foi configurado para que, quando alguém acessar o estágio de desenvolvimento, a API use uma variável para chamar o Lambda com o alias `dev`. Quando acessarem o estágio de produção, ela chama o Lambda com o alias `prod`.

### 📝 Resumo da Ópera
Em vez de duplicar o trabalho criando várias funções, a estrutura conta com:
* **1 única Função Lambda** (mas com "etiquetas" apontando para códigos de versões diferentes).
* **1 única API no API Gateway** (mas com duas portas de entrada: `/Desenvolvimento` e `/Produção`).

---

## 🏗️ Desenho da Arquitetura
Abaixo está a estrutura montada para ilustrar esse fluxo de ponta a ponta:

![Arquitetura do Projeto](./imagens/diagrama.png)

---

## 📜 Código do Back-end Serverless (Python)

Este é o script salvo dentro do AWS Lambda. Ele lê e extrai as variáveis de contexto da requisição (`requestContext`), respondendo dinamicamente de acordo com o ambiente que o chamou, além de contar com suporte a CORS e tratamento correto de caracteres:

```python
import json
import os

def lambda_handler(event, context):
    try:
        stage = event['requestContext']['stage']
    except KeyError:
        stage = 'desconhecido'

    response_body = {
        'message': f'Ola do ambiente {stage}!',
        'functionVersion': context.function_version,
        'functionAlias': (
            context.invoked_function_arn.split(':')[-1]
            if ':' in context.invoked_function_arn else '$LATEST'
        )
    }

    return {
        'statusCode': 200,
        'headers': {
            'Content-Type': 'application/json',
            'Access-Control-Allow-Origin': '*'
        },
        'body': json.dumps(response_body, ensure_ascii=False)
    }
```

---

## 🚀 Telas do Console e Validações

### 1. Configuração do Lambda
A função em Python foi inserida no painel pronta para receber os parâmetros de contexto.

![Configuração da Função Lambda](./imagens/Captura%20de%20Tela%20(1801).png)

### 2. Publicação de Versões e Criação de Aliases
Snapshots do código foram publicados para gerar as versões estáticas. Em seguida, os ponteiros (Aliases) foram configurados apontando cada um para a sua respectiva versão.

![Aliases e Versões Criadas](./imagens/Captura%20de%20Tela%20(1823).png)

### 3. Roteamento Dinâmico com API Gateway Stages
Criação da API REST com integração Lambda Proxy. Na rota, a chamada do Lambda foi vinculada utilizando a variável de estágio: `minha-funcao:${stageVariables.env}`.

![Estrutura de Estágios da API](./imagens/Captura%20de%20Tela%20(1822).png)

---

## 🧪 Resultados dos Testes Práticos

Ao efetuar as requisições nas URLs públicas geradas pelos estágios do API Gateway, os retornos JSON validaram o sucesso do isolamento:

* **Endpoint de Desenvolvimento (`/Desenvolvimento/hello`):** Retornou apontando para o ambiente de testes e utilizando o alias `dev`.
![Teste Dev](./imagens/Captura%20de%20Tela%20(1820).png)

* **Endpoint de Produção (`/Produção/hello`):** Retornou apontando para o ambiente produtivo estável e utilizando o alias `prod`.
![Teste Prod](./imagens/Captura%20de%20Tela%20(1821).png)

---

## 📈 Aprendizados Adquiridos
* **Gerenciamento de Ciclo de Vida (CI/CD):** Entendi o fluxo de deploy seguro de novos códigos em ambientes de homologação sem impactar usuários de produção.
* **FinOps e Eficiência:** Otimização de recursos utilizando o poder das versões e apelidos dentro de um mesmo componente computacional, reduzindo custos e esforço de manutenção.
* **Variáveis de Estágio:** Compreensão prática de como mapear e passar parâmetros dinâmicos do API Gateway para o ecossistema serverless.