# ZagoSheetsWin

<details>
<summary>🌐 Idiomas de documentación · Elegir idioma</summary>

- [EN - English](../../../README.md)
- [ZH - 中文 / Chinese (Simplified) (zh)](../zh/README.md)
- [HI - हिन्दी / Hindi (hi)](../hi/README.md)
- **ES - Español / Spanish (es)** — página actual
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

**Abre archivos de hojas de cálculo locales en Hojas de cálculo de Google desde Windows.** ZagoSheetsWin es una aplicación gratuita y de código abierto para Windows, desarrollada por **Zagotools** y derivada de [Open in Google](https://github.com/SwatiK425/open-in-google).

**Estado: versión estable 1.0.0 — [publicada en GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** La aplicación publicada conserva el comportamiento funcional de la versión base final 0.9.48. La etiqueta de la versión apunta al commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. El [registro de publicación](../../RELEASE_1_0.md) y la [documentación técnica vigente](../../README.md) describen la versión publicada.

> Este README en español está sincronizado con la documentación en inglés y portugués de Brasil de la versión 1.0.0. Las páginas de otros idiomas pueden conservar información histórica: consulta el aviso de versión de cada una. La disponibilidad de 51 idiomas en la interfaz no implica que todas las traducciones hayan pasado una revisión editorial por hablantes nativos.

## Cómo funciona

Con una cuenta de Google autorizada y un tipo de archivo compatible asociado en Windows, abre una hoja de cálculo desde la aplicación o haz doble clic en el archivo:

1. ZagoSheetsWin valida el archivo local y crea una copia de seguridad recuperable.
2. La aplicación importa y convierte el archivo mediante la API oficial de Google Drive en un documento nativo de Hojas de cálculo de Google.
3. Cuando la sustitución está permitida y verificada, crea un acceso directo de Internet `.url` **en la carpeta original** y retira de allí el archivo original. La copia de seguridad recuperable permanece en el almacenamiento privado local de la aplicación.
4. El navegador abre el documento de Hojas de cálculo de Google. Al abrir posteriormente ese mismo acceso directo, se accede al documento remoto sin volver a subir el archivo.

La sustitución depende de las **preferencias del usuario y de las comprobaciones de seguridad**. En **CSV/TSV**, las diferencias en los valores de las celdas exportadas por Google **impiden la sustitución**. En **XLS/ODS y otras conversiones no textuales compatibles**, no se garantiza la fidelidad completa de la hoja: si se superan las comprobaciones de integridad y del documento remoto, pueden convertirse fórmulas, valores o funciones complejos cuya equivalencia no está demostrada y, aun así, sustituirse el original por un acceso directo. La **copia de seguridad local verificada** permite recuperar los bytes originales. **Comprueba el resultado en Hojas de cálculo de Google**, especialmente con XLS u ODS. Selecciona **Importar como copia** antes de abrir el archivo si deseas conservar el original en su ubicación. Las protecciones de sincronización/red o los fallos graves de validación pueden conservar el original o impedir la operación. El atributo **solo lectura** de Windows puede impedir retirar el archivo: la aplicación informa del error y conserva el original y la copia existente.

**No existe sincronización bidireccional**: las modificaciones posteriores en línea no se guardan en el archivo original Excel/ODS/CSV/TSV ni en su copia de seguridad original. ZagoSheetsWin no sobrescribe silenciosamente un documento remoto de Hojas de cálculo de Google cuando cambia el archivo local.

## Formatos de hojas de cálculo compatibles

| Entrada | Comportamiento actual | Limitaciones importantes |
|---|---|---|
| `.xlsx` | Importación nativa a Hojas de cálculo de Google; los archivos locales aptos pueden sustituirse por un acceso directo | No admite VBA/macros; la importación nativa no garantiza equivalencia visual ni funcional |
| `.xls` | Excel binario se convierte localmente a XLSX; algunas exportaciones HTML con extensión `.xls` se leen como tablas | Algunas fórmulas, valores y funciones avanzadas pueden cambiar; una importación correcta puede sustituir el original; la copia de seguridad permite recuperar sus bytes; no se conservan VBA/macros |
| `.ods` | Se verifican los paquetes OpenDocument reales y se importan los bytes ODS originales; las celdas vacías repetidas al final se tratan sin expandirlas en memoria | Las fórmulas complejas, fechas, estilos y celdas combinadas pueden cambiar pese a una sustitución correcta; se rechazan archivos inválidos o HTML renombrado como `.ods`; la validación integral con Google real sigue pendiente |
| `.csv` | Analizador estricto v4 con coma, punto y coma, TAB, barra vertical, indicación `sep=` en la primera línea, texto de una sola columna/sin encabezado y celdas literales | La ambigüedad real requiere una elección contextual y vista previa; se rechazan comillas incorrectas y anchura irregular; los valores exportados remotamente deben coincidir para sustituir |
| `.tsv` | Importación de texto con campos entrecomillados/multilínea e interpretación versionada | Un TSV de una sola columna puede ser válido; las diferencias confirmadas de valores impiden sustituir; las sesiones remotas antiguas conservan su analizador y datos de carga |

El límite de entrada es de **20 MiB** (los datos normalizados que se suben también deben respetarlo). Para las **nuevas importaciones CSV/TSV v4**, los límites son **100.000 registros lógicos, 2.000.000 de celdas y 1.000 columnas**; v1/v2 mantienen límites menores, mientras que v3 y v4 comparten los máximos actuales de filas/celdas y conservan sus respectivas reglas de interpretación y carga. Los demás formatos mantienen **50.000 filas / 500.000 celdas** cuando corresponda. El límite de texto por campo es de **32.767 caracteres**. Para la verificación exclusiva de texto, los límites XML y de paquetes son superiores (128 MiB por XML de hoja y 160 MiB de paquete expandido), no para XLS/ODS/XLSX en general. Una importación correcta **no** garantiza fidelidad visual o funcional completa. Consulta [formatos y limitaciones](../../FORMATS_AND_LIMITS.md).

## Comportamiento actual de importación, recuperación e interfaz

**Importación de texto (0.9.36–0.9.41):** CSV/TSV admite coma, punto y coma, TAB, barra vertical, tratamiento preciso de comillas y campos multilínea, entrada de una sola columna/sin encabezado, indicación opcional `sep=` en la primera línea, elección contextual con vista previa de tres filas en casos de ambigüedad real y alternativa controlada a Windows-1252. La interpretación y los datos de carga se versionan por operación; **las importaciones remotas existentes nunca se reinterpretan silenciosamente**. Las nuevas importaciones CSV/TSV pueden contener hasta **100.000 registros lógicos y 2.000.000 de celdas**, sujetos al tamaño de entrada/carga y demás límites. **En CSV/TSV, las diferencias de valores exportados por Google impiden sustituir**; las diferencias de fidelidad en XLS/ODS complejos siguen siendo advertencias según la política específica de 0.9.33.

**Reparación explícita (0.9.36):** Desde **Copias de seguridad → Más acciones → Volver a importar en un documento nuevo**, selecciona la interpretación de un CSV/TSV previamente leído de forma incorrecta. La aplicación lee la copia original verificada y crea un documento **independiente** de Hojas de cálculo de Google. El documento anterior, su acceso directo y la operación original permanecen intactos. La reparación requiere que la copia de seguridad original esté disponible.

**Gestión de errores (0.9.36–0.9.39):** Los mensajes de error permanecen visibles después de minimizar/restaurar; los mensajes de progreso tardíos no sobrescriben los errores finales y los diagnósticos distinguen el intento del historial completo. Un origen permanentemente inválido no se reintenta automáticamente. Ante una ambigüedad real del separador se destaca **Elegir separador** y se ofrece una vista previa. Si el resultado de una carga remota es incierto, se reconcilia mediante el marcador de la operación **existente**, sin recrearla a ciegas; un acceso directo ausente puede repararse de forma segura con el registro de operaciones, sin repetir la carga.

**Política de copias de seguridad (0.9.43):** **La limpieza es manual.** No se eliminan automáticamente las copias completadas vencidas ni las que pueden eliminarse por cuota; la aplicación tampoco espera que otras importaciones liberen espacio. Si una instantánea supera la cuota, la operación falla de inmediato, conserva el archivo original y dirige al usuario a **Copias de seguridad** para liberar espacio apto. **Limpiar caducadas** utiliza el periodo de conservación configurado; seleccionar/eliminar copias completadas es una acción explícita del usuario. Las copias pendientes o no verificadas permanecen protegidas. Los valores de conservación y cuota se guardan automáticamente; **no existe opción de limpieza automática**. Los archivos de origen distintos pueden importarse simultáneamente (sin cola global ni límite de cantidad de archivos).

**Fiabilidad y memoria (0.9.43):** Las cargas de instantáneas utilizan un único búfer de tamaño exacto en lugar de dos copias completas en memoria. Las confirmaciones remotas registran solo el código numérico HTTP; si la creación es incierta, se comprueba de nuevo el marcador de la operación existente **sin crear otro documento o sesión**. Se validan las carpetas existentes de la cuenta Google sin solicitudes GET redundantes. Los errores por falta de memoria evitan diagnósticos costosos y ofrecen **Cerrar**. La ventana principal es de tamaño fijo, permite minimizarse y no puede maximizarse ni redimensionarse. El área cliente inicial en 1.0.0 mide **540 × 190 px**, antes de los ajustes de DPI y altura por idioma.

**Icono uniforme (0.9.37):** La aplicación, el instalador, las ventanas nativas, las asociaciones de archivos y los accesos directos `.url` comparten el icono de hoja de cálculo suministrado. Los logotipos existentes de Zagotools y los créditos MIT del proyecto original permanecen intactos.

## Mejoras funcionales heredadas de 0.9.44–0.9.48

**Operaciones pendientes (0.9.44):** Las copias incompletas siguen visibles como **pendientes**. En una **apertura independiente posterior**, cuando una operación anterior se haya reanudado/reconciliado de forma segura y se confirme que su documento de Google no existe, puede comenzar una importación nueva, conservando la copia anterior, la asociación remota y el historial. Esto no se activa en aperturas simultáneas, comprobaciones remotas ambiguas/fallidas ni reintentos dentro de la misma apertura. Un elemento pendiente no demuestra que sus bytes originales puedan descartarse.

**Interfaz Windows rediseñada (0.9.45–0.9.47):** Encabezados visuales uniformes, controles alineados, configuración, opciones avanzadas, asistente de primer uso, Acerca de/Licencias y tarjetas de copias de seguridad. La barra lateral de recuperación contiene secciones independientes e inicialmente contraídas de **Configuración**, **Espacio utilizado** y **Consejo**. Las casillas reflejan las filas realmente seleccionadas; los indicadores de almacenamiento reflejan datos reales sin cambiar la política de cuota. El refinamiento de textos de 0.9.47 utiliza **85 mensajes en los 51 idiomas existentes**, de un CSV aprobado; no se añadieron ni eliminaron idiomas. El asistente de primer uso conserva tres pasos.

**Ajustes finales de interfaz (0.9.48):** Dimensiones del selector de idioma del instalador y panel lateral de marca, anchura de la barra lateral de copias y límites del indicador de ocupación, texto del *cuerpo* más pequeño (títulos sin cambios), alineación vertical de botones y ajuste de líneas en errores localizados. **Seleccionar todo / Borrar selección** utilizan lotes nativos de 32 elementos con indicador giratorio temporal, sin cambiar qué elementos se pueden eliminar. Se quitó el control redundante de selección del encabezado, conservando las casillas individuales. El acabado visual alinea el icono de carpeta de inicio, controla el salto de línea de la flecha de **Más acciones** y pone en negrita los prefijos de resúmenes de recuperación y consejos de atajos. La corrección RTL actual mantiene los márgenes físicos de Inicio/Configuración en diseños reflejados; no cambia el procesamiento de archivos.

**Alcance y validación:** La versión 1.0.0 publicada se basa en 0.9.48, incluida la [corrección RTL aprobada](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) y [distribución protegida #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) se aprobaron en el commit de la versión (segundo intento de la compilación protegida). El registro informa de 407 pruebas superadas y 1 no ejecutada; la CI sin conexión y la aceptación registrada por el mantenedor no demuestran todos los escenarios reales de conversión o recuperación en Google. Consulta el [estado de la versión](../../RELEASE_STATUS.md).

## Instalación y primer uso

1. Descarga `ZagoSheetsWin-Setup-win-x64.exe` desde la [publicación oficial 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), junto con `SHA256SUMS.txt` y `build-info.json`. Verifica el SHA-256 publicado y los metadatos de compilación. La compilación protegida oficial es la [ejecución 40164076287, intento 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). El instalador **no tiene firma Authenticode**; puede aparecer una advertencia de editor desconocido o de reputación. La suma de comprobación identifica los bytes respecto a la referencia publicada, no al editor ni la ausencia de malware. No desactives las funciones de seguridad de Windows; investiga por separado las detecciones explícitas de malware.
2. Ejecuta `ZagoSheetsWin-Setup-win-x64.exe` en Windows 11 x64. La instalación es por usuario; no requiere editar manualmente las asociaciones predeterminadas de Windows.
3. Completa el asistente de primer uso de tres páginas, incluida la autorización de Google desde el navegador. No necesitas crear un proyecto de Google Cloud para las compilaciones ordinarias que incluyen la configuración OAuth de escritorio.
4. En **Configuración de Windows → Aplicaciones → Aplicaciones predeterminadas**, elige ZagoSheetsWin para las extensiones compatibles que desees abrir con doble clic. La aplicación se registra como opción, pero no modifica silenciosamente tus valores predeterminados.
5. Empieza con una hoja de cálculo de prueba prescindible y verifica el documento de Google, el acceso directo local, la copia de seguridad y la restauración.

La aplicación incluye un tutorial nativo de cuatro páginas, distinto del asistente de primer uso de tres páginas. El botón **Ayuda** de la pantalla de inicio abre una URL de Zagotools específica del idioma; **no se ha verificado la disponibilidad de esa página web**. Para instrucciones fiables, utiliza las guías versionadas de GitHub. La apariencia predeterminada es el **tema claro**; puede elegirse el oscuro.

Para los procedimientos vigentes, consulta la [guía del usuario](../../USER_GUIDE.md) y la [resolución de problemas](../../TROUBLESHOOTING.md). **No sigas `SETUP.md` para instalar esta aplicación:** ese archivo documenta la antigua herramienta PowerShell del proyecto original.

## Copias de seguridad y recuperación

Se guarda una instantánea de los bytes originales antes de sustituir, incluso tras conversiones de fidelidad incierta. La política predeterminada es de **30 días de conservación** y **200 MB de cuota de almacenamiento**, configurable hasta **1.000 MB (1 GB)**. **No se realiza limpieza automática en 1.0.0** (política introducida en 0.9.43): el usuario debe seleccionar explícitamente las copias que desea eliminar o ejecutar **Limpiar caducadas**. El umbral de antigüedad determina la elegibilidad para esa acción manual, no una eliminación programada. No existe servicio en segundo plano ni opción de rotación por cuota. Los ajustes de conservación y cuota **se guardan automáticamente**. Una cuota llena **impide crear una instantánea nueva sin eliminar copias completadas ni modificar el original**, y ofrece indicaciones de limpieza manual. La lista contiene columnas ordenables **Archivo, Fecha, Tamaño, Estado** y una columna estrecha de casillas. **La casilla de cada fila refleja la selección nativa** (incluido Ctrl/Mayús); las acciones masivas operan sobre las filas seleccionadas. **Seleccionar todo** y **Borrar selección** se ejecutan en lotes cortos en el hilo de interfaz con un indicador giratorio transitorio, sin cambiar la elegibilidad de las copias. Eliminar copias seleccionadas requiere confirmación, con protecciones adicionales para operaciones pendientes. Tras una sustitución correcta, se muestra una confirmación local con el botón **Copias de seguridad** y la opción persistente **No volver a mostrar** (solo una confirmación a la vez).

En **Copias de seguridad/Recuperación**, puedes restaurar en una nueva ubicación local, continuar una operación existente como copia, completar una sustitución apta y exportar diagnósticos con filtros de privacidad. No elimines `%LOCALAPPDATA%\SheetsWindows` como medida de resolución de problemas: contiene el estado de recuperación. El desinstalador conserva intencionadamente el estado local y los documentos de Google.

## Google, seguridad y privacidad

La aplicación usa un flujo OAuth de escritorio con PKCE y el ámbito de Google Drive `https://www.googleapis.com/auth/drive.file`. Los tokens de usuario se protegen localmente con Windows DPAPI. El contenido de las hojas de cálculo se envía directamente a las API de Google, sin pasar por servidores de Zagotools. Los archivos de diagnóstico no incluyen contenido de celdas, tokens OAuth ni identificadores de cuenta Google. El **nombre sugerido del archivo** de diagnóstico puede incluir el nombre base local depurado; revisa los nombres antes de compartirlos.

El código fuente está disponible bajo la **licencia MIT**, conservando los derechos de autor y la atribución de Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google). Las bibliotecas de terceros pueden tener sus propias condiciones; consulta [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) y [avisos de terceros](../../../third-party/NOTICE.md).

Privacidad y condiciones: [Privacidad](https://zagotools.top/legal.html#privacidade), [Condiciones](https://zagotools.top/legal.html#termos), [Licencias](https://zagotools.top/legal.html#licencas). La aplicación integra una URL de ayuda web, pero **aquí no se ha verificado su disponibilidad pública**; utiliza por ahora el [índice de documentación](../../README.md) versionado.

## Preferencias actuales de la interfaz

Opciones avanzadas contiene la configuración del cliente Google, de carpetas/sincronización y el consentimiento de sustitución, además de la preferencia específica de sustitución de XLS. **La sección global de configuración Formatos y texto se eliminó en 0.9.32**; los cinco formatos siguen siendo compatibles. Las preferencias de texto existentes siguen disponibles para operaciones antiguas, mientras que **el selector de texto por importación de 0.9.36** aparece cuando la ambigüedad de entrada requiere una decisión o durante una reparación explícita. **No** restablece la sección global eliminada.

## Idiomas y accesibilidad

La aplicación Windows y el instalador ofrecen **51 opciones de idioma**, según el orden canónico T51 de `i18n/locales.json`. Los idiomas seleccionados se conservan; la selección automática sigue las preferencias de Windows. La interfaz admite diseños de derecha a izquierda en los idiomas pertinentes, fuentes alternativas de Windows, controles nativos y temas claro/oscuro. El empaquetado de localización y las comprobaciones automatizadas no certifican la calidad editorial de cada traducción.

## Documentación y desarrollo del proyecto

- [Índice de documentación: actual e histórica](../../README.md)
- [Guía del usuario](../../USER_GUIDE.md)
- [Arquitectura actual](../../ARCHITECTURE_CURRENT.md)
- [Publicación oficial 1.0 y registro de aceptación](../../RELEASE_1_0.md)
- [Estado actual de 1.0.0, publicación y evidencias de CI](../../RELEASE_STATUS.md)
- [Revisión de importación alfa 0.9.36 y alcance de pruebas verificado](../../IMPORT_REVIEW_0936.md)
- [Registro de implementación y aceptación de interfaz 0.9.44–0.9.48](../../implementation/final-ui-20261024.md), [mapeo de traducciones 0.9.47](../../implementation/refinement-20261024.md), [regresión del backend 0.9.43](../../REGRESSION_0943.md) y [preparación de la versión estable](../../PRE_RELEASE_CHECKLIST.md)
- [Formatos y límites](../../FORMATS_AND_LIMITS.md)
- [Resolución de problemas](../../TROUBLESHOOTING.md)
- [Lista de comprobación para la versión estable](../../PRE_RELEASE_CHECKLIST.md)
- [Registro de cambios (versión estable e hitos históricos)](../../../CHANGELOG.md)
- [Contribuciones](../../../CONTRIBUTING.md)
- [Registros históricos de desarrollo](../../HISTORY.md)

## Relación con Open in Google

Basado en / derivado de **[Open in Google](https://github.com/SwatiK425/open-in-google)** de **Swati K (SwatiK425)**. La referencia auditada del proyecto original es `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin es una evolución independiente con una aplicación nativa Windows en C#/.NET, registro de recuperación, instalador e integración con Hojas de cálculo de Google. El proyecto original es independiente y no se presenta como patrocinador ni aval de este fork.

---

**ZagoSheetsWin — Zagotools.** Software pequeño para problemas reales.
