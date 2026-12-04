---
title: Customize error pages
eleventyNavigation:
  key: Customize error pages
  parent: Customization
  order: 1
---

We recommend that you create custom pages for your errors (HTTP codes 404, 500, and others). You can configure them at
different levels.

## Web server

- [Apache](https://httpd.apache.org/docs/2.4/custom-error.html)
- [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/Options.html)

## Application

Depending on your application, see the following partial list:

- [CakePHP](https://book.cakephp.org/3/en/development/errors.html)
- [Django](https://docs.djangoproject.com/en/dev/topics/http/views/#customizing-error-views)
- [Express.js](https://expressjs.com/en/guide/error-handling.html)
- [Flask](https://flask.palletsprojects.com/en/stable/errorhandling/#custom-error-pages)
- [Laravel](https://laravel.com/docs/6.x/errors)
- [Macaron](https://go-macaron.com/middlewares/templating#response-status-error-and-redirect)
- [Phoenix](https://hexdocs.pm/phoenix/custom_error_pages.html)
- [Sinatra](http://sinatrarb.com/intro.html): _Error Handling_ section
- [Symfony](https://symfony.com/doc/current/controller/error_pages.html)

## Tips

- Track the traffic on these pages. If visits to your error pages increase sharply, then you can find the cause of the
  problem faster.
- Display links to other pages so that visitors can continue browsing.
- Set up a contact form so that visitors can reach you.
