# Quick Reference

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Enter | Execute search (when cursor is in the search field) |
| Escape | Close the search dialog |

## Quick Tasks

| Task | Steps |
|------|-------|
| Search all artifacts | Type query, click Search |
| Find a channel by name | Type the name, click Search (names are searched with their scope) |
| Search current channel only | Open channel editor, click Source Code Search in task pane |
| Search selected channels | Select channels in list, click Source Code Search, check "Selected Channels Only" |
| Search with regex | Check Regex, type pattern, click Search |
| Export to JSON | Search, click Export, select JSON filter, save |
| Export to CSV | Search, click Export, select CSV filter, save |

## Search Scope Quick Reference

| Scope | What It Searches |
|-------|-----------------|
| Channels | Channel name and description, pre/post processing, deploy/undeploy, filter rules, transformer steps, response transformer steps |
| Code Templates | Name, description, and code body of all code templates across all libraries |
| Global Scripts | Global deploy, undeploy, preprocessor, postprocessor, and their names |
| Message Templates | Inbound/outbound templates on transformers and response transformers |
| Connector Properties | Connector configuration as XML: endpoint URLs, hosts, file paths, queue names |

## Common Search Patterns (Regex Mode)

| To Find | Pattern |
|---------|---------|
| Map reads | `channelMap\.get\|globalMap\.get\|sourceMap\.get` |
| Map writes | `channelMap\.put\|globalMap\.put` |
| Log statements | `logger\.(info\|error\|warn\|debug)` |
| Code markers | `TODO\|FIXME\|HACK\|WORKAROUND` |
| OID prefix | `2\.16\.840\.1\.113883` |
| HTTP calls | `HttpUtil\|java\.net\.URL\|HttpURLConnection` |
| Database references | `executeQuery\|executeUpdate\|SELECT\|INSERT\|UPDATE` |
| Error handling | `catch\s*\(` |
| Throw statements | `throw\s+new` |
| Variable assignments from msg | `var\s+\w+\s*=\s*msg` |

---

[← FAQ](FAQ)
