# Search Options

## Search Modes

| Option | Default | Description |
|--------|---------|-------------|
| **Case Sensitive** | Off | Match exact case. When off, `patient` matches `Patient`, `PATIENT`, etc. |
| **Regex** | Off | Use Java regular expression syntax. When off, all characters are treated as literals. |

## Search Scopes

| Option | Default | Description |
|--------|---------|-------------|
| **Channels** | On | Search channel-level scripts and connector scripts, plus each channel's name and description. |
| **Code Templates** | On | Search all code template libraries, including each template's name and description. |
| **Global Scripts** | On | Search global deploy, undeploy, preprocessor, and postprocessor scripts, and their names. |
| **Message Templates** | Off | Search inbound/outbound message templates on connectors. See [Message Templates](Message-Templates) for details. |
| **Connector Properties** | On | Search connector configuration, including endpoint URLs, hosts, file paths, and queue names. |

At least one scope must be meaningful for a search to return results. Unchecking all scopes will simply return no matches.

**Selected Channels Only** sits with the search modifiers rather than the scopes, because it narrows which channels are considered rather than adding a category of content.

## Names and Descriptions

Since 1.3.0, an artifact's name and description are searched alongside its code, as part of that artifact's own scope. There is no separate option to enable.

This matters most for channels, whose name appears in no script at all. Before 1.3.0, searching for a channel by name returned nothing.

For code templates it is less obvious but still useful. A `FUNCTION` template's body usually carries the same name in its `function` declaration, so searching the name found it anyway, but only while the name field and the function name stay in sync. A drag-and-drop code snippet has no declaration at all, so its name is the only label it has. A template's description is a separate property that never appears in the body.

Because names travel with their own scope, unchecking **Channels** also excludes channel names from the search.

## What Gets Searched

### Channels

When **Channels** is checked, the following are searched for each channel:

- Channel Name and Description
- Preprocessing Script
- Postprocessing Script
- Deploy Script
- Undeploy Script
- Source connector: Filter rules, Transformer steps, Response Transformer steps
- Each destination connector: Filter rules, Transformer steps, Response Transformer steps

Each filter rule and transformer step is searched individually. The result location includes the step number, type, and name (e.g., `Source > Transformer > Step 0 (JavaScript): init`).

### Code Templates

When **Code Templates** is checked, the code body, name, and description of every code template are searched. Results are **grouped under their library** in the tree (e.g., **My Library → myUtilityFunction**), so templates with the same name in different libraries stay distinct. Templates that belong to no library are grouped under **(No Library)**.

### Global Scripts

When **Global Scripts** is checked, all global scripts are searched, along with their names. These are the scripts found under **Channels > Edit Global Scripts** in OIE Administrator.

### Connector Properties

When **Connector Properties** is checked, each connector's configuration is searched as serialized XML. This is how a search finds an endpoint hostname, an SFTP path, or a queue name that appears nowhere in any script.

Note that a connector's own name is not part of its properties, so it is not matched here. Connector names do appear in result locations, such as `Dest 1: Send to EMR > Transformer`.

### Message Templates

When **Message Templates** is checked, the inbound and outbound message templates on each connector's transformer and response transformer are searched. See [Message Templates](Message-Templates) for important performance considerations.

## Selected Channels Only

When channels are selected in the Channels list before opening the search dialog, the **Selected Channels Only** checkbox becomes enabled. Checking it restricts the channel search to only the selected channels.

This is useful when you want to search a specific group of channels without searching the entire environment. Code Templates and Global Scripts are not affected by this filter.

When the search dialog is launched from the channel editor, this option is automatically checked and locked to the current channel.

On a server using role-based authorization, results are additionally limited to the channels your role can access, regardless of what is selected here. See [Permissions](Permissions).

---

[← Getting Started](Getting-Started) | [Next: Exporting Results →](Exporting-Results)
