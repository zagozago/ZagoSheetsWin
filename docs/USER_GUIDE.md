# Manual do usuário — ZagoSheetsWin

**Status:** manual técnico da versão estável **1.0.0**, publicada em 13/12/2026, com comportamento funcional da 0.9.48. Veja [estado da versão e evidências](RELEASE_STATUS.md). Os procedimentos usam português técnico claro; nomes dos botões podem variar conforme o idioma.

## 1. O que o aplicativo faz

O ZagoSheetsWin abre planilhas locais no Google Sheets. O programa importa um arquivo, cria um documento Google nativo e abre o navegador. Se o arquivo for elegível à substituição e o usuário tiver autorizado esse comportamento, o aplicativo guarda uma **cópia de segurança dos bytes originais** e substitui o arquivo local por um **atalho `.url`** na mesma pasta.

**O atalho não é a planilha.** Ele contém um endereço para o documento Google. O backup é uma cópia local recuperável da importação inicial. **Não existe sincronização bidirecional:** alterações no Google Sheets não voltam ao arquivo original.

### Atenção: alterações na conversão podem afetar dados

Na 1.0.0, **para formatos não textuais (como XLS/ODS), uma importação concluída pode substituir o original por um atalho mesmo quando a equivalência de fórmulas, valores ou estilos não é comprovada**. Para **CSV/TSV**, uma divergência de valores detectada na conferência impede a substituição. Essa situação não força mais, por si só, a importação como cópia. O backup preserva os bytes do arquivo original, mas **não corrige o documento convertido no Google Sheets**. Confira a planilha no navegador. Para manter o original na pasta, ative **Importar como cópia antes de abrir**.

Quando houver substituição concluída, o programa mostra uma confirmação **depois** da operação: ela informa que o original virou atalho e permite abrir **Backups**. Marque **Não mostrar novamente** para ocultar confirmações futuras; a preferência é persistente. O programa impede que duas confirmações fiquem sobrepostas. Essa confirmação **não** é pedido de autorização para cada arquivo.

## 2. Pré-requisitos

- Windows 11 x64, navegador padrão e conexão com a Internet.
- Uma conta Google que possa autorizar o aplicativo e utilizar Google Drive.
- Espaço suficiente no disco para backup e arquivos temporários.
- Arquivo local de um destes tipos: `.xlsx`, `.xls`, `.ods`, `.csv` ou `.tsv`.

Use cópias de teste para conhecer o comportamento, especialmente em conversões complexas. Não presuma que fórmulas, gráficos, formatação ou macros terão correspondência integral no Google Sheets.

## 3. Instalar

1. Abra a [Release oficial 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).
2. Baixe `ZagoSheetsWin-Setup-win-x64.exe`, `SHA256SUMS.txt` e `build-info.json`. Compare o SHA-256 do EXE com o checksum publicado (no PowerShell: `Get-FileHash .\ZagoSheetsWin-Setup-win-x64.exe -Algorithm SHA256`). Confira a versão e o commit no manifesto.
3. Execute o EXE. O instalador não tem assinatura Authenticode (`NotSigned`); avisos de publicador desconhecido/reputação podem ocorrer. Não desative a proteção do Windows; detecções explícitas de malware devem ser investigadas. O hash não comprova identidade do publicador nem ausência de malware.
4. Escolha o idioma no seletor do instalador. O aplicativo conserva essa escolha explícita.
5. Complete o assistente de primeira utilização de **três páginas**, incluindo a conexão da conta Google.
6. No Windows, abra **Configurações → Aplicativos → Aplicativos padrão** e escolha ZagoSheetsWin para as extensões desejadas.

O instalador **registra o aplicativo como opção**, mas o Windows mantém o controle do programa padrão de cada tipo de arquivo. A instalação é por usuário, no perfil local do Windows.

## 4. Primeiro uso e autorização

1. Leia a explicação do fluxo de importação, backup e substituição.
2. Selecione **Conectar Google** e autorize o acesso no navegador do sistema. O escopo solicitado é `drive.file`.
3. Confira o estado da conexão e prossiga.
4. Defina os aplicativos padrão do Windows, se desejar abrir por duplo clique.
5. Finalize. O programa pode mostrar a tela inicial após o assistente.

O assistente de primeira utilização tem **três páginas**. O tutorial de Ajuda dentro do aplicativo é outro recurso e possui **quatro páginas**. No uso padrão com pacote protegido, o aplicativo já inclui a identificação OAuth desktop; o usuário não precisa configurar Google Cloud. Um JSON próprio é um recurso avançado, disponível antes da vinculação do cliente. Não altere o cliente OAuth existente apagando arquivos de configuração.

