# AgentKey Docs

Documentation for [AgentKey](https://agentkey.app) — one key that connects your
AI agent to web search, scraping, social media, e-commerce, crypto/on-chain,
finance, business, jobs, travel, weather, academic and developer data, plus image
and video generation. Built with
[Mintlify](https://mintlify.com).

## Develop locally

Install the Mintlify CLI and run the dev server from the repo root (where
`docs.json` lives):

```bash
npm i -g mint
mint dev
```

The site is served at `http://localhost:3000`.

## Validate

```bash
mint validate        # strict build check
mint broken-links    # internal links
mint openapi-check api-reference/openapi/v2.yaml
```

## Structure

```
docs.json                       # navigation, theme, and site config
index.mdx                       # introduction
quickstart.mdx                  # 0 → first tool call
authentication.mdx              # master key usage (MCP and REST)
connect/                        # installation (one-line / npx / prompt / desktop), supported agents
concepts/                       # unified key, two ways to call, discover→describe→execute, billing, failover
capabilities/                   # the categories: search, scrape, social, ecommerce, crypto, finance,
                                #   business, jobs, travel, weather, academic, developer, media
api-reference/
  introduction.mdx              # the two surfaces
  media/overview.mdx            # Media REST and MCP workflow and reference
  scenario/*.mdx                # Scenario Methods guides: overview, quickstart, requests, responses,
                                #   routing-and-pricing, errors
  scenario/methods/*.mdx        # GENERATED — one stub per public method, rendered from the OpenAPI file
  openapi/v2.yaml               # GENERATED — copy of the server's OpenAPI snapshot
  find-tools.mdx, describe-tool.mdx, execute-tool.mdx   # MCP catalog workflow
  account.mdx, send-feedback.mdx, errors.mdx           # balance, MCP feedback and errors
scripts/
  sync-openapi.py               # pulls the OpenAPI snapshot from the server repo and regenerates the above
  scenario-excluded.txt         # methods that exist in the snapshot but have no routable provider yet
faq.mdx, support.mdx            # resources
logo/, favicon.svg              # placeholder brand assets — replace with official ones
```

## Syncing the Scenario Methods reference

The method pages under `api-reference/scenario/methods/` and the `Methods` /
`Catalog & Describe` groups in `docs.json` are generated from the server's
OpenAPI snapshot (`docs/openapi/v2.yaml` in the AgentKey-Server repo). Whenever
that snapshot changes:

```bash
python3 scripts/sync-openapi.py --server-repo /path/to/AgentKey-Server
```

The script copies the spec, writes one MDX stub per method (frontmatter
`openapi:` points at the operation; Mintlify renders the page), removes stubs
for methods that disappeared, and rewrites the generated navigation groups. Hand
edits to generated stubs are overwritten.

Methods listed in `scripts/scenario-excluded.txt` are skipped: they are in the
snapshot but every provider binding is still a draft, so calling them returns
`502`. Refresh that list from the server repo with
`go run ./tools/gen-scenario methods` (exclude methods whose bindings are all
`(draft)`). The script also prints a "verify" list of methods whose providers all
have at least one draft binding — check those against the server before
publishing.

Requires Python 3 and PyYAML.

The snapshot includes `social.post.get_free`. This method has no paid
provider bindings. Keep it out of the draft exclusion list. Check
`GET /v2/ops/social.post.get_free` for the deployment's `enabled_platforms`.
Keep the REST and MCP examples in `capabilities/social.mdx` in sync.

## Maintaining the media reference

The scenario sync only manages `/v2/ops`. Check `capabilities/media.mdx` and
`api-reference/media/overview.mdx` against the server's `docs/media.md`,
`internal/handler/mediaspec/openapi.yaml` and `internal/handler/mediaspec/mcp-catalog.json`
when the media API changes. Publish these pages when the deployment exposes
`/v1/media` and the Console has the corresponding Marketplace switch.

## Notes

- Match the Console's Get Started prompt and [install instructions](https://agentkey.app/install.md).
  Check client-specific commands in the [skill repository](https://github.com/chainbase-labs/Agentkey).
  The installer uses the CLI device-code flow. Native MCP plugins can use OAuth.
- Verify the optional MCP `send_feedback` arguments in `internal/handler/mcp_feedback.go`
  and the reporting limit in `internal/store/mcp_feedback.go` in the server repository.
- Link to https://agentkey.app/pricing.html for current plan prices and allowances.
  Media examples are in credits per task. Verify them with a free quote before publishing.
- Keep the full catalog totals in `snippets/catalog-coverage.mdx` separate from
  the services enabled on a particular deployment. Count tools once across REST and MCP.
- The Scenario sync script prints the number of methods, public pages and exclusions
  for the current snapshot. Compare its output with `scripts/scenario-excluded.txt`.
- Brand assets in `logo/` and `favicon.svg` are placeholders.

## Deploy

Connect the repo in the [Mintlify dashboard](https://dashboard.mintlify.com);
changes pushed to the default branch deploy automatically.
