# ZagoSheetsWin

<details>
<summary>🌐 Idiomas da documentação · Escolha seu idioma</summary>

- [EN - English](../../../README.md)
- [ZH - 中文 / Chinese (Simplified) (zh)](../zh/README.md)
- [HI - हिन्दी / Hindi (hi)](../hi/README.md)
- [ES - Español / Spanish (es)](../es/README.md)
- [AR - العربية / Arabic (ar)](../ar/README.md)
- [FR - Français / French (fr)](../fr/README.md)
- [BN - বাংলা / Bengali (bn)](../bn/README.md)
- **PT - Português / Portuguese (pt)** — página atual
- [ID - Bahasa Indonesia / Indonesian (id)](../id/README.md)
- [UR - اردو / Urdu (ur)](../ur/README.md)
- [RU - Русский / Russian (ru)](../ru/README.md)
- [DE - Deutsch / German (de)](../de/README.md)
- [JA - 日本語 / Japanese (ja)](../ja/README.md)
- [VI - Tiếng Việt / Vietnamese (vi)](../vi/README.md)
- [TR - Türkçe / Turkish (tr)](../tr/README.md)
- [KO - 한국어 / Korean (ko)](../ko/README.md)
- [IT - Italiano / Italian (it)](../it/README.md)
- [TH - ไทย / Thai (th)](../th/README.md)
- [TL - Filipino](../fil/README.md)
- [MS - Bahasa Melayu / Malay (ms)](../ms/README.md)
- [SW - Kiswahili / Swahili (sw)](../sw/README.md)
- [PCM - Nigerian Pidgin](../pcm/README.md)
- [MR - मराठी / Marathi (mr)](../mr/README.md)
- [TE - తెలుగు / Telugu (te)](../te/README.md)
- [HA - Hausa](../ha/README.md)
- [PA - ਪੰਜਾਬੀ / Punjabi (pa)](../pa/README.md)
- [TA - தமிழ் / Tamil (ta)](../ta/README.md)
- [YUE - 粵語 / Cantonese (yue)](../yue/README.md)
- [FA - فارسی / Persian (fa)](../fa/README.md)
- [AM - አማርኛ / Amharic (am)](../am/README.md)
- [JV - Basa Jawa / Javanese (jv)](../jv/README.md)
- [GU - ગુજરાતી / Gujarati (gu)](../gu/README.md)
- [KN - ಕನ್ನಡ / Kannada (kn)](../kn/README.md)
- [YO - Yorùbá / Yoruba (yo)](../yo/README.md)
- [BHO - भोजपुरी / Bhojpuri (bho)](../bho/README.md)
- [PS - پښتو / Pashto (ps)](../ps/README.md)
- [OR - ଓଡ଼ିଆ / Odia (or)](../or/README.md)
- [MY - မြန်မာဘာသာ / Burmese (my)](../my/README.md)
- [ML - മലയാളം / Malayalam (ml)](../ml/README.md)
- [PL - Polski / Polish (pl)](../pl/README.md)
- [SU - Basa Sunda / Sundanese (su)](../su/README.md)
- [MAI - मैथिली / Maithili (mai)](../mai/README.md)
- [UK - Українська / Ukrainian (uk)](../uk/README.md)
- [OM - Afaan Oromoo / Oromo (om)](../om/README.md)
- [UZ - Oʻzbekcha / Uzbek (uz)](../uz/README.md)
- [SD - سنڌي / Sindhi (sd)](../sd/README.md)
- [NE - नेपाली / Nepali (ne)](../ne/README.md)
- [IG - Igbo](../ig/README.md)
- [AZ - Azərbaycanca / Azerbaijani (az)](../az/README.md)
- [NL - Nederlands / Dutch (nl)](../nl/README.md)
- [GN - Avañe’ẽ / Guarani (gn)](../gn/README.md)

</details>

