# app

Screens, the parts on them and their state: the interface every app is made of, for the
[Verifiable Build Format](https://verifiableformats.org/vbf/). It is an interface pack: its parts show records of any
kind and know nothing of any area ([Packs](https://verifiableformats.org/vbf/specification/v0/packs)). Screens are
drawn with the A2UI basic catalog, each part with its style ([Rendering](https://verifiableformats.org/vbf/specification/v0/rendering)).

| Kinds                                            | What they are                                              |
| ------------------------------------------------ | ---------------------------------------------------------- |
| `Screen`                                         | A screen, its parts in order and its `state`.              |
| `Text`, `Image`                                  | Words, fixed or computed, and pictures.                    |
| `Button`, `List`                                 | An action, and an entity's records, a row or card each.    |
| `TextField`, `Choice`, `DateField`, `CheckBox`   | Fields, each bound to a value of the screen's state.       |
| `Icon`, `Divider`, `Video`, `Audio`              | An icon, a line, and media to play.                        |
| `Slider`                                         | A field that picks a number between two ends.              |
| `Row`, `Column`, `Card`, `Tabs`, `Modal`         | Containers that lay out other parts, or show them above.   |
| `Design`                                         | How the whole app looks, in CSS. A file has at most one.   |
| `Style`                                          | How one part looks, in CSS, as every part's `style`.       |
| `Glyph`                                          | The picture of an icon: a name of the set, or a path.      |

A screen's `state` names the values it keeps while it is open, each with a JSON Schema type and an optional `start`; a
value without `start` starts empty: an empty text, `false`, `0`, an empty list or an empty object, by its type. Fields
bind to them with a JSON Pointer, actions `set` them, and expressions read them as `state`. Every part but a screen may
have `visible`, and buttons and fields `enabled`, each an expression; a field's `check` lists what its value must be,
with the sentence shown when it is not. A screen may have an address of its own (`path`), with words (`description`) and
a picture (`image`) for search results and link previews, and the design may hold the `icon` of the app, the `language`
its words are written in and the `currency` of its prices: a site is published in that language, while an app speaks the
language of the person using it. A screen may leave its title out (`hide_title`) to show a heading of its own, and a
text field may show `placeholder` words while empty and keep its label only for assistive technology (`label_hidden`),
as a search box does. A button stands out as its `variant` says: `primary` for the main action of a screen, `secondary`,
the default, or `plain` words. Its words are fixed (`label`) or computed (`value`), such as the count of a cart; it may
show an `icon` before them, or the icon alone (`label_hidden`), its words kept for assistive technology. An icon is a
name of the shared set or, for one the set lacks, a `path` drawn in a box of 24 by 24 as SVG path data, which holds only
commands and numbers.

A list shows the records of an entity: a few of their fields (`show`), or a part drawn once for each record
(`template`), such as a card with a picture, a name, a price and a button. That part and the parts inside it read the
record as `item`, and so do the list's `filter`, which keeps the records for which it is true, and its action. The list
orders the records by a field (`sort`), shows at most `limit` of them, and shows its `empty` words while none is left.

Every part may have a `style`, in CSS: the CSS property names in camelCase, as React and React Native write them, with
CSS values, and a number meaning pixels where the property takes a length. A style also sets custom properties
(`--name`) and holds declarations for a state (`:hover`, `:active`, `:focus-visible`, `:disabled`, `:checked`) and for a
media condition (`@media`, on the width or height of the screen, the dark mode, reduced motion, the orientation and
hover). It may instead name a style of the design, or list names and declarations, applied in order; an entry of the
list may hold only `when` an expression is true, such as an outline on the chosen card, reading the state and the row's
`item`. The design holds the app's `variables`, read with `var(--name)`; the style of the `app` itself; the style each
part of a kind starts from (`kinds`); named `styles`; `keyframes` for animations; and the `fonts` it loads, each from an
https address. Selectors are left out: each part says what it uses. A value never loads an address (`url()` and
`@import`), so the only calls a design makes are its fonts. Animations and transitions play only for people who have not
asked for less motion, an animation may follow the part scrolling into view (`animationTimeline: "view()"`), and a part
may morph from one screen to the next (`viewTransitionName`).

```json
{
  "id": "look",
  "kind": "app:Design",
  "variables": { "--leaf": "#0b5d3b", "@media (prefers-color-scheme: dark)": { "--leaf": "#5fd39a" } },
  "kinds": { "app:Button": { "backgroundColor": "var(--leaf)", "borderRadius": 999, ":active": { "scale": 0.97 } } },
  "styles": { "title": { "fontSize": 40, "fontWeight": 700, "lineHeight": 1.05 } }
}
```

Its rules keep an app whole: exactly one screen opens first and asks for no login, every other part but the design sits
in exactly one screen or container and reaches a screen, screens are reached by going to them and never nested, fields
and actions use only the names their screen's state declares, lists and choices show entities the file declares, a list draws its records with one of the file's parts, a file
has one design at most, and parts use only the styles it declares.

Specification: [the app pack](https://verifiableformats.org/vbf/specification/v0/parts#the-app-pack).

## Use it

A VBF file names the pack, at an exact version, in `uses`:

```json
{ "$schema": "vbf/0", "uses": ["app@0.1.0"] }
```

It depends on `core@0.1.0`. The [verifier](https://github.com/verifiableformats/verifier) checks a file with it:

```sh
verify check app.vbf.json --pack <core> --packs <folder with the packs>
```

## Problems

Each problem has a code that does not change and at least one example in [`examples/fail/`](examples/fail) that must
fail with it.

| Code | The problem |
| ---- | ----------- |
| `app.shape` | A part does not have the fields of its kind. |
| `app.screen.start` | Exactly one screen must open first. |
| `app.screen.start-public` | The screen that opens first asks for a login. |
| `app.screen.role` | The screen is for a role the file does not have. |
| `app.screen.path` | Another screen has the same address. |
| `app.screen.child` | The screen shows a part that does not exist. |
| `app.screen.child-screen` | The screen shows another screen inside it. |
| `app.part.parent` | The part is not shown by exactly one screen or container. |
| `app.part.reach` | The part is on no screen: the parts that hold it never reach one. |
| `app.container.child` | The container shows a part that does not exist, or a screen. |
| `app.field.bind` | The field is bound to a name its screen's state does not declare. |
| `app.action.screen` | The action goes to a part that is not a screen. |
| `app.action.set` | The action sets a name the state of its screen does not declare. |
| `app.action.with` | The action gives the next screen a value its state does not declare. |
| `app.list.source` | The list shows an entity the file does not declare. |
| `app.list.template` | The list draws its records with a part that does not exist, or a screen. |
| `app.choice.source` | The choice offers records of an entity the file does not declare. |
| `app.design.one` | The file has more than one design. |
| `app.style.name` | The part uses a style the design does not declare. |

## Check the pack

With the verifier's `verify` command on the path, Node.js 20 or later, and a folder holding the packs it is checked
with (`core`, and `food`, whose tables the examples list):

```sh
PACKS=../packs node tools/check.mjs
```

It runs every example in [`examples/cases.json`](examples/cases.json) and confirms that every rule has a problem above
and an example that fails with it. CI does the same with the versions pinned in
[`.github/workflows/check.yml`](.github/workflows/check.yml).

## License

[Apache 2.0](LICENSE).
