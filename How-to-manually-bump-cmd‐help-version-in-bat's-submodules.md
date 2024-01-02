In the `bat` project, the sample test messsage we use to test `cmd-help` for regression comes from `bat v0.22.1`.

We also track that sample in this project ([source](https://github.com/victor-gp/cmd-help-sublime-syntax/blob/main/tests/source/bat-short-0.22.1.txt), [highlighted](https://github.com/victor-gp/cmd-help-sublime-syntax/blob/main/tests/highlighted/bat-short-0.22.1.txt)).

If the highlighted version changes while running tests (and we merge into `main`), we have to propagate that change to `bat`.

That's because, normally, `cmd-help.sublime-syntax` is automatically updated by `bat`'s Dependabot setup. ([example](https://github.com/sharkdp/bat/pull/2463))

But when the regression test message changes, we break the tests there and the Dependabot update won't proceed. ([example](https://github.com/sharkdp/bat/pull/2683))

So we have to update the highlighting of that message in `bat` and make a PR:

- Clone the `bat` repository and `cd` in
- Update the submodule to latest:

  ```bash
  git submodule update --remote assets/syntaxes/02_Extra/cmd-help
  ```

- Build a bat binary with modified syntaxes and themes:

  ```bash
  bash assets/create.sh
  cargo install --path . --locked --force
  ```

- Run syntax highlighting regression tests to update the highlighted version of the test:

  ```bash
  tests/syntax_tests/update.sh
  ```

- Update the Changelog in their style
- Commit everything together
- Make a PR ([example](https://github.com/sharkdp/bat/pull/2819))

---

References:

- https://github.com/sharkdp/bat#development
- https://github.com/sharkdp/bat/blob/master/doc/assets.md#syntax-tests
