This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-mcp#readme). The README is the full guide and is always the most current.

## Install

```bash
pip install hotkv-mcp
```

or run it without installing, with [uv](https://docs.astral.sh/uv/):

```bash
uvx hotkv-mcp --url hotkv://localhost:6379
```

Python 3.10 or newer.

## Connect a client

The server speaks stdio by default, so a client launches it as a subprocess.

**Claude Code**

```bash
claude mcp add hotkv -- uvx hotkv-mcp --url hotkv://localhost:6379
```

**Claude Desktop, Cursor and other clients that read an `mcpServers` file**

```json
{
  "mcpServers": {
    "hotkv": {
      "command": "uvx",
      "args": ["hotkv-mcp", "--read-only"],
      "env": { "HOTKV_URL": "hotkv://:your-password@localhost:6379" }
    }
  }
}
```

Keep the password in `HOTKV_URL` (or the client's secret store) and not on the command line,
where other users of the machine can see it. Use `hotkvs://` for a TLS connection.
