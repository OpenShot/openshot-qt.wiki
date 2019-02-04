This document contains all the steps needed for a new release of OpenShot Video Editor. Many things need to happen in a specific sequence during a release, and this is my attempt to document the process.

## Call for Translations
Before we can start the release process, we need to update the POT translation template (https://github.com/OpenShot/openshot-qt/blob/develop/src/language/OpenShot.pot), which contains all translatable strings contained in OpenShot. Run the following script to update the template file:

`python3 src/language/generate_translations.py`

Once the OpenShot.pot file is updated, merge this change into the `develop` branch. [LaunchPad](https://translations.launchpad.net/openshot/2.0/+translations) will automatically detect a change in this file, and make the new translations available on their website. Translators can use LaunchPad to translate these English phrases and words into their own languages. If you are interested in helping translate OpenShot, [instructions](https://github.com/OpenShot/openshot-qt/wiki/Become-a-Translator) are available.