## Tipo de mudança

- [ ] Aplicativo: comportamento, interface ou dados
- [ ] Somente documentação

<!-- Em documentação apenas, explique o alcance e verifique links/coerência. Marque como
     não aplicáveis os itens de versão, números e Release; não altere referências para
     satisfazer o checklist. As regras abaixo continuam valendo para versões do app. -->

## Versão

<!-- X.Y.Z desta rodada e o documento para o coordenador (link) -->

## O que muda para o usuário

-

## O que muda nos números

<!-- Composições cujo HH, duração ou dias mudaram, com antes → depois e o motivo.
     Se nada mudou, escreva "nenhum" (o teste de referência confirma). -->

## Conferência

- [ ] `APP_VERSION`, comentário da 1ª linha e entrada nova no topo de `NOVIDADES` (nenhuma antiga apagada)
- [ ] `python testes/rodar.py index.html` → `RESULTADO: OK` (ou diferenças declaradas acima e `--atualizar-referencia`)
- [ ] Pendências de engenharia decididas com o Osvaldo; nenhum aviso de revisão no arquivo
- [ ] Nada gravado na base compartilhada; atividades novas em `dados-atividades-novas`
- [ ] `docs/HISTORICO_TECNICO.md` atualizado
- [ ] Depois do merge: etiqueta `vX.Y.Z` e Release com o `index.html` anexado
