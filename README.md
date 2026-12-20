# Springtint

A refreshing green theme for VS Code, inspired by the classic Source Insight color palette.

## What you'll notice

- **Classic syntax colors.** Purple italic comments, deep-blue control flow
  and strings, and red numbers give different parts of the code a distinct
  look. Strings keep the editor background.
- **Highlights for reading C and C++.** Recognized macro references are red,
  function parameters are underlined, and inactive branches such as `#if 0`
  are gray.
- **Easy-to-spot matches.** Search results use yellow highlights, while
  symbol references use light blue.

## Install

1. In VS Code, open **Extensions** and search for **Springtint**.
2. Select **Springtint** and click **Install**.
3. Open **Preferences: Color Theme** and choose **Springtint**.

If you already have the `.vsix`, run **Extensions: Install from VSIX...**
from the Command Palette, then choose **Springtint** as your color theme.

## Customize

To adjust a color without modifying the theme, use your VS Code settings.
For example, if you prefer a clearer separation between the editor and the
sidebar, add the following to your user settings. The changes apply only
when Springtint is selected:

```json
{
    "workbench.colorCustomizations": {
        "[Springtint]": {
            "sideBar.background": "#FAFCFA",
            "sideBar.border": "#94AB98",
            "modernSideBar.background": "#FAFCFA",
            "modernSideBar.border": "#94AB98"
        }
    }
}
```

See the [VS Code color theme guide](https://code.visualstudio.com/docs/configure/themes#_customizing-a-color-theme)
for more workbench and syntax color overrides.

## Syntax highlighting

Springtint does not require another extension for basic syntax colors. When a
language extension supplies semantic highlighting, Springtint can also style
roles such as macro references and function parameters. If colors differ from
what you expect, check the file's language mode and whether semantic
highlighting is enabled for that language. User and workspace color overrides
can also change the result.

## Contribute

The palette lives in [springtint-color-theme.json](./themes/springtint-color-theme.json).
For syntax changes, use **Developer: Inspect Editor Tokens and Scopes** to
see which rules apply. When reporting an unexpected color, include the
language, a small code example, and the token or scope shown by the inspector.
See the [changelog](./CHANGELOG.md) for release notes.

## Credits and license

Springtint is based on GitHub Light Default from
[GitHub Theme 6.7.0](https://github.com/primer/github-vscode-theme/tree/v6.7.0).
Released under the [MIT License](./LICENSE).
