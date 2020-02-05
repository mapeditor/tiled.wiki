## Adding a New Translation

If you've got Qt installed then you can:

* Open `translations/tiled_en.ts` in Qt Linguist
* Change the Target Language in Edit -> Translation File Settings...
* Save the file as `tiled_XX.ts`, where XX is the two-letter language code
* Translate the strings in the file, keeping an eye on the suggestions and consistency checks to speed up the process

Alternatively, the translation can be made on Weblate:

* Go to https://hosted.weblate.org/projects/tiled/translations/
* Start a new translation using the box on the right

Keep in mind that shortcuts should generally not be translated, unless they are commonly different in your language. But even then, don't translate the names of the keys.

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
