**WIP: I'm trying to simplify the translation process, I need some time to update the Wiki**

<details>
  <summary>Old text</summary>

# Premise
Starting from version 1.4.0 the addon supports localization in different languages but I don't have established a procedure do to that.
I'm looking for something that permits people not familiar with Git/GitHub to contribute easily.

## Non-developer guide
If you are not a developer and you still want to contribute you have two ways:
* Learn something about Git and GitHub and their terminology (pull, push, clone, fork, pull request) and follow the developers guide ¯\\\_(ツ)_/¯ (teaching this to you is out of the purpose of this guide);
* Follow these steps:
  * Download this project as a ZIP file from the [Homepage](https://github.com/nico9889/OneNote2XournalppAddon);
  * Extract it;
  * Follow the steps from 3 to 5 of the developers guide;
  * Open a new **discussion** [here](https://github.com/nico9889/OneNote2XournalppAddon/discussions/new?category=internationalization) with category **Internationalization** and upload the translated file so I can take care of it for you (proper credit, if requested, will be given in the README file or Changelog).

**Please be sure to open a Discussion and not an Issue to post the translation. The only issue here is that this guide is awful and I don't have time (or maybe I'm just too lazy?) to find and setup a proper way to translate this addon.**

**Translations will be verified using automated translator and then will be approved.**

## Developer (or people familiar with the tools) guide
If you are a developer or you are familiar with Git/GitHub you can follow these steps:
1) Make your own fork of this repository;
2) Clone your fork on your own PC;
3) Open the folder `OneNote2XournalppAddon/_locales`;
4) Make a copy of the "en" folder using the [ISO 639 standard](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) **lowercase** of the language that you want to add. If you want to add a language with significant variants use the standard "[ISO_639](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes)-[ISO 3166-1 alpha-2](https://it.wikipedia.org/wiki/ISO_3166-1_alpha-2)". For example you can distinguish Britain English from American English using the respectively codes: **en-gb** and **en-us**;
5) Start translating the file `messages.json`. I recommend using [POEdit](https://poedit.net/) to avoid making breaking changes;
6) Commit and push the changes;
7) Create a Pull request to this repository.

**Translations will be verified using automated translator and then will be approved.**

Suggestions are welcomed.
</details>

Additional information can be found here: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Internationalization