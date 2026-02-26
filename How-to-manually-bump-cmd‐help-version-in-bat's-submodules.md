<!--
The check_bat_ci_compliance.sh script links to this page. If we rename this page, we should update the link there.

https://github.com/victor-gp/cmd-help-sublime-syntax/blob/0ed244b23a52fb960f7b46b75e9378000ade5ea3/scripts/check_bat_ci_compliance.sh#L23
-->

## Motivation

In the `bat` project, they use a sample test message to test `cmd-help` for regression ([source](https://github.com/sharkdp/bat/blob/master/tests/syntax-tests/source/cmd-help/test.cmd-help), [highlighted](https://github.com/sharkdp/bat/blob/master/tests/syntax-tests/highlighted/cmd-help/test.cmd-help)).

We also track that sample in this project: [source](https://github.com/victor-gp/cmd-help-sublime-syntax/blob/main/tests/source/bat-short-0.22.1.txt), [highlighted](https://github.com/victor-gp/cmd-help-sublime-syntax/blob/main/tests/highlighted/bat-short-0.22.1.txt).

If our highlighted version changes while running tests (and we merge the changes into `main`), we have to propagate that test change to `bat`.

That's because, normally, `cmd-help.sublime-syntax` is automatically updated by `bat`'s Dependabot setup. ([example](https://github.com/sharkdp/bat/pull/2463))

But when the regression test message changes, we break the tests there, Dependabot flags our change, and the update won't proceed. ([example](https://github.com/sharkdp/bat/pull/2683))

So we have to update the highlighting of that message in `bat` and make a PR. ([example](https://github.com/sharkdp/bat/pull/2819))

## Detailed steps

- Clone the `bat` repository and `cd` in
- Update the submodule to latest:

  ```bash
  git submodule update --remote assets/syntaxes/02_Extra/cmd-help
  ```

- Build and install a `bat` binary with modified syntaxes and themes:

  ```bash
  bash assets/create.sh
  cargo install --path . --locked --force
  ```

- Run syntax highlighting regression tests to update our test:

  ```bash
  tests/syntax_tests/update.sh
  ```

- Git add _only_ the updated highlighted test file for cmd-help, nothing else
- Update the Changelog in their style (see PR example above)
- Commit everything together
- Make the PR

## Clean up

Consider if you want to downgrade `bat` from this unreleased version you built & installed to the previous one you had installed.

In any case, run this to restore the custom `bat` syntaxes & themes for your `bat` installation:

```bash
bat cache --build
```

## References

- <https://github.com/sharkdp/bat#development>
- <https://github.com/sharkdp/bat/blob/master/doc/assets.md#syntax-tests>
