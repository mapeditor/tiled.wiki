## Adding a New Translation

If you've got Qt installed then you can:

* Open `translations/tiled_en.ts` in Qt Linguist
* Change the Target Language in Edit -> Translation File Settings...
* Save the file as `tiled_XX.ts`, where XX is the two-letter language code
* Translate the strings in the file, keeping an eye on the suggestions and consistency checks to speed up the process

Alternatively, the translation can be made on Transifex:

* Go to https://www.transifex.com/mapeditororg/tiled/
* Add language / request to Join the translators for your language
* I will approve and then you can proceed to use the online editor for making translations

Keep in mind that shortcuts should generally not be translated, unless they are commonly different in your language. But even then, don't translate the names of the keys.

## Updating a Translation

When the string freeze for the next release starts, I update the translation files in the repository and the source file on Transifex. I then send an e-mail to all current translators to notify them about the freeze.

The translation files can be found here:

https://github.com/bjorn/tiled/tree/master/translations

Making updates on Weblate is also an option:

https://hosted.weblate.org/projects/tiled/translations/

The easiest method is probably by using Qt Linguist, but it's up to you. The most convenient way for me to receive a translation update is by pull request. Alternatively, translations can be sent back to me by mail or by updating/uploading on weblate.org (and notifying me when to pull it from there).