# based

Six Codex skills for taking one feature from specification to local merge. Choose one way to make them available across projects for your user account.

## Work from a live checkout

For a checkout at `~/Work/Based.Skills`, run these commands once to link the repository into your user skills directory.

```sh
mkdir -p ~/.agents/skills
ln -s ~/Work/Based.Skills ~/.agents/skills/based
```

If `~/.agents/skills/based` already points to this checkout, setup is complete. Codex follows the repository's visible `skills/` link to the six skill directories. Edits take effect from the checkout. In a new Codex session, type `$` and select `based:based-code` for the complete workflow or `based:spec` for the interview alone.

## Install the packaged version

From the repository root, register the local marketplace and install the bundle.

```sh
codex plugin marketplace add "$PWD"
codex plugin add based@based
```

The plugin installation uses a cached copy. The [plugin manifest](.claude-plugin/plugin.json) lists the skills included in a release, and the [marketplace](.claude-plugin/marketplace.json) exposes them as one installable package.
