# ZagoSheetsWin

<details>
<summary>🌐 Dokumentationssprachen · Sprache wählen</summary>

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
- **DE - Deutsch / German (de)** — aktuelle Seite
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

**Lokale Tabellenkalkulationsdateien unter Windows in Google Tabellen öffnen.** ZagoSheetsWin ist eine kostenlose Open-Source-Anwendung für Windows, entwickelt von **Zagotools** und abgeleitet von [Open in Google](https://github.com/SwatiK425/open-in-google).

**Status: stabile Version 1.0.0 — [auf GitHub Releases veröffentlicht](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** Die veröffentlichte Anwendung behält das funktionale Verhalten der endgültigen Basisversion 0.9.48 bei. Der Release-Tag verweist auf den Commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. Das [Release-Protokoll](../../RELEASE_1_0.md) und die [aktuelle technische Dokumentation](../../README.md) beschreiben die veröffentlichte Version.

> Diese deutsche README ist mit der englischen und brasilianisch-portugiesischen Dokumentation der Version 1.0.0 abgestimmt. Andere Sprachfassungen können noch historische Angaben enthalten; beachten Sie den Versionshinweis der jeweiligen Seite. Die Verfügbarkeit von 51 Oberflächensprachen bedeutet nicht, dass alle Übersetzungen redaktionell von Muttersprachlern geprüft wurden.

## Funktionsweise

Nachdem ein Google-Konto autorisiert und ein unterstützter Dateityp in Windows zugeordnet wurde, öffnen Sie eine Tabellenkalkulation über die Anwendung oder per Doppelklick:

1. ZagoSheetsWin überprüft die lokale Datei und erstellt eine wiederherstellbare Sicherung.
2. Die Anwendung importiert und konvertiert die Datei über die offizielle Google Drive API in ein natives Google-Tabellen-Dokument.
3. Wenn das Ersetzen zulässig und überprüft ist, erstellt die Anwendung eine Internetverknüpfung `.url` **im ursprünglichen Ordner** und entfernt die Originaldatei von dort. Die wiederherstellbare Sicherung verbleibt im privaten lokalen Speicher der Anwendung.
4. Der Browser öffnet das Google-Tabellen-Dokument. Beim späteren Öffnen derselben Verknüpfung gelangen Sie ohne erneuten Upload direkt zum entfernten Dokument.

Das Ersetzen hängt von den **Benutzereinstellungen und Sicherheitsprüfungen** ab. Bei **CSV/TSV** **verhindern Abweichungen der von Google exportierten Zellwerte das Ersetzen**. Bei **XLS/ODS und anderen unterstützten Nichttextformaten** ist die vollständige Übereinstimmung mit der ursprünglichen Tabelle nicht gewährleistet: Wenn die erforderlichen Integritätsprüfungen und Prüfungen des entfernten Dokuments erfolgreich sind, können komplexe Formeln, Werte oder Funktionen ohne nachweisbare Gleichwertigkeit konvertiert werden; das Original kann trotzdem durch eine Verknüpfung ersetzt werden. Über die **überprüfte lokale Sicherung** lassen sich die ursprünglichen Bytes wiederherstellen. **Prüfen Sie das Ergebnis in Google Tabellen**, insbesondere bei XLS oder ODS. Wählen Sie vor dem Öffnen **Als Kopie importieren**, wenn das Original am bisherigen Speicherort bleiben soll. Schutzmaßnahmen für Synchronisierung und Netzwerk oder schwerwiegende Validierungsfehler können das Original weiterhin erhalten oder den Vorgang blockieren. Das Windows-Attribut **Schreibgeschützt** kann das Entfernen verhindern: Die Anwendung meldet den Fehler und erhält die Quelldatei sowie die vorhandene Sicherung.

Es gibt **keine bidirektionale Synchronisierung**: Spätere Onlineänderungen werden nicht in die ursprüngliche Excel-/ODS-/CSV-/TSV-Datei oder deren ursprüngliche Sicherung zurückgeschrieben. ZagoSheetsWin überschreibt bei Änderungen an der lokalen Datei kein entferntes Google-Tabellen-Dokument stillschweigend.

## Unterstützte Tabellenkalkulationsformate

| Eingabe | Aktuelles Verhalten | Wichtige Einschränkungen |
|---|---|---|
| `.xlsx` | Nativer Import in Google Tabellen; geeignete lokale Dateien können durch eine Verknüpfung ersetzt werden | VBA/Makros werden nicht unterstützt; der native Import garantiert keine visuelle oder funktionale Gleichwertigkeit |
| `.xls` | Binäre Excel-Dateien werden lokal in XLSX konvertiert; einige HTML-Exporte mit der Endung `.xls` werden als Tabellen gelesen | Formeln, Werte und erweiterte Funktionen können sich ändern; auch ein erfolgreicher Import kann das Original ersetzen; die Sicherung ermöglicht die Wiederherstellung der ursprünglichen Bytes; VBA/Makros bleiben nicht erhalten |
| `.ods` | Echte OpenDocument-Pakete werden überprüft und mit den ursprünglichen ODS-Bytes importiert; leere, wiederholte Zellen am Ende werden ohne Expansion im Arbeitsspeicher verarbeitet | Komplexe Formeln, Datumsangaben, Stile und Zellverbindungen können sich trotz erfolgreichen Ersetzens ändern; ungültige Dateien oder in `.ods` umbenannte HTML-Dateien werden abgelehnt; die Ende-zu-Ende-Validierung mit Google steht noch aus |
| `.csv` | Strikter Parser v4 mit Komma, Semikolon, TAB, senkrechtem Strich, `sep=`-Hinweis in der ersten Zeile, einspaltigem Text oder Text ohne Kopfzeile und wörtlichen Zellwerten | Tatsächliche Mehrdeutigkeit löst eine kontextbezogene Auswahl mit Vorschau aus; unsichere Anführungszeichen oder unregelmäßige Spaltenzahlen werden abgelehnt; zum Ersetzen müssen die entfernt exportierten Werte übereinstimmen |
| `.tsv` | Textimport mit Feldern in Anführungszeichen oder mehrzeiligen Feldern und versionierter Interpretation | Einspaltige TSV-Dateien können gültig sein; bestätigte Wertabweichungen blockieren das Ersetzen; ältere entfernte Sitzungen behalten ihren Parser und ihre Upload-Nutzdaten |

Die Eingabegröße bleibt auf **20 MiB** begrenzt (auch die normalisierten Upload-Daten müssen in diese Grenze passen). Für **neue CSV/TSV-Importe mit v4** gelten **100.000 logische Zeilen, 2.000.000 Zellen und 1.000 Spalten**; v1/v2 behalten kleinere Grenzen, während v3 und v4 dieselben aktuellen Zeilen- und Zellgrenzen nutzen und ihre jeweiligen Interpretations- und Nutzdatenregeln beibehalten. Andere Formate bleiben gegebenenfalls auf **50.000 Zeilen / 500.000 Zellen** begrenzt. Textfelder sind auf **32.767 Zeichen** begrenzt. Nur für die Textprüfung gelten höhere XML-/Paketgrenzen (128 MiB pro Arbeitsblatt-XML; 160 MiB für das entpackte Paket), nicht generell für XLS/ODS/XLSX. Ein erfolgreicher Import bedeutet **keine** vollständige visuelle oder funktionale Gleichwertigkeit. Siehe [Formate und Einschränkungen](../../FORMATS_AND_LIMITS.md).

## Aktuelles Import-, Wiederherstellungs- und Oberflächenverhalten

**Textimport (0.9.36–0.9.41):** CSV/TSV unterstützt Komma, Semikolon, TAB und senkrechten Strich, die präzise Verarbeitung von Anführungszeichen und mehrzeiligen Feldern, einspaltige Eingaben oder Eingaben ohne Kopfzeile, einen optionalen `sep=`-Hinweis in der ersten Zeile, eine kontextbezogene Auswahl mit dreizeiliger Vorschau bei tatsächlicher Mehrdeutigkeit sowie einen begrenzten Rückgriff auf Windows-1252. Interpretation und Upload-Nutzdaten werden pro Vorgang versioniert; **bestehende entfernte Importe werden niemals stillschweigend neu interpretiert**. Neue CSV/TSV-Importe können bis zu **100.000 logische Zeilen und 2.000.000 Zellen** enthalten, vorbehaltlich der Eingabe-, Nutzdaten- und sonstigen Grenzen. **Bei CSV/TSV blockieren abweichende Google-Exportwerte das Ersetzen**; Abweichungen bei komplexen XLS/ODS-Dateien bleiben nach der separaten Regelung von 0.9.33 Warnungen.

**Explizite Reparatur (0.9.36):** Wählen Sie unter **Sicherungen → Weitere Aktionen → In ein neues Dokument erneut importieren** die Interpretation einer zuvor falsch gelesenen CSV/TSV-Datei. Die Anwendung liest die überprüfte Originalsicherung und erstellt ein **separates** Google-Tabellen-Dokument. Das alte Dokument, seine Verknüpfung und der ursprüngliche Vorgang bleiben unverändert. Die Originalsicherung muss verfügbar sein.

**Fehlerbehandlung (0.9.36–0.9.39):** Fehlermeldungen bleiben nach dem Minimieren und Wiederherstellen sichtbar; verspätete Fortschrittsmeldungen überschreiben keinen endgültigen Fehler, und die Diagnose unterscheidet den Versuch vom vollständigen Verlauf. Eine dauerhaft ungültige Quelldatei wird nicht automatisch erneut verarbeitet. Bei tatsächlicher Mehrdeutigkeit des Trennzeichens erscheinen die hervorgehobene Aktion **Trennzeichen auswählen** und eine Vorschau. Ein ungewisser Abschluss eines entfernten Uploads wird anhand der Markierung des **bestehenden** Vorgangs abgeglichen, statt ihn blind neu zu erstellen; eine fehlende Verknüpfung kann anhand des Vorgangsprotokolls ohne erneuten Upload sicher repariert werden.

**Sicherungsrichtlinie (0.9.43):** **Die Bereinigung erfolgt ausschließlich manuell.** Weder abgelaufene noch aufgrund der Speicherquote löschbare abgeschlossene Sicherungen werden automatisch entfernt; die Anwendung wartet auch nicht mehr darauf, dass andere Importe Speicher freigeben. Würde ein Snapshot die Quote überschreiten, schlägt der Vorgang unverzüglich fehl, das Original bleibt erhalten und der Benutzer wird zu **Sicherungen** geleitet, um geeigneten Speicher freizugeben. **Abgelaufene Sicherungen bereinigen** verwendet die eingestellte Aufbewahrungsdauer; das Auswählen und Löschen abgeschlossener Sicherungen erfordert eine ausdrückliche Benutzeraktion. Ausstehende oder nicht überprüfte Sicherungen bleiben geschützt. Aufbewahrungsdauer und Quote werden automatisch gespeichert; **es gibt keinen Schalter für automatische Bereinigung**. Verschiedene Quelldateien können weiterhin parallel importiert werden (keine globale Warteschlange oder Begrenzung der Dateianzahl).

**Zuverlässigkeit und Speicher (0.9.43):** Snapshot-Uploads verwenden einen einzigen Puffer exakter Größe statt zweier vollständiger Kopien im Arbeitsspeicher. Entfernte Bestätigungen protokollieren nur den numerischen HTTP-Status; ungewisse Erstellungsvorgänge werden anhand der bestehenden Vorgangsmarkierung erneut geprüft, **ohne ein weiteres Dokument oder eine neue Sitzung zu erstellen**. Bestehende Google-Kontoordner werden ohne redundante GET-Anfragen validiert. Bei Speichermangel vermeidet die Anwendung aufwendige Diagnosen und bietet **Schließen** an. Das Hauptfenster hat eine feste Größe, kann minimiert, aber weder maximiert noch in der Größe verändert werden. Die anfängliche Clientfläche in 1.0.0 beträgt **540 × 190 px**, vor DPI- und sprachbedingten Höhenanpassungen.

**Einheitliches Symbol (0.9.37):** Anwendung, Installationsprogramm, native Fenster, Dateizuordnungen und `.url`-Verknüpfungen verwenden das bereitgestellte Tabellenkalkulationssymbol. Bestehende Zagotools-Logos und die MIT-Urheberhinweise des Ursprungsprojekts bleiben unverändert.

## Funktionale Verbesserungen aus 0.9.44–0.9.48

**Ausstehende Vorgänge (0.9.44):** Unvollständige Sicherungen bleiben als **ausstehend** sichtbar. Bei einem **späteren unabhängigen Öffnen** kann ein neuer Import beginnen, wenn ein früherer Vorgang sicher fortgesetzt oder abgeglichen wurde und das zugehörige Google-Dokument nachweislich fehlt. Die frühere Sicherung, entfernte Zuordnung und der Verlauf bleiben erhalten. Dies gilt nicht beim gleichzeitigen Öffnen, bei unklaren oder fehlgeschlagenen entfernten Prüfungen oder bei einem erneuten Versuch innerhalb desselben Öffnungsvorgangs. Der Status „ausstehend“ beweist nicht, dass die ursprünglichen Bytes verworfen werden dürfen.

**Neu gestaltete Windows-Oberfläche (0.9.45–0.9.47):** Einheitliche visuelle Überschriften, ausgerichtete Steuerelemente, Einstellungen, erweiterte Optionen, Ersteinrichtungsassistent, Info/Lizenzen und Sicherungskarten. Die Seitenleiste für die Wiederherstellung enthält die unabhängigen, zunächst eingeklappten Bereiche **Einstellungen**, **Belegter Speicher** und **Tipp**. Kontrollkästchen spiegeln die tatsächlich ausgewählten Zeilen wider; Speicherkennzahlen zeigen reale Daten und ändern die Quotenrichtlinie nicht. Die Textverbesserungen in 0.9.47 verwenden **85 Zeichenfolgen in den bestehenden 51 Sprachen** aus einer freigegebenen CSV-Datei; keine Sprache wurde hinzugefügt oder entfernt. Der Ersteinrichtungsassistent behält drei Schritte.

**Letzte Oberflächenanpassungen (0.9.48):** Abmessungen der Sprachauswahl des Installationsprogramms und Seitenleiste mit Markenauftritt, Breite der Sicherungsseitenleiste und Grenzen der Speicheranzeige, kleinerer *Fließtext* (Überschriften unverändert), vertikal ausgerichtete Schaltflächen und Zeilenumbruch lokalisierter Fehler. **Alle auswählen / Auswahl aufheben** nutzen native UI-Pakete mit je 32 Elementen und einer vorübergehenden Ladeanzeige, ohne die Löschberechtigung zu ändern. Ein redundantes Auswahlfeld in der Kopfzeile wurde entfernt; die Kontrollkästchen der einzelnen Zeilen bleiben erhalten. Die letzte optische Überarbeitung richtet das Ordnersymbol im Hauptfenster aus, verbessert den Umbruch des Pfeils unter **Weitere Aktionen** und hebt die Präfixe der Wiederherstellungszusammenfassungen und Verknüpfungstipps fett hervor. Der aktuelle RTL-Hotfix erhält die physischen Innenabstände in gespiegelten Hauptfenster-/Einstellungslayouts; die Dateiverarbeitung bleibt unverändert.

**Umfang und Validierung:** Die veröffentlichte Version 1.0.0 basiert auf 0.9.48 einschließlich des [freigegebenen RTL-Hotfixes](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) und [geschützte Distribution #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) waren auf dem Release-Commit erfolgreich (zweiter Versuch des geschützten Builds). Das Release-Protokoll nennt 407 erfolgreiche Tests und 1 nicht ausgeführten Test; Offline-CI und die dokumentierte Abnahme durch den Maintainer belegen nicht jedes reale Google-Konvertierungs- oder Wiederherstellungsszenario. Siehe [Release-Status](../../RELEASE_STATUS.md).

## Installation und erste Verwendung

1. Laden Sie `ZagoSheetsWin-Setup-win-x64.exe` vom [offiziellen Release 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0) zusammen mit `SHA256SUMS.txt` und `build-info.json` herunter. Überprüfen Sie den veröffentlichten SHA-256-Wert und die Build-Metadaten. Der offizielle geschützte Build ist [Lauf 40164076287, Versuch 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). Das Installationsprogramm ist **nicht Authenticode-signiert**; Warnungen zu einem unbekannten Herausgeber oder dessen Reputation sind möglich. Eine Prüfsumme bestätigt die Bytes im Vergleich zur veröffentlichten Referenz, nicht die Identität des Herausgebers oder die Abwesenheit von Schadsoftware. Deaktivieren Sie keine Windows-Sicherheitsfunktionen; untersuchen Sie konkrete Schadsoftwaremeldungen separat.
2. Führen Sie `ZagoSheetsWin-Setup-win-x64.exe` unter Windows 11 x64 aus. Die Installation erfolgt pro Benutzer; die Windows-Standardzuordnungen müssen nicht manuell bearbeitet werden.
3. Schließen Sie den dreiseitigen Ersteinrichtungsassistenten einschließlich der Google-Autorisierung im Browser ab. Für normale Distributionsbuilds mit integrierter Desktop-OAuth-Konfiguration benötigen Sie kein eigenes Google-Cloud-Projekt.
4. Wählen Sie unter **Windows-Einstellungen → Apps → Standard-Apps** ZagoSheetsWin für die unterstützten Dateiendungen aus, die Sie per Doppelklick öffnen möchten. Die Anwendung registriert sich als Option, ändert Ihre Standardzuordnungen aber nicht stillschweigend.
5. Beginnen Sie mit einer entbehrlichen Testtabelle und überprüfen Sie das resultierende Sheets-Dokument, die lokale Verknüpfung, die Sicherung und die Wiederherstellung.

Die Anwendung enthält ein natives vierseitiges Tutorial, getrennt vom dreiseitigen Ersteinrichtungsassistenten. Die Schaltfläche **Hilfe** im Hauptfenster öffnet eine sprachspezifische URL auf Zagotools; **die Verfügbarkeit dieser Webseite wurde nicht überprüft**. Verwenden Sie für verlässliche Anleitungen die versionierten GitHub-Handbücher. Standardmäßig wird das **helle Design** verwendet; ein dunkles Design kann ausgewählt werden.

Aktuelle Anleitungen finden Sie im [Benutzerhandbuch](../../USER_GUIDE.md) und in der [Fehlerbehebung](../../TROUBLESHOOTING.md). **Verwenden Sie `SETUP.md` nicht zur Installation dieser Anwendung:** Diese Datei dokumentiert das ältere PowerShell-Werkzeug des Ursprungsprojekts.

## Sicherungen und Wiederherstellung

Vor dem Ersetzen wird ein Snapshot der ursprünglichen Bytes aufbewahrt, auch bei Konvertierungen mit ungewisser Übereinstimmung. Die Standardeinstellungen sind **30 Tage Aufbewahrung** und **200 MB Speicherquote**, konfigurierbar bis **1.000 MB (1 GB)**. **In 1.0.0 erfolgt keine automatische Bereinigung** (Regelung seit 0.9.43): Benutzer müssen zu löschende Sicherungen ausdrücklich auswählen oder **Abgelaufene Sicherungen bereinigen** ausführen. Die Altersgrenze bestimmt die Zulässigkeit dieser manuellen Aktion, nicht einen geplanten Löschvorgang. Es gibt keinen Hintergrunddienst oder Schalter für automatische Rotation nach Quote. Aufbewahrungsdauer und Quote **werden automatisch gespeichert**. Eine volle Quote **blockiert einen neuen Snapshot, ohne abgeschlossene Sicherungen zu löschen oder das Original zu verändern**, und bietet Hinweise zur manuellen Bereinigung. Die Liste enthält die sortierbaren Spalten **Datei, Datum, Größe, Status** und eine schmale Kontrollkästchenspalte. **Das Kontrollkästchen jeder Zeile spiegelt die native Auswahl wider** (einschließlich Strg/Umschalt); Sammelaktionen verwenden die tatsächlich ausgewählten Zeilen. **Alle auswählen** und **Auswahl aufheben** werden in kurzen Paketen im UI-Thread mit einer vorübergehenden Ladeanzeige ausgeführt; die Löschberechtigung bleibt unverändert. Das Löschen ausgewählter Sicherungen erfordert eine Bestätigung, mit verstärktem Schutz für ausstehende Vorgänge. Nach erfolgreichem Ersetzen zeigt die Anwendung eine lokale Bestätigung mit der Schaltfläche **Sicherungen** und der dauerhaft gespeicherten Option **Nicht mehr anzeigen** (jeweils nur eine Bestätigung).

Unter **Sicherungen/Wiederherstellung** können Benutzer an einem neuen lokalen Ziel wiederherstellen, einen bestehenden Vorgang als Kopie fortsetzen, ein zulässiges Ersetzen abschließen und datenschutzgefilterte Diagnosen exportieren. Löschen Sie zur Fehlerbehebung nicht `%LOCALAPPDATA%\SheetsWindows`: Dort ist der Wiederherstellungszustand gespeichert. Das Deinstallationsprogramm erhält bewusst den lokalen Zustand und die Google-Dokumente.

## Google, Sicherheit und Datenschutz

Die Anwendung verwendet Desktop-OAuth mit PKCE und den Google-Drive-Berechtigungsumfang `https://www.googleapis.com/auth/drive.file`. Benutzertoken werden lokal mit Windows DPAPI geschützt. Tabelleninhalte gelangen direkt zu den Google-APIs, nicht über einen Zagotools-Server. Diagnosedateien enthalten weder Zellinhalte noch OAuth-Token oder Google-Kontoidentifikatoren. Der vorgeschlagene Diagnose-**Dateiname** kann einen bereinigten lokalen Basisdateinamen enthalten; prüfen Sie die Namen vor dem Weitergeben.

Der Quellcode steht unter der **MIT-Lizenz** zur Verfügung; Urheberrecht und Namensnennung von Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google) bleiben erhalten. Bibliotheken von Drittanbietern können eigene Lizenzbedingungen haben; siehe [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) und [Hinweise zu Drittanbietern](../../../third-party/NOTICE.md).

Datenschutz und Nutzungsbedingungen: [Datenschutz](https://zagotools.top/legal.html#privacidade), [Bedingungen](https://zagotools.top/legal.html#termos), [Lizenzen](https://zagotools.top/legal.html#licencas). Eine Webhilfe-URL ist integriert, ihre öffentliche Verfügbarkeit wurde **hier jedoch nicht geprüft**; verwenden Sie vorerst das versionierte [Dokumentationsverzeichnis](../../README.md).

## Aktuelle Oberflächeneinstellungen

Die erweiterten Optionen enthalten die Google-Client-Konfiguration, Ordner-/Synchronisierungseinstellungen und die Zustimmung zum Ersetzen sowie die spezifische XLS-Ersetzungseinstellung. **Der globale Einstellungsbereich Formate und Text wurde in 0.9.32 entfernt**; alle fünf Formate werden weiterhin unterstützt. Vorhandene Texteinstellungen bleiben für ältere Vorgänge verfügbar, während die **neue Textauswahl pro Import aus 0.9.36** bei entscheidungsbedürftiger Mehrdeutigkeit oder bei einer expliziten Reparatur angezeigt wird. Sie stellt den entfernten globalen Einstellungsbereich nicht wieder her.

## Sprachen und Barrierefreiheit

Die Windows-Anwendung und das Installationsprogramm bieten **51 Sprachoptionen** in der kanonischen T51-Reihenfolge aus `i18n/locales.json`. Ausgewählte Sprachen bleiben gespeichert; die automatische Auswahl folgt den Windows-Einstellungen. Die Oberfläche unterstützt Rechts-nach-links-Layouts für entsprechende Sprachen, Windows-Ersatzschriftarten, native Steuerelemente und helle/dunkle Designs. Lokalisierungspakete und automatisierte Prüfungen bescheinigen nicht die redaktionelle Qualität jeder Übersetzung.

## Projektdokumentation und Entwicklung

- [Dokumentationsverzeichnis: aktuell und historisch](../../README.md)
- [Benutzerhandbuch](../../USER_GUIDE.md)
- [Aktuelle Architektur](../../ARCHITECTURE_CURRENT.md)
- [Offizieller Release 1.0 und Abnahmeprotokoll](../../RELEASE_1_0.md)
- [Aktueller Status 1.0.0, Release und CI-Nachweise](../../RELEASE_STATUS.md)
- [Importprüfung Alpha 0.9.36 und verifizierter Testumfang](../../IMPORT_REVIEW_0936.md)
- [Implementierung 0.9.44–0.9.48 und UI-Abnahme](../../implementation/final-ui-20261024.md), [Übersetzungszuordnung 0.9.47](../../implementation/refinement-20261024.md), [Backend-Regression 0.9.43](../../REGRESSION_0943.md) und [Bereitschaft für den stabilen Release](../../PRE_RELEASE_CHECKLIST.md)
- [Formate und Grenzen](../../FORMATS_AND_LIMITS.md)
- [Fehlerbehebung](../../TROUBLESHOOTING.md)
- [Checkliste zur Bereitschaft für den stabilen Release](../../PRE_RELEASE_CHECKLIST.md)
- [Änderungsprotokoll (stabiler Release und historische Entwicklungsmeilensteine)](../../../CHANGELOG.md)
- [Mitwirken](../../../CONTRIBUTING.md)
- [Historische Entwicklungsaufzeichnungen](../../HISTORY.md)

## Beziehung zu Open in Google

Basiert auf / abgeleitet von **[Open in Google](https://github.com/SwatiK425/open-in-google)** von **Swati K (SwatiK425)**. Die geprüfte Referenz des Ursprungsprojekts lautet `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin ist eine eigenständige Weiterentwicklung mit nativer C#/.NET-Windows-Anwendung, Wiederherstellungsprotokoll, Installationsprogramm und Google-Tabellen-Integration. Das Ursprungsprojekt bleibt unabhängig; eine Befürwortung dieses Forks durch das Ursprungsprojekt wird nicht behauptet.

---

**ZagoSheetsWin — Zagotools.** Kleine Software für echte Probleme.
