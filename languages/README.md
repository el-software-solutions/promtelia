# Translation files

To change the interface language, open **View → Settings… → Appearance**,
choose **Language**, click **Save** and restart Promtelia. The list uses each
language’s own name. Choose **English** there to return to the built-in language.

The 28 accompanying DKLang packages use these Windows tags.

```
ar-SA cs-CZ da-DK de-DE es-ES es-MX fa-IR fr-FR he-IL hi-IN hu-HU id-ID it-IT ja-JP
ko-KR nl-NL pl-PL pt-BR pt-PT ro-RO ru-RU sv-SE th-TH tr-TR uk-UA vi-VN zh-CN zh-TW
```

This folder belongs beside `Promtelia.exe`. A new `.lng` uses UTF-8 with BOM,
a decimal `LANGID` and the `[$CONSTANTS]` section. The loader also reads UTF-16.
Promtelia uses embedded English when the selected package is unavailable.
