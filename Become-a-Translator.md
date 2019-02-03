If you are a non-English native speaking user of OpenShot and want to help localize and translate OpenShot for your native language, you have come to the right place! In fact, contributing translations for OpenShot is one of the easiest ways to contribute, and only requires a little bit of patience and a web browser.

***
Please do **not** use any automated translation systems (such as Google Translate).
***

## Getting Started with LaunchPad
We currently use the LaunchPad.net website to submit and edit translations for OpenShot. Before you can start translating, you will first need to [register and login](https://login.launchpad.net/+login) to LaunchPad.

## Choose Your Template
OpenShot has two groups of translations (called templates). One for our desktop application (including buttons, menus, windows, errors, etc...), and one for our website (including html, links, content, etc...). 

* **Desktop Application:** https://translations.launchpad.net/openshot/2.0/+translations
* **Website:** https://translations.launchpad.net/openshot/website/+pots/django

## Choose Your Language
Once you are logged into LaunchPad, and have chosen a translation template above, you can choose your language by clicking the [Change your preferred language](https://translations.launchpad.net/+editmylanguages) link or by clicking on your language link. For example, to view the Japanese translations for the OpenShot desktop application, the link would be: https://translations.launchpad.net/openshot/2.0/+pots/openshot/ja/+translate.

## Filter Untranslated Items
By default, LaunchPad displays all translatable text. However, you can easily filter the screen to only show **untranslated items** by using the dropdown at the top left of the page. For example, to view the untranslated Japanese items, the link would be https://translations.launchpad.net/openshot/2.0/+pots/openshot/ja/+translate?start=0&batch=10&show=untranslated.

## Placeholders and Formatting
OpenShot uses a few different types of placeholders in our translations, and some minimal HTML. Please try and preserve these placeholders the best of your ability, or OpenShot will fail and crash when loading them. Here are some example placeholders:
```
"Error loading settings file: %(file_path)s. Settings will be reset."
"Failed to load project file %(path)s: %(error)s"
"Missing File in Clip (%s)"
"Choose the <b>start</b> and <b>end</b> of each clip"
```
In these examples, you would not translate, **%(file_path)s** or **%(path)s** or **%(error)s** or **< b >** or **< / b >**.

## Testing
Once you have submitted the translations to LaunchPad, you will need to wait until those translations are pulled into OpenShot and available for testing. It can speed up the process if you send an email to translate@openshot.org when you have completed a translation, and let us know.