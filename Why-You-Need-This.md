# Why You Need This

**"Which channels use that deprecated code template?"** — Search for the function name across all channels. The results tell you exactly which channels call it, in which connector, and on which step.

**"Someone hardcoded a production IP address somewhere."** — Search for the IP. Every occurrence across every script, every channel, every code template — found in seconds.

**"We're migrating from `channelMap` to `channelProperties`."** — Search for `channelMap.put` and export the results to CSV. Hand the spreadsheet to your team as a migration punch list with channel names, locations, and line numbers.

**"A vendor changed their OID and we need to find every reference."** — Turn on Message Templates and search for `2.16.840.1.113883.3.123`. Hits in both scripts and sample messages, across all channels, in one search.

**"Is anyone using `java.net.URL` instead of our HTTP utility?"** — Regex search for `new\s+URL\(` across all channels and code templates. Find the offenders before they cause connection pool issues in production.

**"I inherited 200 channels and I have no idea what's in them."** — Search for `TODO`, `FIXME`, `HACK`, or `WORKAROUND`. Instant archaeology. Export to JSON and you have a technical debt inventory.

**"Which channels reference this database table?"** — Search for the table name. The location breadcrumbs tell you whether it's in a Database Reader query, a JavaScript writer, or a transformer step.

**"Our security audit needs a list of every channel that uses Basic Auth."** — Search for `Authorization` or `Basic ` across all channels. Export to CSV for the auditors.

**"I need to rename a global map key but I'm afraid of breaking something."** — Search for the key name. See every channel and script that reads or writes it. Refactor with confidence.

**"The new developer keeps putting `try/catch` blocks that swallow exceptions."** — Regex search for `catch\s*\(` and review the results. Code review across the entire environment in one click.

**"Who left `// TODO: fix this later` three years ago?"** — Search for `TODO`. Sort by channel. Schedule a meeting. Bring receipts.

**"The server log is full of mystery `logger.info` messages with no channel name."** — Search for `logger.info` and look for the ones missing a channel identifier. Find the culprit. Add a prefix. Restore order.

---

[← Home](Home) | [Next: Getting Started →](Getting-Started)
