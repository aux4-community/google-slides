# google slides command injection

Part of the `core` group in `test.suite.md`. This is a security regression test.
The `presentationId` argument flows into the request URL. Before remediation the
URL was interpolated inline inside a single-quoted composite value
(`--url '${apiUrl}/presentations/${presentationId}'`), so a quote in the argument
could break out of the shell string and run arbitrary commands. After remediation
the URL is built with `set:` and passed through `value(requestUrl)`, which
shell-escapes the value, so the payload is inert.

## with a quote-bearing presentationId

```beforeAll
rm -f /tmp/AUX4_INJ_slides
```

```afterAll
rm -f /tmp/AUX4_INJ_slides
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

### should not execute an injected command from the presentation ID

```execute
aux4 google slides get "x'; touch /tmp/AUX4_INJ_slides; echo '" --apiUrl http://127.0.0.1:1 --tokenFile google-token.json </dev/null || true
```

### should leave no marker file behind

```execute
test -f /tmp/AUX4_INJ_slides && echo VULNERABLE || echo SAFE
```

```expect
SAFE
```
