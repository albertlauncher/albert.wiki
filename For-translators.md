The core app and plugins maintain _separate sets of translations_.
Translations are stored in the `i18n` subdirectory of each project. 

# Adding translations

* Fork and clone the Albert repository.
* Open a terminal and `cd` into the `i18n` folder of the (sub)project you want to translate.
* Create a Qt translation file for your desired language, e.g. by converting an existing one: E.g. for spanish:
  ```sh
  lconvert -drop-translations albert_de.ts -target-language es -o albert_es.ts
  ```
* Add translations. `QtLinguist` is the recommended editor for `*.ts` files.
* Eventually save, commit, push and send a PR.

# Python plugin translations

[TODO]

