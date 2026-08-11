# 04. Testes da API

Os testes de API foram criados para validar as regras principais do backend sem depender da interface gráfica.

## Ferramentas utilizadas

### Vitest

O Vitest é o executor de testes. Ele organiza os cenários, executa as validações e informa se os testes passaram ou falharam.

Comando usado:

```bash
npm.cmd test
```

### Supertest

O Supertest é usado para simular chamadas HTTP para a API.

Exemplo:

```javascript
await request(app)
  .post("/api/clientes")
  .send({ nome: "Maria Silva", telefone: "(85) 99999-9999" })
  .expect(201);
```

Esse teste envia uma requisição para cadastrar um cliente e espera que a API responda com status `201 Created`.

## Por que testar a API?

Os testes de API validam as regras de negócio diretamente no backend.

Isso é importante porque:

- Garante que dados inválidos sejam bloqueados.
- Verifica se os cálculos estão corretos.
- Ajuda a identificar regressões.
- Permite testar sem depender de cliques na tela.
- Facilita a execução automática em CI.

## Estrutura dos testes

Arquivo principal:

```text
tests/api/loja.api.test.mjs
```

Esse arquivo contém testes para:

- Clientes
- Produtos
- Compras
- Ficha do cliente
- Pagamentos

## Isolamento dos dados

Os testes usam um banco JSON temporário criado na pasta temporária do sistema.

Isso evita que os testes alterem o arquivo real:

```text
data/db.json
```

Assim, os testes podem criar clientes, produtos, compras e pagamentos sem sujar os dados da aplicação.

## Cenários automatizados

Atualmente, a suíte cobre os seguintes cenários:

- Cadastrar cliente com nome e telefone.
- Bloquear cadastro de cliente sem nome.
- Cadastrar produto com nome e valor.
- Bloquear produto com valor inválido.
- Registrar compra com cliente e produtos.
- Calcular corretamente o total da compra.
- Bloquear compra sem produtos.
- Consultar ficha do cliente.
- Registrar pagamento em dinheiro.
- Bloquear pagamento maior que o saldo devedor.

## Resultado atual

Última execução:

```text
Test Files  1 passed
Tests       8 passed
```

## Como rodar

Para rodar todos os testes:

```bash
npm.cmd test
```

Para rodar apenas os testes de API:

```bash
npm.cmd run test:api
```
