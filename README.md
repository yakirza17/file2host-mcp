<p align="center"><img src="assets/logo.png" width="96" alt="File2Host"></p>

# File2Host MCP server

Free file sharing for AI assistants. [File2Host](https://f2h.io/en/) has shared files by link since 2006. Its remote MCP server lets Claude, ChatGPT, Cursor, VS Code, Gemini CLI, Codex and other MCP apps upload a file and hand back a link anyone can open, organize your folders, open a link where other people send you files, and send files end-to-end encrypted.

```
https://api.f2h.io/mcp
```

Streamable HTTP with OAuth sign-in. No API key: you sign in to File2Host once, choose to allow the app, and can disconnect it at any time on your account page. Any File2Host account works, free ones included.

This repository holds only the connection settings, a skill and the plugin files for the apps that install from GitHub. The server itself runs at File2Host.

## What it can do

- **Upload and share:** upload a file the assistant made, or a file from your computer of any size your plan allows, and get a share link, with an optional password, expiry date and QR code.
- **Receive files:** open a receive link on a folder, so clients or friends upload into it with no account, then ask what arrived and who sent it.
- **Send encrypted:** the file and its name are encrypted before the upload, and the key stays in the link.
- **Find and organize:** search your files by name, create folders, rename, move, change who can open a file, and restore from the trash.
- **Look up and download:** see what any File2Host link holds, and download files or whole folders as a ZIP on paid plans.

The assistant asks you before it deletes anything or lets more people in. Deleted files stay restorable for 30 days.

| Tool | What it does |
|---|---|
| `upload_file` | Upload a file and get its share link |
| `list_my_files` | List and search your files and folders |
| `organize_files` | Create folders, rename, move, restore from the trash |
| `set_sharing` | Public, password or private; expiry; receive links |
| `check_inbox` | What people sent through your receive links |
| `get_file` | What a File2Host link holds |
| `download_file` | Download a file or a folder as a ZIP (paid plans) |
| `read_file_text` | Read the text of a file (Plus and Studio) |
| `delete_files` | Move items to the trash, after you say yes |
| `get_account` | Your plan, storage used and storage left |

## Connect

### Claude

Add File2Host from [Claude's connector directory](https://claude.ai/directory/connectors/file2host).

**Claude Code**, as a plugin with the File2Host skill:

```
claude plugin marketplace add yakirza17/file2host-mcp
claude plugin install file2host@file2host
```

Then run `/mcp`, choose `f2h` and sign in. Or add only the server:

```
claude mcp add --transport http f2h https://api.f2h.io/mcp
```

### ChatGPT

Add File2Host from [ChatGPT's app directory](https://chatgpt.com/plugins/plugin_asdk_app_6b01a7c4b3fc819194d5688450f1d10f).

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "f2h": {
      "url": "https://api.f2h.io/mcp",
      "auth": {
        "CLIENT_ID": "https://api.f2h.io/oauth/apps/cursor.json"
      }
    }
  }
}
```

### VS Code

[Install in VS Code](https://f2h.io/en/agents), or run **MCP: Add Server**, choose HTTP and enter `https://api.f2h.io/mcp`.

### Gemini CLI

```
gemini extensions install https://github.com/yakirza17/file2host-mcp
```

Then run `/mcp auth f2h` and sign in.

### Codex

```
codex mcp add f2h --url https://api.f2h.io/mcp
```

### Other apps

Any app that connects to a remote MCP server by URL with OAuth works: enter `https://api.f2h.io/mcp`. More steps for each app: https://f2h.io/en/agents

## Plans

Free: upload with no sign-up, up to 1 GB per file; a free account adds 5 GB of storage, receive links and encrypted sending. Plus and Studio raise the limits to 5 GB and 10 GB per file, remove ads and the wait, and let assistants download files for you. See https://f2h.io/en/pages/upgrade

## Privacy and support

- Privacy policy: https://f2h.io/en/pages/privacy
- Terms: https://f2h.io/en/pages/terms
- Contact: support@file2host.com or https://f2h.io/en/pages/contact

Also listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/) as `io.f2h/files`.
