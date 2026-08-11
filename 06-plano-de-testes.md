# 06. Plano de Testes

## Objetivo

Este plano de testes define como o **Sistema de Loja de Roupas** será validado.

O foco é garantir que as principais funcionalidades funcionem corretamente e que as regras de negócio sejam respeitadas.

## Escopo dos testes

Serão testadas as seguintes áreas:

- Cadastro de clientes
- Cadastro de produtos
- Registro de compras
- Cálculo do total da compra
- Consulta da ficha do cliente
- Registro de pagamentos em dinheiro
- Cálculo do saldo devedor
- Validações de dados obrigatórios e inválidos

## Fora do escopo

Nesta primeira versão, não serão testados:

- Login e autenticação
- Controle de estoque
- Integração com banco de dados real
- Integração com meios de pagamento
- Envio de e-mail ou mensagem
- Emissão de nota fiscal

Essas funcionalidades não fazem parte do escopo atual do sistema.

## Tipos de teste

### Testes de API

Validam as rotas do backend e as regras de negócio.

Ferramentas:

- Vitest
- Supertest

Status atual:

```text
Implementado
```

### Testes manuais

Validam o comportamento do sistema pelo navegador, simulando o uso por uma pessoa da loja.

Status atual:

```text
Planejado/documentado
```

### Testes de interface

Validam fluxo completo no navegador de forma automatizada.

Ferramenta sugerida:

- Playwright

Status atual:

```text
Próxima evolução
```

## Ambiente de teste

Ambiente local:

```text
Sistema operacional: Windows
Runtime: Node.js
Servidor local: http://localhost:3000
Armazenamento: data/db.json
```

## Massa de teste sugerida

Clientes:

- Maria Silva
- João Nunes
- Beatriz Costa

Produtos:

- Camiseta preta - R$ 59,90
- Calça jeans - R$ 120,00
- Jaqueta - R$ 200,00

Compras:

- Cliente com uma compra
- Cliente com mais de um produto na compra
- Cliente com pagamento parcial
- Cliente com saldo quitado

## Critérios de entrada

Para iniciar os testes:

- O projeto deve estar instalado.
- As dependências devem estar instaladas.
- O servidor deve iniciar sem erro.
- A aplicação deve estar acessível no navegador.

## Critérios de saída

Os testes podem ser considerados concluídos quando:

- Os testes automatizados passarem.
- Os principais fluxos manuais forem executados.
- As regras de negócio documentadas forem validadas.
- Não houver defeitos críticos conhecidos.

## Riscos

- Alterações no cálculo de saldo podem afetar a ficha do cliente.
- Mudanças nas rotas da API podem quebrar os testes automatizados.
- Dados no arquivo JSON podem ser alterados manualmente e causar inconsistência.

## Estratégia de regressão

Sempre que houver alteração no backend, executar:

```bash
npm.cmd test
```

Sempre que houver alteração na tela, validar manualmente:

- Cadastro de cliente
- Cadastro de produto
- Registro de compra
- Consulta da ficha
- Abatimento de pagamento