## 5. Abrir uma planilha

1. Se o ZagoSheetsWin for o aplicativo padrão da extensão, dê dois cliques no arquivo. Alternativamente, abra o programa e selecione **Abrir planilha**.
2. Antes de iniciar, escolha **Importar como cópia** nas configurações quando quiser manter o original na pasta. Para XLS, confira também a preferência específica de substituição.
3. Acompanhe a janela de processamento e aguarde o retorno do aplicativo.
4. Abra o Google Sheets e **confira valores, fórmulas, datas e formatação**. A importação pode ter alterado recursos do documento, mesmo quando concluiu normalmente.
5. Confira o atalho `.url` na origem, **se a substituição ocorreu**. A versão inicial dos bytes permanece no backup.
6. Quando a confirmação de substituição aparecer, use o botão **Backups** para consultar/restaurar o original ou escolha **Não mostrar novamente** se não quiser ver essa confirmação de novo.
7. Para próximas aberturas, use o atalho para ir diretamente ao documento existente.

O aplicativo não converte um atalho em arquivo editável offline. Se o arquivo local mudar depois de uma importação conservada, o sistema impede reenvio silencioso da versão divergente. Não tente forçar a criação de outro documento eliminando o histórico.

### CSV e TSV: interpretação por conteúdo (0.9.36)

O programa lê o conteúdo antes de decidir o separador. Ele reconhece **vírgula (,), ponto e vírgula (;), tabulação (TAB) e barra vertical (|)**. Suporta aspas e campos com quebras de linha. A leitura é de **UTF-8 estrito** ou UTF-16 com BOM; quando um arquivo **sem BOM** falha na decodificação UTF-8, há um fallback **controlado para Windows-1252**, com recusa de caracteres indefinidos/controles de aparência binária.

Quando houver **ambiguidade**, o programa apresenta uma janela de interpretação para escolher delimitador e codificação **somente para aquela tentativa**. Isso não reintroduz um seletor global em Opções avançadas. O conteúdo é importado como **texto literal**, sem executar fórmulas.

Os limites atuais de CSV/TSV v4 são **100.000 registros lógicos, 2.000.000 células, 1.000 colunas e 20 MiB por arquivo/payload**, além de 32.767 caracteres/célula. Células vazias contam. As versões v1/v2 mantêm limites menores; v3 e v4 usam o mesmo teto atual de linhas/células, preservando a interpretação e o payload vinculados a operações antigas. A contagem de registros é **lógica**, ou seja, um campo com quebra de linha dentro de aspas não representa necessariamente outro registro. Os outros formatos mantêm os limites anteriores quando aplicáveis.

Se um erro permanente exigir corrigir o arquivo, salve a correção e depois tente novamente. Não repita automaticamente uma importação com erro estrutural antes de editar a fonte.

## 6. Importar como cópia

Use o modo **Importar como cópia** quando desejar manter o arquivo na pasta original. O Google Sheets é criado; a fonte local permanece. Se a criação de atalhos estiver habilitada, o atalho de cópia fica na pasta privada do aplicativo, acessível por **Abrir pasta de atalhos das cópias** quando disponível.

O programa também pode usar o modo de cópia automaticamente ao reconhecer origem sincronizada, como OneDrive, ou rede. Isso evita que a retirada local se propague a outros dispositivos. Arquivos somente na nuvem devem estar disponíveis localmente antes de serem importados. A detecção não cobre todos os provedores, configurações de sincronização ou compartilhamentos: confira sua pasta.

## 7. Configurações

Na tela **Configurações**, o usuário pode conferir/conectar/verificar/desconectar a conta Google, abrir os aplicativos padrão do Windows, habilitar atalhos e selecionar importação como cópia.

Em **Opções avançadas**, estão a configuração alternativa de cliente Google, a política de pasta e sincronização, o consentimento de substituição e o comportamento específico de **substituição de XLS**. A seção **Formatos e texto** foi retirada na 0.9.32: não há seletor **global** de extensões/codificação/delimitador. Os **cinco formatos continuam habilitados**, e configurações anteriores de texto são preservadas. Desde a 0.9.36, **escolher delimitador e codificação por importação** é possível na janela que aparece quando o conteúdo de CSV/TSV é ambíguo, e também ao usar o reparo explícito. Isso não equivale a alterar retroativamente as opções de uma operação antiga. As preferências exibidas são salvas automaticamente.

