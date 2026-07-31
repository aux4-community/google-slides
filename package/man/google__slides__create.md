#### Description

The `create` command creates a new, empty Google Slides presentation. It sends a `POST` to the `presentations` collection with the given title and returns the full presentation resource, including the generated `presentationId`, the default slide, and the master and layout definitions Google creates automatically.

Store the returned `presentationId` — every other command in this package needs it. This command requires the full `https://www.googleapis.com/auth/presentations` scope.

#### Usage

```bash
aux4 google slides create [--title <title>] [--tokenFile <path>]
```

--title      Title of the new presentation
--tokenFile  Where the shared Google OAuth token is stored (default: `~/.aux4.config/.oauth/google.json`, env `AUX4_GOOGLE_TOKEN_FILE`)

#### Example

```bash
aux4 google slides create --title "Quarterly Review"
```

```text
{
  "presentationId": "1a2b3c4d5e6f",
  "title": "Quarterly Review",
  "slides": [
    {
      "objectId": "p",
      "slideProperties": {
        "layoutObjectId": "p1",
        "masterObjectId": "p0"
      }
    }
  ],
  "revisionId": "abc123"
}
```
