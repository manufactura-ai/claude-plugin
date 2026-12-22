# Manufactura for Claude

This repository holds the Manufactura plugin for Claude. You add it once. New agents, workflows and data then reach you from your Manufactura account, so you never need to add it again.

## Add it in Claude

1. Open Claude and go to Customize, then Plugins.
2. Click Add, then Add marketplace.
3. Paste https://github.com/manufactura-ai/claude-plugin into the field and add it. Add a marketplace only from a source you trust.
4. Select the Manufactura plugin to read what it holds, then select Add.
5. Sign in to your Manufactura account when Claude asks. Open the sign-in email in the same browser.

On a Team or Enterprise plan, an Owner must first turn on User-created skills in Organization settings, Plugins & skills, Policy.

## Add it in Claude Code

Type this in Claude Code. It adds the marketplace and installs Manufactura in one step:

```
/plugin install manufactura --marketplace manufactura-ai/claude-plugin
```

On an older Claude Code, type `/plugin marketplace add manufactura-ai/claude-plugin` first, then install Manufactura from the list.

Then turn on auto-update, so each new version of the plugin reaches you by itself. Claude Code leaves auto-update off for a marketplace you add yourself. Type `/plugin`, open the Marketplaces tab, select manufactura and turn on auto-update.

Then sign in to your Manufactura account. Type `/mcp`, select manufactura and select Authenticate, then sign in in the browser that opens. If Claude Code gives you a sign-in link in the chat instead, open it and sign in.

## What is inside

The plugin is in `plugins/manufactura`. Its own README says what it sends and where. Read the [support page](https://manufactura.ai/support/) for help, the [privacy policy](https://manufactura.ai/privacy/) for how your data is used, and the [terms](https://manufactura.ai/terms/) for the rules of use.
