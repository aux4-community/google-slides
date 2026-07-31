#### Description

The `batch-update` command applies one or more update operations to a presentation in a single request. It sends a `POST` to `presentations/<presentationId>:batchUpdate` with a `{"requests": [...]}` body, where the array is the raw JSON you pass to `--requests`. Operations run in order, and the whole batch either succeeds or fails atomically.

This is the primary way to change a presentation: create slides, insert or delete text, create shapes and text boxes, replace images, update styling, and more. Pass the JSON array exactly as documented in the [Slides API request reference](https://developers.google.com/slides/api/reference/rest/v1/presentations/request). This command requires the full `https://www.googleapis.com/auth/presentations` scope.

#### Usage

```bash
aux4 google slides batch-update <presentationId> [--requests <json>] [--tokenFile <path>]
```

presentationId   The presentation ID (required)
--requests       JSON array of Slides API update requests (default: `[]`)
--tokenFile      Where the shared Google OAuth token is stored (default: `~/.aux4.config/.oauth/google.json`, env `AUX4_GOOGLE_TOKEN_FILE`)

#### Example

Add a blank slide:

```bash
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{}}]'
```

```text
{
  "presentationId": "1a2b3c4d5e6f",
  "replies": [
    {
      "createSlide": {
        "objectId": "SLIDES_API123"
      }
    }
  ]
}
```

Insert text into an existing shape:

```bash
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"insertText":{"objectId":"textbox1","text":"Hello, Sally!","insertionIndex":0}}]'
```

Run several operations in order:

```bash
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{"objectId":"slide2"}},{"createShape":{"objectId":"box1","shapeType":"TEXT_BOX","elementProperties":{"pageObjectId":"slide2"}}}]'
```
