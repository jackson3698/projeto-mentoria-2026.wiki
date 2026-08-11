# 03. Regras de Negócio

Esta página descreve as principais regras que o sistema deve respeitar.

## Clientes

### RN-001: Cliente deve ter nome

O sistema não deve permitir o cadastro de cliente sem nome.

Motivo: toda compra precisa estar vinculada a um cliente identificável.

### RN-002: Telefone é opcional

O telefone pode ser informado, mas não é obrigatório.

Motivo: o cadastro deve ser simples e rápido, permitindo registrar clientes mesmo quando o telefone não estiver disponível.

## Produtos

### RN-003: Produto deve ter nome

O sistema não deve permitir cadastro de produto sem nome.

Motivo: o produto precisa ser identificado na compra e na ficha do cliente.

### RN-004: Produto deve ter valor maior que zero

O sistema não deve permitir produto com valor zero, negativo ou inválido.

Motivo: o valor do produto é usado no cálculo do total da compra.

## Compras

### RN-005: Compra deve ter cliente

Toda compra precisa estar vinculada a um cliente existente.

Motivo: o sistema controla quanto cada cliente deve.

### RN-006: Compra deve ter pelo menos um produto

O sistema não deve permitir finalizar uma compra vazia.

Motivo: compra sem item não possui valor financeiro.

### RN-007: Quantidade deve ser maior que zero

Cada item da compra deve ter quantidade inteira maior que zero.

Motivo: evita subtotal inválido e inconsistência no total.

### RN-008: Total da compra deve ser calculado automaticamente

O usuário não informa o total manualmente. A API calcula o total com base no valor dos produtos e nas quantidades.

Motivo: reduz risco de erro manual.

## Ficha do cliente

### RN-009: Saldo devedor deve ser calculado automaticamente

O saldo devedor é calculado assim:

```text
Saldo devedor = Total de compras - Total de pagamentos
```

Motivo: a ficha do cliente deve refletir a situação financeira atual.

## Pagamentos

### RN-010: Pagamento deve ser maior que zero

O sistema não deve aceitar pagamento igual a zero, negativo ou inválido.

Motivo: apenas valores reais devem abater a dívida do cliente.

### RN-011: Pagamento não pode ser maior que a dívida

O sistema não deve permitir que o valor pago seja maior que o saldo devedor.

Motivo: evita que a ficha do cliente fique com saldo negativo.

### RN-012: Pagamento deve ser registrado como abatimento

Todo pagamento em dinheiro reduz o saldo devedor do cliente.

Motivo: o sistema representa vendas com pagamento total ou parcial em dinheiro.
