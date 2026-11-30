# Como o dimensionamento funciona

[← Documentação](README.md) · [Visão geral](../README.md)

## 1. Da atividade à composição

Uma **atividade** tem unidade, origem e coeficientes de recursos, expressos em horas por
unidade. Uma **composição** reúne atividades e usa fórmulas para calcular suas quantidades.
Uma **equipe** informa quantas unidades de cada recurso participam do serviço.

No arquivo atual, `compEval()` avalia as fórmulas; `compCalc()` acumula o esforço e a
duração. O avaliador `compileExpr()` aceita os operadores e funções previstos no código.

### Exemplo didático fictício

Considere uma atividade com quantidade 10 e os coeficientes abaixo:

| Recurso | Coeficiente | Quantidade | Esforço | Equipe | Tempo produtivo do recurso |
|---|---|---|---|---|---|
| Recurso A | 2 h/unidade | 10 unidades | 20 horas de recurso | 2 pessoas | 10 horas |
| Recurso B | 1 h/unidade | 10 unidades | 10 horas de recurso | 1 pessoa | 10 horas |

O esforço total do exemplo é **30 HH**, mas a duração produtiva da atividade é **10 horas**.
O código usa o maior tempo entre os recursos (`horas do recurso / equipe do recurso`).
Na composição, as durações das atividades são somadas, conforme `compCalc()`.

O exemplo explica a regra do arquivo auditado; não representa um coeficiente de engenharia
aprovado. Revise a origem e a unidade de cada atividade antes de usar seus resultados.

## 2. Da duração ao calendário

`schedule()` posiciona as composições marcadas no cronograma. Ele considera a data inicial,
os vínculos e as folgas, além do calendário e da capacidade produtiva de cada mês.
Os vínculos existentes são TI (término–início), II (início–início), TT (término–término)
e IT (início–término). A interface explica a sintaxe ao lado das predecessoras.

**Dias corridos, dias úteis e horas produtivas têm funções diferentes.** Uma duração de
10 horas não significa automaticamente dois dias: jornada, início, feriados e
praticabilidade participam da distribuição.

## 3. Do cronograma ao histograma

`histo()` reúne a ocupação dos recursos em cada dia. Há distribuição uniforme e distribuição
por atividade, conforme a seleção da interface. A segunda respeita a sequência das
atividades da composição. Séries, picos e escala devem ser lidos junto dessa escolha.

O CSV exporta tabelas; o JSON carrega o projeto para exportação/importação. São saídas com
finalidades diferentes, e exportar uma delas não substitui revisar o projeto.

## 4. Arquitetura em um arquivo

| Parte | Responsabilidade | Onde procurar em `index.html` |
|---|---|---|
| Dados embutidos | Atividades, recursos e composições padrão | Blocos `dados-base` e `dados-composicoes` |
| Cálculo | Fórmulas, equipes, calendário, vínculos e distribuição | `compEval`, `compCalc`, `schedule`, `histo` |
| Interface | Telas, janelas, busca e verificação | Índice de seções do script principal |
| Persistência | Conta, projetos e bases compartilhadas | Integração Firebase |
| Testes externos | Cenários e referência numérica | [`testes/rodar.py`](../testes/rodar.py) |

> [!IMPORTANT]
> A base carregada da nuvem prevalece sobre a embutida. Alterar os blocos do HTML não
> atualiza silenciosamente a base compartilhada. As regras de alteração e publicação
> estão em [CLAUDE.md](../CLAUDE.md).

## 5. Decisões já registradas

| Decisão | Consequência prática | Fonte |
|---|---|---|
| Aplicativo em um único arquivo | Não acrescentar uma etapa de compilação ou dependência de execução sem rever a decisão | [Regras permanentes](../CLAUDE.md#regras-permanentes-não-negociáveis) |
| Firebase como dependência externa | Testes do arquivo usam simulação; operação conectada tem verificações próprias | [Testes](../CLAUDE.md#testes) |
| Mudança numérica precisa ser declarada | Comparar com a referência e explicar a diferença antes de atualizá-la | [Fluxo de versão](../CLAUDE.md#como-fazer-uma-versão) |
| Geradores antigos são históricos | Editar o arquivo atual diretamente | [LEIA-ME](../LEIA-ME.md) |

## Glossário rápido

| Termo | Significado |
|---|---|
| HH | Homem-hora: medida de esforço de mão de obra |
| Coeficiente | Horas de um recurso por unidade de serviço |
| Praticabilidade | Redução prevista da capacidade produtiva conforme o mês |
| Predecessora | Composição que impõe uma relação temporal a outra |
| Histograma | Distribuição da necessidade de recursos ao longo do tempo |
| Referência de teste | Valores usados para detectar alterações numéricas |
| Release | Entrega versionada disponibilizada no GitHub |
