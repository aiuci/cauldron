# REA evidence for a software map

REA is the existing analysis engine. Discover its current tool schemas through the host. A skill alone does not install/register the server. Use the existing REA skill's recovery branch only if tools or a required provider are actually unavailable; continue supported research meanwhile.

## Select the narrow route

| Target / question | Existing REA route | Evidence boundary |
| --- | --- | --- |
| Existing selected browser page | `list_browser_targets` at the supplied loopback CDP endpoint, then `inspect_web_page` using the returned target ID | Passive observation does not navigate, click, execute page JS, or recover prior traffic. |
| Agent-operated public demo or feature page | `capture_browser_scenario`, with declared actions and selected DOM/accessibility/screenshot capture | Prefer launch mode with an existing installed browser and a temporary profile. Connect mode navigates the selected existing page and may discard unsaved state. Request only necessary capture sections. Read action outcomes and cleanup status. |
| Local Electron/JavaScript package or extracted shipped tree | `analyze_javascript_application`, initially summary for large/unknown inputs; then retained views and focused feature tracing | Static graph and semantic coverage are separate. Dependencies, server behavior and unobserved runtime remain unknown. |
| Native, managed, Android or archive artifact | Follow the installed REA skill's exact target route and current provider capabilities | Do not assume the tool can inspect a package without its required engine or open target. |
| Ordinary source repository | Normal source/tree/search tools | Do not call REA readiness or decompile merely to inspect available source. |

Use an existing accessible target or an official public page selected for the focus. Do not enumerate unrelated user apps or artifacts. Source maps, endpoint names and static branches are candidates until supported by corresponding evidence.

## Bound the check

Choose one workflow question that changes the map. Define initial state, action and expected visible result before an active scenario. Select actions using the current schema; never guess action fields. A docs-only capture can validate connectivity and vendor claims, but cannot pass a product-interaction check. Record a gated or unavailable workflow as partial.

The current browser scenario contract requires at least one action; an empty array is rejected. For a docs-only capture, the installed contract supplies a bounded settling action such as `{"step_id":"settle","action":"wait_for_timeout","duration_ms":1000}`. Select `at_end: ["url", "accessibility"]` when readable page evidence is needed; the default URL-only capture cannot establish feature claims. Verify these fields against the connected schema or installed contract when versions differ.

Keep original tool results and any exported bundle unchanged. For each finding retain the Evidence ID, product/target URL or digest, observation time, operation, inspected scope and limitations. Save analyst feature mappings separately. Prefer same-session retained references for focused views; on a truncated preview request detail pages or a scoped export rather than repeating the producer. Do not silently include unrelated session records in a research export.

## Language that preserves the claim

- **Documented:** the official guide describes card reuse across whiteboards.
- **Artifact-inspected:** the selected package contains a candidate handler; execution is unverified.
- **Runtime-observed:** the declared action produced a visible result in this target/state.
- **Inferred transfer:** a repository's stable note identity could support that workflow; adapter semantics remain untested.
- **Unknown:** persistence after restart or paid-plan behavior was inaccessible.

An accessibility/DOM capture of a marketing page is runtime observation of that page, and documentation evidence for the advertised application feature. Keep those scopes separate in the feature map.
