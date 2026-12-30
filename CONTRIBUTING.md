# Contributing

Suggest a resource, improve an annotation, or report a broken link by opening an issue or pull request.

- Before adding a resource, search the catalog for its title and link destination. Put it where a reader would expect to find it and keep the section in alphabetical order.
- Use the author’s page, the publisher, the official documentation, or the upstream repository when available.
- Name the concrete problem the resource helps with. For research, say what was studied when that affects how a reader can use the result. Mention a paywall, prerequisites, or version constraints when they affect its usefulness.
- If replacing a link, check that the replacement leads to the same resource or update the title and description to match.
- Use public links and original annotations. Ask the source owner before adding material from a private project.

Follow this entry format.

```markdown
- [Resource title — Author](https://example.org/resource) · *Guide* · One sentence on what the reader can learn.
```

After editing a topic page, run `node site/build.mjs` with Node 22 or later to rebuild the search page, and update the resource count in the README. `node site/build.mjs --check` reports whether the page is current.

By contributing, you agree that your text is licensed under [CC BY 4.0](LICENSE).

For a link report, include the topic page, the old title and URL, and a replacement if you have one.

[Back to the index](README.md)
