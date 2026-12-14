# Waystone for Windows

Download the newest `Waystone-Setup` installer from [Releases](https://github.com/Smacker2/waystone-updates/releases/latest). The installer includes the automatic update feed. In Waystone, select **Check for Updates** to check immediately.

For an older copy of Waystone, select **Waystone → Edit Online Update Source** and use this configuration once:

```json
{
  "kind": "https",
  "value": "https://github.com/Smacker2/waystone-updates/releases/latest/download/latest.json"
}
```

Waystone verifies its signed update manifests and downloads only changed components when an in-place patch is available. Your campaign and profile data are stored separately from the program.
