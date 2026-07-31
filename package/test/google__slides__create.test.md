# google slides create

Part of the `core` group in `test.suite.md`. The Slides API is replaced by a local
echo server, so the test asserts the request aux4 builds — method, path,
`Authorization` header, `Content-Type` and JSON body — without a real presentation.

## against a local mock API

```beforeAll
nohup node mock-echo.js 19000 >/dev/null 2>&1 &
for i in $(seq 1 40); do curl -s -o /dev/null http://127.0.0.1:19000/ 2>/dev/null && break; sleep 0.25; done
```

```afterAll
pkill -f "19000" 2>/dev/null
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

### should POST to the presentations endpoint with a bearer token

```execute
aux4 google slides create --title "Quarterly Review" --tokenFile google-token.json --apiUrl http://127.0.0.1:19000
```

```expect:partial
"method": "POST"
```

```expect:partial
"path": "/presentations"
```

```expect:partial
"authorization": "Bearer test-access-token"
```

```expect:partial
"contentType": "application/json"
```

### should send the title in the request body

```execute
aux4 google slides create --title "Quarterly Review" --tokenFile google-token.json --apiUrl http://127.0.0.1:19000 | aux4 json get --path '$.body'
```

```expect:json
{
  "title": "Quarterly Review"
}
```

## without a stored token

### should report that the google provider has no token

```execute
aux4 google slides create --title "Quarterly Review" --tokenFile ./no-such-directory/google.json --apiUrl http://127.0.0.1:19000
```

```error:partial
no token found for provider "google"
```
