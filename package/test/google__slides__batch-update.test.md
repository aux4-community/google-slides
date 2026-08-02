# google slides batch-update

Part of the `core` group in `test.suite.md`. The Slides API is replaced by an
`aux4/mock` server that returns a realistic batchUpdate reply, so the test
asserts both the response the command surfaces and the request aux4 builds —
method, path, `Authorization` header, `Content-Type` and the `{"requests": [...]}`
body — without a real presentation. Note the `:batchUpdate` colon path.

## against a local mock API

```beforeAll
aux4 aux4 pkger install aux4/mock >/dev/null 2>&1
```

```afterAll
aux4 mock stop --port 19003 >/dev/null 2>&1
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

### should return the batchUpdate reply

```execute
aux4 mock start --port 19003 >/dev/null 2>&1
sleep 1
aux4 mock stub --port 19003 --method POST --path '/presentations/1a2b3c4d5e6f:batchUpdate' --status 200 --body '{"presentationId":"1a2b3c4d5e6f","replies":[{"createSlide":{"objectId":"slide2"}}]}'
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{}}]' --tokenFile google-token.json --apiUrl http://127.0.0.1:19003/api
```

```expect:partial
"presentationId":"1a2b3c4d5e6f"
```

### should POST to the batchUpdate endpoint with a bearer token

```execute
aux4 mock verify --port 19003 --method POST --path '/presentations/1a2b3c4d5e6f:batchUpdate' --header "authorization=Bearer test-access-token" --header "content-type=application/json"
```

```expect:partial
verify ok
```

### should wrap a single request in the requests envelope

```execute
aux4 mock verify --port 19003 --method POST --path '/presentations/1a2b3c4d5e6f:batchUpdate' --body-contains '{"requests":[{"createSlide":{}}]}'
```

```expect:partial
verify ok
```

### should preserve multiple ordered requests in the body

```execute
aux4 mock reset --port 19003 --requests >/dev/null 2>&1
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{"objectId":"slide2"}},{"insertText":{"objectId":"box1","text":"Hello, Sally!","insertionIndex":0}}]' --tokenFile google-token.json --apiUrl http://127.0.0.1:19003/api >/dev/null
aux4 mock verify --port 19003 --method POST --path '/presentations/1a2b3c4d5e6f:batchUpdate' --body-contains '"objectId":"slide2"' --body-contains '"text":"Hello, Sally!"' --body-contains '"insertionIndex":0'
```

```expect:partial
verify ok
```

## without a stored token

### should report that the google provider has no token

```execute
aux4 google slides batch-update 1a2b3c4d5e6f --requests '[{"createSlide":{}}]' --tokenFile ./no-such-directory/google.json --apiUrl http://127.0.0.1:19003/api
```

```error:partial
no token found for provider "google"
```
