# hexad plugin for Claude

Lets Claude start, follow and answer sessions on your own hexad server.

This repository holds no server address, password, key or token. You enter the address when you set the plugin up, and you sign in through your server's own sign-in page.

## Claude Code

```
/plugin marketplace add Ref12/hexad-plugin
/plugin install hexad@hexad
```

Enter the address of your hexad server's MCP endpoint when asked, for example `https://hexad.example.com/mcp`. If you are not asked, run `/plugin configure hexad@hexad`. Then run `/mcp`, choose `hexad` and sign in.

## claude.ai

Plugins on claude.ai cannot ask for an address, so the connection is added separately:

1. Add your hexad server as a custom connector, with the address of its MCP endpoint, and sign in.
2. Add this repository as a plugin marketplace on the plugins page, and add the `hexad` plugin. It brings the instructions.
