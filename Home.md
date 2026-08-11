# Wiki do Projeto - Sistema de Loja de Roupas

## 1. Objetivo do projeto

O projeto é um sistema web simples para uma loja de roupas. Ele foi criado para praticar desenvolvimento em JavaScript e, principalmente, para servir como base de estudo em testes de software.

O sistema permite cadastrar clientes, cadastrar produtos, registrar compras e consultar quanto cada cliente ainda deve para a loja.

## 2. Tecnologias utilizadas

- JavaScript
- Node.js
- Express
- HTML
- CSS
- JSON como armazenamento local
- Vitest para execução dos testes
- Supertest para testes de API

## 3. Funcionalidades já implementadas

### Cadastro de clientes

O sistema permite cadastrar clientes informando nome e telefone. O nome é obrigatório, pois toda compra precisa estar vinculada a um cliente válido.

### Cadastro de produtos

O sistema permite cadastrar produtos informando nome e valor. O produto precisa ter nome e o valor deve ser maior que zero.

### Registro de compras

Na tela de compras, é possível selecionar um cliente, selecionar produtos, informar quantidade e finalizar a compra. O sistema calcula automaticamente o total da compra.

### Ficha do cliente

A ficha do cliente mostra:

- Dados do cliente
- Compras realizadas
- Pagamentos registrados
- Total comprado
- Total pago
- Saldo devedor

### Abatimento de valores

Como o pagamento será feito em dinheiro, o sistema permite registrar pagamentos parciais ou totais para abater a dívida do cliente.

Exemplo:

```text
Compra: R$ 200,00
Pagamento: R$ 75,00
Saldo devedor: R$ 125,00
```

## 4. Regras de negócio

- Não é permitido cadastrar cliente sem nome.
- Não é permitido cadastrar produto sem nome.
- Não é permitido cadastrar produto com valor zero ou negativo.
- Uma compra deve estar vinculada a um cliente existente.
- Uma compra deve ter pelo menos um produto.
- A quantidade de produtos na compra deve ser maior que zero.
- O total da compra é calculado automaticamente.
- O saldo devedor do cliente é calculado com base no total de compras menos os pagamentos.
- Não é permitido registrar pagamento maior que o saldo devedor.

## 5. Estrutura do projeto

```text
projetofinal
├── data
│   └── db.json
├── public
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── src
│   └── app.js
├── tests
│   └── api
│       └── loja.api.test.mjs
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## 6. Papel de cada arquivo principal

### server.js

Arquivo responsável por iniciar o servidor na porta 3000.

### src/app.js

Arquivo principal da aplicação Express. Nele ficam as rotas da API e as regras de cadastro, compra, ficha do cliente e pagamento.

Essa separação foi feita para facilitar os testes automatizados, pois os testes conseguem importar a aplicação sem precisar iniciar o servidor manualmente.

### public/index.html

Arquivo da tela principal exibida no navegador.

### public/app.js

Arquivo com a lógica do frontend. Ele controla os formulários, chamadas para API, atualização das listas, carrinho de compra e ficha do cliente.

### public/styles.css

Arquivo responsável pelo visual do sistema.

### data/db.json

Arquivo usado como banco de dados local. Ele armazena clientes, produtos, compras e pagamentos.

### tests/api/loja.api.test.mjs

Arquivo com os testes automatizados de API.

## 7. Como rodar o projeto

Entre na pasta do projeto:

```bash
cd C:\Ccodex-skills\Desafio3\projetofinal
```

No PowerShell, rode:

```bash
npm.cmd start
```

Ou rode diretamente:

```bash
node server.js
```

Depois acesse no navegador:

```text
http://localhost:3000
```

## 8. Como rodar os testes

Para rodar todos os testes:

```bash
npm.cmd test
```

Para rodar apenas os testes de API:

```bash
npm.cmd run test:api
```

## 9. Testes de API criados

Os testes foram criados com Vitest e Supertest.

### Vitest

É a ferramenta que executa os testes, organiza os cenários e mostra se eles passaram ou falharam.

### Supertest

É a ferramenta usada para chamar as rotas da API durante os testes, simulando requisições HTTP.

## 10. Cenários testados

- Deve cadastrar cliente com nome e telefone.
- Não deve cadastrar cliente sem nome.
- Deve cadastrar produto com nome e valor.
- Não deve cadastrar produto com valor inválido.
- Deve registrar compra e calcular o total.
- Não deve registrar compra sem produtos.
- Deve consultar ficha do cliente com saldo devedor.
- Deve abater pagamento em dinheiro.
- Não deve permitir pagamento maior que o saldo devedor.

## 11. Resultado atual dos testes

Última execução:

```text
Test Files  1 passed
Tests       8 passed
```

## 12. Próximos passos sugeridos

- Criar testes de tela com Playwright.
- Melhorar o layout da aplicação.
- Adicionar edição e exclusão de clientes/produtos.
- Adicionar busca por cliente.
- Criar documentação dos casos de teste manuais.
- Criar uma apresentação explicando o projeto e os testes.