**Abra arquivos de planilhas locais no Google Sheets pelo Windows.** O ZagoSheetsWin é um aplicativo gratuito e de código aberto para Windows, desenvolvido pela **Zagotools** e derivado do [Open in Google](https://github.com/SwatiK425/open-in-google).

**Status: versão estável 1.0.0 — [publicada no GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** O aplicativo publicado mantém o comportamento funcional da base final 0.9.48. A tag da release aponta para o commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. O [registro da release](../../RELEASE_1_0.md) e a [documentação técnica atual](../../README.md) descrevem a versão publicada. Os READMEs em inglês e português brasileiro estão alinhados à 1.0.0; as demais versões por idioma estão sendo sincronizadas na ordem T51.

> Os READMEs localizados ainda não sincronizados permanecem como registros históricos; confira o aviso de versão de cada página. Para consultar o comportamento atual, limites e restrições de segurança, use o [README em inglês](../../../README.md), este README em português brasileiro e o [índice da documentação atual](../../README.md). A disponibilidade de 51 idiomas na interface não significa que todas as traduções tenham passado por revisão editorial nativa.

## Como funciona

Com uma conta Google autorizada e um tipo de arquivo compatível associado no Windows, abra uma planilha pelo aplicativo ou dê dois cliques no arquivo:

1. O ZagoSheetsWin valida o arquivo local e cria um backup recuperável.
2. O aplicativo importa e converte o arquivo pela API oficial do Google Drive em um documento nativo do Google Sheets.
3. Quando a substituição é permitida e verificada, o aplicativo cria um atalho de Internet `.url` **na pasta original** e retira dali o arquivo original. O backup recuperável permanece no armazenamento privado local do aplicativo.
4. O navegador abre o documento do Google Sheets. Nas próximas aberturas, esse mesmo atalho leva diretamente ao documento remoto, sem novo upload.

A substituição depende das **preferências do usuário e das verificações de segurança**. Para **CSV/TSV**, diferenças nos valores das células exportadas pelo Google **impedem a substituição**. Para **XLS/ODS e outras conversões não textuais compatíveis**, a fidelidade integral da planilha não é garantida: quando as verificações obrigatórias de integridade e do documento remoto são aprovadas, fórmulas, valores ou recursos complexos sem equivalência comprovada podem ser convertidos e o original ainda pode ser substituído por um atalho. O **backup local verificado** permite recuperar os bytes originais. **Confira o resultado no Google Sheets**, especialmente para XLS ou ODS. Se quiser manter o original no lugar, escolha **Importar como cópia** antes de abrir o arquivo. Proteções para pastas sincronizadas/rede ou falhas fatais de validação ainda podem preservar o original ou bloquear a operação. Um arquivo do Windows marcado como **somente leitura** pode impedir a retirada: o aplicativo informa o erro e preserva a fonte e o backup existente.

**Não existe sincronização bidirecional:** edições online posteriores não são copiadas de volta ao arquivo original Excel/ODS/CSV/TSV nem ao backup original. O ZagoSheetsWin não sobrescreve silenciosamente um documento remoto do Google Sheets quando o arquivo local muda.

## Formatos de planilha compatíveis

| Entrada | Comportamento atual | Limitações importantes |
|---|---|---|
| `.xlsx` | Importação nativa no Sheets; arquivos locais elegíveis podem ser substituídos por um atalho | VBA/macros não são compatíveis; importação nativa não garante equivalência visual/funcional |
| `.xls` | Excel binário é convertido localmente para XLSX; alguns relatórios HTML com extensão `.xls` são lidos como tabelas | Algumas fórmulas, valores e recursos avançados podem mudar: importações bem-sucedidas podem substituir o original; use o backup para recuperar os bytes originais; VBA/macros não são preservadas |
| `.ods` | Pacotes OpenDocument reais são verificados e importados usando os bytes ODS originais; células vazias repetidas no final são tratadas sem expandi-las na memória | Fórmulas complexas, datas, estilos e mesclagens podem mudar mesmo após substituição bem-sucedida; HTML inválido/renomeado para `.ods` é rejeitado; homologação ponta a ponta no Google real permanece pendente |
| `.csv` | Parser estrito v4 com vírgula/ponto e vírgula/TAB/barra vertical, indicação `sep=` na primeira linha, texto de coluna única/sem cabeçalho e células literais | Ambiguidade real apresenta escolha contextual e prévia; aspas inválidas/largura irregular são rejeitadas; valores exportados remotamente precisam coincidir para substituir |
| `.tsv` | Importação de texto com campos entre aspas/multilinha e interpretação versionada | TSV de uma coluna pode ser válido; divergências confirmadas de valores bloqueiam a substituição; sessões remotas antigas mantêm seu parser/payload |

O limite de entrada permanece em **20 MiB** (o payload normalizado também deve respeitá-lo). Para **novas importações CSV/TSV v4**, os limites são **100.000 registros lógicos, 2.000.000 de células e 1.000 colunas**; v1/v2 mantêm limites menores, enquanto v3 e v4 compartilham os tetos atuais de registros/células e preservam suas respectivas semânticas de interpretação e payload. Outros formatos mantêm **50.000 linhas / 500.000 células** quando aplicável. O limite de texto por campo é de **32.767 caracteres**. Para a conferência exclusiva de texto, os limites de XML/pacote são maiores (128 MiB por XML de aba; 160 MiB por pacote expandido), não para XLS/ODS/XLSX em geral. Sucesso na importação **não** significa fidelidade visual/funcional completa. Consulte [formatos e limitações](../../FORMATS_AND_LIMITS.md).

## Comportamento atual de importação, recuperação e interface

**Importação de texto (0.9.36–0.9.41):** CSV/TSV aceita vírgula, ponto e vírgula, TAB, barra vertical, tratamento preciso de aspas e campos multilinha, entrada de coluna única/sem cabeçalho, indicação opcional `sep=` na primeira linha, escolha contextual com prévia de três registros quando houver ambiguidade real e fallback controlado para Windows-1252. A interpretação e o payload de upload são versionados por operação; **importações remotas existentes nunca são reinterpretadas silenciosamente**. Novas importações CSV/TSV podem conter até **100.000 registros lógicos e 2.000.000 de células**, sujeitos aos limites de entrada/payload e demais restrições. **Para CSV/TSV, diferenças nos valores exportados pelo Google impedem a substituição**; diferenças de fidelidade em XLS/ODS complexos continuam sendo advertências sob a política específica da 0.9.33.

**Reparo explícito (0.9.36):** Em **Backups → Mais ações → Reimportar em novo documento**, selecione a interpretação de um CSV/TSV anteriormente lido incorretamente. O aplicativo lê o backup original verificado e cria um documento **separado** no Google Sheets. O documento antigo, seu atalho e a operação original permanecem intactos. O reparo exige que o backup original esteja disponível.

**Tratamento de falhas (0.9.36–0.9.39):** Mensagens de erro permanecem visíveis após minimizar/restaurar, atualizações tardias de progresso não sobrescrevem falhas terminais e os diagnósticos distinguem a tentativa do histórico completo. Uma fonte permanentemente inválida não é submetida a nova tentativa automática. Ambiguidade real de delimitador apresenta a ação destacada **Escolher separador** e uma prévia. Uma conclusão remota incerta é reconciliada pelo marcador da operação **existente**, sem recriá-la às cegas; um atalho ausente pode ser reparado com segurança a partir do registro de operações, sem novo upload.

**Política de backups (0.9.43):** A **limpeza é manual**. Nem backups concluídos vencidos nem aqueles elegíveis por cota são removidos automaticamente, e o aplicativo não espera outras importações liberarem espaço de backup. Se um snapshot ultrapassaria a cota, a operação falha prontamente, preserva o arquivo original e direciona o usuário a **Backups** para liberar espaço elegível. A ação **Limpar expirados** usa o período de retenção configurado; a seleção/exclusão de backups concluídos é uma ação explícita do usuário. Backups pendentes/não verificados permanecem protegidos. Os valores de retenção/cota são salvos automaticamente; **não há opção de limpeza automática**. Arquivos de origem distintos continuam podendo ser importados em paralelo (sem fila global ou limite de quantidade de arquivos).

**Confiabilidade e memória (0.9.43):** Uploads de snapshots usam um único buffer de tamanho exato, em vez de duas cópias completas em memória. Confirmações remotas registram apenas o código de status HTTP numérico; uma criação incerta é conferida novamente pelo marcador da operação existente **sem criar outro documento/sessão**. Pastas existentes da conta Google são validadas sem GETs redundantes. Falhas por falta de memória evitam diagnósticos custosos e oferecem **Fechar**. A janela inicial permanece de tamanho fixo, permite minimizar e não pode ser maximizada/redimensionada. O tamanho inicial da área cliente na 1.0.0 é **540 × 190 px**, antes dos ajustes de DPI e altura por idioma.

**Ícone consistente (0.9.37):** Aplicativo, instalador, janelas nativas, associações de arquivos e atalhos `.url` usam o mesmo ícone de planilha fornecido. Logos da Zagotools e créditos MIT do upstream permanecem inalterados.

## Melhorias funcionais herdadas da 0.9.44–0.9.48

**Operações pendentes (0.9.44):** Backups incompletos permanecem visíveis como **pendentes**. Em uma **nova abertura independente posterior**, quando uma operação anterior tiver sido retomada/reconciliada com segurança e a ausência do documento Google tiver sido confirmada, uma nova importação pode começar mantendo o backup, a associação remota e o histórico anteriores. Isso não ocorre em abertura simultânea, verificações remotas ambíguas/com falha ou nova tentativa dentro da mesma abertura. Um item pendente não prova que seus bytes originais podem ser descartados.

**Interface Windows redesenhada (0.9.45–0.9.47):** Cabeçalhos visuais consistentes, alinhamento de controles, configurações, opções avançadas, assistente de primeiro uso, Sobre/Licenças e cartões de backup. A lateral de recuperação inclui seções independentes e inicialmente recolhidas de **Configurações**, **Espaço utilizado** e **Dica**. As caixas de seleção refletem as linhas efetivamente selecionadas; métricas de armazenamento refletem dados reais, sem alterar a política de cota. O refinamento de textos da 0.9.47 usa **85 mensagens nos 51 idiomas existentes**, provenientes de um CSV aprovado; nenhum idioma foi adicionado ou removido. O assistente de primeiro uso continua com três etapas.

**Ajustes finais da interface (0.9.48):** Dimensões do seletor de idioma do instalador e painel lateral com identidade visual, largura da lateral de backups e limites do indicador de ocupação, fontes menores no *corpo* do texto (títulos inalterados), alinhamento vertical de botões e quebra de linhas de erro no idioma local. **Selecionar todos / Limpar seleção** utilizam lotes nativos de 32 itens na interface com indicador giratório temporário, sem alterar o que pode ser excluído. Um controle redundante de seleção do cabeçalho foi retirado, mantendo as caixas individuais. O acabamento visual alinha o ícone de pasta da tela inicial, controla a quebra da seta em **Mais ações**, destaca prefixos nos resumos de recuperação e dicas de atalhos. O hotfix RTL atual preserva os recuos físicos na tela inicial/Configurações em layouts espelhados; não altera o processamento de arquivos.

**Escopo e validação:** a 1.0.0 publicada é baseada na 0.9.48, incluindo o [hotfix RTL aprovado](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) e [distribuição protegida #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) passaram no commit da release (tentativa 2 da distribuição protegida). O registro da release informa 407 testes aprovados e 1 não executado; o CI offline e o aceite registrado pelo mantenedor não comprovam todos os cenários reais de conversão ou recuperação no Google. Consulte o [estado da versão](../../RELEASE_STATUS.md).

## Instalação e primeiro uso

1. Baixe `ZagoSheetsWin-Setup-win-x64.exe` da [Release oficial 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), junto com `SHA256SUMS.txt` e `build-info.json`. Verifique o SHA-256 publicado e os metadados do build. A distribuição protegida oficial é a [execução 40164076287, tentativa 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). O instalador **não tem assinatura Authenticode**; pode ocorrer aviso de publicador desconhecido ou reputação. O checksum identifica os bytes frente à referência publicada, não o publicador nem a ausência de malware. Não desative os recursos de segurança do Windows; investigue separadamente detecções explícitas de malware.
2. Execute `ZagoSheetsWin-Setup-win-x64.exe` no Windows 11 x64. A instalação é por usuário; não exige edição manual das associações padrão do Windows.
3. Complete o assistente de primeiro uso de três páginas, incluindo autorização Google pelo navegador. Não é necessário criar projeto no Google Cloud para pacotes comuns de distribuição com configuração OAuth desktop incluída.
4. Use **Configurações do Windows → Aplicativos → Aplicativos padrão** para selecionar ZagoSheetsWin nas extensões compatíveis que deseja abrir por duplo clique. O aplicativo se registra como opção, mas não altera silenciosamente seus padrões.
5. Comece com uma planilha de teste descartável e confira o documento Sheets resultante, atalho local, backup e restauração.

O aplicativo inclui um tutorial nativo de quatro páginas, distinto do assistente de primeiro uso de três páginas. O botão **Ajuda** na tela inicial abre uma URL localizada por idioma na Zagotools; **a disponibilidade dessa página web não foi verificada**. Para instruções confiáveis, consulte os guias versionados do GitHub. O tema padrão é **claro**; o tema escuro pode ser selecionado.

Para os procedimentos atuais, use o [manual do usuário](../../USER_GUIDE.md) e a [solução de problemas](../../TROUBLESHOOTING.md). **Não use `SETUP.md` para instalar este aplicativo:** esse arquivo documenta a ferramenta PowerShell antiga do upstream.

## Backups e recuperação

Um snapshot dos bytes originais é mantido antes da substituição, inclusive após conversões com fidelidade incerta. A política padrão é de **30 dias de retenção** e **cota de armazenamento de 200 MB**, configurável até **1.000 MB (1 GB)**. **Não há limpeza automática na 1.0.0** (política introduzida na 0.9.43): o usuário precisa selecionar explicitamente os backups a excluir ou executar **Limpar expirados**. O limite de idade determina a elegibilidade para essa ação manual, não uma exclusão agendada. Não há serviço em segundo plano nem opção de rotação por cota. As configurações de retenção e cota **são salvas automaticamente**. Cota cheia **bloqueia um novo snapshot sem excluir backups concluídos ou alterar o original** e orienta a limpeza manual. A lista possui colunas ordenáveis **Arquivo, Data, Tamanho, Estado** e uma coluna estreita de caixas de seleção. **A caixa de cada linha reflete a seleção nativa** (inclusive Ctrl/Shift); ações em lote usam as linhas efetivamente selecionadas. **Selecionar todos** e **Limpar seleção** operam em lotes curtos na thread da interface, mostrando um indicador giratório temporário, sem alterar a elegibilidade dos backups. A exclusão dos backups selecionados exige confirmação, com proteções adicionais para operações pendentes. Após uma substituição bem-sucedida, o aplicativo exibe uma confirmação local com botão **Backups** e opção persistente **Não mostrar novamente** (apenas uma confirmação é exibida por vez).

Em **Backups/Recuperação**, é possível restaurar para um novo destino local, retomar uma operação existente como cópia, concluir uma substituição elegível e exportar diagnósticos com filtros de privacidade. Não exclua `%LOCALAPPDATA%\SheetsWindows` para solucionar problemas: esse diretório contém o estado de recuperação. O desinstalador preserva intencionalmente o estado local e os documentos Google.

## Google, segurança e privacidade

O aplicativo usa um fluxo OAuth desktop com PKCE e o escopo Google Drive `https://www.googleapis.com/auth/drive.file`. Tokens do usuário são protegidos localmente com DPAPI do Windows. O conteúdo das planilhas vai diretamente às APIs do Google, sem passar por um servidor da Zagotools. Arquivos de diagnóstico não incluem conteúdo de células, tokens OAuth ou identificadores da conta Google. O **nome sugerido do arquivo** de diagnóstico pode incluir o nome base local higienizado: confira os nomes antes de compartilhar.

O código-fonte está disponível sob a **licença MIT**, preservando copyright e atribuição de Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google). Bibliotecas de terceiros podem ter termos de licença próprios; consulte [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) e [avisos de terceiros](../../../third-party/NOTICE.md).

Privacidade e termos: [Privacidade](https://zagotools.top/legal.html#privacidade), [Termos](https://zagotools.top/legal.html#termos), [Licenças](https://zagotools.top/legal.html#licencas). O aplicativo integra uma URL de ajuda web, mas sua disponibilidade pública **não foi verificada aqui**; por enquanto, use o [índice da documentação](../../README.md) versionada.

## Preferências atuais da interface

Opções avançadas inclui configuração do cliente Google, pasta/sincronização e consentimento de substituição, além da preferência específica de substituição de XLS. **A seção global Formatos e texto foi removida na 0.9.32**; os cinco formatos continuam compatíveis. Preferências de texto existentes permanecem disponíveis para operações legadas, enquanto **o seletor de texto por importação da 0.9.36** aparece quando a ambiguidade da entrada exige uma decisão ou durante um reparo explícito. Ele **não** restaura a seção global de configurações removida.

## Idiomas e acessibilidade

O aplicativo Windows e o instalador disponibilizam **51 opções de idioma**, seguindo a ordem canônica T51 em `i18n/locales.json`. Os idiomas selecionados são preservados; a seleção automática segue as preferências do Windows. A interface oferece layouts da direita para a esquerda nos idiomas pertinentes, fallback de fontes do Windows, controles nativos e temas claro/escuro. O empacotamento de localização e as verificações automatizadas não certificam a qualidade editorial de cada tradução.

## Documentação e desenvolvimento do projeto

- [Índice da documentação: atual e histórica](../../README.md)
- [Manual do usuário](../../USER_GUIDE.md)
- [Arquitetura atual](../../ARCHITECTURE_CURRENT.md)
- [Release oficial 1.0 e registro de aceite](../../RELEASE_1_0.md)
- [Estado atual da 1.0.0, release e evidências de CI](../../RELEASE_STATUS.md)
- [Revisão da importação alfa 0.9.36 e escopo de testes verificado](../../IMPORT_REVIEW_0936.md)
- [Registro de implementação e aceite de interface 0.9.44–0.9.48](../../implementation/final-ui-20261024.md), [mapeamento de traduções 0.9.47](../../implementation/refinement-20261024.md), [regressão do backend 0.9.43](../../REGRESSION_0943.md) e [prontidão para release estável](../../PRE_RELEASE_CHECKLIST.md)
- [Formatos e limites](../../FORMATS_AND_LIMITS.md)
- [Solução de problemas](../../TROUBLESHOOTING.md)
- [Checklist de prontidão para release estável](../../PRE_RELEASE_CHECKLIST.md)
- [Changelog (release estável e marcos históricos de desenvolvimento)](../../../CHANGELOG.md)
- [Como contribuir](../../../CONTRIBUTING.md)
- [Registros históricos de desenvolvimento](../../HISTORY.md)

## Relação com o Open in Google

Baseado no / derivado do **[Open in Google](https://github.com/SwatiK425/open-in-google)** de **Swati K (SwatiK425)**. A referência auditada do upstream é `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. O ZagoSheetsWin é uma evolução independente, construída com um aplicativo Windows nativo em C#/.NET, registro de recuperação, instalador e integração com Google Sheets. O projeto upstream é independente e não é apresentado como endossando este fork.

---

**ZagoSheetsWin — Zagotools.** Software pequeno para problemas reais.
