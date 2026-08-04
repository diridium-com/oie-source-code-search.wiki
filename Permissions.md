# Permissions

Starting in 1.3.0, the plugin publishes a permission to the server and honors per-role channel restrictions. What that means for you depends entirely on whether your server uses role-based authorization.

## Stock OIE

Nothing changes. The default authorization controller permits every operation for every authenticated user, exactly as it does for the channel editor. Any user who can log in can already open every channel, code template, and global script in the Administrator, so the search exposes nothing new.

You can stop reading here unless you run a role-based authorization plugin.

## Role-based servers

On a server running a role-based authorization controller, the plugin registers a single permission:

| Permission | Grants |
|------------|--------|
| **Search Source Code** | Access to both search operations and both menu entries |

A role must be granted this permission before its users can search. Without it, a search returns a `403` naming the missing permission.

### Results stay inside the role

Granting the permission does not hand over the whole server. Search results are limited to what the role can already reach:

| Content | Behavior for a channel-restricted role |
|---------|----------------------------------------|
| Channels | Channels outside the role are skipped entirely, along with their scripts, message templates, connector properties, names, and descriptions |
| Code Templates | Limited to libraries in scope for at least one accessible channel. Templates belonging to no library are excluded |
| Global Scripts | Excluded, since they are server-wide rather than channel-scoped |

A channel a role cannot access is never visited, so its name cannot surface through a name search either.

### Incomplete results are labeled

When anything is filtered out, the dialog says so above the results, including a count of the channels that were withheld:

> Limited results: 3 channels were excluded because your role does not grant access to them. Code templates and global scripts outside your role's channels are excluded as well, so this list may be incomplete.

The notice also appears when a filtered search finds nothing, so a restricted user never sees a bare "No matches found" for a query that would have matched in a channel they cannot see.

Exports carry the same warning. JSON exports include `restricted` and `skippedChannelCount` fields, and a filtered CSV export gets a leading comment row. An exported file outlives the dialog that produced it, so a partial result set is never mistaken for a complete one.

### Auditing

Both operations are auditable. Searches appear in the server event log with the user, the query, and the channel filter. Note that the query string itself is recorded, so a search for a patient identifier writes that identifier into the event log.

## Upgrading from 1.2.0 or earlier

**This is a behavior change on role-based servers.** Before 1.3.0 the plugin registered no permission, so its operations fell through to whatever the authorization controller does with unmapped operations. In practice that usually meant any user holding any role could search everything, regardless of their channel restrictions.

After upgrading, an administrator must grant **Search Source Code** to each role that should keep it. Users whose roles have not been granted the permission will find their searches denied.

See [issue #5](https://github.com/diridium-com/oie-source-code-search/issues/5) for the full write-up of what the gap was and who it affected.

## Known limitation

The menu entry is currently visible even to users whose role lacks the permission. Clicking it and running a search is correctly denied by the server, so this is a cosmetic issue rather than an exposure, but it is untidy.

The cause is upstream: the engine only evaluates task visibility for its own built-in task indices, and never for entries added by a plugin, so the permission has no opportunity to hide them. Tracked as [issue #8](https://github.com/diridium-com/oie-source-code-search/issues/8) here and [role-based-access-control#8](https://github.com/diridium-com/role-based-access-control/issues/8) upstream.

## Version Information

| Attribute | Value |
|-----------|-------|
| Introduced | 1.3.0 |
| Applies to | Servers running a role-based authorization controller |
| Stock OIE | No effect |

---

[← Message Templates](Message-Templates) | [Next: FAQ →](FAQ)
