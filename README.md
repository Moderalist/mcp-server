# Moderalist MCP server

To-do list app. Manage your to-dos from Claude or Cursor: add tasks, set due dates and priorities.

This page explains how to connect. Moderalist hosts the server, so there is nothing to install.

- App: https://moderalist.com
- How to connect, step by step: https://moderalist.com/ai-tools/
- Server address: `https://api.moderalist.com/v1/mcp` (Streamable HTTP)
- Official MCP Registry name: `com.moderalist/lists`

## Connect

You need Sync, the paid plan (30 days free). Claude connects when you sign in. Cursor and other tools need a key.

### Claude

1. Open Settings, Connectors, Add custom connector.
2. Give it a name, for example "Moderalist".
3. Paste the server address: `https://api.moderalist.com/v1/mcp`
4. Press Connect, sign in to Moderalist and press Allow.

### Cursor

1. In Moderalist, open Settings, AI tools, Make a key. Copy the key straight away. You won't be able to see it again.
2. In your home folder, open the file `.cursor/mcp.json`, or make it if it isn't there, and paste this. If the file already lists other tools, add only the "moderalist" part.
3. Put your key in place of `your-key`.

```json
{
  "mcpServers": {
    "moderalist": {
      "url": "https://api.moderalist.com/v1/mcp",
      "headers": {
        "Authorization": "Bearer your-key"
      }
    }
  }
}
```

### Other tools

Use the server address, and send your key in the header `Authorization: Bearer your-key`.

### Keep your key private

- Anyone with your key can read and change your lists. Treat it like a password.
- Don't put it in a project folder. It can end up on GitHub with the rest of the project.
- Don't add it to a connector that a whole team shares. Everyone on the team would change your lists as you.
- If it leaks, remove it in Settings, AI tools, and make a new one.

## Try asking

- What lists do I have?
- What's left on my Saturday list?
- Add milk to my shopping list
- Make a packing list for a weekend away

## Tools

| Tool | What it does |
|---|---|
| `list_lists` | See your lists |
| `open_tasks` | See everything still to do |
| `read_list` | Read a list |
| `create_list` | Make a list |
| `add_task` | Add a task or a sub-task |
| `edit_task` | Change a task's words |
| `tick_task` | Tick or untick a task |
| `cancel_task` | Cancel a task, or put it back |
| `move_task` | Move a task and its sub-tasks within a list |
| `set_priority` | Set a task's priority |
| `set_due_date` | Set, change or remove a due date |

## Help

Email hello@moderalist.com
