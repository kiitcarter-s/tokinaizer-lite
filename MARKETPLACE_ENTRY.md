# Marketplace entry for Tokinaizer Lite

Add this object to the `plugins` array in `.grok-plugin/marketplace.json` on a fork of [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace) (reviewed against commit `7f9f9cfa5f51ae56baef70c82b9b064323066d33`).

`sha` below is a 40-character placeholder. Replace it with the real HEAD of the public repo before opening the marketplace pull request. `scripts/validate-catalog.py` accepts only 40 lowercase hex characters, and it will not accept a branch name, a tag, or a short SHA.

```json
{
  "name": "tokinaizer-lite",
  "description": "Free Tokinaizer Lite skill. Shortens instructions, pasted context, and the allowed length of an answer. Smaller public subset of the paid Tokinaizer skill.",
  "category": "productivity",
  "source": {
    "source": "url",
    "url": "https://github.com/kiitcarter-s/tokinaizer-lite.git",
    "sha": "0000000000000000000000000000000000000000"
  },
  "homepage": "https://github.com/kiitcarter-s/tokinaizer-lite",
  "keywords": ["tokinaizer", "tokinaizer lite"]
}
```

No `domains` field. Tokinaizer does not have its own host. `payhip.com` and `gumroad.com` are shared storefronts, so listing them would suggest this plugin on unrelated pages.

Keywords are the product name only. Leave out generic words such as tokens, ai, or prompt. Those fields drive the Grok Build install suggestion.

## Remaining steps

Do these yourself. The public repository does not exist yet, and this file does not open a pull request against `xai-org/plugin-marketplace`.

1. Create a new **public** repository `https://github.com/kiitcarter-s/tokinaizer-lite`. The private repo `kiitcarter-s/tokinaizer` cannot be the catalog source: marketplace CI has to clone the pinned commit, and that repo also contains the paid skill. Publishing the parent repo would publish the paid skill.
2. Push **only** the contents of this `tokinaizer-lite/` directory as the root of that new repository (`.grok-plugin/plugin.json`, `skills/tokinaizer-lite/SKILL.md`, `README.md`, `LICENSE` at the repo root). Do not nest them in another `tokinaizer-lite/` folder, and do not push `../skills/token-saver/`.
3. Pin the commit. From any machine that can see the public repo:

   ```bash
   git ls-remote https://github.com/kiitcarter-s/tokinaizer-lite.git HEAD
   ```

   The first field is the 40-character SHA. Put that value in `source.sha` in place of `0000000000000000000000000000000000000000`. The commit must stay reachable. A force-push that removes it makes catalog CI fail.

4. Fork `https://github.com/xai-org/plugin-marketplace` and branch from `main`.
5. Append the JSON object above to the `plugins` array in `.grok-plugin/marketplace.json`. Keep the file valid JSON (commas between entries, no trailing comma).
6. From the marketplace repo root, regenerate the index and validate:

   ```bash
   python3 scripts/generate-plugin-index.py
   python3 scripts/validate-catalog.py
   python3 scripts/generate-plugin-index.py --check
   ```

   `generate-plugin-index.py` clones `source.url` at `source.sha`. Both commands have to succeed, and the regenerated `.grok-plugin/plugin-index.json` has to be committed. Do not edit that index by hand.

7. Open a pull request against `xai-org/plugin-marketplace`. CI runs the validator and `generate-plugin-index.py --check`. Code-owner review is required.

## Review notes from CONTRIBUTING

- The source URL is the personal account `kiitcarter-s`, which is the owner's GitHub account. CONTRIBUTING says a branded plugin sourced from a personal account may be questioned. There is no separate org to move it to.
- The plugin ships one skill and nothing else: no hooks, no MCP server, no LSP server, no install script, no network client.
- License is MIT, stated in `LICENSE` and in `.grok-plugin/plugin.json`. The private parent repo states no license; MIT applies to this lite folder only.
