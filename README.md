# lume-clock

Clock slide with a 3D rotating globe via WGSL shader.

## Preview

![Slide Preview](art/j-card.svg)

## Usage

Build the slide:

```bash
./build.sh
```

Produces `clock.vzglyd` — a packaged slide ready to be placed in your VZGLYD slides directory.

## Requirements

- Rust stable with `wasm32-wasip1` target: `rustup target add wasm32-wasip1`

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE) at your option.
