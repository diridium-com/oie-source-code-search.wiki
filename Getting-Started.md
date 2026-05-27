# Getting Started

Source Code Search is an OIE plugin — install it through the OIE Administrator Tool like any other plugin and restart the engine.

## Opening the Search Dialog

Source Code Search can be launched from two locations within OIE Administrator.

### From the Channels List

1. Navigate to the **Channels** view.
2. Optionally select one or more channels to narrow the search scope.
3. Click **Source Code Search** in the task pane on the left.

If channels are selected in the list, the "Selected Channels Only" checkbox becomes available in the search dialog.

![Channel list task](images/1.png)

### From the Channel Editor

1. Open a channel for editing.
2. Click **Source Code Search** in the task pane.

When launched from the channel editor, the search is automatically scoped to the current channel. The Channels checkbox is locked on and "Selected Channels Only" is checked and greyed out.

![Channel editor task](images/2.png)

## Your First Search

1. Type a search term in the **Search** field (e.g., `channelMap`).
2. Press **Enter** or click **Search**.
3. The plugin first counts matches. If there are more than 5,000, you'll be prompted to continue or refine your query.
4. Results appear in a tree organized by artifact type, name, and location.

![Search results](images/3.png)

## Understanding the Result Tree

Results are organized hierarchically:

| Level | Description |
|-------|-------------|
| **Root** | Artifact type — Channels, Code Templates, or Global Scripts |
| **Name** | Channel name or global script name |
| **Location** | Script location path, e.g., `Source > Transformer > Step 2 (Mapper): patientId` |
| **Match** | Line number and matched text. The matching portion is highlighted in yellow. |

**Code Templates** are grouped by their library, so matches nest one level deeper:

```
Code Templates
  My Library
    myUtilityFunction
      Line 12: ...
  (No Library)
    orphanedFunction
      Line 8: ...
```

This mirrors how code templates are organized in the editor and keeps same-named functions in different libraries cleanly separated.

![Code template matches grouped under their library](images/5.png)

Above, a single search spans every artifact type at once. Under **Code Templates**, each match sits beneath the library it belongs to (here, *The Health* and *Library 2*), so you can see at a glance where a template lives.

The tree expands automatically after each search. Matching text within each result line is highlighted to help you quickly identify the match in context.

---

[← Why You Need This](Why-You-Need-This) | [Next: Search Options →](Search-Options)
