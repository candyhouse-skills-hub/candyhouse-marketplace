# Candyhouse Marketplace

Candyhouse's Claude Code plugin marketplace. Each listed plugin lives in its own repository — this repo only holds the catalog (`.claude-plugin/marketplace.json`), not any plugin code.

## Add this marketplace

```
/plugin marketplace add candyhouse-skills-hub/candyhouse-marketplace
```

## Install a plugin from it

```
/plugin install <plugin-name>@candyhouse-marketplace
```

## Adding a new plugin to the catalog

1. The plugin must live in its own repository with a valid `.claude-plugin/plugin.json` at its root.
2. Add an entry to `.claude-plugin/marketplace.json`'s `plugins` array:
   ```json
   {
     "name": "<plugin-name>",
     "source": {
       "source": "url",
       "url": "https://github.com/<org>/<repo>.git"
     }
   }
   ```
3. Run `claude plugin validate .` before committing.
