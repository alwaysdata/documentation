---
title: WordPress
eleventyNavigation:
  key: WordPress
  parent: Marketplace
  order: 2
---

- [Activate the HTTP cache on WordPress](/en/docs/web-hosting/sites/customizing/activate-http-cache-on-wordpress/)

## Migrate from another hosting provider

You need to edit the following items:

- the _siteurl_ and _home_ parameters in the `_options` table of the database.
- the `/home/[account]/path/to/the/application/wp-config.php` file, at the root of the application.

## Recommendations

Because WordPress is popular, it's a primary target for hackers. Follow these recommendations:

- Update _WordPress_ and its plugins regularly.
- Before you install a plugin, check its bug reports and security vulnerabilities.
- Set up the [specific profile](/en/docs/web-hosting/sites/customizing/waf/#available-profiles) of our WAF.
- Use a prefix other than _wp__ for the names of your tables. To change this value on a WordPress site that's already
  deployed, edit the `_options` table and the `/home/[account]/path/to/the/application/wp_config.php` file.
- Delete inactive themes and plugins.
- Delete the readme.txt file at the root of your application. This file contains the current version of your
  WordPress, which helps attackers find exploitable security vulnerabilities.
- Edit the `/home/[account]/path/to/the/application/wp-content/themes/theme_name/functions.php` file of your theme, and
  then add:

    ```php
    remove_action("wp_head", "wp_generator");
    ```

    This line hides the version number in the generator meta tag. To hide login errors, add:

    ```php
    add_filter('login_errors',create_function('$a', "return null;"));
    ```

- Delete the "admin" account that WordPress creates by default.
- Apply [other rules](/en/docs/web-hosting/sites/troubleshooting/clean-up-a-site/#3-remove-the-infection-vectors).

---

## Useful links

- [iThemes Security](http://wordpress.org/plugins/better-wp-security/): improves the security of your WordPress site
- [WordFence](https://wordpress.org/plugins/wordfence/): scans your site for vulnerabilities, and provides a WAF and
  other tools to secure your WordPress interface
