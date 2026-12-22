# Contributing

Thanks for helping to improve the Connecti5 plugin.

This repository contains only the plugin: its manifest, skills and documentation. For problems with your account or the Connecti5 service, use https://connecti5.com/contact.

## Suggest a change

1. Open an issue that describes the problem or idea.
2. Fork the repository and make your change on a branch.
3. Run `claude plugin validate .` and fix what it reports.
4. Try the plugin with `claude --plugin-dir .`.
5. Open a pull request that says what changed and why.

## Rules

- Never commit passwords, tokens, keys or real contact data. Use made-up names in examples.
- Skills must keep the preview and approval step for every change to a user's data.
- For a release, raise the version in the plugin manifest and add an entry to the changelog.

Report security issues privately, as described in the [security policy](SECURITY.md).
