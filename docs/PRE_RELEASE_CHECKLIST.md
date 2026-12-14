# Validação da 1.0.0 publicada e checklist para próximas versões

**Estado:** a [1.0.0 está publicada](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0). Revisão documental em 13/12/2026 (14/12 UTC). Os registros do [aceite e publicação](RELEASE_1_0.md) e [estado da versão](RELEASE_STATUS.md) prevalecem sobre checklists históricos. Aceite manual registrado e CI aprovado não comprovam todos os cenários com Google real. Itens específicos sem evidência continuam abertos.

| Área | Critério | Estado da 1.0.0 |
|---|---|---|
| Versões | Projeto, instalador, catálogo e recursos coerentes | **1.0.0**, catálogo revisão 17, 51 idiomas |
| GitHub | Tag, Release e ativos | **Publicado**, tag no SHA `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`, três ativos |
| OAuth | Cliente desktop oficial no pacote; configuração administrativa | Build protegido aprovado; verificação independente das configurações Google Cloud não refeita |
| Google real | Conta, autorização, renovação, permissões, cenários de falha | Aceite manual do mantenedor registrado; matriz específica completa não demonstrada |
| Importação e recuperação | Cinco formatos, limites v4, CSV/TSV, ODS, pendências, integridade | CI aprovado; testes adicionais em campo permanecem úteis |
| Backups | Retenção 30 dias, cota 200 MB, limpeza manual, quota imediata, paralelismo | Regras preservadas; CI e aceite geral registrados, não todos os casos extremos |
| Multilíngue | 51 idiomas, RTL, DPI, tradução | UI/instalador e hotfix RTL aprovados; revisão editorial documental pendente |
| Dependências/licenças | Auditoria, runtime, atribuições | Registro do pacote: zero vulnerabilidades conhecidas na auditoria transitiva e licenças conferidas |
| Segurança | Assinatura e alertas | Authenticode **NotSigned** por decisão de distribuição; detecção histórica sem diagnóstico conclusivo; não desativar proteção |
| Distribuição | CI/build no SHA da tag, digest | [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) e [Protected distribution #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) aprovados; digest GitHub coincide com o registro de aceite |
| Atualização | Instalação, upgrade, desinstalação e reinstalação | Ciclo aprovado no CI em perfil descartável; fixture de upgrade sintético não prova todas as versões reais |
| Documentação | Guias atuais e 51 READMEs | Revisão técnica desta etapa; PT/EN e 49 idiomas restantes ainda precisam de harmonização T51 |
| Ajuda web | URL, idioma, acessibilidade | URL existe no aplicativo; disponibilidade pública não verificada nesta etapa |

## Checklist histórico anterior à publicação

Os itens abaixo foram formulados durante os candidatos alfa e preservam sua evidência de época. Pendências de empacotamento anteriores ao build final foram superadas pela publicação da 1.0.0, sem promover retroativamente todos os testes de campo a aprovados. O procedimento genérico continua válido para futuras versões.

## Diferenças acrescentadas para o aceite 0.9.36–0.9.37

- [ ] Testar no Google real as **oito amostras** documentadas no [relatório do Escopo B](IMPORT_REVIEW_0936.md), observando posições de células, acentos, `19,90`, aspas, 53.941 × 10 e limites novos.
- [ ] Testar ODS com quatro abas e caudas vazias sem confundir parser local aprovado com conversão Google concluída. Não alegar validação dos outros nove ODS não fornecidos.
- [ ] Testar a escolha de delimitador **por importação** e persistência da interpretação imutável após o vínculo remoto.
- [ ] Testar **Backups → Mais ações → Reimportar em novo documento** preservando Google Sheets antigo, link anterior e edições online.
- [ ] Testar mensagem de erro após minimizar/restaurar, progresso atrasado, correção do arquivo e os dois modos de diagnóstico (tentativa/histórico).
- [ ] Inspecionar **novo ícone comum** no executável, janelas, instalador, extensões associadas e atalhos `.url`, em diferentes tamanhos e escalas de Windows.
- [x] Confirmar que **Local core e Protected alpha distribution 0.9.37** concluíram com sucesso no mesmo SHA `f58b630`; é verificação automatizada, não aceite de campo.

## Procedimento de aceite para próximas releases

1. Fixar o commit candidato para testes (não usar automaticamente HEAD de uma branch mutável).
2. Rodar CI Windows/Linux, auditoria de dependências, verificação de recursos e pacote protegido no mesmo commit.
3. Validar checksum e manifesto de novo **pacote final ainda não aprovado** no SHA escolhido. Não reutilizar pacotes/hashes anteriores nem promover o HEAD com CI vermelho.
4. Testar em Windows 11 físico ou VM representativa com conta Google real, arquivos descartáveis e origem local.
5. Executar fluxos de falha, recuperação, edição online, reabertura por `.url`, importação como cópia, rede e OneDrive. **Incluir conversão parcial, aviso Backups/Não mostrar novamente, readonly, ambiguidades TAB/pipe/CP1252, correção de arquivo e reparo em documento novo sem alterar o anterior.**
6. Registrar resultados específicos por formato, principalmente ODS e XLS com fórmulas e valores divergentes. **Aceitar conscientemente que a fonte pode virar atalho mesmo com diferença no Sheets.**
7. Revisar privacidade, licença MIT original, licenças de terceiros e apresentação Zagotools.
8. Conferir documentação traduzida e central de ajuda, sem anunciar conteúdo que não existe.
9. Decidir versão de publicação, criar tag **somente após aceite**, e publicar Release real com hashes e limitações.
10. Atualizar o [CHANGELOG](../CHANGELOG.md) com a data e a URL oficiais verificadas.

O release só estará pronto quando os responsáveis registrarem evidência para os critérios obrigatórios. Não alterar o número de versão para simular conclusão.


## Aceite complementar histórico — baseline 0.9.43

- [x] **Resolver falha SQLite/CI Windows da baseline 0.9.42:** corrigida pela abertura de schemas atualizados sem DDL repetida, documentada em [REGRESSION_0942.md](REGRESSION_0942.md); Local core 0.9.43 aprovado.
- [x] **Local core e Protected alpha distribution aprovados no commit 0.9.43 `9fbec2a`**; [CI](https://github.com/zagozago/ZagoSheetsWin/actions/runs/39346495162) e [distribuição](https://github.com/zagozago/ZagoSheetsWin/actions/runs/39346495298) passaram. Uma futura 1.0 exige revalidar seu próprio SHA de lançamento.
- [ ] Homologar **CSV/TSV v4 de até 2.000.000 células** e o arquivo real de **1.018.712 células** em Windows 11 + Google real (teste local já passou).
- [ ] Validar a regra **CSV/TSV: divergência de valores bloqueia retirada**, e **XLS/ODS: fidelidade parcial pode permitir substituição**.
- [ ] Testar lote real com **arquivos diferentes importados em paralelo** e quota cheia; confirmar **falha imediata com orientação de limpeza manual**, sem espera por capacidade/rotação/eliminação automática e sem alterar originais, atalhos ou backups anteriores.
- [ ] Confirmar a limpeza **somente manual**, inclusive após importação bem-sucedida; testar **Limpar expirados**, exclusão selecionada, compatibilidade com configurações antigas (`AutomaticCleanup=false`), quota de 1 GB e proteção de pendências.
- [ ] Verificar o fluxo de `403 rateLimitExceeded`/`userRateLimitExceeded` vs `403 permissionDenied`, respeito a `Retry-After` e recuperação de resposta remota incerta.
- [ ] Rever 51 interfaces e traduzir editorialmente 50 READMEs; garantir informações de limite v4, **backup exclusivamente manual**, falha rápida por quota, memória e paralelismo, sem publicar conteúdo obsoleto.
- [ ] Retestar ODS complexos/caudas/repetições com amostras reais e validar licenças, OAuth, assinatura e URL de ajuda no site.

## Verificações específicas dos candidatos 0.9.43–0.9.48

- [x] [Local core 39346495162](https://github.com/zagozago/ZagoSheetsWin/actions/runs/39346495162) — Windows e Ubuntu verdes no commit `9fbec2a`.
- [x] [Protected alpha distribution 39346495298](https://github.com/zagozago/ZagoSheetsWin/actions/runs/39346495298) — instalador e distribuição protegida verdes no **mesmo SHA**.
- [ ] Reproduzir no Windows do usuário a quota excedida por arquivo pequeno/médio, sem espera/polling nem rotação, e realizar a limpeza **manual** de um backup concluído.
- [ ] Testar lotes paralelos de 12/20 arquivos, inclusive 2 milhões de células e memória limitada, verificando que `OutOfMemoryException` oferece **Fechar** e não ocasiona exclusão da fonte.
- [ ] Testar a recuperação de upload com resposta ambígua, verificando que duas reconsultas não criam segundo Google Sheets.
- [ ] Conferir a altura reduzida **somente da janela Home** (500×192 de client size), minimizar/restaurar em 51 idiomas e DPI 100/125/150/200%, sem botões cortados.
- [ ] Confirmar no arquivo oficial os hashes/checksum e o estado de assinatura de publicador, além da efetiva distribuição fora do Actions quando planejada.

## Aceite final da interface 0.9.44–0.9.48

- [ ] Confirmar que abertura **independente** de operação pendente permite nova importação somente com remoto **comprovadamente ausente** após reconciliação; preservar backup, associação e histórico, e negar nova importação por erro de rede, resultado ambíguo, concorrência ou retry da mesma abertura.
- [ ] Comparar Home, Configurações, Opções avançadas, três etapas de primeiro uso, Recuperação e Sobre/Licenças com [0.9.47](implementation/refinement-20261024.md) e [0.9.48](implementation/final-ui-20261024.md).
- [ ] Validar catálogo de **85 textos × 51 idiomas** com placeholders, créditos MIT/upstream e títulos legais preservados.
- [ ] Testar lista com **313+ backups**: checkboxes espelham seleção real, seleção/limpeza em lotes de 32 com spinner, nenhuma perda de estado, sem checkbox extra no cabeçalho e sem exclusão indevida de pendentes.
- [ ] Inspecionar painéis inicialmente recolhidos (Configurações/Espaço utilizado/Dica), métricas reais, barra dentro do cartão, lateral 285 unidades, fonte do corpo -2 pt, prefixos em negrito e ícone da pasta.
- [ ] Confirmar seta de **Mais ações** alinhada à última palavra, mensagens de erro longas com quebra automática e telas 51 idiomas × 2 temas × DPI 100/125/150/200.
- [ ] **Hotfix RTL** `08dbced`: verificar recuos físicos esquerdo/direito em Home e Configurações, completar CI do commit e repetir distribuição protegida no mesmo SHA congelado caso seja promovido.
- [ ] Homologar com Google real o caso de backup pendente recuperado em uma nova abertura; CI nativo não substitui esse aceite.

- [ ] Depois do hotfix RTL de `08dbced`, verificar **Local core #40127989036** e obter aprovação para **Protected distribution #40127989020** no SHA `df01b85`. O último commit altera apenas comentário no workflow, mas requer sua própria evidência de distribuição.

- [x] **Hotfix RTL `08dbced` com Local core #40126683024 aprovado** para 5 línguas RTL no conjunto de 51 e quatro escalas DPI; ver [registro](implementation/rtl-insets-20261024.md).
- [ ] Aguardar/concluir o **Protected alpha distribution #40127989020** e o CI do commit documental `ee09a90`; manter aceite no Windows real separado.
