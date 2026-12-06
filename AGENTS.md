## Writing Blog Posts

When writing or revising Korean blog posts under `src/content/posts/`, always apply the following skills/guidelines in this exact order:

1. `humanizer` — detect and remove AI-generated Korean writing patterns while preserving the original meaning and tone.
2. `fluent-korean` — refine sentence completeness, particles/endings, clarity, and natural Korean structure.

Write in a concise, direct Korean plain style (`~다`, 평어) matching the author's technical note voice—short sentences, minimal fluff, and practical examples/references.

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
