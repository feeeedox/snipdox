<div align="center">

<img width="760" src="https://art.maximjsx.com/api/banner?title=Snipdox&subtitle=Share%20code%2C%20and%20the%20error%20that%20came%20with%20it&font=mono&background=0f0f1a,6366f1,4f46e5&width=1000&height=280" alt="Snipdox">

**Snipdox is a clean, modern code sharing platform built with Nuxt (Vue) and PostgreSQL.**

It allows users to share code snippets easily and optionally include error titles and details alongside the shared code.

[![Nuxt](https://img.shields.io/badge/Nuxt-4-6366f1?style=flat&logo=nuxt&logoColor=white)](https://nuxt.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-6366f1?style=flat&logo=postgresql&logoColor=white)](database.sql)
[![License](https://img.shields.io/github/license/feeeedox/snipdox?style=flat&color=4f46e5)](LICENSE)

<a href="https://snipdox.fedox.ovh/"><img height="52" src="https://art.maximjsx.com/api/button?text=Open%20Snipdox&icon=arrow&color=6366f1&height=52" alt="Open Snipdox"></a>

</div>

> [!NOTE]
> This is by no means a professional or company-ready project, it's purely a hobby project. The code quality is quite rough in many places, so please be gentle! Pull requests are very welcome 😉

## Features

| | |
|---|---|
| Code | Highlighted with CodeMirror: JavaScript, TypeScript, Python, Java, C#, C, C++, Go, Rust, PHP, Kotlin, SQL, YAML, Markdown, shell and more |
| Error | An optional error title and output shown next to the code |
| Expiry | 1 hour, 1 day, 1 week or never; expired pastes are deleted every minute |
| Privacy | Public, or private behind a password |
| Your pastes | A list of your pastes with search and pagination; create, read and delete (editing may come later) |

Built with Nuxt 4 (Vue 3), its Nitro server and PostgreSQL. Sign-in is through GitHub OAuth, and only addresses on an allowlist can register. Admins get a panel for users, pastes, reports and the allowlist, and anyone can report a paste.

## API

Generate an API key on your profile page, then create pastes from scripts or CI:

```sh
curl -X POST https://snipdox.fedox.ovh/api/paste/upload \
  -H "x-api-key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"paste_title": "Crash on start", "language": "java", "content": "...", "error_title": "NullPointerException", "expiration": "1d"}'
```

`paste_title`, `content` and `language` are required. `expiration` takes `1h`, `1d`, `1w`, `1m` or `never`, and `private` is `true` or `false`. The response contains the paste `url`.

## Self-hosting

1. Clone the repository and install with pnpm (`pnpm install`).
2. Copy `.env.example` to `.env` and fill in the GitHub OAuth app (`GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`), `AUTH_SECRET`, `AUTH_ORIGIN` and `NUXT_POSTGRES_URL`.
3. Create the tables from [`database.sql`](database.sql) and run the files in [`migrations/`](migrations).
4. Add your own GitHub email to `allowed_emails` so you can sign in.
5. Start it with `pnpm dev`, or in production with Docker:

```sh
docker compose up -d --build
```

The app listens on port 3000.

> [!WARNING]
> Replace or remove everything in [`public/legal/`](public/legal) (imprint, privacy policy) before making your instance public. The files there are placeholders for the author's own site, and legal compliance for your instance is your responsibility.

<details>
<summary>Credits</summary>

- [CodeMirror](https://codemirror.net/) for the editor and highlighting
- [Font Awesome](https://fontawesome.com/) for icons
- [Google Fonts](https://fonts.google.com/) for typography

</details>

<div align="center">
<br>
<sub><a href="https://snipdox.fedox.ovh/">snipdox.fedox.ovh</a> | <a href="LICENSE">MIT license</a> | Made by <a href="https://github.com/feeeedox">feeeedox</a></sub>
</div>
