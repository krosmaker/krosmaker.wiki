> To contribute you need [a GitHub account](https://github.com/login).

## Translations

We're always looking for additional translations! If you want to help,
there are a few ways to do it.

### Without Git

If you know nothing about programming in general or Git in particular,
don't worry - you can still help!

* If you have noticed a translation error,
[submit a bug report](https://github.com/krosmaker/krosmaker/issues/new?labels=bug&template=bug_report.md).
Tell us where you've noticed the incorrect text and how it should be translated
instead.

* If you want to translate the application to a new language, see
[the English translation file](https://github.com/krosmaker/krosmaker/blob/master/locales/en.js).
In order to translate the application, copy the English translation file and
translate all the texts surrounded with `"` or `` ` `` symbols to your language.
If you notice any placeholders surrounded with `{}` such as `{item}`, do _not_
translate their content. They will be replaced with actual values (e.g. name
of a Krosmaster) when they are shown to the users. Instead, move the placeholders
to the correct place so that the sentence makes sense in your language, or remove
them altogether and prepare a generic text in your language, depending on what
works best in each case.

* If you'd like to translate the wiki, please contact us via
[GitHub discussions](https://github.com/krosmaker/krosmaker/discussions).

### With Git

If you have a basic knowledge of Git repositories, you can modify the files
directly and submit a pull request with your changes. If you use Git to submit
your translation, you will be officially listed as a contributor in GitHub.

All texts are stored in the
[locales](https://github.com/krosmaker/krosmaker/tree/master/locales)
directory. You fix a translation text, find in the corresponding translation
file and modify its content. You submit a new translation, create a new file
for your language (e.g. `pl.js`) with the translated `en.js` content.

#### Adding a new translation

Adding a new translation file is not enough to add complete support for a new
language. You also need to:

* Register the new locale under `i18n.locales` in the `nuxt.config.js` file.
* Add a new language icon at `assets/img/locale`.

If you don't know how to do either of those things, don't worry - you can submit
a pull request with a new `.js` translation file and it will be accepted.
However, this is necessary if you want to run the project locally and test your
changes first.

Also, if you installed the project locally, run `npm run format` before committing
the files.

## Testing

If you find any bugs or think of new features, please let us know using
[GitHub issues](https://github.com/krosmaker/krosmaker/issues).

In particular, testing on Windows and MacOS would be very helpful - if you notice
any problems with the tool, functional or visual, don't hesitate to submit a new
bug report.

## Playtesting

**Krosmaker** is not just a tool to create cards - it's an ongoing project to
convert **Krosmaster: Arena** profiles to **Krosmaster: Blast**. You can find
some of the converted profiles on [Twitter](https://twitter.com/krosmaker) and
[GitHub](https://github.com/krosmaker/krosmaker/discussions?discussions_q=category%3A%22Show+and+tell%22).
If you have any thoughts or suggestions regarding the converted cards,
don't hesitate to
[join the discussions](https://github.com/krosmaker/krosmaker/discussions).

### Match reports

If you have just played a game of **Krosmaster: Blast**, please fill
[this anonymous form](https://forms.gle/riWBDwvioMKB7sqb8) with some basic data
about your match - regardless of whether you used our converted profiles or just
the original cards. We're hoping to gather some statistics on the various
Krosmasters for a future project. Thanks!

## New features

If you are familiar with Nuxt.js or Vue.js and want to help with the project,
that's great! You probably already know what to do. Still, the main `README` file
of the project contains a few tips and useful commands on how to run the project
locally.

Please use TypeScript whenever possible. Throughout the project, JavaScript is
used only for configuration files, translation files and scripts that are not
technically a part of the frontend application.

Also, make sure to format your changes either by setting up a commit hook with
`husky` or running `npm run format` manually.
