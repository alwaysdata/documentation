# Validation

* Ensure modified files pass `prek` validation.

# Translating content into English

* An `aldjango` repository must exist in the parent directory (`../aldjango`). Stop if it is missing.
* Run `git pull` in `../aldjango` before translating. Stop if it fails.
* Use `../aldjango/locale/en/LC_MESSAGES/django*.po` to translate administration interface labels and to reuse existing terminology.
