# Markup fixes: annotated copy

`index.html` here is a **copy** of your root `index.html` with comments added. No fixes are applied, so you still make every change yourself in the real file.

## The comments

- `<!-- TODO: … -->` is something to fix.
- `<!-- TODO (optional): … -->` is a nice-to-have.
- `<!-- ✓ … -->` is already right; the note explains why.
- `<!-- ==== <Hero /> ==== -->` marks where a "component" starts and ends.

## Tracking it in WebStorm

- **Side by side:** select both `index.html` files, then right-click → **Compare Files** (⌘D). Only the comments show up as differences, so each one sits right next to the line you need to change.
- **TODO panel:** **View → Tool Windows → TODO** lists every `TODO` comment. Click one to jump to it.

## HTML as components (React mental model)

| React | Plain HTML |
|---|---|
| `<Hero />` component | a `<section>` block; mark it with a comment |
| `layers.map(l => <LayerCard …/>)` | the same markup, copied once per item |
| props | the text and attributes inside each copy |
| `<Link to="/work">` | `<a href="work.html">` |
| `onClick` that navigates | an `<a href>`, not a `<button>` |
| `onClick` that does something on the page | `<button>`, wired up later with JS |
| fragment `<>…</>` | not needed; an element can have siblings |

When you've fixed a TODO in your real file, you can delete it here, or delete this folder once you're done.
