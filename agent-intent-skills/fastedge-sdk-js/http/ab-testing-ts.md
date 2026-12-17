# Synthesis Instructions: ab-testing-ts.md

> For shared output format, sections, extraction rules, and exclusions see [_scaffold-blueprint-http.md](./_scaffold-blueprint-http.md)

## Target file
`plugins/gcore-fastedge/skills/scaffold/reference/http/ab-testing-ts.md`

## Frontmatter
```yaml
type: feature
app_type: http
languages: [typescript, javascript]
capabilities: [ab-testing]
base_skeleton: http-base
source_example: FastEdge-sdk-js/examples/ab-testing
```

## Example-specific extraction hints
- Extract variant selection logic (cookie-based, random assignment)
- Show how response varies by variant and cookie setting for persistence
- "When to Use" hint: user wants to split traffic between variants, run experiments, or serve different content based on assignment
- Edge cases, if mentioned, must be exact: a generated `xid` can be `""` (`Math.random()` of `0`) or slice to `"e-7"` (a very small value in exponential notation), and `Number.parseFloat` of either is `NaN`, so no variant is set; the cookie pattern accepts every `1.<digits>` value, which gives a percentage of 100 or more and matches no bucket
- Cookie stripping only applies to a value the extraction regex matches; a malformed `x-fastedge-abid` stays in the forwarded `cookie` header, so do not say the origin never sees the cookie
