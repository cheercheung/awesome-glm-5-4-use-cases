# Maintaining the GLM-5.4 use case collection

[The English README](../README.md) is the editorial source. The [structured case index](../data/use-cases.json) records the public subset, evidence links, and exact media and playback relationships. The [source index](source-index.md) is a human-readable entry point.

1. Confirm the author's evidence, model attribution, publication date, and all distinct media. Mark author-reported results, preview builds, and failures.
2. Reserve the next stable case number. Update the English case, category and Menu, then carry the same identity and media through the ten other README editions.
3. Reconcile the README case metadata with the structured index and update the permalink ignore set. Preserve the original input text whenever you quote it.
4. Check original posts, media and playback. In comparison cases, keep the media next to the applicable model or run. Render both wide and narrow views.
5. Run the shared use case, semantic localization, rendered-media and public link checks from the model repository pipeline before publishing.

```sh
git diff --check
git status --short
```

Open an issue for a credit correction or takedown request and include the affected source permalink.