O tema inicial é **claro**. O usuário pode escolher o tema escuro e selecionar qualquer um dos **51 idiomas**. Uma seleção explícita prevalece sobre a preferência automática do Windows.

## 8. Backups e restauração

**Valores padrão:** 30 dias de retenção e cota de 200 MB, configuráveis de 1 a 365 dias e de 1 a 1.000 MB. As regras numéricas salvam automaticamente. **A limpeza é exclusivamente manual na 0.9.43:** use **Limpar expirados** para executar a limpeza de backups elegíveis pelo prazo ou selecione backups concluídos para exclusão explícita com confirmação. O aplicativo **não** remove backups automaticamente ao atingir a cota nem após importar. Pendentes, não verificados e fontes necessárias à recuperação permanecem protegidos.

A tabela **Arquivo, Data, Tamanho, Estado** permite ordenar cada coluna ao clicar no cabeçalho. Um novo clique inverte a direção. Data e Tamanho têm ordenação por valores, não apenas por texto. Selecione uma ou várias **linhas inteiras**; não há caixas de seleção por linha. Use **Selecionar todos** e **Limpar seleção** quando necessário. A restauração individual exige que **um único** backup esteja selecionado.

Para restaurar:

1. Abra **Backups/Recuperação**.
2. Selecione a operação desejada.
3. Clique em **Restaurar em…**.
4. Escolha um **novo destino**, sem sobrescrever um arquivo existente.
5. Verifique a extensão e o conteúdo restaurados.

A restauração recupera **o original importado**, não edições feitas depois no Google Sheets. Excluir um backup concluído remove a possibilidade de recuperar aqueles bytes locais. Operações pendentes/ambíguas recebem proteção adicional; uma exclusão excepcional de operação pendente requer consentimento explícito e deve ser tratada como descarte da recuperação.

Outras ações: **Retomar como cópia**, **Concluir substituição** quando elegível, **Limpar vencidos/excesso**, **Apagar selecionados** e **Exportar diagnóstico**. Não exclua manualmente o diretório de dados do aplicativo.

### Corrigir importações antigas sem perder a planilha anterior (0.9.36)

Se um CSV ou TSV antigo foi interpretado com colunas incorretas, **não exclua o documento Google antigo nem seu atalho para forçar nova importação**.

1. Abra **Backups/Recuperação**.
2. Selecione o registro do arquivo que deseja corrigir e confirme que há um backup **disponível**.
3. Abra **Mais ações → Reimportar em novo documento**.
4. Escolha o delimitador/codificação corretos e confirme.
5. Aguarde a criação de um **novo** Google Sheets e confira o resultado.

O reparo lê e verifica o **backup original** e inicia uma operação diferente. A planilha anterior, suas edições online, o atalho anterior e a associação original permanecem intactos; o reparo **não retira o arquivo de origem**. Se o backup não estiver disponível ou íntegro, o reparo não pode ser garantido. Ele não é sincronização, atualização in-place nem substituição da planilha antiga.

### Diagnóstico de erro da tentativa e do histórico (0.9.36)

A tela de erro conserva a mensagem terminal ao minimizar e restaurar a janela, após retorno de progresso atrasado e durante a exportação de diagnóstico. **Exportar diagnóstico** nessa tela gera o resultado relacionado à **tentativa atual**. Em **Backups → Mais ações → Exportar histórico**, é possível gerar o histórico geral. Revise o nome do arquivo de diagnóstico antes de compartilhar; **nunca compartilhe planilhas, backups ou credenciais**.

Erros de capacidade e estrutura de texto são tratados como **não transitórios**, sem contagem regressiva de repetição automática. Para entrada corrigível, o botão de repetição só volta a ficar disponível depois que o arquivo original muda. Se houve intenção remota criada, a operação é reconciliada em vez de se criar outro Google Sheets às cegas.

## 9. Interrupções e erros

A interface oferece uma tentativa automática **limitada** para falhas transitórias, com contagem regressiva. Na janela de erro, **Tentar novamente** permite nova tentativa explícita; o histórico evita recriar cegamente uma importação que possa ter chegado ao Google. Em dúvida, escolha **Recuperar operação/backup** e mantenha o original. Falhas de conexão, autorização, formato, limite ou conferência exigem correções diferentes; use [Solução de problemas](TROUBLESHOOTING.md).

### Arquivo marcado como somente leitura (0.9.35)

O atributo **Somente leitura** do Windows pode impedir a exclusão controlada que conclui a substituição. **O programa não deve ignorar o atributo nem apagar o arquivo à força.** Em caso de erro, o original permanece no local e o backup já criado continua disponível. A mensagem genérica de erro informa essa possibilidade nos 51 idiomas.

