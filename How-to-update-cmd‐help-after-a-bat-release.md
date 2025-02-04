Whenever a new version of `bat` is released:

- [ ] add a new tag to `cmd-help` (5m)

  ```bash
  GIT_COMMITTER_DATE="$datetime" git tag -am "$msg" $tag <commit-SHA>`
  ```

  - on the latest commit of cmd-help that was [included in the release](https://github.com/sharkdp/bat/tree/master/assets/syntaxes/02_Extra)
  - `tag=bat-v<x.y.z>`
  - `msg="Version of the syntax included with bat v<x.y.z>"`
  - `datetime="<yyyy-MM-dd> 23:59:59"`, on the same date as the new bat version was released
  - [ ] validate with `git tag -ln` and `git show v<x.y.z>`
  - [ ] `git push --tags`

- [ ] update the `bat` & `syntect` versions used in tests (10-30m)
  - [ ] bump `BAT_VERSION` in `tests/docker/bat-test.dockerfile`
  - [ ] match `SYNTECT_VERSION` in `tests/docker/syntest.dockerfile` to [the one in `bat`](https://github.com/sharkdp/bat/blob/master/Cargo.lock)
  - [ ] see if we need to update base image versions (for Debian, Rust)
  - [ ] re-run all tests

    ```bash
    tests/highlight_regression.sh
    tests/theme_regression.sh
    tests/syntax.py
    ```

  - [ ] commit any changes

- [ ] update docs/wiki as needed
  - if a theme regression file changed, update [the theme's demo screenshot](./Theme-support#theme-support-demos)
  - see also if that theme's [reported support level](./Theme-support#list-of-themes-by-support-level) should change

- [ ] consider adding the current `bat` help messages (`--help` and `-h`) to the test body
  - (you need to update your local bat installation to do this)

## For the version after v0.25.0

Remove [this patch](https://github.com/victor-gp/cmd-help-sublime-syntax/commit/02816d068a6038d4586a0225c446e38808932c02#diff-77e6c59c85d488e4fe7ffc66d6e4787e2bfd9ea649687a987eb0513604fb21d1L13), because the root bug was fixed on [bat #3188](https://github.com/sharkdp/bat/issues/3188).

Don't just look in `inner_theme_regression.sh`, the patch may be included in other scripts that iterate over `bat` themes (e.g.: `inner_demo_themes.sh`).
