# Built with Kode

[![Built with Kode](https://ecocee.in/kode/built-with-kode.svg)](https://kode.ecocee.in/showcase)

> **Made by developers, shared with everyone.**  
> Official community showcase for applications, developer tools, libraries, CLI utilities, and experiments built with the [Kode](https://kode.ecocee.in) programming language.

**[Browse Live Showcase](https://kode.ecocee.in/showcase)** · **[Kode Website](https://kode.ecocee.in)** · **[Kode Docs](https://kode.ecocee.in/kode/guide)** · **[Kode Compiler](https://github.com/ecocee/Kode)** · **[Ecocee](https://ecocee.in)**

---

## Why Submit Your Project?

When your Pull Request is reviewed and merged into `main`, your project is featured on **[kode.ecocee.in/showcase](https://kode.ecocee.in/showcase)** within minutes:

- **Visibility**: Listed in the searchable, category-filtered Kode directory with your project screenshot and tags.
- **Contributor Attribution**: Direct link to your GitHub profile (`@username`), repository, and optional live demo.
- **Community Support**: Reviewed and maintained with ❤️ by the **Ecocee** team to help grow the Kode ecosystem.
- **Official Badge**: Display the `Built with Kode` badge in your repository's `README.md`.

---

## How to Submit (3 Steps)

1. **Fork this repository** (`ecocee/kode-showcase`) and create a branch (`feat/add-your-project`).
2. **Add a screenshot** (`16:9` `.png`, `.jpg`, `.webp`, or `.svg`) to `images/<your-project-id>.png`.
3. **Add your entry to `projects.json`** and open a Pull Request. GitHub Actions (`validate`) automatically verifies your JSON fields and screenshot path, and the Ecocee team reviews and merges approved submissions.

### `projects.json` Entry Template

```json
{
  "id": "my-kode-tool",
  "name": "My Kode Tool",
  "description": "Fast CLI utility compiled to a single native binary with Kode.",
  "category": "cli-utilities",
  "repoUrl": "https://github.com/username/my-kode-tool",
  "demoUrl": "https://example.com",
  "screenshotUrl": "/images/my-kode-tool.png",
  "screenshotAlt": "Screenshot of My Kode Tool",
  "contributor": {
    "name": "Your Name",
    "githubUsername": "username",
    "githubUrl": "https://github.com/username"
  },
  "kodeVersion": "0.3.11",
  "tags": ["cli", "native", "tools"],
  "approved": true,
  "submittedAt": "2026-12-09"
}
```

### Allowed Categories & Tags

- **`category`** (pick one): `applications` · `developer-tools` · `libraries` · `cli-utilities` · `experiments`
- **`tags`**: Up to 5 short lowercase keywords (e.g. `["cli", "http", "postgres", "wasm", "ai"]`)

---

## Add the "Built with Kode" Badge to Your Repo

Copy and paste this into your project's `README.md`:

```markdown
[![Built with Kode](https://ecocee.in/kode/built-with-kode.svg)](https://kode.ecocee.in/showcase)
```

---

## Useful Links

- **Live Showcase**: https://kode.ecocee.in/showcase
- **Kode Language**: https://kode.ecocee.in
- **Documentation**: https://kode.ecocee.in/kode/guide
- **Kode GitHub**: https://github.com/ecocee/Kode
- **Ecocee**: https://ecocee.in

---

Supported with ❤️ by **[Ecocee](https://ecocee.in)**.
