# gudron.ssh_keys_generator

Ansible role for generating users' SSH key pairs. For each entry of
the `new_keys` list the role creates the directory of the private key
and generates an RSA or ed25519 key pair via `ssh-keygen`.

All keys are generated **on the control node** (`delegate_to:
localhost`), not on the target hosts. Existing key pairs are never
overwritten: `ssh-keygen` is invoked with a `creates:` guard on the
private key file, so the role is idempotent and skips entries whose
private key already exists.

## Requirements

- ansible-core >= 2.10 (see `meta/main.yml`)
- `ssh-keygen` available on the control node (usually provided by the
  `openssh-client` package)

## Supported platforms

- Ubuntu 22.04 (jammy), 24.04 (noble), 26.04 (resolute)
- Debian 10 (buster), 11 (bullseye), 12 (bookworm), 13 (trixie)

Note that the platform list is informational here: keys are generated
on the control node, so the actual requirement is a working
`ssh-keygen` on the machine running Ansible.

Earlier releases (Ubuntu 16.04/18.04, Debian 8/9) were dropped
consciously: there are no maintained container images suitable for
testing them, so support for those platforms can no longer be
verified.

## Role variables

Variables from `defaults/main.yml`:

| Variable           | Default | Description                              |
|--------------------|---------|------------------------------------------|
| `new_keys`         | see below | List of key pairs to generate          |
| `default_key_size` | `4096`  | Default RSA key size (in `vars/main.yml`) |

Each entry of `new_keys` is a dict with the following fields:

| Field      | Required | Description                                          |
|------------|----------|------------------------------------------------------|
| `priv`     | yes      | Path of the private key file on the control node     |
| `pub`      | yes      | Path of the public key file on the control node      |
| `key_type` | yes      | Key type: `rsa` or `ed25519`                         |
| `comment`  | no       | Key comment (passed to `ssh-keygen -C`)              |
| `size`     | no       | RSA key size in bits; defaults to `default_key_size` (ignored for `ed25519`) |

**Important:** `new_keys` MUST be overridden. The shipped defaults are
non-functional examples — their `priv`/`pub` values use
`lookup('file', ...)`, which reads existing files instead of defining
paths where new keys should be written.

## Dependencies

None.

## Example playbook

```yaml
- hosts: servers
  roles:
    - role: gudron.ssh_keys_generator
      vars:
        new_keys:
          - comment: deploy_user
            key_type: rsa
            size: 4096
            priv: "~/.ssh/deploy_user_rsa"
            pub: "~/.ssh/deploy_user_rsa.pub"
          - comment: app_service
            key_type: ed25519
            priv: "~/.ssh/app_service_ed25519"
            pub: "~/.ssh/app_service_ed25519.pub"
```

## Testing

The role is tested with [molecule](https://molecule.readthedocs.io/)
using the docker driver. The test scenario converges the role across
all seven supported platforms (Ubuntu 22.04/24.04/26.04 and Debian
10/11/12/13); since key generation is delegated to the control node,
the generated key pairs are verified locally by the verify play
(existence, permissions and correspondence between private and public
keys) and cleaned up afterwards.

Requirements: docker daemon, `molecule` and
`molecule-plugins[docker]`:

```bash
pip install molecule molecule-plugins[docker]
```

Run the full test cycle (create, prepare, converge, idempotence,
verify, destroy) from the role root:

```bash
molecule test
```

Individual steps can be run separately, e.g.:

```bash
molecule create
molecule converge
molecule verify
molecule destroy
```

The role is also linted with
[ansible-lint](https://ansible-lint.readthedocs.io/) and
[yamllint](https://yamllint.readthedocs.io/):

```bash
ansible-lint
yamllint .
```

## License

Apache

## Author Information

Alex V Kotelnikov
