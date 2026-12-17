# cspell

Shared [cspell](https://cspell.org) configuration and KubeVirt word list used
to spell check the documentation repositories.

- `kubevirt-words.txt`: shared dictionary, one word per line. Used by
  `kubevirt/kubevirt.github.io` (via its `.cspell.json`) and
  `kubevirt/user-guide` (via `make check_spelling`).
- `cspell.json`: shared settings downloaded by `make check_spelling` in
  `kubevirt/user-guide`. Only Markdown and HTML files are checked; code
  blocks, inline code, HTML tags, Liquid tags, URLs, words containing
  digits and bold initials such as `**N**ame` are ignored.

cspell is installed in the `kubevirt-kubevirt.github.io` and
`kubevirt-user-guide` images.

## Adding words

Add the base form of the word to `kubevirt-words.txt` in the relevant
section. Matching is case-insensitive and possessive forms (`'s`) are
accepted automatically.

To check content locally against a modified dictionary, from the root of the
content repository:

```bash
npx cspell@10.7.0 --no-progress -c /path/to/project-infra/images/cspell/cspell.json "**/*.{md,html}"
```
