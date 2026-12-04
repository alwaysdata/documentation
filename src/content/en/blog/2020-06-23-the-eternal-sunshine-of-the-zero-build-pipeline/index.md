---
title: "A new hope for frontend development: goodbye, build!"
description: "Serve frontend dependencies without an intermediate build"
date: 2020-06-23
authors: ["Matthias Dugué"]
---

Over the years, frontend web development has become an obstacle course. It has become more complex in terms of both
tools and frameworks, and you have surely faced *JavaScript fatigue* because of the fast growth of the whole ecosystem.

So hold on: in 2020, we go back in time! The future is already here, and it looks bright 🤩!

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExMTBlYjhnb2xoZnF4cHJ5OG5zdzNkaTJwbWQycWhuazAxdThvaXpxNiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3o6Mbn3J84dYw00DVm/giphy.gif)

## In the beginning was JavaScript

Then everything sped up. With the arrival of Node.js, JS became *the* new challenger. The ability to run
JavaScript on both the *backend* and the *frontend* greatly simplified the development of many tools, new (small)
libraries, and new environments. Driven by the *NPM Registry*, it spread quickly, and it's now the *de facto* language
for all *frontend* development tools and for the distribution of dependencies.

Then came reactive *frontend* frameworks, such as *React*, *Vue.js*, or *Svelte*. With their smart architectures,
they're currently the fastest UI libraries to develop complex interfaces in the browser.

Finally, the *PWA* era. We now develop web applications with web technologies, but they aren't necessarily tied to
websites. They're applications like any other. You can install them, they run in *chromeless* browsers such as
Electron or WebViews, and they're as good as native versions.

It's 2020, and we now think outside the browser: JavaScript runs everywhere, we develop applications with web
technologies, and we apply the same patterns as for native development. All of this comes with the same caveats: as
the JS ecosystem grows, the dependencies of our applications grow too. We now *compile for the web*, as for native
development.

However, there's a small but significant difference: we stream our applications. When you serve a web application, you
still use the fundamentals of the web: your server sends an HTML page, which in turn requests its resources (images,
JS, fonts, and CSS). Every day, we send tons of *GB* to the browsers of our users, and it's time to stop the bleeding,
by tackling the problem at design time!

## The original sin: *packing*

In the early days of web applications, we had a new model to distribute pieces of JavaScript across projects as small
libraries: *CommonJS*. It was so modern that it became the standard for module distribution in the Node.js
environment. The main problem was that the VM of our browsers couldn't understand or use this format.

So we started to develop *loaders*, which load CommonJS modules and inject them into our main pages. But this quickly
led to another problem: we served too many dependencies to the browser, which increased connection costs.

