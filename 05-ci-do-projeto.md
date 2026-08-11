# 05. CI do Projeto

CI significa **Continuous Integration**, ou Integração Contínua.

No projeto, a CI é usada para executar os testes automaticamente no GitHub sempre que houver alteração no código.

## Objetivo da CI

O objetivo é garantir que o projeto continue funcionando após cada mudança.

Quando alguém envia código para o repositório, a CI deve:

1. Baixar o projeto.
2. Instalar as dependências.
3. Executar os testes automatizados.
4. Informar se os testes passaram ou falharam.

## Ferramenta utilizada

O projeto usa **GitHub Actions**.

O arquivo de configuração fica em:

```text
.github/workflows/ci.yml
```

## Quando a CI roda?

A CI foi configurada para rodar em:

- Push na branch `main`
- Pull request para a branch `main`

## Etapas configuradas

### 1. Checkout do código

Baixa o código do repositório para o ambiente do GitHub Actions.

### 2. Configuração do Node.js

Prepara o ambiente Node.js para executar o projeto.

### 3. Instalação das dependências

Executa:

```bash
npm ci
```

Esse comando instala as dependências com base no `package-lock.json`.

### 4. Execução dos testes

Executa:

```bash
npm test
```

Esse comando roda os testes automatizados de API com Vitest.

## Resultado esperado

Se todos os testes passarem, o GitHub Actions mostra a execução como sucesso.

Se algum teste falhar, a execução fica marcada como falha, indicando que existe algo para corrigir antes de considerar a alteração segura.

## Benefício para o projeto

A CI ajuda a mostrar maturidade no processo de qualidade, pois os testes deixam de depender apenas de execução manual local.

Isso reforça uma prática importante de teste de software: automatizar verificações críticas para receber feedback rápido.
