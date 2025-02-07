> [!IMPORTANT]  
> As this project didn't receive any contribution on translation, I'm moving the internationalization process to Weblate, which should be more user-friendly and more familiar to the most.
>
> The project is currently waiting for approval for the free Hosted plan for open source projects.
>
> If it get approved, this guide will be updated with the necessary information. 
>
> Thank for you patience.

Link to Weblate: https://hosted.weblate.org/projects/onenote2xournalpp.

# Old guide

> [!WARNING]  
> I'm leaving this guide here only for reference. If the project get approved for Weblate Hosted, this will be removed.
>
> Please wait for the project approval on Weblate.


**WIP: this is partially still a draft since I'm making changes to this guide trying to make the process the easiest as possible. I didn't really tests all the steps on myself, most of them are only theorical, please open an Issue if you find something that doesn't work.**

In this page you will find some guidelines to translate this add-on into your language.

I tried to create the most streamlined process here on GitHub. I know there are others existing dedicated tools, but there are only a few lines to translate, it's not worth the effort to configure one of those.

This guide is written assuming you know **nothing** about programming.

# Requisites 
Make sure you:
- [ ] have a good enough knowledge of the English language. It's not strictly required for translating the add-on, but it's required to communicate with others;
- [ ] have a good enough knowledge of the language you want to translate the add-on into. Preferably near native to make sure the translation is quality;
- [ ] read this entire page before proceeding. It will save some time not to explain things twice :) (you are free to do any question about this guide if something is not clear).
- [ ] have a GitHub account. I'm sorry, but whichever method I would have choose, it would still have require an account of some kind.

# Introduction
The add-on makes use of some built-in browser instructions to fetch the strings required. Those strings are saved into the `_locales/{language_code}/messages.json` folder, where `{language_code}` is the language in [ISO 639](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) standard.

For example, the Italian translation sits in `_locales/it`.

Some languages may have multiple variants depending on the country where those are spoken. In this case the folder changes into `_locales/{language_code}-{country_code}/messages.json`, where the `{language_code}` is the same as before, the `{country_code}` is the country in [ISO 3166-1 alpha-2](https://it.wikipedia.org/wiki/ISO_3166-1_alpha-2) standard.

For example, the American English translation would sit in `_locales/en-US`.

# How to start
I assume you know nothing about programming, Git or GitHub in general.

**I assume as well that you already created an account on GitHub and you logged into.**

As you can imagine, to start translating the add-on you need a new `messages.json` file corresponding to the language you want to translate this add-on into.
Unfortunately, there's no way to create a new folder from GitHub, so I prepared a new dedicated issue form to request it's creation.

So, the first step is to request the creation of the required file. You need to open a [new issue](https://github.com/nico9889/OneNote2XournalppAddon/issues/new/choose), selecting the `Language Request` form.

In this form there are two things required:
* you need to specify in which language you want to translate the add-on into;
* the language code in ISO 639 standard. Assuming your browser is already set into the language you want to translate into, you can find it by pasting [window.navigator.languages](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/languages) into your browser console (press F12 and select Console). It will return to you a list of country codes supported by your browser. If you can please delete the extra ones when copy-pasting, otherwise I'll try to filter them based on your first answer.

**Warning: some website may suggest you not to write anything in your browser Console. The "command" `window.navigator.languages` as documented here https://developer.mozilla.org/en-US/docs/Web/API/Navigator/languages will only return the code of the languages configured in your browser. If you are somewhat paranoid you can open the console into an empty window in Incognito mode.**

In the same form there's an extra field where you can ask anything about the process.

As I see the issue, I'll try to create anything you need as soon as possible (it could be minutes, it could be a couple of weeks... remember that I'm doing this for free :) be patient).

Once I've done I will close the issue and create a [Discussion](https://github.com/nico9889/OneNote2XournalppAddon/discussions) related to the translation, where you can freely discuss with other people about the translation (though it may be not necessary).

You will be notified by email about the update.

# The "hard" part
Now that the files exists, you'll find them in the [`_locales`](https://github.com/nico9889/OneNote2XournalppAddon/discussions) folder in the repository, pre-populated with the strings ID.

Open the `messages.json` related to your language, then click on the `Edit` button (the one with a pencil icon) on the top-right of the file preview.

This will automatically create a copy of the entire project on your GitHub account, where you can freely work and make your changes.

To translate the add-on you need to populate every `message: ""` field for every string ID.
You may want to refer to the English version as an example: https://github.com/nico9889/OneNote2XournalppAddon/blob/main/_locales/en/messages.json.

If you want a nice interface and reduce the risk of mistakes, you can make a copy of both the English and your language `messages.json` on your desktop, and open those with [POEdit](https://poedit.net/) (first the file in your language, then it will ask you to load the English one). After editing you can save the changes, and copy the content back into the GitHub Editor.

Save the changes on GitHub, this requires a "Commit message" which is a short description of what you have done.

After saving the changes on your copy of the repository it will appear a button "Make a pull request".

Click that button to make a request to merge your changes into the main repository.

**Translations will be verified with automated tools**, if everything is ok the changes will be approved and merged into the main repository, otherwise we will discuss what need to be changed. Before approving the changes I may provide a preview version of the add-on so that you can try it and check that everything works as expected.

# "F.A.Q."

## Wait, I know how Git and GitHub works, do I need to make all the steps manually as described?
Obviously no, you can skip the "Language request" part. If you know Node.js you can create the required folder and run the command `npm run build`, so `messages.json` will be automatically created, otherwise you can make a copy the English version and edit that copy. Just be sure to set the language and/or the country code(s) correctly.


Additional information can be found here: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Internationalization