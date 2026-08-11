# 01. Visão do Sistema

## Objetivo

O **Sistema de Loja de Roupas** é uma aplicação web criada para controlar vendas simples de uma loja que trabalha com clientes, produtos e pagamentos em dinheiro.

A ideia principal é permitir que a loja saiba:

- Quem são seus clientes
- Quais produtos estão cadastrados
- Quais compras cada cliente realizou
- Quanto cada cliente já pagou
- Quanto cada cliente ainda deve

## Problema que o sistema resolve

Muitas lojas pequenas controlam vendas fiadas ou pagamentos parciais de forma manual, em caderno, planilha ou mensagens. Isso pode gerar erro de cálculo, esquecimento de pagamentos e dificuldade para consultar o histórico de cada cliente.

O sistema organiza esse fluxo em uma aplicação simples, acessada pelo navegador.

## Escopo atual

O sistema possui as seguintes funcionalidades:

- Cadastro de clientes
- Cadastro de produtos
- Registro de compras
- Cálculo automático do total da compra
- Consulta da ficha do cliente
- Registro de pagamentos em dinheiro
- Cálculo automático do saldo devedor

## Fora do escopo neste momento

Para manter o projeto simples e adequado ao curso, alguns recursos não foram incluídos nesta primeira versão:

- Login de usuário
- Controle de estoque
- Pagamento por cartão ou PIX
- Nota fiscal
- Integração com banco de dados real
- Edição e exclusão de registros

Esses itens podem ser evoluções futuras do projeto.

## Perfil de uso

O sistema foi pensado para uma pessoa da loja registrar operações do dia a dia:

1. Cadastrar o cliente.
2. Cadastrar os produtos vendidos.
3. Registrar uma compra para o cliente.
4. Consultar a ficha do cliente.
5. Registrar pagamentos em dinheiro quando o cliente abater parte da dívida.

## Estrutura da aplicação

O projeto possui frontend e backend no mesmo repositório.

- O frontend fica na pasta `public`.
- A API fica na pasta `src`.
- O servidor é iniciado pelo arquivo `server.js`.
- Os dados ficam no arquivo `data/db.json`.
- Os testes ficam na pasta `tests`.
