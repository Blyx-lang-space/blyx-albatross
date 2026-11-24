# Blyx Albatross

Estimate a build forest's scheduling lower bound from dependencies and worker capacity.

This extension includes the Blyx Albatross 0.2.0 source, a runnable example and completions for its public functions. It uses the Blyx Language extension for syntax highlighting and execution.

## Per-worker model-state memory

Size balanced model-state shards across workers and find the fewest ranks that meet a device memory budget. [Commands and worked example](https://github.com/Rahulchaube1/blyx-albatross/blob/v0.2.0/SCALE.md) · [Measurements and source data](https://www.blyx-lang.space/articles/training-in-factors)

## Run in the editor

1. Open an empty file named `albatross-demo.blyx`.
2. Type `blyx-albatross-demo` and select **Albatross — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
8
11
8
3
```

## Use Albatross in a project

Extract the starter into a new folder. It contains `main.blyx`, the licensed framework source in `vendor/albatross`, and a VS Code task. With the Blyx 0.2.1 compiler and host toolchain installed, run `blyxc native-run main.blyx` from that folder. Type `blyx-albatross-` in a Blyx file to see the framework completions. [Download the starter ZIP](https://github.com/Rahulchaube1/blyx-albatross/releases/download/v0.2.0/blyx-albatross-starter-0.2.0.zip)

[API and input requirements](https://www.blyx-lang.space/packages/albatross) · [Framework source](https://github.com/Rahulchaube1/blyx-albatross/tree/v0.2.0) · [Report an issue](https://github.com/Rahulchaube1/blyx-albatross/issues)

[GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
