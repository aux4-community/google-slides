# google slides batch-update

Part of the `core` group in `test.suite.md`. The Slides API is replaced by a local
echo server, so the test asserts the request aux4 builds — method, path,
`Authorization` header, `Content-Type` and the `{"requests": [...]}` body — without a
real presentation.

## against a local mock API

```beforeAll
nohup node mock-echo.js 19003 >/dev/null 2>&1 &
for i in $(seq 1 40); do curl -s -o /dev/null http://127.0.0.1:19003/ 2>/dev/null && break; sleep 0.25; done
```

```afterAll
pkill -f "19003" 2>/dev/null
```

```file:google-token.json
{
  "clientId": "test-client",
  "clientSecret": "test-secret",
  "authUrl": "https://accounts.google.com/o/oauth2/v2/auth",
  "tokenUrl": "https://oauth2.googleapis.com/token",
  "scopes": "https://www.googleapis.com/auth/presentations",
  "accessToken": "test-access-token",
  "refreshToken": "test-refresh-token",
  "expiresAt": "2099-12-31T23:59:59Z"
}
```

### should POST to the batchUpdate endpoint with a bearer token

```execute
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{}}]' --tokenFile google-token.json --apiUrl http://127.0.0.1:19003
```

```expect:partial
"method": "POST"
```

```expect:partial
"path": "/presentations/1a2b3c4d5e6f:batchUpdate"
```

```expect:partial
"authorization": "Bearer test-access-token"
```

```expect:partial
"contentType": "application/json"
```

### should wrap a single request in the requests envelope

```execute
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{}}]' --tokenFile google-token.json --apiUrl http://127.0.0.1:19003 | aux4 json get --path '$.body'
```

```expect:json
{
  "requests": [
    {
      "createSlide": {}
    }
  ]
}
```

### should preserve multiple ordered requests in the body

```execute
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{"objectId":"slide2"}},{"insertText":{"objectId":"box1","text":"Hello, Sally!","insertionIndex":0}}]' --tokenFile google-token.json --apiUrl http://127.0.0.1:19003 | aux4 json get --path '$.body'
```

```expect:json
{
  "requests": [
    {
      "createSlide": {
        "objectId": "slide2"
      }
    },
    {
      "insertText": {
        "insertionIndex": 0,
        "objectId": "box1",
        "text": "Hello, Sally!"
      }
    }
  ]
}
```

## without a stored token

### should report that the google provider has no token

```execute
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{}}]' --tokenFile ./no-such-directory/google.json --apiUrl http://127.0.0.1:19003
```

```error:partial
no token found for provider "google"
```
