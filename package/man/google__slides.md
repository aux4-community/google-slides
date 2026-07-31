#### Description

The `google slides` command group provides access to the Google Slides API v1. Every request is signed with the shared Google OAuth2 token that `community/google-auth` maintains, so there is nothing to configure beyond a single login.

Available subcommands:

- **create** — Create a new, empty presentation
- **get** — Get the latest version of a presentation
- **pages get** — Get a single page (slide) of a presentation
- **batch-update** — Apply one or more update operations to a presentation

#### Prerequisites

Authenticate once before first use. Scopes are resolved from the installed Google service packages, so no `--scopes` flag is required:

```bash
aux4 google auth login
```

This package requests `https://www.googleapis.com/auth/presentations` for full create and edit access. For read-only commands (`get`, `pages get`), you can authenticate with the narrower read-only scope:

```bash
aux4 google auth login --readonly true
```

The token is read from `~/.aux4.config/.oauth/google.json`. Override it per command with `--tokenFile`, or for the whole shell with the `AUX4_GOOGLE_TOKEN_FILE` environment variable.

#### Usage

```bash
aux4 google slides <subcommand>
```

#### Example

```bash
aux4 google slides create --title "Quarterly Review"
aux4 google slides get 1a2b3c4d5e6f
aux4 google slides pages get 1a2b3c4d5e6f --pageObjectId p1
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{}}]'
```
