#### Description

The `pages get` command retrieves a single page (slide) of a presentation by its page object ID. Use it when you only need one slide rather than the whole presentation returned by `aux4 google slides get`.

The page object ID for the first slide is usually `p` or `p1`. You can find every page's `objectId` in the output of `aux4 google slides get`. This command works with either the full or the read-only presentations scope.

#### Usage

```bash
aux4 google slides pages get <presentationId> [--pageObjectId <id>] [--tokenFile <path>]
```

presentationId   The presentation ID (required)
--pageObjectId   The object ID of the page to retrieve
--tokenFile      Where the shared Google OAuth token is stored (default: `~/.aux4.config/.oauth/google.json`, env `AUX4_GOOGLE_TOKEN_FILE`)

#### Example

```bash
aux4 google slides pages get 1a2b3c4d5e6f --pageObjectId p1
```

```text
{
  "objectId": "p1",
  "pageType": "SLIDE",
  "pageElements": [
    {
      "objectId": "title1",
      "shape": {
        "shapeType": "TEXT_BOX",
        "text": {
          "textElements": [
            { "textRun": { "content": "Welcome" } }
          ]
        }
      }
    }
  ]
}
```
