# google slides

Part of the optional `integration` group in `test.suite.md`. These tests talk to the
real Slides API, so they need a completed `aux4 google auth login` — a Google Cloud
OAuth Desktop client plus a human approving the consent screen in a browser. They only
run when asked for explicitly:

```bash
aux4 test run --group integration
```

Set `SLIDES_PRESENTATION_ID` to a presentation the authenticated account can read.

```timeout
15000
```

## get

### should return the presentation resource

```execute
aux4 google slides get ${SLIDES_PRESENTATION_ID}
```

```expect:partial
"presentationId"
```

```expect:partial
"slides"
```

## pages get

### should return a single page

```execute
aux4 google slides get ${SLIDES_PRESENTATION_ID} | aux4 json get --path '$.slides[0].objectId'
```

```expect:partial
p
```
