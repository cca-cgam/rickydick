# rickydick

A VS Code color theme — **Rick and Morty syntax colors on Catppuccin Mocha backgrounds**.

## Install

### From a packaged `.vsix` (recommended, portable)

```sh
code --install-extension rickydick-0.0.2.vsix
```

Then open the Command Palette (`Ctrl+Shift+P`) → **Preferences: Color Theme** → **rickydick**.

### From source (development)

Symlink or copy this folder into your VS Code extensions directory:

- Windows: `%USERPROFILE%\.vscode\extensions\rickydick`
- macOS/Linux: `~/.vscode/extensions/rickydick`

Reload VS Code and pick the theme as above.

## Build the `.vsix`

Requires Node.js. No global install needed:

```sh
npx @vscode/vsce package
```

This produces `rickydick-<version>.vsix` in the project root.

## Develop

Edit `themes/rickydick.json`. Press `F5` in VS Code (with this folder open) to launch an Extension Development Host and preview changes live.

## License

[MIT](./LICENSE)
