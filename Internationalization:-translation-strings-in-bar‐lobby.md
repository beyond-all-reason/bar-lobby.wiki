# Internationalization
A core requirement for the development of ``bar-lobby`` is that it natively supports translations anywhere the text will be displayed to the user. Thankfully, due to the nature of our Vue-based reactive UI, we can swap strings between languages easily using the ``vue-i18n`` library. For further reading of how to use the library specifically, [you can review its guide](https://vue-i18n.intlify.dev/guide/essentials/started.html).

There is a specific way to access translation strings. The below information is here so you can ensure your Pull Requests are not held up for missing translation strings, and to ease new developers into understanding how to use them.

## Inside Single-File-Components
Generally, most translation will happen right in the UI components. These are called Single File Components in Vue parlance, meaning that they can contain UI elements, scripting, and styling all in a single file. These will generally end with a ``.vue`` extension.

To add translations to these components, we first import the library and then create a reference to it. This is done inside ``<script setup>``.
```ts
<script setup>
import { useTypedI18n } from "@renderer/i18n";
const { t } = useTypedI18n();
</script>
```
At this point, you can now use translatable strings in both the ``<template>`` and ``<script>`` sections.
From within the ``<template>`` section of the component, you reference the ``t`` function (from the constant we defined) along with the reference to an appropriate translation string.
For example, an untranslated Button element might look like this:
```ts
<Button>Click Me!</Button>
```
Assuming we've defined a string for multiple languages as ``lobby.controls.button.click-me`` (see below on how to do this), then the button becomes:
```ts
<Button>{{ t("lobby.controls.button.click-me") }}</Button>
```
While the client is running, the string inside the ``<Button>`` element will change according to whatever language is currently selected.

Inside of the ``<script>`` area of the code, there is no need to use the double curly braces, but the ``t()`` function works the same way by providing a string that matches the current language selected.
```ts
const tooltips = {
    button: t("lobby.controls.button.click-me")
}
```

## Inside ``.ts`` Files
If for some reason you need a translation string from within a non-SFC file (for example, ``tachyon.store.ts``), the method to access it is slightly different. First, import ``setupI18n`` and then near the top of the file, you need to create a ``i18n`` constant to access the library. Then you can access the translation function with ``i18n.global.t()``.
For example:
```ts
import { setupI18n } from "@renderer/i18n";
...
const i18n = setupI18n();
let myString = i18n.global.t('path.to.my.string');
```

# Creating New Translation Strings
In order for the translation function to provide the correct string for the selected language, it must first exist. Once they exist, however, autocomplete should offer suggestions to you based on what string it thinks you are trying to access, which is very convenient. Accordingly, once you have identified some strings that are needed, it's time to create them!

To create a new translation string, you want to first edit the ``./lang/en/lobby.json`` to include the new strings. Note that is a _different_ file from ``./src/renderer/assets/languages/en.json``, which should **not** be manually edited.

Our button above, for example, our required string would look like below.
```json
{
    "lobby": {
        "controls": {
            "button": {
                "click-me": "Click Me!"
            }
        }
    }
}
```
Once you have saved the changes to ``en.json``, you then need to run the generate script, ``npm run generate-i18n-assets``. It will update the renderer's language files to match the changes made to the language files, which will subsequently allow you to access the newly added string.

You can see that the string is nested in the JSON under ``lobby`` > ``controls`` > ``button`` > ``click-me`` which is why the translation function has to access it using ``'lobby.controls.button.click-me'``.

As a convention, the generated path to the translation string should match where it is used in the source code. This is to ensure that correct translation string can always be located. Only extremely common strings should be re-used between places, as it would be undesirable for a change to a string in one place to incidentally change it in another place unintentionally.

## Interpolated Strings
As can be seen in the guide, [interpolated strings](https://vue-i18n.intlify.dev/guide/essentials/syntax.html#interpolations) are a powerful way to provide flexibility to translation. Make sure to use these when appropriate so the translations will make more sense in all languages.
```ts
//inside the language file
"team-is-ready": "Team {id} is ready!"
```
```ts
//inside the component
<Team :display-name="t('lobby.team-is-ready', {id:12})" />
//or
<Team>{{ t('lobby.team-is-ready', {id:12}) }}</Team>
```
Which would result in this "Team" component receiving a ``display-name`` property with "Team 12 is ready!" as a string for this particular language.