Se for legítimo remover o atributo, altere-o nas **Propriedades do arquivo** no Windows, após confirmar que o arquivo pode ser modificado, e use a ação de recuperação/retomada da operação existente. Se preferir, importe como cópia. Não apague o original nem os registros locais para tentar repetir o upload.

### Aparência do aplicativo (0.9.37)

O aplicativo, o instalador, as janelas nativas, as extensões de planilha associadas e os atalhos `.url` usam o **mesmo ícone de planilha** fornecido para a 0.9.37. Os logotipos Zagotools do cabeçalho, a licença MIT e os créditos à base Open in Google permanecem preservados.

## 10. Atualização e desinstalação

Atualize instalando uma versão posterior aprovada. **Não apague configuração, registros SQLite, backups ou autorizações como forma de atualizar.** Versões antigas podem ser bloqueadas por incompatibilidade de estado. Na desinstalação, o aplicativo remove seus arquivos e registros de integração próprios, preservando por padrão o estado local, os backups, atalhos do usuário e documentos Google. Use o novo instalador oficial disponibilizado em GitHub Releases; não há atualização automática assinada confirmada.

## 11. Privacidade, direitos e suporte

As planilhas são enviadas diretamente às APIs Google; não passam por servidor Zagotools. Tokens do usuário são protegidos com DPAPI. Backups locais são acessíveis no contexto autorizado do Windows e **não têm criptografia própria de conteúdo**. Relatórios de diagnóstico excluem dados de células e tokens, mas o **nome sugerido do arquivo exportado** pode revelar o nome do documento: revise-o antes de enviar.

