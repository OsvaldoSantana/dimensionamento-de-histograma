# Projeto — Dimensionamento de Histograma

Este repositório é a fonte de trabalho do app. No ambiente local original, as versões
prontas ficavam em `..\versoes`; essa pasta irmã não acompanha um clone. Consulte as
[Releases](https://github.com/OsvaldoSantana/dimensionamento-de-histograma/releases) e o
[README](README.md) para localizar entregas publicadas.

- `index.html` — a versão de trabalho (1.13.1 na auditoria de 30/11/2026; conferir `APP_VERSION`). É o app inteiro, num arquivo só.
- `CLAUDE.md` — regras do projeto e mapa do arquivo, escrito para quem for mexer (pessoa ou IA).
- `testes\` — testes automáticos e valores de referência.
- `ferramentas\geradores\` — scripts antigos que geraram as versões 1.5.0 a 1.9.0. Ficam só como
  histórico: a partir da 1.9.0 o arquivo é editado direto.

## Onde editar os dados

Abra `index.html` num editor de texto (VS Code, Notepad++) e procure:

- `id="dados-base"` — base de atividades: uma atividade por linha (código, disciplina, grupo, serviço,
  unidade, fonte, observação e as horas por unidade de cada recurso).
- `id="dados-composicoes"` — composições padrão: entradas, parâmetros com nome, atividades com a fórmula
  da quantidade e observações, cada item numa linha.

O app de verdade usa a base da nuvem quando ela carrega. Mudanças na base de atividades que já está na
nuvem são feitas pelo administrador na tela Base de atividades.

## Como rodar os testes (Windows)

Uma vez só:

```
py -m pip install -r testes\requisitos.txt
py -m playwright install chromium
```

Depois, a cada versão, na raiz deste repositório:

```
py testes\rodar.py index.html
```

A última linha diz `RESULTADO: OK` ou lista o que mudou (por exemplo, o HH de uma composição).
