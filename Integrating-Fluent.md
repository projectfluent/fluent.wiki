Fluent is designed to be [minimalist, modular and composable](https://github.com/projectfluent/fluent/wiki/Design-Principles).  It's a low-level toolbox on top of which higher-level abstractions can be built.  The Fluent API is simple and unopinionated.  It doesn't make many assumptions about the stack it's going to be integrated into.  This allows great flexibility and makes Fluent a good choice for many different use-cases.

With time, frequently used boilerplate may become part of Project Fluent, preferably as small independent modules.  Some modules may also serve as _meta_ modules and pull other smaller modules together for a more complete solution.

Integrating Fluent into your project will likely require writing some glue code.  Because you'll write that code yourself, it has a much better chance of fitting well into the rest of your stack.  What follows is an overview of areas which may require consideration.  We're trying to offer modular and composable solutions to all of them.

## Formatting Translations

_Problem_: You need to parse translation resources and format translations to be able to show them in the UI.  Formatting may involve interpolating external variables, selecting the right plural form or formatting dates according to the user's locale. 

_Solution_: [fluent](https://github.com/projectfluent/fluent.js/tree/master/fluent) in JavaScript.

## Language Negotiation

_Problem_: You need to choose the best language among the ones your project is available in to show to the user, according to the browser preferences the user has set.

_Solution_: [fluent-langneg](https://github.com/projectfluent/fluent.js/tree/master/fluent-langneg) in JavaScript.

## Locale Data

_Problem_: Your project supports a large number of locales many of which are not well supported natively by the browsers or the OS.

_Solution_: [fluent-intl-polyfill](https://github.com/stasm/fluent.js/tree/master/fluent-intl-polyfill) in JavaScript, 
or the more complete [Intl.js](https://github.com/andyearnshaw/Intl.js/) polyfill.

## Fetching Translations

_Problem_: You need to fetch translations dynamically on the client after the language negotiation is done.  Or you want to spit translations per-view and load them only when required.  Or you need to render one view on the server-side.  Or you want to fetch _most_ of the translations asynchronously but bundle the _Please wait…_ UI in all supported languages together with the app so that it's always available.  Or… _(you get the idea)_.

_Solution_: Write your own code.  Fluent doesn't provide any IO methods and expects that the developer will supply the proper translations to it.  Even the [React bindings for Fluent](https://github.com/projectfluent/fluent.js/tree/master/fluent-react) rely on the developer creating a wrapper component for fetching translations.  This allows for maximum flexibility.

## Extraction

_Problem_: You'd like to put your source copy in the source code and then have a script automatically extract it into an updated translation resource.

_Solution_: None yet, but we're working on designing the [extraction from source](https://github.com/projectfluent/fluent.js/wiki/React-bindings-for-Fluent#future-plans-extraction) in `fluent-react`.

## Localization Cycle

_Problem_:  You'd like to notify localizers when translations require updating or create a build-step which merges each locale's localization files with your source language, thus providing a rudimentary build-time fallback mechanism.  Or you'd like to perform a similar fallback optimization in a ServiceWorker which would benefit from knowing the current user's preferred language fallback order.

_Solution_:  None yet. Fluent is designed to be agnostic with regards to the localization cycle and can be used with any process.  We'd like to see the ecosystem of tools around Fluent grow organically.  We've created [fluent-syntax](https://github.com/projectfluent/fluent.js/tree/master/fluent-syntax) in JavaScript, [python-fluent](https://github.com/projectfluent/python-fluent) in Python and [fluent-rs](https://github.com/projectfluent/fluent-rs) in Rust to provide the building blocks.  We'll be happy to consider 

## Authoring Translations

_Problem_: You'd like to have a nice tool for localizing Fluent translation files.  Your localizers are not developers and they prefer easy-to-use GUI <acronym title="Computer-Assisted Translation">CAT</acronym> tools.

_Solution_:  Mozilla develops [Pontoon](https://pontoon.mozilla.org/) which is a beautiful and usable web-based translation tool.  Fluent support in Pontoon is [on the way](https://github.com/mozilla/pontoon/pull/518).
