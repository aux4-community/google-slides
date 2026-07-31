#### Description

The `get` command retrieves the latest version of a presentation, including every page (slide), page element, and their properties. Use it to inspect the structure of a presentation — page object IDs, shapes, text boxes, images — before building a `batch-update` request.

The presentation ID is the long identifier in the presentation URL (`https://docs.google.com/presentation/d/<presentationId>/edit`) and is also returned by `aux4 google slides create`. This command works with either the full or the read-only presentations scope.

#### Usage

```bash
aux4 google slides get <presentationId> [--tokenFile <path>]
```

presentationId   The presentation ID (required)
--tokenFile      Where the shared Google OAuth token is stored (default: `~/.aux4.config/.oauth/google.json`, env `AUX4_GOOGLE_TOKEN_FILE`)

#### Example

```bash
aux4 google slides get 1a2b3c4d5e6f
```

```text
{
  "presentationId": "1a2b3c4d5e6f",
  "title": "Quarterly Review",
  "slides": [
    {
      "objectId": "p",
      "pageElements": [
        {
          "objectId": "textbox1",
          "shape": {
            "shapeType": "TEXT_BOX"
          }
        }
      ]
    }
  ],
  "pageSize": {
    "width": { "magnitude": 9144000, "unit": "EMU" },
    "height": { "magnitude": 6858000, "unit": "EMU" }
  }
}
```
