# @zorv/mcp

Model Context Protocol (MCP) stdio server enabling multiple AI coding agents and humans to edit the same live CRDT buffer concurrently via `@zorv/core`.

## Setup

`@zorv/mcp` is not published to npm yet, so build it from a clone of this repository. You need Node.js 20 or newer. On Windows, run these commands in Git Bash, because the build uses `chmod`.

```bash
npm ci
npm run build --workspace=@zorv/core
npm run build --workspace=@zorv/mcp
```

This creates `packages/mcp/dist/index.js`. In the configurations below, replace `/absolute/path/to/zorv` with the full path of your clone. On Windows, use forward slashes, such as `C:/Users/you/zorv`.

### Claude Desktop

Open **Settings → Developer → Edit Config**, or edit the file directly:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "zorv": {
      "command": "node",
      "args": ["/absolute/path/to/zorv/packages/mcp/dist/index.js"]
    }
  }
}
```

If the file already has an `mcpServers` section, add only the `zorv` entry to it. Then quit Claude Desktop completely and start it again.

### Cursor

Edit `~/.cursor/mcp.json` to use the server in every project, or `.cursor/mcp.json` inside one project:

```json
{
  "mcpServers": {
    "zorv": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/zorv/packages/mcp/dist/index.js"]
    }
  }
}
```

### Visual Studio Code

VS Code supports MCP servers through GitHub Copilot. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`), run **Chat: Open Customizations**, and select **MCP Servers**.

For a workspace-level configuration, create `.mcp.json` in the workspace root:

```json
{
  "mcpServers": {
    "zorv": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/zorv/packages/mcp/dist/index.js"]
    }
  }
}
```

Replace `/absolute/path/to/zorv` with the full path to your Zorv clone. If the file already contains an `mcpServers` section, add only the `zorv` entry.

## Tools

| Tool | Parameters | Returned text |
| --- | --- | --- |
| `zorv_open_buffer` | `roomId`, `initialText` (optional) | The buffer's text |
| `zorv_read_buffer` | `roomId` | The buffer's text |
| `zorv_apply_patch` | `roomId`, `index`, `deleteLen`, `insertText` | The buffer's text after the patch |
| `zorv_get_stats` | `roomId` | JSON statistics |
| `zorv_inspect_document` | `roomId` | JSON statistics and the state vector |
| `zorv_close_buffer` | `roomId` | `closed:<roomId>` |

Open a buffer with `zorv_open_buffer` before calling any other tool on it. If the buffer is already open, `zorv_open_buffer` returns its current text and ignores `initialText`.

### Parameters

All parameters are required except `initialText`.

| Parameter | Type | Description |
| --- | --- | --- |
| `roomId` | string | Unique buffer name. Must not be empty. |
| `initialText` | string | Text for a newly created buffer. Defaults to empty. |
| `index` | integer, 0 to 4294967295 | Zero-based position where the patch starts. |
| `deleteLen` | integer, 0 to 4294967295 | Number of characters to delete at `index`. Use `0` to only insert. |
| `insertText` | string | Text to insert at `index` after the deletion. Use `""` to only delete. |

`index` and `deleteLen` count UTF-16 code units, like JavaScript strings: most characters count as 1, and most emoji count as 2. Values past the end of the text are clamped to the end.

### Results

Every tool returns a single text item. For example, this `zorv_apply_patch` call on a buffer containing `Hello world`:

```json
{ "roomId": "notes", "index": 6, "deleteLen": 5, "insertText": "Zorv" }
```

returns:

```json
{ "content": [{ "type": "text", "text": "Hello Zorv" }] }
```

`zorv_get_stats` then returns this JSON as its text:

```json
{ "activeChars": 10, "tombstoneChars": 5, "blockCount": 3, "pendingOps": 0, "rawBytes": 15, "compressedBytes": 84 }
```

| Field | Meaning |
| --- | --- |
| `activeChars` | Size of the visible text, in UTF-8 bytes |
| `tombstoneChars` | Size of the deleted text the CRDT still tracks, in UTF-8 bytes |
| `blockCount` | Number of run-length encoded blocks |
| `pendingOps` | Operations waiting for earlier ones to arrive |
| `rawBytes` | `activeChars` plus `tombstoneChars` |
| `compressedBytes` | Size of the encoded document. Varies slightly between runs, because each buffer gets a random client ID. |

`zorv_inspect_document` returns the same values, with `activeChars` named `characterCount` and `tombstoneChars` named `tombstoneCount`. It adds `roomId` and `stateVector`, an object with `byteLength`, `hex` and `base64`.

When a call fails, for example because the buffer is not open, the result has `"isError": true` and the text is the error message.

## Limits

- Buffers are kept in memory and are lost when the server stops.
- Each MCP client starts its own server process, so Claude Desktop and Cursor do not share buffers. Agents share a buffer only when they use the same server process and `roomId`.
- Buffers are not connected to rooms in the Zorv web app.
