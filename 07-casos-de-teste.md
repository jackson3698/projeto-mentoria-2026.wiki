# 07. Casos de Teste

Esta página descreve casos de teste para validar o sistema pelo ponto de vista funcional.

## CT-001: Cadastrar cliente com dados válidos

Funcionalidade: Cadastro de clientes

Pré-condição:

- Sistema aberto na aba Clientes.

Passos:

1. Informar o nome do cliente.
2. Informar o telefone do cliente.
3. Clicar em `Salvar cliente`.

Resultado esperado:

- O cliente deve ser cadastrado com sucesso.
- O cliente deve aparecer na lista de clientes.
- O saldo devedor inicial deve ser R$ 0,00.

## CT-002: Bloquear cadastro de cliente sem nome

Funcionalidade: Cadastro de clientes

Pré-condição:

- Sistema aberto na aba Clientes.

Passos:

1. Deixar o campo nome vazio.
2. Informar ou não um telefone.
3. Tentar salvar o cliente.

Resultado esperado:

- O sistema não deve cadastrar o cliente.
- O sistema deve informar que o nome é obrigatório.

## CT-003: Cadastrar produto com dados válidos

Funcionalidade: Cadastro de produtos

Pré-condição:

- Sistema aberto na aba Produtos.

Passos:

1. Informar o nome do produto.
2. Informar um valor maior que zero.
3. Clicar em `Salvar produto`.

Resultado esperado:

- O produto deve ser cadastrado com sucesso.
- O produto deve aparecer na lista de produtos.

## CT-004: Bloquear produto com valor zero

Funcionalidade: Cadastro de produtos

Pré-condição:

- Sistema aberto na aba Produtos.

Passos:

1. Informar o nome do produto.
2. Informar valor igual a zero.
3. Tentar salvar o produto.

Resultado esperado:

- O sistema não deve cadastrar o produto.
- O sistema deve informar que o valor deve ser maior que zero.

## CT-005: Registrar compra com um produto

Funcionalidade: Registro de compras

Pré-condição:

- Existe pelo menos um cliente cadastrado.
- Existe pelo menos um produto cadastrado.

Passos:

1. Acessar a aba Compras.
2. Selecionar um cliente.
3. Selecionar um produto.
4. Informar a quantidade.
5. Clicar em `Adicionar produto`.
6. Clicar em `Finalizar compra`.

Resultado esperado:

- A compra deve ser registrada.
- O total deve ser calculado automaticamente.
- A compra deve aparecer na lista de últimas compras.
- O saldo devedor do cliente deve aumentar.

## CT-006: Registrar compra com mais de um produto

Funcionalidade: Registro de compras

Pré-condição:

- Existe pelo menos um cliente cadastrado.
- Existem pelo menos dois produtos cadastrados.

Passos:

1. Acessar a aba Compras.
2. Selecionar um cliente.
3. Adicionar o primeiro produto.
4. Adicionar o segundo produto.
5. Finalizar a compra.

Resultado esperado:

- A compra deve ser registrada com todos os itens.
- O total deve ser a soma dos subtotais dos produtos.

## CT-007: Bloquear compra sem produto

Funcionalidade: Registro de compras

Pré-condição:

- Existe pelo menos um cliente cadastrado.

Passos:

1. Acessar a aba Compras.
2. Selecionar um cliente.
3. Não adicionar nenhum produto.
4. Tentar finalizar a compra.

Resultado esperado:

- A compra não deve ser registrada.
- O sistema deve informar que é necessário adicionar pelo menos um produto.

## CT-008: Consultar ficha do cliente

Funcionalidade: Ficha do cliente

Pré-condição:

- Existe um cliente cadastrado.
- O cliente possui pelo menos uma compra.

Passos:

1. Acessar a aba Ficha do cliente.
2. Selecionar o cliente.
3. Clicar em `Abrir ficha`.

Resultado esperado:

- O sistema deve exibir os dados do cliente.
- O sistema deve listar as compras do cliente.
- O sistema deve exibir total comprado, total pago e saldo devedor.

## CT-009: Registrar pagamento parcial

Funcionalidade: Pagamentos

Pré-condição:

- Existe um cliente com saldo devedor.
- A ficha do cliente está aberta.

Passos:

1. Informar um valor menor que o saldo devedor.
2. Informar uma observação.
3. Clicar em `Registrar abatimento`.

Resultado esperado:

- O pagamento deve ser registrado.
- O total pago deve aumentar.
- O saldo devedor deve diminuir.

## CT-010: Bloquear pagamento maior que a dívida

Funcionalidade: Pagamentos

Pré-condição:

- Existe um cliente com saldo devedor.
- A ficha do cliente está aberta.

Passos:

1. Informar um valor maior que o saldo devedor.
2. Tentar registrar o pagamento.

Resultado esperado:

- O pagamento não deve ser registrado.
- O sistema deve informar que o pagamento não pode ser maior que o saldo devedor.

## CT-011: Quitar dívida do cliente

Funcionalidade: Pagamentos

Pré-condição:

- Existe um cliente com saldo devedor.

Passos:

1. Abrir a ficha do cliente.
2. Informar pagamento com valor igual ao saldo devedor.
3. Registrar o abatimento.

Resultado esperado:

- O pagamento deve ser registrado.
- O saldo devedor deve ficar R$ 0,00.

## CT-012: Validar cálculo de quantidade

Funcionalidade: Registro de compras

Pré-condição:

- Existe um produto cadastrado com valor conhecido.
- Existe um cliente cadastrado.

Passos:

1. Registrar uma compra com quantidade maior que 1.
2. Finalizar a compra.

Resultado esperado:

- O subtotal do item deve ser `valor do produto x quantidade`.
- O total da compra deve considerar a quantidade informada.
