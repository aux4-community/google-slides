# google slides pages get

Part of the `core` group in `test.suite.md`. The Slides API is replaced by an
`aux4/mock` server that returns a realistic page resource so the GET request for
a single page can be asserted without a real presentation.

## against a local mock API

```beforeAll
aux4 aux4 pkger install aux4/mock >/dev/null 2>&1
```

```afterAll
aux4 mock stop --port 19002 >/dev/null 2>&1
pkill -f "19002" 2>/dev/null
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

### should return the page resource

```execute
aux4 mock start --port 19002 >/dev/null 2>&1
sleep 1
aux4 mock stub --port 19002 --method GET --path '/presentations/1a2b3c4d5e6f/pages/p1' --status 200 --body '{"objectId":"p1","pageType":"SLIDE","pageElements":[{"objectId":"box1","shape":{"shapeType":"TEXT_BOX"}}]}'
aux4 google slides pages get 1a2b3c4d5e6f --pageObjectId p1 --tokenFile google-token.json --apiUrl http://127.0.0.1:19002/api
```

```expect:partial
"objectId":"p1"
```

### should GET the page resource with a bearer token

```execute
aux4 mock verify --port 19002 --method GET --path '/presentations/1a2b3c4d5e6f/pages/p1' --header "authorization=Bearer test-access-token"
```

```expect:partial
verify ok
```

### should send no request body

```execute
aux4 mock requests --port 19002 --method GET --path '/presentations/1a2b3c4d5e6f/pages/p1' | aux4 json get --path '$.0.body'
```

```expect
""
```

## without a stored token

### should report that the google provider has no token

```execute
aux4 google slides pages get 1a2b3c4d5e6f --pageObjectId p1 --tokenFile ./no-such-directory/google.json --apiUrl http://127.0.0.1:19002/api
```

```error:partial
no token found for provider "google"
```