So we created *bundlers*, such as [Webpack](https://webpack.js.org/). They collect all of the dependencies and modules
of your application and produce a single JS file that your browser can run. They quickly became *packers* too: they let
you apply changes and optimizations to your builds, and add mechanisms to import much more than JS dependencies!

Then we added preprocessors and transpilers, to write in new languages that compile to JavaScript (such as
CoffeeScript or TypeScript). Then came new tools for more optimizations, which split resources into small chunks and
serve them only on demand. Because performance took a serious hit.

Our development tooling is now more complicated than ever. We're in an endless race to add new tools that help us
deal with performance problems. We created them because we needed them, but our build chain is now a horribly bloated
process. It's very hard to understand, and it takes forever to start and compile each time that you start a project or
save a file.

Is this situation still justified?

## Welcome to 2020: *zero build pipeline*

So let's go through the list. What do we have in our toolbox today?

1. *Native ES6 modules*: sorry, CommonJS, but your descendant, the *ES6 module*, is much more efficient. Both
   [Node.js](https://nodejs.org/api/esm.html) and [browsers](https://caniuse.com/#feat=es6-module) support it natively.
   There's no longer any reason to avoid it.
2. *Precompiled libraries*: [TypeScript](https://www.typescriptlang.org/) is more and more common[^1], and many new
   libraries use this language. Even when developers write them in VanillaJS, these modules can be optimized outside
   our toolchain and distributed in a production version. We don't need to handle this on our side in *our* project.
3. *A large ecosystem*: NPM is one of the largest dependency registries in the world. The whole JavaScript and
   TypeScript universe is full of excellent tools and useful libraries, ready to use without bundling them in our
   final build.
4. *HTTP/2*: version 2 of the protocol is widely available and supported, and it reduces the cost of many requests.
   Thanks to the protocol optimizations, it's probably more efficient to serve many small files over HTTP/2 than a
   single large file. Caching adds another benefit.
5. All of our tools, from Unix commands to dedicated *frontend* applications, offer a *CLI*, which lets you build
   advanced pipelines.

So this toolbox offers many possibilities. Intuitively, it leads us to **bare modules devtools**. Here are the simple
ideas behind the concept:

1. We use modules as they're distributed, in their ES6 module format, without packing or bundling them.
2. We rely on HTTP/2 to serve resource files efficiently and keep performance high.
3. We stick to 0 ms to start the development environment: we serve only raw files and modules, and we don't change them
   in a *development* context.
4. We preprocess and postprocess our source files directly with CLIs (or with native tools) to avoid creating new
   complex toolchains.

On May 5, version 2 of [Snowpack](https://www.snowpack.dev/#get-started) was released, and it's exactly what we needed
to implement this concept! This new tool is both a development tool and a build tool. The development tool lets you run
your applications in development mode with no startup time, no *packing*, and fast updates. The build tool lets you
define and *pipe* tools to prepare your resources for production versions when needed.

## You ain't seen nothing yet!

![](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExa2Fid2ZheWNtZ290ZDE3c2dzeTk1emZpZmZpenc5bjU1Mjd5MzFjNCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3o6ozsTeR2bs1hjBU4/giphy.gif)

First, install *Snowpack* as a dependency of your project:

```sh
cd my-project
npm install --save-dev snowpack@next
```

That's it! It's now ready to handle your development process.

### Development tools

*Snowpack* scans your project for `import` statements. Then it copies the resources from the `node_modules` directory of
the project, or installs them directly, into a `web_modules` directory.

From there, you can serve your resources as web modules and import them into your page:

```html
<html lang="en">
  <body>
    <canvas id="canvas"></canvas>
    <script type="module">
      import confetti from '/web_modules/canvas-confetti.js';

      confetti.create(document.getElementById('canvas'))({
        particleCount: 200,
        spread: 200
      })
    </script>
  </body>
</html>
```

You must declare your scripts in the HTML with the `type=module` attribute to enable ES6 module mode. Your resources
are imported from the `web_modules` directory at the root.

Run the snowpack installation from your project directory: the `web_modules` folder fills up with your dependencies. You
can also manage them [from your package.json file](https://www.snowpack.dev/#webdependencies) and with the
[snowpack configuration entries](https://www.snowpack.dev/#config-files).

In *development mode*, this configuration lets you declare useful features, such as mount directives. They act like
Unix mount points, and let you serve any element that you want from the integrated development server:

```json
{
  "snowpack": {
    "scripts": {
      "mount:public": "mount public --to /",
      "mount:web_modules": "mount web_modules"
    }
  }
}
```

Then run `snowpack dev` to get a full development server, which serves your resources with an embedded *LiveReload*.
With the `dev` command, you don't even need to update the paths yourself: follow the usual syntax, such as
`import * as React from 'react'` in your JS files, and Snowpack converts the path on the fly.

At *build* time, Snowpack only copies your files, so you can deploy them however you want. It also adds a `--bundle`
option, which passes your output files to Parcel to optimize your production versions with an existing ecosystem.

You can also define your own *snowpack* scripts to customize your build pipelines, for example:

```json
{
  "scripts": {
    /* Build JS and JSX files with Babel */
    "build:js,jsx": "babel --filename $FILE",
    /* Pass CSS to PostCSS */
    "build:css": "postcss"
  }
}
```

---

The old model no longer fits our modern constraints. With the technologies available today, we no longer need to pack
and bundle our applications with their dependencies. Instead, we can focus on development rather than tooling.

This approach has a good philosophy: it relies on existing tools to maintain cross-compatibility (it works with Parcel,
Rollup, and Babel under the hood), it imposes no constraints, so you can fall back on any other *build* tool if you
need to, and it's fast.

Snowpack is the first contender in this new universe, with many interesting features, such as `import-maps`, request
proxying, and *HMR*. Other alternatives will surely appear soon[^2], and now is the right time to jump on the
*bare modules development* train!

[^1]: Did you know that you can run TypeScript directly on alwaysdata servers with [Deno](/en/docs/web-hosting/languages/deno)?
[^2]: Vue.js has already started to work on its own tool for Vue.js: [Vite](https://medium.com/@wearethreebears/getting-started-with-vite-a-no-bundler-dev-environment-for-vue-js-217a6eb7c9d0).
