# estudos/ufms/estrutura_de_dados/gestao_emergencias — Gestão de Emergências

> Trabalho de Estrutura de Dados (UFMS): gerenciamento de emergências em C, com relatório de complexidade.

**Status:** `pausado` (trabalho acadêmico concluído) · **Domínio/cliente:** acadêmico (UFMS, Estrutura de Dados) · **Herança:** submódulo de `estudos`

## O que é / Para que serve

Implementação em C de um sistema de gestão de emergências (exercício da disciplina de Estrutura de Dados). Inclui código-fonte, PDF de relatório de complexidade e planilha de acompanhamento.

## Features e status

- [x] Implementação em C (`gerenciamento.c`)
- [x] Relatório de complexidade (`relatorio_complexidade.pdf`) e planilha de horas (`avaliacao_horas.xlsx`)
- [~] Binário compilado `gerenciamento.out` está versionado (artefato de build)

## Stack

- C (compilador `gcc`/`clang`)

## Como instalar e executar (Docker)

Este projeto não usa Docker.

```sh
# compilar e executar (macOS/Linux com gcc ou clang)
gcc -Wall -Wextra -O2 gerenciamento.c -o gerenciamento
./gerenciamento
```

## Estrutura do repo

```text
gestao_emergencias/
├── gerenciamento.c
├── gerenciamento.out            # ⚠️ binário versionado
├── relatorio_complexidade.pdf
├── avaliacao_horas.xlsx
└── README.md
```

## Pendências / próximos passos

- [ ] Remover binário `*.out` do versionamento e adicionar `.gitignore` para artefatos de compilação.

## Links

- Repositório: https://github.com/budkee/gestao_emergencias
