- [Custom Font Properties](#custom-font-properties)
  - [Font Name](#font-name)
  - [Font URL](#font-url)
  - [Local Name](#local-name)

------------------------------------

Wudooh allows you to add and use custom fonts in addition to the many fonts it comes preinstalled with.

This allows you to use your own favorite fonts into your Wudooh experience without requiring them to be preinstalled.

**NOTE: The Custom Fonts feature is in beta, some things may not work as intended or be changed in the future**

Wudooh does this by "injecting" your fonts using a [CSS `@font-face`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face) for every CustomFont into all the pages you visit. 

All the fonts are placed into a single `<style>` element into each page's `<head>` so that the page can successfully resolve the font's name and source when Wudooh's updating feature tells it to use your Custom Font.

And just like magic, your Custom Font is recognized and usable across all your pages!

# Custom Font Properties

Custom Fonts have 3 properties:
  - [Font Name](#font-name)
  - [Font URL](#font-url)
  - [Local Name](#local-name)

## Font Name



## Font URL

## Local Name


