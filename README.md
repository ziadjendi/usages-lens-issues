<p align="center"><img src="images/icon.png" width="96" alt="Usages Lens icon"></p>

# Usages Lens: Kotlin + TypeScript

Usage and implementation counts next to every class, interface, object, function and
property in Kotlin and TypeScript, in VS Code and Cursor. Click a count to see where it is used.

This repository is the home of the extension: report wrong counts, suggest ideas and ask questions here.
The source code is not public at the moment.

![Usages Lens on Kotlin code](images/screenshot-inline.png)

Or above the declaration, on a line of its own (`"usagesLens.position": "above"`):

![Usages Lens counts above the declaration](images/screenshot-kotlin.png)

![Usages Lens on TypeScript code](images/screenshot-typescript.png)

## Install

- **Cursor**: Extensions panel, search for "Usages Lens", or see it on
  [Open VSX](https://open-vsx.org/extension/ziadjendi/usages-lens).
- **VS Code**: Extensions panel, search for "Usages Lens", or see it on the
  [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ziadjendi.usages-lens).

For Kotlin you also need a Kotlin language server, such as
[Kotlin by JetBrains](https://marketplace.visualstudio.com/items?itemName=JetBrains.kotlin-server).
TypeScript works out of the box.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `usagesLens.enabled` | `true` | Turns the counts on or off. |
| `usagesLens.position` | `inline` | `inline`: at the end of the declaration's own line. `above`: on a line of its own above the declaration, like IntelliJ. |
| `usagesLens.languages` | `kotlin`, `typescript`, `typescriptreact` | Languages that get counts. Add `javascript`, `javascriptreact` or `java`. |
| `usagesLens.kinds` | class, interface, object, enum, function, method, property, typeAlias | Kinds of declaration that get a count. In TypeScript and JavaScript, a constant that holds a function (`const Page = () => ...`) counts as a function. |
| `usagesLens.showImplementations` | `true` | Also show implementation counts. |
| `usagesLens.showOnOverrides` | `false` | Also show a count above `override` members. |
| `usagesLens.hideZero` | `false` | Hide `no usages`. |
| `usagesLens.wording` | `usages` | `usages` (IntelliJ) or `references` (VS Code). |
| `usagesLens.debug` | `false` | Write every count to the Usages Lens output channel. |

See the [changelog](CHANGELOG.md) for what changed in each version.

## Feedback

- **A count is wrong or missing?** [Report it](../../issues/new?template=wrong_count.yml). Turning on
  `usagesLens.debug` and pasting the output channel lines helps a lot.
- **Have an idea?** [Suggest a feature](../../issues/new?template=feature_request.yml).
- **A question?** [Ask in Discussions](../../discussions) or open an issue.

Click **Watch**, then **Custom**, then **Releases** to hear about new versions.

## Licence

Free to use; see [LICENSE](LICENSE). Not affiliated with JetBrains, Microsoft or Cursor.
