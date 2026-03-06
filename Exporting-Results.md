# Exporting Results

After a search completes, click **Export** to save results to a file. The file chooser lets you select between JSON and CSV formats.

## JSON Format

JSON export includes search metadata (query, options used) and the full result list. This format is useful for programmatic processing or archiving searches with full context.

```json
{
  "query": "channelMap",
  "caseSensitive": false,
  "regex": false,
  "searchChannels": true,
  "searchCodeTemplates": true,
  "searchGlobalScripts": true,
  "searchMessageTemplates": false,
  "resultCount": 42,
  "results": [
    {
      "groupType": "CHANNEL",
      "channelId": "abc-123",
      "channelName": "My Channel",
      "location": "Source > Transformer > Step 0 (JavaScript): init",
      "lineNumber": 5,
      "lineText": "var name = channelMap.get('patientName');"
    }
  ]
}
```

### JSON Fields

| Field | Description |
|-------|-------------|
| `query` | The search string used |
| `caseSensitive` | Whether case-sensitive matching was enabled |
| `regex` | Whether regex mode was enabled |
| `searchChannels` | Whether Channels scope was enabled |
| `searchCodeTemplates` | Whether Code Templates scope was enabled |
| `searchGlobalScripts` | Whether Global Scripts scope was enabled |
| `searchMessageTemplates` | Whether Message Templates scope was enabled |
| `resultCount` | Total number of matches |
| `results` | Array of match objects |

### Match Object Fields

| Field | Description |
|-------|-------------|
| `groupType` | `CHANNEL`, `CODE_TEMPLATE`, or `GLOBAL_SCRIPT` |
| `channelId` | Channel or code template UUID (null for global scripts) |
| `channelName` | Channel name, code template name, or global script name |
| `location` | Full path to the match location |
| `lineNumber` | Line number within the script (1-based) |
| `lineText` | The text of the matching line (trimmed) |

## CSV Format

CSV export is a flat file suitable for Excel, Google Sheets, or other spreadsheet tools. It contains only the match data without search metadata.

```csv
groupType,channelId,channelName,location,lineNumber,lineText
CHANNEL,abc-123,My Channel,Source > Transformer > Step 0 (JavaScript): init,5,var name = channelMap.get('patientName');
CODE_TEMPLATE,def-456,myHelper,Utility Library > myHelper,12,function myHelper(input) {
GLOBAL_SCRIPT,,Deploy,Deploy,3,globalMap.put('startTime', new Date());
```

Values containing commas, quotes, or newlines are properly escaped with RFC 4180 quoting.

## Export Metadata Accuracy

The export captures the search options that were in effect when the search was executed, not the current state of the checkboxes. If you change options after a search but before exporting, the export will still reflect the original search parameters.

---

[← Search Options](Search-Options) | [Next: Regex Tips →](Regex-Tips)
