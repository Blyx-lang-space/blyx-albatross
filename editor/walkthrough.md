## Estimate a build's critical-path lower bound

Returns [critical path, total work, lower bound with given workers, deepest stage count]. The capacity bound assumes divisible worker time; actual nonpreemptive schedules can take longer. Invalid arguments and nonfinite results return an empty vector.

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

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-albatross)
