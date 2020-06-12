## Adding a New Translation

If you've got Qt installed then you can:

* Open `translations/tiled_en.ts` in Qt Linguist
* Change the Target Language in Edit -> Translation File Settings...
* Save the file as `tiled_XX.ts`, where XX is the two-letter language code
* Translate the strings in the file, keeping an eye on the suggestions and consistency checks to speed up the process

Alternatively, the translation can be made on Weblate:

* Go to https://hosted.weblate.org/projects/tiled/translations/
* Start a new translation using the button at the bottom

## Updating a Translation

When the string freeze for the next release starts, I update the translation files in the repository, which also makes them available for translation on Weblate. I then send an e-mail to all current translators to notify them about the freeze.

The translation files can be found here:

https://github.com/bjorn/tiled/tree/master/translations

Updates can also be made on Weblate:

https://hosted.weblate.org/projects/tiled/translations/

I'd recommend doing the translations using Qt Linguist, but it's up to you. The most convenient way for me to receive a translation update is by pull request. Alternatively, translations can be sent back to me by mail or by updating/uploading on weblate.org (and notifying me when to pull it from there).

## Things to Keep in Mind

### Singular Plural Form

When translating the singular plural form, for most languages the `%n` can be left out of the translation entirely. It will always be 1 and including it will generally make the text look a bit silly.

## Current Translations

Before updating a translation, please make sure you're not causing conflicts or duplicating effort. The following table lists the last translator for a given language and the Tiled version for which the translation was last updated.

| Language              | Code    | State         | Translator(s)  |
|-----------------------|---------|---------------|----------------|
| Arabic (Algeria)      | `ar_DZ` | 0.12          | loursbourg     |
| Bulgarian             | `bg`    | 1.4           | Lyubomir Vasilev (@lyubomirv) |
| Chinese (Simplified)  | `zh_CN` | 1.4           | Bilge Theall (@theall) |
| Chinese (Traditional) | `zh_TW` | 0.17 (74%)    | Bilge Theall (@theall) |
| Czech                 | `cs`    | 1.4           | Petr Viktorin (@encukou) |
| Dutch                 | `nl`    | 1.2           | Thorbjørn Lindeijer |
| English               | `en`    | _Source_      | _n/a_ |
| Finnish               | `fi`    | 1.4           | Tuomas Lähteenmäki (@lahtis), odamite |
| French                | `fr`    | 1.4           | Rhenaud Dubois (@RhenaudTheLukark) |
| German                | `de`    | 1.2           | Erik Schilling               |
| Hebrew                | `he`    | 0.18          | Tomer Daniel, Sibiot |
| Hindi                 | `hi`    | _Disabled_    | Prachi Joshi |
| Hungarian             | `hu`    | 1.1           | Balázs Úr |
| Italian               | `it`    | 1.0           | - |
| Japanese              | `ja`    | 0.18          | Hiroki Utsunomiya (email), monolifed (Weblate) |
| Korean                | `ko`    | 1.0           | - |
| Latvian               | `lv`    | _Disabled_    | Ansis Māliņš |
| Marathi               | `mr`    | _Disabled_    | Prachi Joshi |
| Norwegian Bokmål      | `nb`    | 1.4 (50%)     | Allan Nordhøy (@comradekingu) |
| Polish                | `pl`    | 1.1           | UnknownSkyrimPasserby |
| Portuguese            | `pt`    | 1.0           | Laete Meireles (email), CaptainCrumble (Weblate) |
| Portuguese (Portugal) | `pt_PT` | 1.4           | Caldas Lopes (@linux-man) |
| Russian               | `ru`    | 1.2           | Igor (Weblate), Tripolis777 (Weblate), Rafael Osipov (GitHub) |
| Spanish               | `es`    | 1.1           | Mauricio Muñoz Lucero (email) |
| Swedish               | `sv`    | 1.4 (43%)     | Mattias Münster (@mattiasmun) |
| Thai                  | `th`    | _Disabled_    | Thanachart Monpassorn |
| Turkish               | `tr`    | 1.4           | @monolifed |
| Ukrainian             | `uk`    | 1.4 (67%)     | Olexandr Nesterenko (@burunduk) |
