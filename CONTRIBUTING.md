# Contribuir com o Dimensionamento de Histograma

[← Visão geral](README.md) · [Regras detalhadas](CLAUDE.md)

O aplicativo atende ao planejamento de instalações da Volga. Esta orientação organiza
mudanças de documentação e código sem alterar as regras de engenharia ou de publicação.

## Antes de editar

1. Leia o [funcionamento](docs/COMO_FUNCIONA.md) e as regras de [CLAUDE.md](CLAUDE.md).
2. Confira se a mudança é documental, de interface, de cálculo ou de dados.
3. Crie uma branch a partir da `main`. Use `docs/<tema>` para documentação; mudanças do app
   seguem os ramos `versao/X.Y.Z` ou `correcao/<tema>` do projeto.
4. Preserve o aplicativo em `index.html`, a base compartilhada e o histórico das versões.

## Evidência adequada à mudança

| Mudança | Conferência |
|---|---|
| Documentação | Links, nomes reais de arquivos/funções e coerência com o código |
| Interface ou comportamento | `python testes/rodar.py index.html`, incluindo a tela móvel |
| Coeficientes, fórmula ou calendário | Testes e explicação dos valores anteriores e novos |
| Referência numérica | Atualizar somente depois de declarar e aprovar a diferença pretendida |

Não inclua projetos reais de clientes, senhas ou dados pessoais em exemplos ou issues.
Use cenários sintéticos e descreva as condições para reproduzir o comportamento.

## Pull request e entrega

Abra PR para `main`, usando o template existente. Explique o problema, a mudança, o que foi
verificado e o que não se aplica. Não faça desenvolvimento direto na `main`.

Para uma **versão do aplicativo**, siga integralmente [Como fazer uma versão](CLAUDE.md#como-fazer-uma-versão):
conferência do site, testes, numeração, novidades, histórico, arquivo de entrega e publicação
pelo responsável. Uma edição apenas documental não muda `APP_VERSION`, os coeficientes ou
os valores de referência, e não produz uma nova Release do aplicativo.

## Propostas, convivência e direitos

Use o modelo de erro para um comportamento reproduzível e o de proposta para uma melhoria.
Explique os termos, critique a solução com respeito e não exponha informação confidencial.
Pendências de engenharia devem ser decididas com o responsável antes de uma versão sair.

A declaração de direitos de uso interno permanece no [README](README.md#contribuição-acesso-e-direitos).
Contribuir não atribui automaticamente uma licença aberta ao projeto.
