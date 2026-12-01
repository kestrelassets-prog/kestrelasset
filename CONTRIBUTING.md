# Contributing

Thanks for helping with Kestrel Asset.

## Ways to help

- **Bugs**: open an issue with the page (for example `#trade`), your device and browser, what you expected and what happened. Screenshots help.
- **Translations**: corrections to the Arabic text are very welcome. Point to the page and the sentence.
- **Ideas**: open an issue that starts with `Idea:`.

## Changing the code

1. Fork the repository and create a branch.
2. Edit `public/index.html`. Keep it one file with no build step.
3. Check the site in a browser at phone width and at desktop width, in both languages.
4. Run `node tests/smoke.mjs` if you can.
5. Open a pull request that says what changed and why.

## Rules for content

- Never add a contract address unless it has been announced on x.com/kestrelasset.
- Every price must say where it comes from, or say it is simulated.
- No price predictions and no investment advice.
- Keep text short and plain.

## Security issues

Do not open a public issue. See [SECURITY.md](SECURITY.md).
