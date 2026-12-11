# app

Screens, the parts on them and their state: the interface every app is made of, for the
[Verifiable Build Format](https://verifiableformats.org/vbf/). It is an interface pack: its parts show records of any
kind and know nothing of any area ([Packs](https://verifiableformats.org/vbf/specification/v0/packs)). Screens are
drawn with the A2UI basic catalog ([Rendering](https://verifiableformats.org/vbf/specification/v0/rendering)).

| Kinds                                            | What they are                                              |
| ------------------------------------------------ | ---------------------------------------------------------- |
| `Screen`                                         | A screen, its parts in order and its `state`.              |
| `Text`, `Image`                                  | Words, fixed or computed, and pictures.                    |
| `Button`, `List`                                 | An action, and the records of an entity, one row each.     |
| `TextField`, `Choice`, `DateField`, `CheckBox`   | Fields, each bound to a value of the screen's state.       |
| `Icon`, `Divider`, `Video`, `Audio`              | An icon of the shared set, a line, and media to play.      |
| `Slider`                                         | A field that picks a number between two ends.              |
| `Row`, `Column`, `Card`, `Tabs`, `Modal`         | Containers that lay out other parts, or show them above.   |

A screen's `state` names the values it keeps while it is open, each with a JSON Schema type and an optional `start`; a
value without `start` starts empty: an empty text, `false`, `0`, an empty list or an empty object, by its type. Fields
bind to them with a JSON Pointer, actions `set` them, and expressions read them as `state`. A list's action reads
the chosen record as `item`. Every part but a screen may have `visible`, and buttons and fields `enabled`, each an
expression; a field's `check` lists what its value must be, with the sentence shown when it is not.

Its rules keep an app whole: exactly one screen opens first and asks for no login, every other part sits in exactly one
screen or container and reaches a screen, screens are reached by going to them and never nested, fields and actions use
only the names their screen's state declares, and lists and choices show entities the file declares.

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
| `app.choice.source` | The choice offers records of an entity the file does not declare. |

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