Links: [Privacidade](https://zagotools.top/legal.html#privacidade), [Termos](https://zagotools.top/legal.html#termos), [Licenças](https://zagotools.top/legal.html#licencas) e [GitHub Issues](https://github.com/zagozago/ZagoSheetsWin/issues). O botão **Ajuda** da tela inicial já tenta abrir um endereço Zagotools, mas a publicação e o funcionamento dessa página não foram verificados; use estes manuais versionados como referência. Consulte o [plano de links](HELP_CENTER_PLAN.md).

Licença MIT. Projeto derivado de [Open in Google](https://github.com/SwatiK425/open-in-google), de Swati K; atribuição preservada em `LICENSE` e `ATTRIBUTION.md`.


## Evolução da importação desde 0.9.38 (comportamento preservado na 1.0.0)

**CSV/TSV:** o leitor v4 admite cabeçalho opcional, coluna única válida, aspas/multilinhas, dica `sep=` na primeira linha exata e quatro separadores. Ambiguidade genuína mostra **Escolher separador**, com prévia local de 3 linhas e 12 colunas. O teto chegou a **2 milhões de células**, até **100.000 registros lógicos**, mas respeita 20 MiB de origem/payload e 1.000 colunas. A versão da interpretação de operações antigas é preservada.

**Fidelidade:** diferenças de valores em CSV/TSV, verificadas pela exportação do Google Sheets, **impedem retirar o original e publicar o novo atalho**; XLS/ODS continuam com política distinta de fidelidade parcial sob regras de backup/identidade. Não misture as duas políticas.

**Backups:** a versão **0.9.43 desfez a limpeza automática introduzida na 0.9.40**. A aplicação nunca remove backups por prazo nem por cota sem ação do usuário. Se não houver espaço para um novo snapshot, informa imediatamente a falta de capacidade e direciona a limpeza **manual** na tela Backups, mantendo arquivo original e backups existentes.

**Aberturas simultâneas:** arquivos de origem diferentes continuam podendo importar **em paralelo**, sem fila global nem teto artificial de quantidade. Na 0.9.43 **não existe espera por capacidade**: se a cota do backup estiver cheia, a nova captura falha prontamente e orienta intervenção manual. Um arquivo maior que a cota também é recusado imediatamente. A simultaneidade real depende de memória disponível e do Google.

**Segurança:** upload incerto deve ser conciliado pelo marcador original, sem outra criação cega. Na 0.9.43 são permitidas até **duas reconsultas limitadas da identidade remota**, sem iniciar outra criação/sessão. Atalho ausente em journal recuperável pode ser recriado com a URL vinculada e integridade confirmada, sem novo upload. **Local core e distribuição protegida 0.9.43 passaram** no mesmo commit.


## Memória e recuperação desde a 0.9.43; janela da versão 0.9.48

- A preparação de bytes do snapshot utiliza um buffer de tamanho exato, reduzindo duplicações de memória durante o envio. Isso **não** elimina limitações físicas de RAM nem garante sucesso com qualquer número de arquivos.
- Se ocorrer falta de memória, a interface tenta apresentar a falha em modo simplificado, com botão **Fechar**, evitando gerar diagnósticos/controles de retry que poderiam exigir mais memória. Não exclua o arquivo original nem os backups para contornar esse erro.
- A janela principal **não pode ser redimensionada ou maximizada**, mas ainda pode ser minimizada. A janela inicial foi posteriormente refinada: no código **1.0.0**, a área cliente inicial da Home é **540×190 px** antes de ajustes de DPI e altura por idioma, com tamanho fixo, minimização disponível e sem maximização/redimensionamento. Não confundir com a dimensão histórica 500×192 px da 0.9.43.
- Uma pasta existente do Google é validada em uma única consulta quando possível; em resposta remota incerta o aplicativo reconsulta o marcador, sem subir o arquivo novamente às cegas.
- A execução protegida [#39346495298](https://github.com/zagozago/ZagoSheetsWin/actions/runs/39346495298) e o CI [#39346495162](https://github.com/zagozago/ZagoSheetsWin/actions/runs/39346495162) passaram no commit `9fbec2a`. **Testes locais e builds aprovados não substituem validação no Google real.**

## Mudanças de interface e segurança de recuperação na 0.9.44–0.9.48

### Pendentes e nova abertura (0.9.44)

Backups incompletos aparecem como **pendentes**, preservando histórico e material de recuperação. Quando uma **abertura posterior e independente** encontra operação anterior, primeiro tenta retomar e reconciliar. Somente se a planilha remota antiga for **confirmada ausente**, em condições de identidade válidas, a nova abertura pode iniciar **outro documento**. A operação antiga, seus backups, associações remotas e histórico permanecem. Isso **não se aplica** a duas aberturas concorrentes, tentativa automática dentro da mesma abertura, resposta remota ambígua ou erro de rede/permissão. Não apague journals nem force outra criação como forma de recuperação.

### Interface de backups (0.9.47–0.9.48)

A interface de recuperação apresenta três áreas independentes que começam recolhidas: **Configurações**, **Espaço utilizado** e **Dica**. O espaço usado/limite, percentual, número de concluídos/pendentes e disponível são **métricas reais**, em MB decimais; o indicador gráfico é limitado visualmente à barra, mesmo quando o uso excede 100% da cota. Expansão/fechamento desses painéis **não modifica a política de quota nem exclui arquivos**.

Na lista, cada item apresenta um **checkbox individual** sincronizado com a seleção nativa. Os comandos em lote atuam exclusivamente nos itens efetivamente selecionados (`SelectedItems`), inclusive com Ctrl e Shift. O cabeçalho tem **coluna estreita de seleção**, mas **nenhum checkbox redundante**. **Selecionar todos** e **Limpar seleção** atualizam a interface em pequenos lotes (32 itens), com indicador temporário de processamento; preservam a exclusão de estados inelegíveis. **Não prometa Ctrl+A**, que não foi implementado como atalho de seleção.

A lateral está ligeiramente mais larga, os cartões exibem métricas sem sair da borda, e textos informativos usam fonte de corpo 2 pt menor que antes, preservando títulos. Mensagens de erro longas se ajustam automaticamente à largura disponível, sem alterar o texto original.

### Configuração, instalador, ajuda e idiomas

Cabeçalhos, rodapés legais, ícones, botões, Sobre/Licenças, Configurações e Opções avançadas receberam acabamento visual. O primeiro uso mantém **três passos**, com números circulares, hierarquia tipográfica e miniatura unificada. A tela Sobre conserva integralmente a licença MIT e os créditos; a seleção do instalador conserva seus **51 idiomas** e recebeu arte oficial e margens melhor ajustadas.

A 0.9.47 incorporou **85 mensagens por idioma** de um CSV fornecido e validado (4.335 linhas, 51 locais), sem tradução inventada. A 0.9.48 aprimorou o agrupamento visual da palavra final com a seta em **Mais ações**, o alinhamento do ícone da pasta e os prefixos em negrito em Backups/Disponível/Dica. O hotfix `08dbced` protege os **recuos laterais físicos das ações em Home e Configurações quando o idioma usa RTL**; não altera importação nem exclusão.

**Validação:** ver [registro 0.9.47](implementation/refinement-20261024.md), [aceite visual 0.9.48](implementation/final-ui-20261024.md) e [estado exato dos workflows](RELEASE_STATUS.md). Capturas e testes nativos não equivalem à homologação de importação no Google real.
