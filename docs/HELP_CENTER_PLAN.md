# Central de ajuda Zagotools — integração e verificação web

**Estado na 1.0.0:** a [Release do aplicativo](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0) está publicada e o código já abre a URL localizada de ajuda. A publicação e disponibilidade da central web são uma entrega separada, **não verificadas nesta revisão documental**. Consulte [estado da versão](RELEASE_STATUS.md).

## Links existentes usados pelo aplicativo

- [Site Zagotools](https://zagotools.top/)
- [Política de privacidade](https://zagotools.top/legal.html#privacidade)
- [Termos de uso](https://zagotools.top/legal.html#termos)
- [Licenciamento](https://zagotools.top/legal.html#licencas)
- [Código e issues do ZagoSheetsWin](https://github.com/zagozago/ZagoSheetsWin)
- [Guia atual versionado](USER_GUIDE.md) e [solução de problemas](TROUBLESHOOTING.md)

Os links legais estão no código atual. A disponibilidade HTTP, texto publicado e requisitos do Google Cloud devem ser conferidos separadamente; não presumir a disponibilidade de todas as páginas pela publicação do EXE.

## Endereço implementado no aplicativo, publicação ainda não comprovada

O código publicado de `LauncherForm.cs` na tag `v1.0.0` usa o botão **Ajuda** para abrir a URL abaixo com o código do idioma selecionado:

```text
https://zagotools.top/apps/zagosheetswin/ajuda/?lang=<codigo-do-idioma>
```

**O endereço está codificado no aplicativo**, mas não foi testado por HTTP nesta revisão. Não promovê-lo como link garantido de suporte nos READMEs até que a hospedagem exista, o conteúdo esteja revisado e o comportamento do idioma seja testado. Se o navegador falhar ao abrir, o aplicativo pode exibir o endereço para consulta manual, mas isso não prova que a página responda.

## Checklist de publicação do site

1. Confirmar caminho definitivo e proprietário responsável.
2. Publicar manual de usuário, formatos, limitações, privacidade e recuperação em HTTPS.
3. Conferir links internos, idioma padrão, códigos T51, fallback, dispositivos móveis e acessibilidade.
4. Conferir se idiomas ainda não revisados não exibem conteúdo enganoso.
5. Testar URL com e sem `?lang=` e comportamento para códigos desconhecidos.
6. Depois da verificação, inserir o link público na documentação principal e somente propor ajuste do aplicativo se a URL vigente precisar mudar.
7. Registrar aprovação, data de publicação e endereço efetivo, sem supor redirecionamentos.

Até essa validação, usar o repositório GitHub como referência documental versionada. Harmonizar PT/EN e os demais 49 READMEs pelo T51 antes de reutilizar o conteúdo na ajuda web.
