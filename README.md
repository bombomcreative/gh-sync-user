# gh sync-user

A [gh CLI](https://cli.github.com) extension that sets the current repo's
`git config user.name` and `user.email` to whatever account is currently
authenticated with `gh`. Handy if you juggle multiple GitHub accounts with
`gh auth switch` and keep committing as the wrong identity.

## Install

```sh
gh extension install bombomcreative/gh-sync-user
```

## Usage

From inside any git repository:

```sh
gh sync-user
```

```
✓ my-repo → user.name="bombomcreative" user.email="136606552+bombomcreative@users.noreply.github.com"
```

It sets the **local** (repo-only) git config, so your global identity is
untouched. If the account's profile name or email is private, it falls back
to the login and GitHub's `{id}+{login}@users.noreply.github.com` noreply
address — commits still attribute to the right account and count toward
your contribution graph.

## Optional: auto-sync on `gh auth switch`

`gh` has no hook system, so to run this automatically after every account
switch, add this small wrapper to your `~/.zshrc` / `~/.bashrc`:

```sh
gh() {
  command gh "$@"
  local rc=$?
  if [ $rc -eq 0 ] && [ "$1" = "auth" ] && [ "$2" = "switch" ]; then
    git rev-parse --is-inside-work-tree > /dev/null 2>&1 && command gh sync-user
  fi
  return $rc
}
```
