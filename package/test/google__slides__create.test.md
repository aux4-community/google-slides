# google slides create

Part of the `core` group in `test.suite.md`. The Slides API is replaced by an
`aux4/mock` server that returns a realistic presentation resource, so the test
asserts both the response the command surfaces and the request aux4 builds —
method, path, `Authorization` header, `Content-Type` and JSON body — without a
real presentation.

## against a local mock API

```beforeAll
aux4 aux4 pkger install aux4/mock >/dev/null 2>&1
```

```afterAll
aux4 mock stop --port 19000 >/dev/null 2>&1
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

### should return the created presentation resource

```execute
aux4 mock start --port 19000 >/dev/null 2>&1
sleep 1
aux4 mock stub --port 19000 --method POST --path /presentations --status 200 --body '{"presentationId":"aBcD1234efGH","title":"Quarterly Review","revisionId":"rev-1","slides":[{"objectId":"p1"}]}'
aux4 google slides create --title "Quarterly Review" --tokenFile google-token.json --apiUrl http://127.0.0.1:19000/api
```

```expect:partial
"presentationId":"aBcD1234efGH"
```

### should POST to the presentations endpoint with a bearer token

```execute
aux4 mock verify --port 19000 --method POST --path /presentations --header "authorization=Bearer test-access-token" --header "content-type=application/json"
```

```expect:partial
verify ok
```

### should send the title in the request body

```execute
aux4 mock verify --port 19000 --method POST --path /presentations --body-contains '"title":"Quarterly Review"'
```

```expect:partial
verify ok
```

## without a stored token

### should report that the google provider has no token

```execute
aux4 google slides create --title "Quarterly Review" --tokenFile ./no-such-directory/google.json --apiUrl http://127.0.0.1:19000/api
```

```error:partial
no token found for provider "google"
```
