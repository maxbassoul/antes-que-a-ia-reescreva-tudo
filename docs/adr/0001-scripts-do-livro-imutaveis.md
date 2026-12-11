# ADR-0001: Scripts do livro são cópias exatas

Status: aceita. Registrada retroativamente em 2026-12-11.

## Contexto
O leitor compara o código impresso com o do repositório.

## Decisão
Os arquivos em `src/contencao/livro/` ficam idênticos aos do livro.
O comando `contencao` apenas monta os argumentos e executa cada script.

## Consequências
- O que está no livro é o que roda.
- Correções nesses arquivos esperam a próxima edição e a aprovação do autor.

## Verificação
`.github/CODEOWNERS` exige aprovação do autor nesse caminho.
