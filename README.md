# Fullcast MCP skills

Skills that teach Claude how to work in Fullcast through the Fullcast MCP connector. Install them once as a plugin and Claude keeps them up to date.

## Install

In Claude Code:

```
/plugin marketplace add fullcast-io/fullcast-mcp-skills
/plugin install fullcast-mcp-skills@fullcast
```

In Claude (Customize > Plugins), add the marketplace `fullcast-io/fullcast-mcp-skills`, then install **Fullcast MCP skills**.

You also need the **Fullcast** connector connected and signed in to your Fullcast tenant. The skills drive that connector's tools; they do not replace it.

## Get updates

Each change to a Fullcast skill publishes a new plugin version to this repository.

Third-party marketplaces do not update in the background by default. Do one of these:

- Turn on auto-update: in Claude Code run `/plugin`, open **Marketplaces**, select **fullcast**, and turn on auto-update.
- Update by hand: run `/plugin marketplace update fullcast`.
- Team and Enterprise admins can register the marketplace and turn on auto-update for everyone with `extraKnownMarketplaces` and `enabledPlugins` in managed settings.

## For maintainers

Do not edit the files under `plugins/fullcast-mcp-skills/skills/` here. They are copied from the `mcp-openapi/skills/` folder of Fullcast's core repository by a workflow, and the next sync overwrites any change made here. The workflow also bumps `version` in `plugins/fullcast-mcp-skills/.claude-plugin/plugin.json`, which is what tells Claude a new version exists.
