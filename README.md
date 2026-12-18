# piece-tokens

Shared design tokens for the Piece component libraries.

Colors, typography, spacing, shadows and border radii are defined in `tokens.json`. A small build script generates the corresponding Rust and CSS files.

Generated files are committed directly to their respective repositories, so consumers don't need to install any additional dependencies.

## Token structure

- `color`: every color in light and dark, as `hsl()`, in groups like `surface`, `primary` and `danger`.
- `radius`: the corner radius scale, `none` to `full`.
- `tailwind`: Tailwind's spacing, text sizes, font weights, shadows and mono font. Only the Rust side gets these. The web side already has them from Tailwind, and the native side needs the same values to match it.

## Changing a token

No dependencies, Node 18 or newer.

Clone this repo next to the libraries, so the folders sit side by side:

```
piece-tokens/
piece-native/
piece-web/      (optional, skipped when it isn't there)
```

Edit `tokens.json`, then regenerate:

```sh
node piece-tokens/build.mjs          # write every generated file
node piece-tokens/build.mjs --check  # fail if one is out of date, change nothing
```

Then look at the change in the libraries (for piece-native, `cargo run -p piece-native --features gallery`) and open a pull request here with the JSON change. The generated files go into each library's own pull request.

Never edit a generated file by hand. The next run overwrites it.

## Generated files

| File | Used as |
|---|---|
| `piece-native/crates/ui/src/theme/tokens.rs` | GPUI: `LIGHT` and `DARK` palettes, `radius`, `SPACING`, `text`, `font_weight`, `shadow` |
| `piece-web/src/styles/tokens/colors.css` | Tailwind `@theme` colors |
| `piece-web/src/styles/tokens/radius.css` | Tailwind `@theme` radii |

## License

MIT, see [LICENSE](LICENSE).
