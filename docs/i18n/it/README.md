# ZagoSheetsWin

<details>
<summary>🌐 Lingua della documentazione · Scegli una lingua</summary>

- [EN - English](../../../README.md)
- [ZH - 中文 / Chinese (Simplified) (zh)](../zh/README.md)
- [HI - हिन्दी / Hindi (hi)](../hi/README.md)
- [ES - Español / Spanish (es)](../es/README.md)
- [AR - العربية / Arabic (ar)](../ar/README.md)
- [FR - Français / French (fr)](../fr/README.md)
- [BN - বাংলা / Bengali (bn)](../bn/README.md)
- [PT - Português / Portuguese (pt)](../pt/README.md)
- [ID - Bahasa Indonesia / Indonesian (id)](../id/README.md)
- [UR - اردو / Urdu (ur)](../ur/README.md)
- [RU - Русский / Russian (ru)](../ru/README.md)
- [DE - Deutsch / German (de)](../de/README.md)
- [JA - 日本語 / Japanese (ja)](../ja/README.md)
- [VI - Tiếng Việt / Vietnamese (vi)](../vi/README.md)
- [TR - Türkçe / Turkish (tr)](../tr/README.md)
- [KO - 한국어 / Korean (ko)](../ko/README.md)
- **IT - Italiano / Italian (it)** — pagina corrente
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

**Apri i file di fogli di calcolo locali in Fogli Google da Windows.** ZagoSheetsWin è un'applicazione gratuita e open source per Windows, sviluppata da **Zagotools** e derivata da [Open in Google](https://github.com/SwatiK425/open-in-google).

