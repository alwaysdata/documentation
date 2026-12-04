---
title: Create your own application installation script
eleventyNavigation:
  key: Create an installation script
  parent: Marketplace
  order: 1
---

Any user can offer a script, in the *language of their choice*, that lets users install their application. The script
runs with the *permissions of the account where the installation takes place*, and it must start with a comment in YAML
format.

![](images/create-script.png)

Scripts consist of two parts:

* the **dataset** in YAML format, which configures the site and asks the user for the information that the script needs
  (the `FORM_*` variables). It has four sections:
  * **site**: see the [API documentation](https://api.alwaysdata.com/v1/site/doc/), which lists all of the options.
  * **database**: mysql, postgresql, rabbitmq.
  * **requirements**: specify the blocking conditions that can cause issues on some hosting plans or packs.
  * **form**: all of the variables requested from the user who creates the site—for example, site title, administrator
    username, email address, and administrator name.
* the **script** itself.

## Environment variables

| Variables | Description | Example |
| --- | --- | --- |
| USER | Account name | `foo` |
| HOME | Account root for the script | `/home/foo/example/` |
| APPLICATION_NAME | Application name | |
| INSTALL_URL | Site address | `foo.example.net/test` |
| INSTALL_URL_PATH | Site root (base URL) | `/test` |
| INSTALL_URL_HOSTNAME | Site hostname | `foo.example.net` |
| INSTALL_PATH_RELATIVE | Relative path from the account root (without a trailing slash) | `example` |
| INSTALL_PATH | Absolute path (without a trailing slash) | `/home/foo/example` |
| DATABASE_USERNAME | User that connects to the database (generated automatically) | `foo_*` |
| DATABASE_PASSWORD | Password of the user that connects to the database (generated automatically) | |
| DATABASE_NAME | Site database (generated automatically) | `foo_*` |
| DATABASE_HOST | Hostname of the database server | `mysql-foo.alwaysdata.net` (MySQL database) |
| SMTP_HOST | Hostname of the email sending server | `smtp-foo.alwaysdata.net` |
| RESELLER_DOMAIN | Root domain used by the hosting provider | `alwaysdata.net` |
| FORM_* | Other variables explicitly requested from the user in the "form" section of the YAML dataset | |
| PORT | Specific port for sites of the User program, Node.js, Elixir, .NET, and Deno types | |
| `::` or IP | Specific IP for sites of the User program, Node.js, Elixir, .NET, and Deno types (prefer `::` to IP) | |

If you need other variables, open a [support ticket](https://admin.alwaysdata.com/support/add/).

### Notes and tips

* The script must start with `set -e` so that it stops when it fails.
* We recommend that you specify the **language version** (PHP, Python, Ruby, Node.js, and Elixir). Then the script
  doesn't depend on the default configuration of the account.
* The root directory that the user specifies (`INSTALL_PATH`) is the root for the script. By default, the system runs
  `export HOME=`.
* To make an installation script public, you must specify the `disk` condition in `requirements`.
* Request as little information as possible so that the script stays short. *Users can edit the configuration of their
  application later.*
* To add an **optional** form field, set the `required` option to `false`. If the user doesn't enter anything, then the
  field stays empty.
* You can translate the *labels* and *regex_text*. The user sees the form questions in the language selected in their
  administration interface, if you provide that language.

> [!NOTE]
> To make your script available to alwaysdata platform users, select the checkbox that makes it *public*.
> **You must maintain every script marked as public. The alwaysdata team checks it, at a minimum.**

<!-- -->

> [!TIP] Tip
> To make maintenance easier, you can specify a *repository URL*. In this case, after you push your changes to the
> repository, update the application with the dedicated button.

## Examples

1. Odoo installation script

   ```bash
   #!/bin/bash

   # Declare site in YAML, as documented here: https://help.alwaysdata.com/en/docs/development/marketplace/build-application-script/
   # site:
   #     type: user_program
   #     working_directory: '{INSTALL_PATH_RELATIVE}'
   #     command: '.venv/bin/python odoo-bin --config=.odoorc --http-port=$PORT'
   # database:
   #     type: postgresql
   # requirements:
   #     disk: 1400

   set -e

   # https://www.odoo.com/documentation/19.0/administration/install/source.html
   # https://www.odoo.com/documentation/19.0/administration/on_premise/deploy.html#builtin-server
   # https://www.odoo.com/documentation/19.0/developer/reference/cli.html

   export PYTHON_VERSION=3.13
   export NODEJS_VERSION=24

   git clone -b 19.0 --depth 1 https://github.com/odoo/odoo.git .

   npm install -g rtlcss

   # Create virtualenv & install dependencies in it
   python -m venv .venv
   source .venv/bin/activate

   pip install --upgrade pip
   pip install -r requirements.txt

   mkdir -p odoo-data

   # Configuration
   cat << EOF > .odoorc
   [options]
   db_name = $DATABASE_NAME
   db_user = $DATABASE_USERNAME
   db_password = $DATABASE_PASSWORD
   db_host = $DATABASE_HOST
   addons_path = $INSTALL_PATH/addons
   data_dir = $INSTALL_PATH/odoo-data
   email_from = $USER@$RESELLER_DOMAIN
   http_interface = ::
   EOF

   # Install
   python odoo-bin --config=.odoorc --init --no-http --stop-after-init

   # Default credentials for first login: admin / admin
   ```

   The `disk:1400` condition specifies that the Odoo installation needs 1,400 MB of disk space. The free plan (Free)
   doesn't have enough disk space.

2. Backdrop installation script

```bash
#!/bin/bash

# Declare site in YAML, as documented here: https://help.alwaysdata.com/en/docs/development/marketplace/build-application-script/
# site:
#     type: php
#     path: '{INSTALL_PATH_RELATIVE}'
#     php_version: '8.5'
# database:
#     type: mysql
# requirements:
#     disk: 60
# form:
#     language:
#         type: choices
#         label:
#             en: Language
#             fr: Langue
#         choices:
#             de: Deutsch
#             en: English
#             es: Español
#             fr: Français
#             it: Italiano
#     site_name:
#         label:
#             en: Site name
#             fr: Nom du site
#         max_length: 255
#     email:
#         type: email
#         label:
#             en: Email
#             fr: Email
#         max_length: 255
#     admin_username:
#         label:
#             en: Administrator username
#             fr: Nom d'utilisateur de l'administrateur
#         regex: ^[ a-zA-Z0-9.+_-]+$
#         regex_text:
#             en: "It can include uppercase, lowercase, numbers, spaces, and special characters: .+_-."
#             fr: "Il peut comporter des majuscules, des minuscules, des chiffres, des espaces et les caractères spéciaux : .+_-."
#         max_length: 255
#     admin_password:
#         type: password
#         label:
#             en: Administrator password
#             fr: Mot de passe de l'administrateur
#         min_length: 5
#         max_length: 255

set -e

# https://docs.backdropcms.org/documentation/system-requirements
# https://github.com/backdrop-contrib/bee/wiki/Usage

wget --no-hsts https://github.com/backdrop-contrib/bee/releases/download/1.x-1.1.0/bee.phar
php bee.phar download-core
php bee.phar install --db-name=$DATABASE_NAME --db-user=$DATABASE_USERNAME --db-pass=$DATABASE_PASSWORD --db-host=$DATABASE_HOST --username=$FORM_ADMIN_USERNAME --password=$FORM_ADMIN_PASSWORD --email=$FORM_EMAIL --site-mail=$USER@$RESELLER_DOMAIN --langcode=$FORM_LANGUAGE --site-name=$FORM_SITE_NAME --auto
```

Use the `regex_text` condition to explain each `regex` in words.
