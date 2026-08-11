# 08. Bugs Conhecidos

Esta página registra defeitos encontrados ou pontos de melhoria identificados durante a análise do sistema.

O objetivo não é mostrar que o sistema está ruim, mas demonstrar uma prática importante de QA: registrar problemas de forma clara, reproduzível e priorizada.

## Resumo dos bugs

| ID | Título | Severidade | Prioridade | Status |
|---|---|---|---|---|
| BUG-001 | Sistema permite cadastrar clientes duplicados | Média | Média | Aberto |
| BUG-002 | Sistema permite cadastrar produtos duplicados | Baixa | Média | Aberto |
| BUG-003 | Campo telefone não possui validação de formato | Baixa | Baixa | Aberto |
| BUG-004 | Compra pode conter o mesmo produto repetido em linhas diferentes | Baixa | Baixa | Aberto |
| BUG-005 | Dados podem ser alterados manualmente no arquivo JSON | Média | Baixa | Conhecido |

## BUG-001: Sistema permite cadastrar clientes duplicados

Funcionalidade: Cadastro de clientes

Severidade: Média

Prioridade: Média

Status: Aberto

### Descrição

O sistema permite cadastrar mais de um cliente com o mesmo nome e telefone. Isso pode gerar confusão na hora de registrar compras e consultar a ficha do cliente.

### Passos para reproduzir

1. Acessar a aba `Clientes`.
2. Cadastrar um cliente com nome `Maria Silva` e telefone `(85) 99999-9999`.
3. Cadastrar novamente outro cliente com o mesmo nome e telefone.

### Resultado obtido

O sistema cadastra os dois clientes normalmente.

### Resultado esperado

O sistema deveria alertar que já existe um cliente com os mesmos dados ou pedir confirmação antes de cadastrar duplicado.

### Sugestão de melhoria

Antes de salvar um cliente, verificar se já existe outro cliente com o mesmo nome e telefone.

## BUG-002: Sistema permite cadastrar produtos duplicados

Funcionalidade: Cadastro de produtos

Severidade: Baixa

Prioridade: Média

Status: Aberto

### Descrição

O sistema permite cadastrar produtos com o mesmo nome e valor. Isso pode confundir o usuário ao selecionar produtos na tela de compras.

### Passos para reproduzir

1. Acessar a aba `Produtos`.
2. Cadastrar o produto `Camiseta preta` com valor `59.90`.
3. Cadastrar novamente `Camiseta preta` com o mesmo valor.

### Resultado obtido

Os dois produtos aparecem na lista e também no seletor de produtos da compra.

### Resultado esperado

O sistema deveria evitar duplicidade ou exibir uma confirmação antes de cadastrar um produto repetido.

### Sugestão de melhoria

Validar produto duplicado pelo nome antes de salvar.

## BUG-003: Campo telefone não possui validação de formato

Funcionalidade: Cadastro de clientes

Severidade: Baixa

Prioridade: Baixa

Status: Aberto

### Descrição

O campo telefone aceita qualquer texto, como letras, símbolos ou valores muito curtos. Isso pode prejudicar a qualidade do cadastro.

### Passos para reproduzir

1. Acessar a aba `Clientes`.
2. Informar um nome válido.
3. Informar no telefone o valor `abc`.
4. Salvar o cliente.

### Resultado obtido

O cliente é cadastrado com telefone inválido.

### Resultado esperado

O sistema deveria aceitar apenas telefone em formato válido ou deixar claro que o campo é livre/opcional.

### Sugestão de melhoria

Adicionar máscara ou validação simples para telefone.

## BUG-004: Compra pode conter o mesmo produto repetido em linhas diferentes

Funcionalidade: Registro de compras

Severidade: Baixa

Prioridade: Baixa

Status: Aberto

### Descrição

Na tela de compras, é possível adicionar o mesmo produto mais de uma vez ao carrinho. O total fica correto, mas a visualização pode ficar menos clara.

### Passos para reproduzir

1. Acessar a aba `Compras`.
2. Selecionar um cliente.
3. Selecionar um produto.
4. Adicionar o produto ao carrinho.
5. Adicionar o mesmo produto novamente.

### Resultado obtido

O carrinho mostra duas linhas para o mesmo produto.

### Resultado esperado

O sistema poderia somar as quantidades em uma única linha.

### Sugestão de melhoria

Ao adicionar um produto que já está no carrinho, atualizar a quantidade do item existente.

## BUG-005: Dados podem ser alterados manualmente no arquivo JSON

Funcionalidade: Armazenamento de dados

Severidade: Média

Prioridade: Baixa

Status: Conhecido

### Descrição

O sistema usa o arquivo `data/db.json` como armazenamento local. Como é um arquivo simples, alguém pode alterá-lo manualmente e causar inconsistências nos dados.

### Passos para reproduzir

1. Abrir o arquivo `data/db.json`.
2. Alterar manualmente valores de compra, pagamento ou IDs.
3. Rodar o sistema novamente.

### Resultado obtido

O sistema pode carregar dados inconsistentes.

### Resultado esperado

Em um ambiente real, os dados deveriam ficar em um banco de dados com validações e restrições.

### Sugestão de melhoria

Em uma evolução futura, substituir o JSON por banco de dados como SQLite, PostgreSQL ou MySQL.

## Observação final

Esses bugs foram mantidos como conhecidos porque o projeto ainda está em versão inicial. Eles ajudam a demonstrar análise crítica, priorização e visão de qualidade, pontos importantes em um projeto de teste de software.