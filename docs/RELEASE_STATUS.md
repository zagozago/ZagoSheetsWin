# Estado da versão — referência vigente

**ZagoSheetsWin 1.0.0 — primeira versão estável publicada em 13/12/2026 (14/12 às 00:31:42 UTC).** [Release oficial v1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).

- **Commit imutável do produto/tag:** [`4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`](https://github.com/zagozago/ZagoSheetsWin/commit/4a69b10bdad5aeff52dbd316fa45377c77eeb4c4).
- **Base funcional:** `ee09a9065047a5840a404c55f3fd4b717ec897c3` (0.9.48, incluindo hotfix RTL `08dbced`). A promoção alterou versão, metadados, documentação e recursos gerados; o código funcional, as dependências, as regras de importação, backups, recuperação e OAuth permanecem iguais.
- **Documentação vigente:** `main`, após a integração do [PR #13](https://github.com/zagozago/ZagoSheetsWin/pull/13). Esta revisão técnica não modifica o produto distribuído. PT/EN e os 49 outros READMEs aguardam harmonização editorial T51.
- **Escopo suportado:** Windows 11 x64, instalador EXE por usuário, interface e instalador em 51 idiomas. Sem Authenticode; Microsoft Store/MSIX não faz parte desta versão.
- **Coerência:** projeto Windows, Inno Setup e catálogo `productVersion=1.0.0`, revisão 17; os 51 recursos gerados foram promovidos sem retradução. [Catálogo](../i18n/source.json) e [mapeamento das 85 mensagens](implementation/refinement-20261024-mapping.json). MIT e atribuições preservados.

## Distribuição e integridade

| Arquivo | Referência oficial |
|---|---|
| Instalador (44.258.633 bytes) | [ZagoSheetsWin-Setup-win-x64.exe](https://github.com/zagozago/ZagoSheetsWin/releases/download/v1.0.0/ZagoSheetsWin-Setup-win-x64.exe) |
| Checksum | [SHA256SUMS.txt](https://github.com/zagozago/ZagoSheetsWin/releases/download/v1.0.0/SHA256SUMS.txt) |
| Manifesto | [build-info.json](https://github.com/zagozago/ZagoSheetsWin/releases/download/v1.0.0/build-info.json) |

SHA-256 do EXE publicado, conforme digest da Release e registro de aceite: `115ea5d85453850cd840ca648964879e225bcc1bf707737a179a5eda2691533d`.

O instalador não é assinado (Authenticode `NotSigned`). Um hash identifica os bytes, mas não comprova identidade do publicador nem ausência de malware. Avisos de reputação/publicador desconhecido e detecções explícitas de malware são situações diferentes; não desative a proteção do Windows. Nesta revisão documental conferimos o digest informado pelo GitHub contra o registro de aceite, sem baixar ou recalcular o EXE novamente.

## CI e aceite

| Evidência | Resultado |
|---|---|
| [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) | **Sucesso** em Windows/Linux no SHA da tag |
| [Protected alpha distribution #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) | **Sucesso** na tentativa 2 no mesmo SHA; a tentativa 1 falhou na verificação assíncrona da prévia CSV e passou ao repetir sem mudanças; causa inicial não determinada |
| [Relatório de aceite](RELEASE_1_0.md) | 407 testes aprovados, 1 não executado; UI e instalador em 51 idiomas, ciclo de instalação/atualização/desinstalação/reinstalação em perfil descartável; aceite manual do mantenedor registrado |
| [Hotfix RTL](implementation/rtl-insets-20261024.md) | CI aprovado no commit `08dbced`; cinco idiomas RTL e matriz de 51 preservados |

Os testes de CI usam respostas Google simuladas. O aceite manual registrado não comprova todos os cenários de conversão, ODS complexo, upgrade real de todas as versões ou segurança absoluta. O alerta histórico explícito de malware permanece sem diagnóstico conclusivo no registro de aceite. A auditoria transitiva de dependências registrou zero vulnerabilidades conhecidas naquele build, não uma certificação.

## Comportamento da 1.0.0 (base funcional 0.9.48)

1. **Importação/conversão preservadas:** cinco formatos `.xlsx/.xls/.ods/.csv/.tsv`. CSV/TSV v4 até 2.000.000 células (incluindo vazias), 100.000 registros, 1.000 colunas e 20 MiB/payload. Divergência de valores **CSV/TSV** impede substituição; XLS/ODS podem conservar risco de fidelidade parcial após Google confirmado.
2. **Backup manual:** 30 dias/200 MB por padrão, cota até 1.000 MB, autosave numérico; limpeza **somente manual**. Falta de quota gera erro direto com preservação do original, sem limpeza automática ou espera por capacidade. Backups pendentes/não verificados continuam protegidos.
3. **Pendências — exceção controlada 0.9.44:** operação antiga reconciliada, com remoto confirmado ausente, pode permitir nova importação numa **nova abertura independente** sem remover associação, backup e histórico anteriores. O fluxo **não** age em falha de rede/validação, resultado ambíguo, mesmo clique/retry ou operação concorrente.
4. **Interface 0.9.45–0.9.47:** cabeçalhos, ícones, rodapés, cartões Sobre/Licenças, preferências, informações contextuais, assistente de três telas e miniaturas padronizadas. Backups mostra métricas reais de uso e capacidade em painéis separados inicialmente recolhidos.
5. **Interface 0.9.48:** seleção de backups por checkboxes por linha espelhando `SelectedItems` (sem checkbox extra no cabeçalho); selecionar/limpar todos em lotes curtos de 32 com spinner e proteção de reentrada. Fonte do corpo de painéis reduzida 2 pt, sem alterar títulos; barra de ocupação limitada ao cartão, lateral de 285 unidades, textos de erro com quebra automática.
6. **Ajustes finais:** ícone da pasta da Home alinhado em um pixel; seta de Mais ações associada à última palavra para quebras de linha; prefixos de Backups/Disponível e dicas em negrito. `InsetFlowLayoutPanel` no hotfix `08dbced` mantém **recuos físicos horizontais de botões/painéis na Home e Configurações em RTL**; não toca backend. A Home inicia com `ClientSize 540×190` (antes dos ajustes de DPI e de altura por idioma) no código atual, mantém minimizar e não pode ser maximizada/redimensionada.
7. **Segurança/reliability 0.9.43:** buffer exato para bytes de snapshot, tratamento simplificado de baixa memória, reconciliador remoto sem segundo POST, locks por origem e importações independentes em paralelo; tudo preservado na série visual conforme registros e código.


## Limites e trabalho posterior à publicação

- O produto está publicado. Não confundir revisão documental, tradução ou CI de um PR com a criação de outro instalador ou versão.
- Revisar editorialmente PT/EN e 49 idiomas restantes da documentação; a UI e o instalador já incluem 51 idiomas.
- Homologação adicional de cenários específicos: Google real (especialmente ODS complexo, grandes CSV/TSV, pendências e restauração), migrações reais, investigação de detecções de segurança quando houver e verificação dos links legais/OAuth e da central web. Não afirmar que a central web foi verificada nesta revisão.
- Preservar os registros históricos de [0.9.43](REGRESSION_0943.md), [0.9.47](implementation/refinement-20261024.md), [0.9.48](implementation/final-ui-20261024.md) e [RTL](implementation/rtl-insets-20261024.md). Consulte [checklist](PRE_RELEASE_CHECKLIST.md), [CHANGELOG](../CHANGELOG.md) e [índice](README.md).

**Data da revisão documental:** 13/12/2026 (14/12 UTC).
