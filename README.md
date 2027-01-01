# Linux Directory Provisioner

[![Version](https://img.shields.io/npm/v/@watonomous/linux-directory-provisioner)](https://npmjs.org/package/@watonomous/linux-directory-provisioner)
[![Publish to NPM](https://github.com/WATonomous/linux-directory-provisioner/actions/workflows/npm-publish-github-packages.yml/badge.svg)](https://github.com/WATonomous/linux-directory-provisioner/actions/workflows/npm-publish-github-packages.yml)
[![Test and Lint](https://github.com/WATonomous/linux-directory-provisioner/actions/workflows/test-and-lint.yml/badge.svg)](https://github.com/WATonomous/linux-directory-provisioner/actions/workflows/test-and-lint.yml)

Tool to provision Linux users and groups. Useful for provisioning a large number of users and groups. Much faster than [ansible.builtin.user](https://github.com/ansible/ansible/blob/d664f13b4a117b324f107b603e9b8e2bb9af50c5/lib/ansible/modules/user.py) and [ansible.builtin.group](https://github.com/ansible/ansible/blob/d664f13b4a117b324f107b603e9b8e2bb9af50c5/lib/ansible/modules/group.py). Used internally at [WATcloud](https://cloud.watonomous.ca).

## Getting started

1. Prepare a configuration file in the format specified in [src/schema.mjs](./src/schema.mjs).
2. Run the following command to run the provisioner:
```bash
npx @watonomous/linux-directory-provisioner@^0.0.6 --config=path_to_config.json
```

## Storage mode

Creates and maintains shared folders on a file server, without needing local user accounts. Run it as root.

```bash
provision-directory --storage --config storage.json --dry-run     # preview
provision-directory --storage --config storage.json --no-confirm  # apply
```

```json
{
  "roots": ["/mnt/drive/users", "/mnt/drive/affiliations"],
  "groups": [{ "groupname": "robotics", "gid": 23001 }],
  "directories": [
    { "path": "/mnt/drive/users/alex", "owner": 21001, "group": 21001, "mode": "0700", "update_mode": "on_create" },
    { "path": "/mnt/drive/affiliations/robotics", "owner": "root", "group": "robotics", "mode": "2770" }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `roots` | Existing folders on the data disk. Everything managed must be inside one. |
| `update_mode` | `always` (default) enforces `group` and `mode` on every run. `on_create` sets them on creation and when re-enrolling a locked retired folder; later runs preserve `chmod` and `chgrp` changes (`owner` is still enforced). |
| `default_acl` | Default ACL for new files. `[]` clears it; omitting leaves it unchanged. Needs the `acl` package. |

**Removing a folder from the config never deletes it.** It is locked instead: write and special bits are cleared from its configured `mode` on the folder itself, not from its contents.

If a run would lock more than 10 folders, it applies other changes, skips all locks, and exits with status 2. Raise the limit with `--max-locks`.

Managed folders are recorded in `/var/lib/linux-directory-provisioner/storage.json`. Do not delete it.

## Publishing to NPM

1. Increment the version number in `package.json`:
```bash
npm version prerelease --preid alpha
# or
npm version patch # or minor or major
```

2. Merge the changes into main ([example for `0.0.4-alpha.3`](https://github.com/WATonomous/linux-directory-provisioner/pull/13)).
3. Create a release on GitHub with the appropriate tag name (e.g. create a tag `v0.0.4-alpha.3` during release creation).
4. The GitHub Action pipeline will automatically publish the new version to NPM.

## Development

```bash
# install dependencies
npm ci
# run
npm run start
# lint
npm run lint
# run unit tests
npm run test -- src
# run integration tests (make sure the Docker socket is in the default location or set DOCKER_HOST)
npm run test -- integration-tests
```
