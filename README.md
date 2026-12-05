<img src="assets/logo.png" width="112" height="112" alt="An ivory albatross glides diagonally on long black-tipped wings.">

# Albatross

Estimate a build forest's scheduling lower bound from dependencies and worker capacity. This Blyx workflow framework is part of the packaging and code quality collection.

Adding workers cannot shorten a serial dependency chain. Compare total work with the longest dependency path before sizing a build pool. [Python, topological sorting](https://docs.python.org/3/library/graphlib.html)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-albatross](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-albatross.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-albatross)

## Per-worker model-state memory

Size balanced model-state shards across workers and find the fewest ranks that meet a device memory budget. [Commands and worked example](https://github.com/Rahulchaube1/blyx-albatross/blob/v0.2.0/SCALE.md) · [Measurements and source data](https://www.blyx-lang.space/articles/training-in-factors)

## Editor extension

Install **RahulChaube.blyx-albatross** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-albatross-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/albatross#editor) · [Download the extension](https://github.com/Rahulchaube1/blyx-albatross/releases/download/v0.2.0/blyx-albatross-0.2.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyx-albatross/releases/download/v0.2.0/blyx-albatross-starter-0.2.0.zip)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.2.0 https://github.com/Rahulchaube1/blyx-albatross.git
cd blyx-albatross
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-albatross) · [Package page](https://www.blyx-lang.space/packages/albatross) · [Handbook](https://doc.blyx-lang.space/guide/albatross)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.2.0 https://github.com/Rahulchaube1/blyx-albatross.git vendor/albatross
```

```blyx
use vendor::albatross::albatross;

fn main() {
    let parents = [-1, 0, 0, 2];
    let durations = [1, 3, 2, 5];
    let workers = 2.0;
    let result = albatross_schedule(parents, durations, workers);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
8
11
8
3
```

## API

`albatross_schedule(parents, durations, workers)`

Returns [critical path, total work, lower bound with given workers, deepest stage count]. The capacity bound assumes divisible worker time; actual nonpreemptive schedules can take longer. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| parents | Vector of values, each a exact signed integer |
| durations | Vector of values, each a nonnegative finite number |
| workers | A positive exact integer |

## Run the command-line project

Run the example with your own numbers. Vector arguments accept up to 16 comma-separated entries; use `[]` for an empty vector. The imported API accepts longer vectors. Invalid arguments return a nonzero exit status.

```sh
blyxc native-run project.blyx -- "-1,0,0,2" "1,3,2,5" 2
```

## Libraries

- [DagOrder](https://github.com/Rahulchaube1/blyx-dagorder/tree/v0.1.0) — Validate indexed dependencies in an ordered build forest.
- [RunDuration](https://github.com/Rahulchaube1/blyx-runduration/tree/v0.1.0) — Find the critical-path time in a forest of dependent tasks.

This release includes identical copies of both library modules so a tagged clone can build offline.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-albatross/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). The [artwork notice](assets/NOTICE.txt) records credits for earlier editions.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/albatross/verify_install.blyx
```

On success it prints `albatross: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 7 checks from your own Blyx test program, import `vendor::albatross::verification` and call `albatross_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `albatross_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::albatross::batch` and call `albatross_batch_record(row)` to apply `albatross_schedule` to one tab-separated record. The columns, in order, are `parents`, `durations`, `workers`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/albatross/batch_cli.blyx -- vendor/albatross/batch_sample.tsv` from the extracted Nest package. The first line must match `albatross_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

The packaged native executable also accepts `albatross batch FILE.tsv`.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `parents, durations, workers`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `albatross_bind_columns(header)` once and pass the result to `albatross_bound_record(binding, row)` from `vendor::albatross::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/albatross/batch_cli.blyx -- vendor/albatross/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
