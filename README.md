# Git Repositories

A role for installing and update git repositories.

## Role Variables

- `known_hosts`: lines to ensure in `~/.ssh/known_hosts`. Default `[]`.
- `git_repos`: repositories to clone and keep updated. Default `[]`.

Each `git_repos` item takes:

| Key | Purpose |
|---|---|
| `repo` | Remote URL. With `bundle`, it is only set as `origin` on the first clone |
| `dest` | Checkout path on the host |
| `bundle` | Path on the controller to a git bundle. The role copies it to the host and clones or fast-forwards from it, so the host needs no credential for the remote |
| `version` | Branch the bundle carries. Default `main`. Bundle items only |
| `key_file` | SSH key for the `git` module. Ignored with `bundle` |
| `bare` | Clone bare. Ignored with `bundle` |
| `stash` | Stash uncommitted changes to tracked files before updating |
| `stow` | Run `stow .` in `dest` on every run, so a restow that failed is retried |
| `become`, `become_user` | Run this item's tasks as another user |

### Bundle updates

The playbook is responsible for building the bundle on the controller before this role runs. For example:

    git -C cache.git fetch git@github.com:owner/repo.git +refs/heads/main:refs/heads/main
    git -C cache.git bundle create repo.bundle main

A bundle item only ever fast-forwards. The task fails for that host if the checkout is on another branch or has diverged from the bundle. Under `--check`, the bundle is still copied to a temporary directory so the run reports whether the checkout would move.

The role also deletes `~/.ssh/github`, the account key that earlier versions installed.

## Example Playbook

    - hosts: servers
      roles:
        - role: git-repositories
          git_repos:
            - name: dotfiles
              repo: git@github.com:owner/dotfiles.git
              dest: ~/dotfiles
              bundle: /path/on/controller/dotfiles.bundle
              stow: true

## License

BSD

## Author Information

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
