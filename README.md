# gudron.ssh_keys_generator

Ansible role for generating users' SSH key pairs. For each entry of
the `new_keys` list that defines a private key path, the role creates
the directory of the private key and generates an RSA or ed25519 key
pair via `ssh-keygen`. Entries that define only a public key path
(pub-only items) do not trigger key generation: the role verifies
that the referenced public key file exists on the control node and
looks like a valid public key.

All keys are generated **on the control node** (`delegate_to:
localhost`), not on the target hosts. Existing key pairs are never
overwritten: `ssh-keygen` is invoked with a `creates:` guard on the
private key file, so the role is idempotent and skips entries whose
private key already exists. Input items are validated before any key
operation; items missing both `priv` and `pub` fail with a clear
message.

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

`priv` and `pub` are always **paths to files on the control node**
(never file contents). At least one of them must be set:

- `priv` set — the role generates the key pair; `ssh-keygen` writes
  the public key to `<priv>.pub` alongside the private key;
- only `pub` set (pub-only item) — no key pair is generated; the role
  checks that the public key file exists and starts with a supported
  key type (`ssh-rsa`, `ssh-ed25519`, `ecdsa-sha2-nistp*`).

| Field      | Required            | Description                                          |
|------------|---------------------|------------------------------------------------------|
| `priv`     | at least one of `priv`/`pub` | Path of the private key file on the control node |
| `pub`      | at least one of `priv`/`pub` | Path of the public key file on the control node |
| `key_type` | when `priv` is set  | Key type: `rsa` or `ed25519`                         |
| `comment`  | no                  | Key comment (passed to `ssh-keygen -C`)              |
| `size`     | no                  | RSA key size in bits; defaults to `default_key_size` (ignored for `ed25519`) |

**Important:** `new_keys` MUST be overridden. The shipped defaults are
non-functional path examples only.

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
          # Pub-only item: the key pair is not generated, the role
          # only verifies the existing public key file.
          - comment: external_deploy_key
            pub: "~/.ssh/external_deploy_key.pub"
```

## Testing

The role is tested with [molecule](https://molecule.readthedocs.io/)
using the docker driver. The test scenario converges the role across
all seven supported platforms (Ubuntu 22.04/24.04/26.04 and Debian
10/11/12/13); since key generation is delegated to the control node,
the generated key pairs are verified locally by the verify play
(existence, permissions and correspondence between private and public
keys). The scenario also covers a pub-only key item (no pair
generated, the existing public key file is validated) and a negative
case where an invalid item without `priv` and `pub` must be rejected
by the input validation. All generated files are cleaned up
afterwards.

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
