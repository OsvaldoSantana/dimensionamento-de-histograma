# Dimensionamento de Histograma

**Das quantidades de serviço ao cronograma e à necessidade de recursos por período.**

![Estado: implementação disponível](https://img.shields.io/badge/estado-implementa%C3%A7%C3%A3o_dispon%C3%ADvel-1A7F37)
![HTML e JavaScript](https://img.shields.io/badge/HTML-JavaScript-0969DA?logo=html5&logoColor=white)
![Entrega: arquivo único](https://img.shields.io/badge/entrega-arquivo_%C3%BAnico-8250DF)
[![Testes](https://github.com/OsvaldoSantana/dimensionamento-de-histograma/actions/workflows/testes.yml/badge.svg)](https://github.com/OsvaldoSantana/dimensionamento-de-histograma/actions/workflows/testes.yml)

[O que é](#o-que-é-e-para-quem) · [Primeiro uso](#como-usar) ·
[Funcionamento](#como-funciona) · [Planejamento](#estado-e-planejamento) ·
[Testes](#como-verificar) · [Documentação](docs/README.md)

## O que é e para quem

Aplicativo web da Volga Engenharia, Departamento de Instalação, para quem prepara e revisa
composições de serviços, cronogramas e histogramas. Você informa quantidades, coeficientes,
equipes e calendário; o aplicativo calcula o esforço dos recursos, a duração das composições
e sua distribuição ao longo do planejamento.

**Visão registrada:** manter esse fluxo integrado em um aplicativo publicável como **um
único `index.html`**, sem compilação. As prioridades de próximas funcionalidades estão
**a definir neste repositório**; o plano externo citado em `CLAUDE.md` não está versionado aqui.

> [!NOTE]
> O arquivo auditado declara **1.13.1** em `APP_VERSION`. A versão do código e a versão
> efetivamente publicada devem ser conferidas separadamente. O endereço indicado pelo
> projeto é [dimensionamento-de-histograma.web.app](https://dimensionamento-de-histograma.web.app).

**Legenda:** 🟢 Implementado/evidenciado · 🔵 Em andamento documentado · 🟡 Pendente/a definir · 🟣 Experimental · 🔴 Bloqueio/cuidado concreto. A cor sempre acompanha um texto; não indica, sozinha, qualidade ou aprovação.

## Como usar

O uso conectado requer uma conta corporativa verificada e as permissões do aplicativo.

| Passo | Onde | O que conferir |
|---|---|---|
| **1. Abrir um projeto** | Menu **Projeto → Todos os projetos** | Crie ou abra o projeto correto antes de editar |
| **2. Definir o calendário** | **Parâmetros** | Início, jornada, dias de trabalho, feriados, praticabilidade e prazo quando houver |
| **3. Revisar serviços e equipes** | **Composições** | Entradas, fórmulas, atividades e quantidade de cada recurso |
| **4. Encadear a execução** | **Cronograma** | Composições marcadas, predecessoras, tipos de vínculo e folgas |
| **5. Ler a necessidade de recursos** | **Histograma** | Distribuição, picos, período e séries selecionadas |
| **6. Conferir e exportar** | **Verificar**, menu **Projeto** e botões CSV | Revise os avisos; exporte o projeto JSON ou as tabelas necessárias |

**Conceitos que evitam erros:** HH mede esforço; duração mede tempo produtivo; histograma
mostra a distribuição dos recursos. Eles não são a mesma grandeza.
O [guia de funcionamento](docs/COMO_FUNCIONA.md) apresenta um exemplo numérico fictício.

> [!IMPORTANT]
> O uso normal se conecta ao Firebase. Para testar alterações sem ler ou gravar a base real,
> utilize o roteiro automatizado abaixo, que substitui o Firebase por um simulador.

## Como funciona

```mermaid
flowchart TD
    BASE["Atividades e coeficientes"] --> COMP["Composição: fórmulas, quantidades e equipes"]
    COMP --> CALC["Esforço por recurso e duração"]
    CAL["Calendário e predecessoras"] --> CRON["Cronograma das composições"]
    CALC --> CRON
    CRON --> HIST["Histograma e curva de horas"]
    CRON --> CSV["Tabelas CSV"]
    HIST --> CSV
    COMP --> JSON["Projeto JSON para exportar e importar"]
    classDef implementado fill:#dafbe1,stroke:#1a7f37,color:#1f2328
    class CALC,CRON,HIST implementado
```

HTML, CSS, JavaScript e dados padrão estão em [`index.html`](index.html).
O Firebase fornece autenticação e persistência compartilhada. A base da nuvem prevalece
sobre a cópia embutida quando carrega; por isso, editar o HTML não equivale a atualizar
a base global. Veja [arquitetura e limites](docs/COMO_FUNCIONA.md).

## Estado e planejamento

| Etapa | Estado | Evidência / critério |
|---|---|---|
| Composições, cronograma e histograma | 🟢 Implementados | [`index.html`](index.html) |
| JSON, CSV, verificação e busca | 🟢 Implementados | Funções e histórico de versões no aplicativo |
| Verificações automáticas | 🟢 Suíte versionada | [`testes/rodar.py`](testes/rodar.py); workflow versionado, resultado de cada execução em Actions |
| Publicação de uma nova versão | 🟡 Depende da rodada de entrega | Conferir o site, revisar números, testar e seguir [CONTRIBUTING](CONTRIBUTING.md) |
| Próximas funcionalidades | 🟡 A definir | Priorizar e registrar o plano antes de prometer prazo ou capacidade |
| Visibilidade e direitos de distribuição | 🟡 Confirmação do responsável | GitHub público; declaração de uso interno preservada abaixo |

O histórico já existente está em [`docs/HISTORICO_TECNICO.md`](docs/HISTORICO_TECNICO.md).
Ele registra o que mudou; não substitui um backlog de futuras entregas.

## Como verificar

Requer **Python 3.10 ou superior**, Playwright e Chromium. Na raiz do clone:

```bash
python -m pip install -r testes/requisitos.txt
python -m playwright install chromium
python testes/rodar.py index.html
```

O comando compara HH, duração e dias com a referência, percorre telas, valida dados,
interações e largura móvel, além de medir o cenário de desempenho previsto no teste.
Ao final, imprime `RESULTADO: OK` ou descreve as divergências.

Esses testes usam Firebase simulado: verificam o arquivo e os cenários declarados, sem
comprovar autenticação, permissões ou dados do serviço real. As mesmas verificações estão
no [workflow](.github/workflows/testes.yml).

## Publicar e voltar uma versão

A publicação continua sendo copiar um arquivo. Cada versão pode ser distribuída pela
[página de Releases](https://github.com/OsvaldoSantana/dimensionamento-de-histograma/releases),
com o `index.html` anexado. Baixe o arquivo da versão desejada e siga o procedimento do
responsável pela hospedagem. Para voltar, publique o arquivo de uma versão anterior revisada.

A numeração é **X.Y.Z**: X exige conversão de projetos salvos; Y acrescenta funcionalidade;
Z corrige comportamento. O histórico preserva a origem 1.0.0, o ramo `site-arthur` e a
integração na 1.5.0. O [guia de contribuição](CONTRIBUTING.md) explica o fluxo de entrega.

## Mapa do repositório

| Caminho | Função |
|---|---|
| [`index.html`](index.html) | Aplicativo e dados padrão |
| [`docs/README.md`](docs/README.md) | Índice por objetivo de leitura |
| [`LEIA-ME.md`](LEIA-ME.md) | Orientação de edição e testes no Windows |
| [`CLAUDE.md`](CLAUDE.md) | Regras do projeto e mapa técnico do arquivo |
| [`testes/`](testes/) | Testes e referência numérica |
| [`docs/HISTORICO_TECNICO.md`](docs/HISTORICO_TECNICO.md) | Histórico técnico das versões |
| [`ferramentas/geradores/`](ferramentas/geradores/) | Scripts históricos; não usar como fluxo atual de edição |
| [`ferramentas/criar-repositorio.ps1`](ferramentas/criar-repositorio.ps1) | Script histórico de criação do repositório |

## Contribuição, acesso e direitos

Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Propostas e erros podem ser descritos pelos
modelos de issues, com exemplos sintéticos e sem dados de clientes.

**O GitHub está público na auditoria de 30/11/2026.** A indicação anterior de repositório
privado estava desatualizada. A decisão de manter essa visibilidade precisa ser confirmada
pelo responsável; esta revisão documental não altera acesso.

Permanece a declaração existente: **código e dados de uso interno da Volga Engenharia;
todos os direitos reservados**. Não há uma licença aberta atribuída ao projeto.
