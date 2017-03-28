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

When the string freeze for the next release starts, I update the translation files in the repository and the source file on Transifex. I then send an e-mail to all current translators to notify them about the freeze.

The translation files can be found here:

https://github.com/bjorn/tiled/tree/master/translations

Making updates on Weblate is also an option:

https://hosted.weblate.org/projects/tiled/translations/

The easiest method is probably by using Qt Linguist, but it's up to you. The most convenient way for me to receive a translation update is by pull request. Alternatively, translations can be sent back to me by mail or by updating/uploading on weblate.org (and notifying me when to pull it from there).

## Things to Keep in Mind

### Don't Translate Shortcut Key Names

Names of keys in shortcuts should not be translated, since the code will no longer recognize them otherwise. They are only translatable strings because in some cases the default shortcut for a certain action may need to be changed, but in most cases the shortcut should be left the same. The key names will be translated dynamically within Qt.

### Singular Plural Form

When translating the singular plural form, for most languages the `%n` can be left out of the translation entirely. It will always be 1 and including it will generally make the text look a bit silly.