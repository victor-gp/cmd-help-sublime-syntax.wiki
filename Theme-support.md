## Choosing a theme

`cmd-help.sublime-syntax` works nicely with 2/3rds of the themes bundled with `bat`.

But it's still worth checking that your default `bat` theme is included in [the list of supported themes below.](#list-of-themes-by-support-level)

If it's unsupported and you want to use a different theme for `bathelp`, then add `--theme='<THEME_NAME>'` to [your `bathelp` options.](./Configuration-tips#bathelp-alias-basic-configuration).

Some themes also highlight with italic styles. If they do (see [below](#other-theme-features)) and you want to enable it, you should add `--italic-text=always`.

Here's an example with both options:

```sh
alias bathelp="bat --plain --language=help --theme='Sublime Snazzy' --italic-text=always"
```

<!--TODO: after updating 'Theme support demos'
You can find examples of all the supported themes [in the demos section below](#theme-support-demos).
-->

### What do we mean by _support_?

We consider a `bat` theme to be supported if the colors it uses for each `cmd-help` scope (token type) are different.

For instance: If both `--options` and `<arguments>` are highlighted in green, then support for that theme is less than optimal.

If a theme doesn't highlight a scope (i.e.: it's the same color as plain text), then it's also badly supported.

Some scopes are less relevant than others, and lacking support for them is not so important. For instance, it's not a big deal if `path/names` are highlighted with the same color as arguments, or not highlighted at all.

### List of themes by support level

- Ideal support
  - `Monokai Extended` (default)
  - `Monokai Extended Light` (default light)
  - `1337`
  - `Coldark-Cold`
  - `Coldark-Dark`
  - `Dracula`
  - `Monokai Extended Origin`
  - `OneHalfDark`
  - `OneHalfLight`
  - `Solarized (dark)`
  - `Solarized (light)`
  - `Sublime Snazzy`
  - `TwoDark`
  - `Visual Studio Dark+`
  - `ansi`

- Partial support
  - `GitHub`: subcommands = pathnames (very minor issue)
  - `Monokai Extended Bright`: headings = pathnames (minor issue)
  - `base16` on a dark terminal theme: pathnames not colorized (minor issue)
  - `zenburn`: headings = subcommands = pathnames (regular issues)

- Unsupported
  - `DarkNeon`: options not colorized
  - `Nord`: headings = options, subcommands & pathnames not colorized
  - `base16` on a light terminal theme: normal text barely visible
  - `base16-256` on a dark terminal theme: subcomands colorized in black (poor contrast with background color)
  - `base16-256` on a light terminal theme: normal text colorized in grey (barely visible, poor contrast)
  - `gruvbox-dark`: headings = options, pathnames not colorized
  - `gruvbox-light`: headings = options, pathnames not colorized

### Other theme features

Note that `ansi`, `base16` and `base16-256` are 8-bit themes. [As explained in the `bat` Readme](https://github.com/sharkdp/bat/#8-bit-themes), they adapt to the colors defined by your terminal program.

<!--TODO: try base-16 themes on an actual base16 terminal theme...-->

The themes that use _italics_ for the `cmd-help` scopes are:

- 1337
- Dracula
- Monokai Extended Bright
- Monokai Extended
- Monokai Extended Light
- Monokai Extended Origin
- Sublime Snazzy

## Theme support demos

You can find screenshots for each working theme [in the demo branch.](https://github.com/victor-gp/cmd-help-sublime-syntax/tree/demo/examples/theme)

Or better yet, look up [the screenshots in this PR](https://github.com/victor-gp/cmd-help-sublime-syntax/pull/17), which is more recent.

<img src="/assets/examples-theme/cmd-help-example.png" height="500" alt="alt text" />

<!--TODO: update & add images here

Sorted by `bat --list-themes` order. Unsupported themes not included.

### `1337`
### `1337` (with italics)
### ...
### `ansi` (dark terminal theme)
### `ansi` (light terminal theme)
-->

## Make a custom theme

You can also make a custom theme that targets the `cmd-help` scopes. You have to [add it to `bat` as a custom theme](https://github.com/sharkdp/bat#adding-new-themes) and then [configure it like any other theme.](#choosing-a-theme)

Themes must be [`tmTheme` format files](https://www.sublimetext.com/docs/color_schemes_tmtheme.html). For instance, [this theme](https://github.com/victor-gp/dotfiles/blob/7ac38ff79a916fc42bf20af97804518ac874139e/misc/bat/themes/custom16.tmTheme#L150) targets `cmd-help` (among a few other syntaxes).

<!--TODO: minimal set of scopes
This is the minimal set of scopes your theme has to target:

- `` for headings
- ``
-->
