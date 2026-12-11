# AGENTS.md: material complementar do livro

Ferramentas `contencao` e o projeto de exemplo `loja`.

## Regras
- `src/contencao/livro/` é cópia exata do livro: não altere.
- Os subcomandos novos ficam fora dessa pasta (ver `docs/adr/`).
- O endereço deste repositório está impresso: não renomeie.

## Verificação antes do PR
- `ruff check .` e `pytest` na raiz.
- `mypy --strict` nos arquivos listados em `.github/workflows/verificacao.yml`.
- Um assunto por PR, com teste para cada mudança de comportamento.

## Precedência
Se este arquivo e o código discordarem, siga o código e
aponte a inconsistência.
