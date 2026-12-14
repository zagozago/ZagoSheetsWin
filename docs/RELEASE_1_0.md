# ZagoSheetsWin 1.0.0 — preparação, aceite e publicação

Preparação registrada em 2026-10-25. **Release publicada em 13/12/2026 (14/12 às 00:31:42 UTC)**: [v1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0). Distribuição decidida pelo mantenedor: EXE tradicional, por usuário, no GitHub Releases, sem assinatura Authenticode. Microsoft Store/MSIX fica fora deste lançamento. O site é tratado separadamente pelo mantenedor.

## Base e escopo

- Base funcional: feature/zagosheetswin em ee09a9065047a5840a404c55f3fd4b717ec897c3 (0.9.48), testes manuais concluídos segundo o mantenedor.
- Base documental: main em 057ef77e0e79af197bb2c6c3f7b28fee1b8c0b02. Os 50 READMEs traduzidos e o seletor de 51 idiomas são preservados. As traduções documentais contêm contexto histórico; o README raiz e as notas da Release indicam a distribuição atual.
- Nesta preparação: apenas versão, recursos gerados com nova versão, documentação e comentário de identificação do workflow. Não mudar dependências, algoritmos, preferências, cliente OAuth, AppId do instalador, caminhos de dados ou associações.
- O workflow continua com nome histórico Protected alpha distribution e o mesmo Environment/secret. Nenhuma proteção é removida.

## Verificações de saída

- [x] Catálogo, CSV autorizado, contratos e auditoria de versões/segredos aprovados no commit final.
- [x] Local core: Linux e Windows aprovados, incluindo interface nativa e idiomas.
- [x] Build protegido no commit final, com configuração OAuth oficial existente e auditoria transitiva de dependências.
- [x] Instalação, atualização e desinstalação aprovadas pelo workflow; preservação de configurações, backups, journal e atalhos.
- [x] Instalador final: versão 1.0.0, Authenticode NotSigned, SHA-256 e build-info.json correspondentes aos mesmos bytes/commit/run.
- [ ] Conferir o eventual alerta explícito de malware reportado anteriormente: não atribuí-lo automaticamente à ausência de assinatura. Não recomendar desativar segurança.
- [x] Registrar limitações: CI usa Google simulado; aceite funcional Google/Windows real é do mantenedor. O fixture de upgrade do CI usa versão antiga sintética do instalador e não substitui evidência manual de upgrade da instalação anterior real.
- [x] Consolidar main com o commit aprovado, sem reescrever histórico.
- [x] Criar tag v1.0.0 exatamente em 4a69b10bdad5aeff52dbd316fa45377c77eeb4c4, não no commit documental posterior.
- [x] Preparar Release com EXE, SHA256SUMS.txt e build-info.json. Não recompilar após calcular os hashes.
- [x] Publicação confirmada no GitHub: Release estável, não rascunho nem pré-release, com os três ativos. O aceite manual do mantenedor está registrado abaixo.

## Aceite e evidências finais

O mantenedor confirmou nesta conversa que a etapa 3 (validar o instalador final) funcionou perfeitamente e autorizou fechar a preparação da publicação. A suspeita de lentidão não se confirmou segundo seu relato. Esse aceite não equivale a uma análise antimalware.

- Commit do produto e destino da tag: `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`.
- Build protegido: https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287 — tentativa 2 aprovada; a primeira falhou na verificação assíncrona da prévia CSV, e a repetição passou sem alterações. A causa inicial não foi determinada.
- Local core: https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301 — Windows e Linux aprovados.
- Instalador validado: https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287/artifacts/12603339053.
- Tamanho do EXE extraído: 44.258.633 bytes.
- SHA-256: `115ea5d85453850cd840ca648964879e225bcc1bf707737a179a5eda2691533d`.
- Manifesto: versão 1.0.0, run 40164076287, commit acima, Authenticode NotSigned; hash recalculado igual ao manifesto e ao SHA256SUMS.txt.
- 407 testes aprovados, 1 não executado; instalador em 51 idiomas; lifecycle por usuário, atualização, desinstalação e reinstalação aprovados em perfil descartável. Auditoria transitiva reportou zero vulnerabilidades conhecidas.
- Licenças/atribuições e bibliotecas de runtime conferidas no payload publicado.
- A main recebeu o commit validado por fast-forward. Esta atualização documental posterior não muda o pacote validado nem deve provocar recompilação para a Release.

## Registro histórico da preparação da Release (antes da publicação)

Título: **ZagoSheetsWin 1.0.0**. Tag: **v1.0.0** no commit do produto acima. Manter como **rascunho** nesta etapa; publicação pública depende da etapa 5.

Anexar os três arquivos extraídos do artifact 12603339053: `ZagoSheetsWin-Setup-win-x64.exe`, `SHA256SUMS.txt` e `build-info.json`. Não usar o artifact ZagoSheetsWin-win-x64 de CI comum, não recompilar e não substituir os bytes homologados. Antes de publicar, reconferir hash dos anexos. O alerta histórico explícito de malware continua sem diagnóstico conclusivo e deve ser distinguido de publicador desconhecido.

## Notas da Release — minuta histórica

Primeira versão pública estável do ZagoSheetsWin para Windows 11 x64. Abre XLSX, XLS, ODS, CSV e TSV no Google Sheets, com configuração inicial e interface em 51 idiomas.

Após importação confirmada, o original pode ser substituído por um atalho .url na mesma pasta, preservando cópia recuperável conforme as preferências. Não há sincronização das alterações online de volta ao arquivo local. Conversões podem alterar recursos não suportados pelo Google Sheets.

Instalador por usuário, sem assinatura Authenticode (NotSigned). Avisos de publicador desconhecido/reputação podem ocorrer. Confira procedência, versão e SHA-256; assinatura ou hash não garantem ausência de vulnerabilidades. Não desative mecanismos de segurança. Relate detecções explícitas de malware para investigação.

Arquivos esperados: ZagoSheetsWin-Setup-win-x64.exe, SHA256SUMS.txt e build-info.json. O manifesto identifica o commit e a execução do build oficial. Atualizações são feitas com novo instalador oficial. Desinstalação preserva dados de recuperação e não apaga documentos Google.

Licença MIT, com atribuições e licenças de terceiros incluídas no pacote. Somente escopo Google drive.file; tokens locais protegidos por DPAPI, planilhas enviadas diretamente ao Google.


## Publicação confirmada — atualização de 13/12/2026

A [Release estável v1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0) está publicada. A tag aponta para `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`, conforme previsto. Os três anexos estão presentes e o EXE tem 44.258.633 bytes e digest GitHub `sha256:115ea5d85453850cd840ca648964879e225bcc1bf707737a179a5eda2691533d`, igual ao SHA-256 registrado no aceite. Esta revisão comparou metadados, sem baixar novamente o binário. A `main` incorporou o PR #13 de documentação após a publicação. Nenhuma atualização documental altera os bytes do pacote, a tag ou os resultados do build. O alerta histórico de malware segue sem diagnóstico conclusivo; o status NotSigned é uma decisão de distribuição, não evidência de que um alerta seja falso positivo.
