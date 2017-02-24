Bidirectionality is a complex problem in software localization.

Only quite recently Unicode [UAX#9](http://unicode.org/reports/tr9/) introduces means to reliably handle bidirectional text flow and W3C offered [a recommendation for bidi in HTML](https://www.w3.org/International/articles/inline-bidi-markup/).

Project Fluent aims to capitalize on those technologies in order to provide the complete solution to bidirectional software localization.

# Syntax

Fluent Syntax is handling utf-8 and allows for [directional formatting characters](http://unicode.org/reports/tr9/#Directional_Formatting_Characters) to be manually inserted by the translator, but it also follows the W3C recommendations for [inline BiDi markup](https://www.w3.org/International/articles/inline-bidi-markup/) and [How to use Unicode controls for bidi text](https://www.w3.org/International/questions/qa-bidi-unicode-controls) to annotate each embedded string within another string with directional formatting characters.

That means, that any placeable in Fluent Syntax that is a string will be wrapped in FSI/PDI marks in order to instruct the layout that the placeable may have different directionality.

# Variable formatting

Project Fluent uses ECMA402, or ECMA402-like APIs to format numbers, dates and other units into the appropriate script and format.
That means that any numbers passed to a Fluent Message will be formatter to use the correct format, following ECMA402 `Intl.NumberFormat` API, and the same will happen with dates and `Intl.DateTimeFormat`.

In case of strings, as we previously indicated, Fluent will insert directional formatting characters to allow for unknown directionality mixes between the original string and embedded placeables.

# Language negotiation

One of the aspects of language negotiation in Fluent is that we'll try to match user requested locale using the script of choice for the user. It means that locales that can potentially have multiple scripts like `sr-Cyrl` and `sr-Latn` or `zh-Hans` and `zh-Hant` will have their script part be used to inform us on what fallback languages to look for.

Our aim here is to maximize the chance that all text, dates, units, numbers and other elements stay in the same script.

# HTML bindings

Our DOM bindings will be closely following [HTML BiDi recommendations for structural markup](https://www.w3.org/International/questions/qa-html-dir).
