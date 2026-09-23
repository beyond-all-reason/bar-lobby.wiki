**Note: This version is a draft reflective of pending changes. This notice will be removed when those changes are applied. You can view past revisions to this file in the meantime.**

***

# Internationalization
A core requirement for the development of ``bar-lobby`` is that it natively supports translations anywhere the text will be displayed to the user. Thankfully, due to the nature of our Vue-based reactive UI, we can swap strings between languages easily using the ``vue-i18n`` library. For further reading of how to use the library specifically, [you can review its guide](https://vue-i18n.intlify.dev/guide/essentials/started.html).

There is a specific way to access translation strings. The below information is here so you can ensure your Pull Requests are not held up for missing translation strings, and to ease new developers into understanding how to use them.

All translation in the client goes through a **single, shared** instance of ``vue-i18n``, provided by ``@renderer/i18n``. That shared instance automatically follows the language the user has selected in Settings. You should never create your own instance (for example with ``createI18n``), and you should never need to set the language yourself.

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

Inside of the ``<script>`` area of the code, there is no need to use the double curly braces, and the ``t()`` function works the same way by providing a string that matches the current language selected. However, ``t()`` gives back a plain string for the language selected *at the moment it is called*. To keep up with language changes, wrap script-side translations in a ``computed`` so they are re-evaluated when the language changes (see [Translate When Displayed, Not When Defined](#translate-when-displayed-not-when-defined) below).
```ts
import { computed } from "vue";

const tooltips = computed(() => ({
    button: t("lobby.controls.button.click-me"),
}));
```

## Inside ``.ts`` Files
If you need a translation string from within a non-SFC file (for example, ``tachyon.store.ts``), import ``t`` directly from ``@renderer/i18n``. It is the same translation function that components use, backed by the same shared instance, so it always uses the currently selected language.
For example:
```ts
import { t } from "@renderer/i18n";
...
notificationsApi.alert({ text: t("path.to.my.string"), severity: "error" });
```
Do **not** call ``t()`` at the top level of a ``.ts`` file (for example, when building a constant list or a default value in a store). That code runs only once when the file is first loaded, which may even be before the user's language setting has been loaded, so the string would never update. Store the translation *key* instead, and call ``t()`` when the text is needed. See the next sections for how.

## Translation Keys Are Checked
The ``t`` function only accepts keys that actually exist in the English language file. If you misspell a key, reference one that hasn't been created yet, or point at a group of strings instead of a single string (for example ``"lobby.controls"``), the project will fail to type-check (``npm run typecheck``), and your editor will underline the mistake.

When a key is stored in data rather than written directly inside ``t()``, give it the ``TranslationKey`` type instead of ``string`` so it is checked as well:
```ts
import { type TranslationKey } from "@renderer/i18n";

type MenuItem = { labelKey: TranslationKey; action: () => void };

const items: MenuItem[] = [
    { labelKey: "lobby.controls.button.click-me", action: doSomething },
];
```

## Translate When Displayed, Not When Defined
Because ``t()`` returns a plain string, anything translated once and then kept around will stay in the old language when the user switches languages. This commonly happens with:
- constants at the top of a ``.ts`` file,
- arrays or objects built directly in ``<script setup>`` (outside of a ``computed``),
- values written into a store.

Instead, keep the **key** in your data and call ``t()`` where the text is actually displayed: in the ``<template>``, inside a ``computed``, or inside a function that runs when the text is needed.
```ts
// Avoid: translated once, never updates
const items = [{ label: t("lobby.controls.button.click-me") }];

// Prefer: store the key...
const items: { labelKey: TranslationKey }[] = [{ labelKey: "lobby.controls.button.click-me" }];
```
```ts
// ...and translate it when displayed
<div v-for="item in items">{{ t(item.labelKey) }}</div>
```
For components that take a label property name, such as ``<Select>``, pass a function so each label is translated when shown:
```ts
<Select :options="items" :optionLabel="(item) => t(item.labelKey)" />
```
One exception: if a translated string is only used as a starting value that the user can then edit (such as a default battle title), it is fine to translate it once.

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
Once you have saved the changes to ``lobby.json``, you then need to run the generate script, ``npm run generate-i18n-assets``. It will update the renderer's language files to match the changes made to the language files, which will subsequently allow you to access the newly added string. Until the script has been run, the new key does not exist as far as the code is concerned, and using it will cause a type error. The generated files should be committed along with your changes; the automated checks on Pull Requests will fail if they are out of date.

You can see that the string is nested in the JSON under ``lobby`` > ``controls`` > ``button`` > ``click-me`` which is why the translation function has to access it using ``'lobby.controls.button.click-me'``.

As a convention, the generated path to the translation string should match where it is used in the source code. This is to ensure that correct translation string can always be located. Only extremely common strings should be re-used between places, as it would be undesirable for a change to a string in one place to incidentally change it in another place unintentionally.

To check your work, turn on Dev Mode in Settings and select the ``Dev (Scrambled)`` language. Every translated string will appear with its letters scrambled, so any text that still reads normally has not been translated. Switching the language should also update your new text immediately, without restarting the client.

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
