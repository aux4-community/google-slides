# google slides get

Part of the `core` group in `test.suite.md`. The Slides API is replaced by a local
echo server so the GET request can be asserted without a real presentation.

## against a local mock API

```beforeAll
nohup node mock-echo.js 19001 >/dev/null 2>&1 &
for i in $(seq 1 40); do curl -s -o /dev/null http://127.0.0.1:19001/ 2>/dev/null && break; sleep 0.25; done
```

```afterAll
pkill -f "19001" 2>/dev/null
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

### should GET the presentation resource with a bearer token

```execute
aux4 google slides get 1a2b3c4d5e6f --tokenFile google-token.json --apiUrl http://127.0.0.1:19001
```

```expect:partial
"method": "GET"
```

```expect:partial
"path": "/presentations/1a2b3c4d5e6f"
```

```expect:partial
"authorization": "Bearer test-access-token"
```

### should send no request body

```execute
aux4 google slides get 1a2b3c4d5e6f --tokenFile google-token.json --apiUrl http://127.0.0.1:19001 | aux4 json get --path '$.body'
```

```expect
null
```

## without a stored token

### should report that the google provider has no token

```execute
aux4 google slides get 1a2b3c4d5e6f --tokenFile ./no-such-directory/google.json --apiUrl http://127.0.0.1:19001
```

```error:partial
no token found for provider "google"
```
