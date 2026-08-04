# Message Templates

Message templates are the sample data (HL7 messages, CDA documents, FHIR bundles, XML, JSON, etc.) stored on each connector's transformer and response transformer. OIE uses these templates for auto-mapping and as reference data during development.

Searching message templates is useful for:

- Finding OIDs, code systems, or identifier roots across all channels
- Locating test patient IDs or MRNs that may be embedded in sample data
- Finding specific HL7 segments or fields across your environment
- Identifying channels that process a particular message type

## Why Off by Default

The **Message Templates** option is off by default for three reasons:

1. **Message templates are data, not code.** Most searches target scripts — variable names, function calls, logic patterns. Including templates in every search adds noise.

2. **Templates can be large.** CDA documents, FHIR bundles, and other clinical documents can be 500 KB or more per template. Searching these takes more time than searching scripts.

3. **Regex performance.** Complex regex patterns on large templates can be slow. The per-script timeout protects against runaway patterns, but searches will take longer overall.

## Recommendations

- **Use literal search** (regex off) when searching message templates. Literal matching is significantly faster than regex on large documents.
- **Keep regex patterns simple** if you must use regex. Avoid backtracking-heavy patterns.
- **Combine with Selected Channels Only** to limit the scope when you know which channels to search.

## What Gets Searched

For each connector (source and destinations), the following templates are searched when this option is enabled:

| Template | Location |
|----------|----------|
| Inbound Template | Connector > Transformer |
| Outbound Template | Connector > Transformer |
| Response Inbound Template | Connector > Response Transformer |
| Response Outbound Template | Connector > Response Transformer |

Results appear under the channel name with location breadcrumbs like `Source > Inbound Template` or `Dest 1: MyDest > Response Outbound Template`.

---

[← Regex Tips](Regex-Tips) | [Next: Permissions →](Permissions)