**Stato: versione stabile 1.0.0 — [pubblicata su GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** L'applicazione pubblicata conserva il comportamento funzionale della versione di riferimento finale 0.9.48. Il tag della versione punta al commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. Il [registro di pubblicazione](../../RELEASE_1_0.md) e la [documentazione tecnica attuale](../../README.md) descrivono la versione pubblicata.

> Questo README in italiano è allineato alla documentazione inglese e portoghese brasiliana della versione 1.0.0. Le pagine in altre lingue potrebbero contenere informazioni storiche: controlla l'indicazione della versione in ciascuna pagina. La disponibilità dell'interfaccia in 51 lingue non implica che tutte le traduzioni siano state sottoposte a revisione editoriale da parte di madrelingua.

## Come funziona

Dopo aver autorizzato un account Google e associato un tipo di file supportato in Windows, apri un foglio di calcolo dall'applicazione oppure fai doppio clic sul file:

1. ZagoSheetsWin convalida il file locale e crea un backup recuperabile.
2. L'applicazione importa e converte il file tramite l'API ufficiale di Google Drive in un documento nativo di Fogli Google.
3. Quando la sostituzione è consentita e verificata, l'applicazione crea un collegamento Internet `.url` **nella cartella originale** e rimuove da quella posizione il file originale. Il backup recuperabile rimane nell'archivio locale privato dell'applicazione.
4. Il browser apre il documento di Fogli Google. Le successive aperture dello stesso collegamento accedono direttamente al documento remoto senza un nuovo caricamento.

La sostituzione dipende dalle **preferenze dell'utente e dalle verifiche di sicurezza**. Per **CSV/TSV**, le differenze nei valori delle celle esportati da Google **bloccano la sostituzione**. Per **XLS/ODS e altre conversioni non testuali supportate**, la piena fedeltà del foglio di calcolo non è garantita: quando le verifiche di integrità e del documento remoto richieste hanno esito positivo, formule, valori o funzionalità complesse la cui equivalenza non può essere dimostrata possono essere convertiti e il file originale può comunque essere sostituito da un collegamento. Il **backup locale verificato** consente di recuperare i byte originali. **Controlla il risultato in Fogli Google**, soprattutto con XLS o ODS. Se desideri mantenere il file originale nella sua posizione, scegli **Importa come copia** prima di aprirlo. Le protezioni relative alla sincronizzazione e alla rete o gli errori fatali di convalida possono preservare il file originale o bloccare l'operazione. L'attributo Windows **Sola lettura** può impedire la rimozione: l'applicazione segnala l'errore e preserva il file di origine e il backup esistente.

**Non esiste sincronizzazione bidirezionale**: le modifiche successive effettuate online non vengono riscritte nel file Excel/ODS/CSV/TSV originale né nel suo backup iniziale. ZagoSheetsWin non sovrascrive silenziosamente un documento remoto di Fogli Google quando il file locale cambia.

## Formati di fogli di calcolo supportati

| Input | Comportamento attuale | Limitazioni importanti |
|---|---|---|
| `.xlsx` | Importazione nel formato nativo di Fogli Google; i file locali idonei possono essere sostituiti da un collegamento | VBA e macro non supportati; l'importazione nativa non garantisce l'equivalenza visiva o funzionale |
| `.xls` | I file Excel binari vengono convertiti localmente in XLSX; alcune esportazioni HTML con estensione `.xls` vengono lette come tabelle | Alcune formule, valori e funzionalità avanzate possono cambiare; un'importazione riuscita può comportare la sostituzione dell'originale; usa il backup per recuperare i byte originali; VBA e macro non vengono conservati |
| `.ods` | I pacchetti OpenDocument autentici vengono verificati e importati usando i byte ODS originali; le celle vuote sparse in coda vengono gestite senza espanderle in memoria | Formule complesse, date, stili e celle unite possono cambiare anche dopo una sostituzione riuscita; i file non validi o HTML rinominati in `.ods` vengono rifiutati; la convalida end-to-end con Google reale rimane in sospeso |
| `.csv` | Parser rigoroso v4 con virgola, punto e virgola, TAB, barra verticale, indicazione `sep=` nella prima riga, testo a colonna singola o senza intestazione e valori letterali delle celle | L'ambiguità effettiva richiede una scelta contestuale con anteprima; virgolette non sicure o numero irregolare di colonne vengono rifiutati; per la sostituzione i valori esportati da remoto devono coincidere |
| `.tsv` | Importazione testuale con campi tra virgolette o su più righe e interpretazione versionata | Un TSV a colonna singola può essere valido; differenze confermate nei valori bloccano la sostituzione; le sessioni remote precedenti conservano il loro parser e i dati di caricamento |

Il limite del file in ingresso rimane **20 MiB** (anche i dati normalizzati da caricare devono rispettarlo). Per le **nuove importazioni CSV/TSV v4** i limiti sono **100.000 righe logiche, 2.000.000 di celle e 1.000 colonne**; v1/v2 mantengono limiti inferiori, mentre v3 e v4 condividono gli attuali limiti di righe e celle, conservando le rispettive regole di interpretazione e dei dati di caricamento. Gli altri formati mantengono, ove applicabile, i limiti di **50.000 righe / 500.000 celle**. Il limite di testo per campo è di **32.767 caratteri**. Solo per la verifica dei formati testuali si applicano limiti XML e del pacchetto più elevati (128 MiB per XML di ciascun foglio; 160 MiB per il pacchetto espanso), non per XLS/ODS/XLSX in generale. Un'importazione riuscita **non** garantisce la completa fedeltà visiva o funzionale. Consulta [formati e limitazioni](../../FORMATS_AND_LIMITS.md).

## Comportamento attuale di importazione, recupero e interfaccia

**Importazione di testo (0.9.36–0.9.41):** CSV/TSV supporta virgola, punto e virgola, TAB, barra verticale, gestione precisa delle virgolette e dei campi multilinea, input a colonna singola o senza intestazione, indicazione facoltativa `sep=` nella prima riga, scelta contestuale con anteprima di tre righe per separatori realmente ambigui e ripiego limitato su Windows-1252. L'interpretazione e i dati di caricamento sono versionati per operazione; **le importazioni remote esistenti non vengono mai reinterpretate silenziosamente**. Le nuove importazioni CSV/TSV possono contenere fino a **100.000 righe logiche e 2.000.000 di celle**, nel rispetto dei limiti di dimensione dell'input, del caricamento e degli altri vincoli. **Per CSV/TSV, la mancata corrispondenza dei valori esportati da Google blocca la sostituzione**; le differenze di fedeltà nei file XLS/ODS complessi rimangono avvisi secondo la politica separata della versione 0.9.33.

**Riparazione esplicita (0.9.36):** Da **Backup → Altre azioni → Reimporta in un nuovo documento**, seleziona l'interpretazione di un CSV/TSV precedentemente letto in modo errato. L'applicazione legge il backup originale verificato e crea un documento **separato** di Fogli Google. Il documento precedente, il suo collegamento e l'operazione originale rimangono intatti. La riparazione richiede la disponibilità del backup originale.

**Gestione degli errori (0.9.36–0.9.39):** I messaggi di errore rimangono visibili dopo la riduzione a icona e il ripristino della finestra; gli aggiornamenti tardivi di avanzamento non sovrascrivono l'errore definitivo e la diagnostica distingue il tentativo dalla cronologia completa. Una sorgente permanentemente non valida non viene elaborata di nuovo automaticamente. In caso di effettiva ambiguità del separatore, viene evidenziata l'azione **Scegli separatore** e mostrata un'anteprima. Se il completamento del caricamento remoto è incerto, viene verificato tramite il marcatore dell'operazione **esistente**, senza ricrearla alla cieca; un collegamento mancante può essere riparato in sicurezza dal registro delle operazioni senza un nuovo caricamento.

**Politica dei backup (0.9.43):** **La pulizia è esclusivamente manuale.** I backup completati scaduti o eliminabili in base alla quota non vengono rimossi automaticamente; l'applicazione non attende più che altre importazioni liberino capacità. Se un'istantanea supera la quota, l'operazione fallisce rapidamente, preserva il file originale e indirizza l'utente a **Backup** per liberare spazio idoneo. L'azione **Pulisci scaduti** utilizza il periodo di conservazione configurato; la selezione e l'eliminazione dei backup completati richiedono un'azione esplicita dell'utente. I backup in sospeso o non verificati rimangono protetti. I valori di conservazione e quota vengono salvati automaticamente; **non esiste un interruttore per la pulizia automatica**. File sorgente distinti possono ancora essere importati in parallelo (nessuna coda globale né limite al numero di file).

**Affidabilità e memoria (0.9.43):** Il caricamento delle istantanee usa un unico buffer di dimensione esatta anziché due copie complete in memoria. Le conferme remote registrano soltanto il codice di stato HTTP numerico; una creazione incerta viene ricontrollata tramite il marcatore dell'operazione esistente **senza creare un altro documento o un'altra sessione**. Le cartelle esistenti dell'account Google vengono convalidate senza richieste GET ridondanti. In caso di memoria insufficiente si evitano procedure diagnostiche costose e si offre l'opzione **Chiudi**. La finestra principale ha dimensioni fisse, può essere ridotta a icona ma non ingrandita né ridimensionata. L'area client iniziale di 1.0.0 misura **540 × 190 px**, prima degli adattamenti al DPI e all'altezza in base alla lingua.

**Icona uniforme (0.9.37):** L'applicazione, il programma di installazione, le finestre native, le associazioni dei file e i collegamenti `.url` usano la stessa icona di foglio di calcolo fornita. I loghi Zagotools esistenti e i riconoscimenti MIT del progetto originale rimangono invariati.

## Miglioramenti funzionali ereditati da 0.9.44–0.9.48

**Operazioni in sospeso (0.9.44):** I backup incompleti rimangono visibili come **in sospeso**. In una **successiva apertura indipendente**, se l'operazione precedente è stata ripresa o riconciliata in sicurezza e l'assenza del relativo documento Google è confermata, può iniziare una nuova importazione conservando il backup precedente, l'associazione remota e la cronologia. Ciò non avviene in caso di apertura simultanea, controlli remoti ambigui o falliti, oppure un nuovo tentativo nella stessa apertura. Lo stato in sospeso non dimostra che i byte originali possano essere eliminati.

**Interfaccia Windows riprogettata (0.9.45–0.9.47):** Intestazioni visive coerenti, allineamento dei controlli, impostazioni, opzioni avanzate, procedura guidata di primo utilizzo, Informazioni/Licenze e schede di backup. La barra laterale di recupero contiene sezioni indipendenti, inizialmente compresse: **Impostazioni**, **Spazio utilizzato** e **Suggerimento**. Le caselle di controllo riflettono le righe effettivamente selezionate; gli indicatori di archiviazione mostrano dati reali e non modificano la politica delle quote. Il perfezionamento dei testi in 0.9.47 utilizza **85 stringhe nelle 51 lingue esistenti** da un CSV approvato; nessuna lingua è stata aggiunta o rimossa. La procedura guidata di primo utilizzo rimane articolata in tre passaggi.

**Regolazioni finali dell'interfaccia (0.9.48):** Dimensioni del selettore della lingua del programma di installazione e pannello laterale con il marchio, larghezza della barra laterale dei backup e limiti dell'indicatore di spazio, testo del *corpo* più piccolo (titoli invariati), allineamento verticale dei pulsanti e ritorno a capo degli errori localizzati. **Seleziona tutto / Deseleziona tutto** utilizzano gruppi di 32 elementi nell'interfaccia nativa con un indicatore rotante temporaneo, senza modificare i criteri di eliminazione. È stato rimosso un controllo di selezione ridondante nell'intestazione, mantenendo le caselle di ogni riga. Le ultime rifiniture allineano l'icona della cartella nella schermata principale, regolano il ritorno a capo della freccia in **Altre azioni** e mettono in grassetto i prefissi dei riepiloghi di recupero e dei suggerimenti sui collegamenti. La correzione RTL attuale preserva i margini fisici nella schermata principale e nelle impostazioni con layout speculare; non modifica l'elaborazione dei file.

**Ambito e convalida:** La versione 1.0.0 pubblicata si basa su 0.9.48, compresa la [correzione RTL approvata](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) e la [distribuzione protetta #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) hanno avuto esito positivo sul commit della versione (secondo tentativo della build protetta). Il registro della versione riporta 407 test superati e 1 non eseguito; la CI offline e l'accettazione documentata dal manutentore non dimostrano tutti gli scenari reali di conversione e recupero con Google. Consulta lo [stato della versione](../../RELEASE_STATUS.md).

## Installazione e primo utilizzo

1. Scarica `ZagoSheetsWin-Setup-win-x64.exe` dalla [versione ufficiale 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), insieme a `SHA256SUMS.txt` e `build-info.json`. Verifica lo SHA-256 pubblicato e i metadati della build. La build protetta ufficiale è [l'esecuzione 40164076287, tentativo 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). Il programma di installazione **non è firmato con Authenticode**; può apparire un avviso di editore sconosciuto o relativo alla reputazione. Il checksum verifica la corrispondenza dei byte con il riferimento pubblicato, non l'identità dell'editore né l'assenza di malware. Non disattivare le funzionalità di sicurezza di Windows; indaga separatamente sui rilevamenti espliciti di malware.
2. Esegui `ZagoSheetsWin-Setup-win-x64.exe` su Windows 11 x64. L'installazione è per utente; non richiede la modifica manuale delle associazioni predefinite di Windows.
3. Completa la procedura guidata di primo utilizzo di tre pagine, inclusa l'autorizzazione Google tramite browser. Non è necessario creare un progetto Google Cloud per le normali build di distribuzione con la configurazione OAuth desktop inclusa.
4. In **Impostazioni di Windows → App → App predefinite**, scegli ZagoSheetsWin per le estensioni supportate che desideri aprire con doppio clic. L'applicazione si registra come opzione ma non modifica silenziosamente le impostazioni predefinite.
5. Inizia con un foglio di calcolo di prova non importante e verifica il documento di Fogli Google risultante, il collegamento locale, il backup e il ripristino.

L'applicazione dispone di un tutorial nativo di quattro pagine, distinto dalla procedura guidata di primo utilizzo di tre pagine. Il pulsante **Guida** nella schermata principale apre un URL Zagotools specifico per la lingua; **la disponibilità di tale pagina web non è stata verificata**. Per istruzioni affidabili, usa le guide versionate su GitHub. L'aspetto predefinito è il **tema chiaro**; è possibile selezionare il tema scuro.

Per le procedure attuali consulta la [guida utente](../../USER_GUIDE.md) e la [risoluzione dei problemi](../../TROUBLESHOOTING.md). **Non seguire `SETUP.md` per installare questa applicazione:** quel file documenta il precedente strumento PowerShell del progetto originale.

## Backup e recupero

Prima della sostituzione viene conservata un'istantanea dei byte originali, anche per conversioni di fedeltà incerta. La politica predefinita prevede **30 giorni di conservazione** e una **quota di archiviazione di 200 MB**, configurabile fino a **1.000 MB (1 GB)**. **In 1.0.0 non viene eseguita alcuna pulizia automatica** (politica introdotta in 0.9.43): l'utente deve selezionare esplicitamente i backup da eliminare o eseguire **Pulisci scaduti**. La soglia di età determina l'idoneità a tale azione manuale, non un'eliminazione programmata. Non esistono un servizio in background o un interruttore di rotazione automatica per quota. Le impostazioni di conservazione e quota **vengono salvate automaticamente**. Una quota piena **blocca una nuova istantanea senza eliminare backup completati né modificare l'originale**, fornendo indicazioni per la pulizia manuale. L'elenco contiene le colonne ordinabili **File, Data, Dimensione, Stato** e una colonna stretta di caselle di controllo. **La casella di ciascuna riga riflette la selezione nativa** (inclusi Ctrl/Maiusc); le azioni in blocco utilizzano le righe effettivamente selezionate. **Seleziona tutto** e **Deseleziona tutto** operano in piccoli gruppi sul thread dell'interfaccia, con un indicatore rotante temporaneo, senza modificare l'idoneità dei backup. L'eliminazione dei backup selezionati richiede conferma, con protezioni più rigorose per le operazioni in sospeso. Dopo una sostituzione riuscita, l'applicazione mostra una conferma locale con un pulsante **Backup** e un'opzione persistente **Non mostrare più** (una sola conferma alla volta).

Da **Backup/Recupero**, gli utenti possono ripristinare in una nuova destinazione locale, proseguire un'operazione esistente come copia, completare una sostituzione idonea ed esportare dati diagnostici filtrati per la privacy. Non eliminare `%LOCALAPPDATA%\SheetsWindows` per risolvere problemi: contiene lo stato di recupero. Il programma di disinstallazione conserva intenzionalmente lo stato locale e i documenti Google.

## Google, sicurezza e privacy

L'applicazione utilizza un flusso OAuth desktop con PKCE e l'ambito Google Drive `https://www.googleapis.com/auth/drive.file`. I token degli utenti sono protetti localmente tramite Windows DPAPI. Il contenuto dei fogli di calcolo viene inviato direttamente alle API di Google, senza transitare da un server Zagotools. I file diagnostici non includono contenuti delle celle, token OAuth o identificativi dell'account Google. Il **nome del file** diagnostico suggerito può includere il nome base locale sanificato: controlla i nomi prima di condividerli.

Il codice sorgente è disponibile con **licenza MIT**, preservando il copyright e l'attribuzione a Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google). Le librerie di terze parti possono avere condizioni di licenza separate; consulta [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) e le [note sulle terze parti](../../../third-party/NOTICE.md).

Privacy e condizioni: [Privacy](https://zagotools.top/legal.html#privacidade), [Condizioni](https://zagotools.top/legal.html#termos), [Licenze](https://zagotools.top/legal.html#licencas). Nell'applicazione è integrato un URL di guida web, ma **la sua disponibilità pubblica non è stata verificata qui**; per ora utilizza l'[indice della documentazione](../../README.md) versionato.

## Preferenze attuali dell'interfaccia

Le opzioni avanzate includono la configurazione del client Google, le impostazioni di cartella e sincronizzazione, il consenso alla sostituzione e la preferenza specifica per la sostituzione dei file XLS. **La sezione globale delle impostazioni Formati e testo è stata rimossa in 0.9.32**; tutti e cinque i formati rimangono supportati. Le preferenze testuali esistenti restano disponibili per le operazioni precedenti, mentre **il nuovo selettore del testo per singola importazione introdotto in 0.9.36** appare quando l'ambiguità dell'input richiede una decisione o durante una riparazione esplicita. Non ripristina la sezione globale rimossa.

## Lingue e accessibilità

L'applicazione Windows e il programma di installazione offrono **51 opzioni linguistiche**, secondo l'ordine canonico T51 in `i18n/locales.json`. Le lingue selezionate vengono conservate; la selezione automatica segue le preferenze di Windows. L'interfaccia supporta il layout da destra a sinistra per le lingue pertinenti, i caratteri sostitutivi di Windows, i controlli nativi e i temi chiaro/scuro. I pacchetti di localizzazione e le verifiche automatiche non certificano la qualità editoriale di ogni traduzione.

## Documentazione e sviluppo del progetto

- [Indice della documentazione: attuale e storica](../../README.md)
- [Guida utente](../../USER_GUIDE.md)
- [Architettura attuale](../../ARCHITECTURE_CURRENT.md)
- [Versione ufficiale 1.0 e registro di accettazione](../../RELEASE_1_0.md)
- [Stato attuale di 1.0.0, pubblicazione ed evidenze CI](../../RELEASE_STATUS.md)
- [Revisione dell'importazione alpha 0.9.36 e ambito dei test verificato](../../IMPORT_REVIEW_0936.md)
- [Implementazione 0.9.44–0.9.48 e accettazione dell'interfaccia](../../implementation/final-ui-20261024.md), [mappatura delle traduzioni 0.9.47](../../implementation/refinement-20261024.md), [regressione backend 0.9.43](../../REGRESSION_0943.md) e [preparazione alla versione stabile](../../PRE_RELEASE_CHECKLIST.md)
- [Formati e limiti](../../FORMATS_AND_LIMITS.md)
- [Risoluzione dei problemi](../../TROUBLESHOOTING.md)
- [Lista di controllo per la versione stabile](../../PRE_RELEASE_CHECKLIST.md)
- [Registro delle modifiche (versione stabile e tappe storiche dello sviluppo)](../../../CHANGELOG.md)
- [Contribuire](../../../CONTRIBUTING.md)
- [Registri storici dello sviluppo](../../HISTORY.md)

## Relazione con Open in Google

Basato su / derivato da **[Open in Google](https://github.com/SwatiK425/open-in-google)** di **Swati K (SwatiK425)**. Il riferimento verificato del progetto originale è `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin è un'evoluzione indipendente con un'applicazione Windows nativa in C#/.NET, un registro di recupero, un programma di installazione e integrazione con Fogli Google. Il progetto originale rimane indipendente e non viene presentato come sostenitore di questo fork.

---

**ZagoSheetsWin — Zagotools.** Piccoli software per problemi reali.
