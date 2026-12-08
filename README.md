# app

Screens, texts, buttons and lists: the parts every app is made of, for the
[Verifiable Build Format](https://verifiableformats.org/vbf/). Screens are drawn with the A2UI basic catalog
([Rendering](https://verifiableformats.org/vbf/specification/v0/rendering)).

Its rules keep an app whole: exactly one screen opens first and asks for no login, every other part sits on exactly one
screen, screens are reached by going to them and never nested, and lists show entities the file declares.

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
| `app.shape` | A screen, text, button or list does not have the fields of its kind. |
| `app.screen.start` | Exactly one screen must open first. |
| `app.screen.start-public` | The screen that opens first asks for a login. |
| `app.screen.role` | The screen is for a role the file does not have. |
| `app.screen.child` | The screen shows a part that does not exist. |
| `app.screen.child-screen` | The screen shows another screen inside it. |
| `app.part.parent` | The part is not shown by exactly one screen. |
| `app.action.screen` | The action goes to a part that is not a screen. |
| `app.list.source` | The list shows an entity the file does not declare. |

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
