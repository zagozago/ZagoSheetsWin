# ZagoSheetsWin

<details>
<summary>🌐 Langues de la documentation · Choisir la langue</summary>

- [EN - English](../../../README.md)
- [ZH - 中文 / Chinese (Simplified) (zh)](../zh/README.md)
- [HI - हिन्दी / Hindi (hi)](../hi/README.md)
- [ES - Español / Spanish (es)](../es/README.md)
- [AR - العربية / Arabic (ar)](../ar/README.md)
- **FR - Français / French (fr)** — page actuelle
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

**Ouvrez vos fichiers de tableur locaux dans Google Sheets depuis Windows.** ZagoSheetsWin est une application Windows gratuite et open source, développée par **Zagotools** et dérivée de [Open in Google](https://github.com/SwatiK425/open-in-google).

**État : version stable 1.0.0 — [publiée sur GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** L’application publiée conserve le comportement fonctionnel de la dernière version de référence 0.9.48. Le tag de publication pointe vers le commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. Le [dossier de publication](../../RELEASE_1_0.md) et la [documentation technique actuelle](../../README.md) décrivent la version publiée.

> Ce README français est synchronisé avec la documentation anglaise et portugaise du Brésil de la version 1.0.0. Les pages des autres langues peuvent encore contenir des informations historiques ; consultez l’indication de version de chaque page. La disponibilité de 51 langues dans l’interface ne signifie pas que toutes les traductions ont fait l’objet d’une révision éditoriale par des locuteurs natifs.

## Fonctionnement

Après avoir autorisé un compte Google et associé un type de fichier compatible dans Windows, ouvrez un tableur depuis l’application ou double-cliquez sur le fichier :

1. ZagoSheetsWin valide le fichier local et crée une sauvegarde récupérable.
2. L’application importe et convertit le fichier en document Google Sheets natif via l’API officielle Google Drive.
3. Lorsque le remplacement est autorisé et vérifié, l’application crée un raccourci Internet `.url` **dans le dossier d’origine** et retire le fichier original de ce dossier. La sauvegarde récupérable reste dans le stockage local privé de l’application.
4. Le navigateur ouvre le document Google Sheets. Par la suite, le même raccourci ouvre directement le document distant, sans nouveau téléversement.

Le remplacement dépend des **préférences de l’utilisateur et des contrôles de sécurité**. Pour **CSV/TSV**, les différences entre les valeurs des cellules exportées par Google **bloquent le remplacement**. Pour **XLS/ODS et les autres conversions non textuelles prises en charge**, la fidélité complète du tableur n’est pas garantie : si les contrôles d’intégrité et du document distant requis réussissent, des formules, valeurs ou fonctions complexes dont l’équivalence ne peut être démontrée peuvent être converties et le fichier original peut néanmoins être remplacé par un raccourci. La **sauvegarde locale vérifiée** permet de récupérer les octets d’origine. **Vérifiez le résultat dans Google Sheets**, notamment avec XLS ou ODS. Choisissez **Importer en tant que copie** avant d’ouvrir le fichier si vous souhaitez conserver l’original à son emplacement. Les protections liées à la synchronisation ou au réseau et les échecs critiques de validation peuvent préserver l’original ou bloquer l’opération. Un fichier Windows marqué **en lecture seule** peut ne pas pouvoir être retiré : l’application signale l’erreur et préserve la source et la sauvegarde existante.

Il n’existe **aucune synchronisation bidirectionnelle** : les modifications ultérieures effectuées en ligne ne sont pas répercutées dans le fichier Excel/ODS/CSV/TSV original ni dans sa sauvegarde initiale. ZagoSheetsWin n’écrase pas silencieusement un document Google Sheets distant lorsque le fichier local change.

## Formats de tableur pris en charge

| Entrée | Comportement actuel | Limitations importantes |
|---|---|---|
| `.xlsx` | Importation native dans Sheets ; les fichiers locaux admissibles peuvent être remplacés par un raccourci | VBA et macros non pris en charge ; l’importation native ne garantit pas l’équivalence visuelle ou fonctionnelle |
| `.xls` | Les fichiers Excel binaires sont convertis localement en XLSX ; certains exports HTML nommés `.xls` sont lus comme des tableaux | Certaines formules, valeurs et fonctionnalités avancées peuvent changer ; une importation réussie peut remplacer l’original ; utilisez la sauvegarde pour récupérer les octets d’origine ; VBA et macros ne sont pas conservés |
| `.ods` | Les véritables paquets OpenDocument sont vérifiés et importés avec les octets ODS d’origine ; les cellules vides répétées en fin de feuille sont traitées sans expansion en mémoire | Les formules complexes, dates, styles et fusions peuvent changer malgré un remplacement réussi ; les fichiers invalides ou HTML renommés en `.ods` sont rejetés ; la validation de bout en bout avec Google réel reste à effectuer |
| `.csv` | Analyseur strict v4 : virgule, point-virgule, TAB, barre verticale, indication `sep=` en première ligne, texte à une colonne ou sans en-tête et cellules littérales | Une ambiguïté réelle déclenche un choix contextuel et un aperçu ; les guillemets invalides et les largeurs irrégulières sont rejetés ; les valeurs exportées à distance doivent correspondre pour autoriser le remplacement |
| `.tsv` | Importation de texte avec champs entre guillemets ou multilignes et interprétation versionnée | Un TSV à une seule colonne peut être valide ; les différences de valeurs confirmées bloquent le remplacement ; les anciennes sessions distantes conservent leur analyseur et leurs données de téléversement |

La taille maximale du fichier d’entrée reste **20 MiB** (les données normalisées à téléverser doivent également respecter cette limite). Pour les **nouvelles importations CSV/TSV v4**, les limites sont de **100 000 enregistrements logiques, 2 000 000 de cellules et 1 000 colonnes** ; v1/v2 conservent des limites inférieures, tandis que v3 et v4 partagent les plafonds actuels de lignes et de cellules, tout en conservant leurs règles d’interprétation et de téléversement respectives. Les autres formats restent limités à **50 000 lignes / 500 000 cellules**, le cas échéant. La limite de texte par champ est de **32 767 caractères**. Pour la seule vérification des formats textuels, les plafonds XML et de paquet sont plus élevés (128 MiB par XML de feuille ; 160 MiB pour le paquet décompressé), et non pour les fichiers XLS/ODS/XLSX en général. Une importation réussie ne garantit **pas** une fidélité visuelle ou fonctionnelle complète. Voir [formats et limitations](../../FORMATS_AND_LIMITS.md).

## Comportement actuel de l’importation, de la récupération et de l’interface

**Importation de texte (0.9.36–0.9.41) :** CSV/TSV prend en charge la virgule, le point-virgule, TAB, la barre verticale, le traitement précis des guillemets et des champs multilignes, les entrées à une colonne ou sans en-tête, l’indication facultative `sep=` en première ligne, le choix contextuel avec aperçu de trois lignes en cas d’ambiguïté réelle et le repli contrôlé vers Windows-1252. L’interprétation et les données de téléversement sont versionnées par opération ; **les importations distantes existantes ne sont jamais réinterprétées silencieusement**. Les nouvelles importations CSV/TSV peuvent contenir jusqu’à **100 000 enregistrements logiques et 2 000 000 de cellules**, sous réserve des autres limites, notamment de taille. **Pour CSV/TSV, les divergences de valeurs exportées par Google bloquent le remplacement** ; pour les XLS/ODS complexes, les différences de fidélité restent des avertissements selon la politique distincte de 0.9.33.

**Réparation explicite (0.9.36) :** Dans **Sauvegardes → Autres actions → Réimporter dans un nouveau document**, choisissez l’interprétation d’un CSV/TSV précédemment mal lu. L’application lit la sauvegarde originale vérifiée et crée un document Google Sheets **distinct**. L’ancien document, son raccourci et l’opération d’origine restent intacts. La sauvegarde originale doit être disponible.

**Gestion des échecs (0.9.36–0.9.39) :** Les messages d’erreur restent visibles après réduction/restauration de la fenêtre ; les mises à jour tardives de progression n’écrasent pas l’échec définitif et les diagnostics distinguent la tentative de l’historique complet. Une source définitivement invalide ne fait pas l’objet de nouvelles tentatives automatiques. Une ambiguïté réelle de séparateur met en évidence l’action **Choisir le séparateur** et affiche un aperçu. Un téléversement distant dont l’issue est incertaine est réconcilié à partir du marqueur de l’opération **existante**, sans recréation à l’aveugle ; un raccourci manquant peut être réparé à partir du journal sans nouveau téléversement.

**Politique de sauvegarde (0.9.43) :** **Le nettoyage est manuel.** Les sauvegardes terminées, expirées ou admissibles à la suppression selon le quota, ne sont pas supprimées automatiquement ; l’application n’attend plus que d’autres importations libèrent de l’espace. Si un instantané dépasse le quota, l’opération échoue rapidement, préserve l’original et dirige l’utilisateur vers **Sauvegardes** pour libérer de l’espace admissible. L’action **Nettoyer les sauvegardes expirées** utilise la durée de conservation configurée ; sélectionner et supprimer des sauvegardes terminées relève d’une action explicite de l’utilisateur. Les sauvegardes en attente ou non vérifiées restent protégées. Les durées et quotas sont enregistrés automatiquement ; **il n’existe pas d’option de nettoyage automatique**. Plusieurs fichiers sources distincts peuvent toujours être importés en parallèle (sans file d’attente globale ni plafond du nombre de fichiers).

**Fiabilité et mémoire (0.9.43) :** Le téléversement des instantanés utilise un tampon unique de taille exacte, au lieu de deux copies intégrales en mémoire. Les accusés de réception distants consignent uniquement le code HTTP numérique ; une création incertaine est revérifiée via le marqueur existant **sans créer un autre document ou une autre session**. Les dossiers existants du compte Google sont validés sans requêtes GET redondantes. Les exceptions de mémoire insuffisante évitent les diagnostics coûteux et proposent **Fermer**. La fenêtre d’accueil conserve une taille fixe, peut être réduite mais ni agrandie ni redimensionnée. La taille initiale de la zone cliente dans 1.0.0 est de **540 × 190 px**, avant les ajustements de DPI et de hauteur liés à la langue.

**Icône uniforme (0.9.37) :** L’application, le programme d’installation, les fenêtres natives, les associations de fichiers et les raccourcis `.url` utilisent la même icône de tableur fournie. Les logos Zagotools et les crédits MIT du projet d’origine restent inchangés.

## Améliorations fonctionnelles héritées de 0.9.44–0.9.48

**Opérations en attente (0.9.44) :** Les sauvegardes incomplètes restent visibles comme **en attente**. Lors d’une **ouverture indépendante ultérieure**, si une opération précédente a été reprise ou réconciliée de manière sûre et que l’absence de son document Google est confirmée, une nouvelle importation peut commencer tout en conservant la sauvegarde, l’association distante et l’historique antérieurs. Cela ne se produit pas lors d’une ouverture simultanée, de contrôles distants ambigus ou en échec, ni d’une nouvelle tentative au cours de la même ouverture. Un élément en attente ne prouve pas que ses octets d’origine peuvent être supprimés.

**Interface Windows remaniée (0.9.45–0.9.47) :** En-têtes visuels cohérents, alignement des contrôles, paramètres, options avancées, assistant de première utilisation, À propos/Licences et cartes de sauvegarde. Le panneau latéral de récupération comporte trois sections indépendantes, initialement repliées : **Paramètres**, **Espace utilisé** et **Conseil**. Les cases reflètent les lignes réellement sélectionnées ; les indicateurs de stockage reposent sur des données réelles, sans changer la politique de quota. Les améliorations textuelles de 0.9.47 utilisent **85 chaînes dans les 51 langues existantes**, issues d’un CSV approuvé ; aucune langue n’a été ajoutée ni supprimée. L’assistant de première utilisation conserve trois étapes.

**Derniers ajustements de l’interface (0.9.48) :** Dimensions du sélecteur de langue de l’installateur et panneau latéral aux couleurs de la marque, largeur du panneau des sauvegardes et bornes de la jauge, texte du *corps* plus petit (titres inchangés), alignement vertical des boutons et retour à la ligne des erreurs localisées. **Tout sélectionner / Effacer la sélection** utilisent des lots natifs de 32 éléments, avec un indicateur rotatif temporaire, sans modifier les critères de suppression. Un contrôle de sélection redondant dans l’en-tête a été retiré, tandis que les cases individuelles sont conservées. Les finitions alignent l’icône de dossier de l’accueil, ajustent le retour à la ligne de la flèche d’**Autres actions** et mettent en gras les préfixes des résumés de récupération et des conseils de raccourcis. Le correctif RTL actuel conserve les marges physiques de l’accueil et des paramètres en disposition miroir ; il ne modifie pas le traitement des fichiers.

**Périmètre et validation :** La version 1.0.0 publiée repose sur 0.9.48, y compris le [correctif RTL approuvé](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) et la [distribution protégée #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) ont réussi sur le commit de publication (deuxième tentative de la compilation protégée). Le dossier indique 407 tests réussis et 1 non exécuté ; la CI hors ligne et la validation consignée par le mainteneur ne démontrent pas tous les scénarios réels de conversion et de récupération avec Google. Voir [l’état de la version](../../RELEASE_STATUS.md).

## Installation et première utilisation

1. Téléchargez `ZagoSheetsWin-Setup-win-x64.exe` depuis la [publication officielle 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), ainsi que `SHA256SUMS.txt` et `build-info.json`. Vérifiez le SHA-256 publié et les métadonnées de compilation. La compilation protégée officielle correspond à [l’exécution 40164076287, tentative 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). L’installateur **n’est pas signé Authenticode** ; un avertissement d’éditeur inconnu ou de réputation peut apparaître. La somme de contrôle identifie les octets par rapport à la référence publiée, mais ne prouve ni l’identité de l’éditeur ni l’absence de logiciel malveillant. Ne désactivez pas les protections Windows ; examinez séparément les détections explicites de logiciels malveillants.
2. Exécutez `ZagoSheetsWin-Setup-win-x64.exe` sous Windows 11 x64. L’installation s’effectue par utilisateur ; elle ne nécessite pas de modifier manuellement les associations par défaut.
3. Terminez l’assistant de première utilisation de trois pages, notamment l’autorisation Google dans le navigateur. Il n’est pas nécessaire de créer un projet Google Cloud pour les distributions ordinaires qui intègrent la configuration OAuth de bureau.
4. Dans **Paramètres Windows → Applications → Applications par défaut**, choisissez ZagoSheetsWin pour les extensions compatibles que vous souhaitez ouvrir par double-clic. L’application s’enregistre comme option sans modifier silencieusement vos choix par défaut.
5. Commencez par un fichier de test sans importance et vérifiez le document Sheets obtenu, le raccourci local, la sauvegarde et la restauration.

L’application inclut un tutoriel natif de quatre pages, distinct de l’assistant de première utilisation de trois pages. Le bouton **Aide** de l’accueil ouvre une URL Zagotools propre à la langue ; **la disponibilité de cette page web n’a pas été vérifiée**. Pour des instructions fiables, utilisez les guides versionnés sur GitHub. L’apparence par défaut est le **thème clair** ; le thème sombre peut être sélectionné.

Pour les procédures actuelles, utilisez le [guide utilisateur](../../USER_GUIDE.md) et le [dépannage](../../TROUBLESHOOTING.md). **Ne suivez pas `SETUP.md` pour installer cette application :** ce fichier documente l’ancien outil PowerShell du projet d’origine.

## Sauvegardes et récupération

Un instantané des octets d’origine est conservé avant le remplacement, y compris après des conversions de fidélité incertaine. La politique par défaut prévoit **30 jours de conservation** et un **quota de stockage de 200 MB**, configurable jusqu’à **1 000 MB (1 GB)**. **Aucun nettoyage automatique dans 1.0.0** (politique introduite en 0.9.43) : l’utilisateur doit explicitement sélectionner les sauvegardes à supprimer ou exécuter **Nettoyer les sauvegardes expirées**. Le seuil d’âge détermine l’admissibilité à cette action manuelle, et non une suppression planifiée. Il n’existe ni service en arrière-plan ni option de rotation par quota. Les paramètres de conservation et de quota **s’enregistrent automatiquement**. Un quota plein **bloque la création d’un nouvel instantané sans supprimer les sauvegardes terminées ni modifier l’original**, avec des instructions de nettoyage manuel. La liste comporte les colonnes triables **Fichier, Date, Taille, État** et une colonne étroite de cases à cocher. **Chaque case reflète la sélection native de sa ligne** (y compris Ctrl/Maj) ; les actions groupées utilisent les lignes réellement sélectionnées. **Tout sélectionner** et **Effacer la sélection** s’exécutent par petits lots sur le thread de l’interface, avec un indicateur rotatif transitoire, sans changer l’admissibilité des sauvegardes. La suppression des sauvegardes sélectionnées exige une confirmation, avec des protections renforcées pour les opérations en attente. Après un remplacement réussi, l’application affiche une confirmation locale avec un bouton **Sauvegardes** et une option persistante **Ne plus afficher** (une seule confirmation à la fois).

Depuis **Sauvegardes/Récupération**, il est possible de restaurer vers un nouvel emplacement local, de poursuivre une opération existante en tant que copie, de terminer un remplacement admissible et d’exporter des diagnostics filtrés pour protéger la vie privée. Ne supprimez pas `%LOCALAPPDATA%\SheetsWindows` à des fins de dépannage : ce dossier contient l’état de récupération. Le désinstallateur préserve volontairement l’état local et les documents Google.

## Google, sécurité et confidentialité

L’application utilise un flux OAuth de bureau avec PKCE et le périmètre d’accès Google Drive `https://www.googleapis.com/auth/drive.file`. Les jetons utilisateur sont protégés localement par Windows DPAPI. Le contenu des tableurs est envoyé directement aux API Google, sans passer par un serveur Zagotools. Les fichiers de diagnostic ne contiennent ni contenu de cellule, ni jetons OAuth, ni identifiants de compte Google. Le **nom de fichier** de diagnostic proposé peut inclure le nom de base local assaini : vérifiez les noms avant partage.

Le code source est disponible sous **licence MIT**, en conservant les droits d’auteur et l’attribution de Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google). Les bibliothèques tierces peuvent être soumises à des licences distinctes ; consultez [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) et les [mentions des tiers](../../../third-party/NOTICE.md).

Confidentialité et conditions : [Confidentialité](https://zagotools.top/legal.html#privacidade), [Conditions](https://zagotools.top/legal.html#termos), [Licences](https://zagotools.top/legal.html#licencas). Une URL d’aide web est intégrée à l’application, mais **sa disponibilité publique n’a pas été vérifiée ici** ; utilisez pour le moment l’[index de documentation](../../README.md) versionné.

## Préférences actuelles de l’interface

Les options avancées contiennent la configuration du client Google, les paramètres de dossiers et de synchronisation, le consentement au remplacement, ainsi que la préférence spécifique de remplacement XLS. **La section globale Formats et texte a été supprimée dans 0.9.32** ; les cinq formats restent pris en charge. Les préférences textuelles existantes restent disponibles pour les opérations anciennes, tandis que **le sélecteur de texte par importation introduit dans 0.9.36** apparaît lorsque l’ambiguïté de l’entrée exige une décision ou lors d’une réparation explicite. Il ne rétablit **pas** la section globale supprimée.

## Langues et accessibilité

L’application Windows et le programme d’installation proposent **51 langues**, selon l’ordre canonique T51 de `i18n/locales.json`. Les langues sélectionnées sont conservées ; la sélection automatique suit les préférences Windows. L’interface prend en charge les dispositions de droite à gauche pour les langues concernées, les polices de substitution Windows, les contrôles natifs et les thèmes clair/sombre. Le conditionnement des traductions et les contrôles automatisés ne certifient pas leur qualité éditoriale individuelle.

## Documentation et développement du projet

- [Index de documentation : actuel et historique](../../README.md)
- [Guide utilisateur](../../USER_GUIDE.md)
- [Architecture actuelle](../../ARCHITECTURE_CURRENT.md)
- [Publication officielle 1.0 et dossier de validation](../../RELEASE_1_0.md)
- [État actuel de 1.0.0, publication et preuves CI](../../RELEASE_STATUS.md)
- [Revue de l’importation alpha 0.9.36 et périmètre de test vérifié](../../IMPORT_REVIEW_0936.md)
- [Mise en œuvre et validation de l’interface 0.9.44–0.9.48](../../implementation/final-ui-20261024.md), [correspondance des traductions 0.9.47](../../implementation/refinement-20261024.md), [régression du backend 0.9.43](../../REGRESSION_0943.md) et [préparation de la publication stable](../../PRE_RELEASE_CHECKLIST.md)
- [Formats et limites](../../FORMATS_AND_LIMITS.md)
- [Dépannage](../../TROUBLESHOOTING.md)
- [Liste de contrôle de préparation de la publication stable](../../PRE_RELEASE_CHECKLIST.md)
- [Journal des modifications (version stable et jalons historiques)](../../../CHANGELOG.md)
- [Contribuer](../../../CONTRIBUTING.md)
- [Historique du développement](../../HISTORY.md)

## Relation avec Open in Google

Basé sur / dérivé de **[Open in Google](https://github.com/SwatiK425/open-in-google)** par **Swati K (SwatiK425)**. La référence auditée du projet amont est `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin est une évolution indépendante, avec une application Windows native en C#/.NET, un journal de récupération, un installateur et une intégration Google Sheets. Le projet amont reste indépendant et n’est pas présenté comme cautionnant ce fork.

---

**ZagoSheetsWin — Zagotools.** De petits logiciels pour de vrais problèmes.
