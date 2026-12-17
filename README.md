ansible-role-kubectl
=============

Ansible role for install kubectl package.

Role Variables
--------------

| Variable                  | Default                      | Description                                                                                                                        |
|---------------------------|------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| `kubectl_version`         | `"latest"`                   | Version of kubectl to install. `"latest"` resolves the current stable release via `https://dl.k8s.io/release/stable.txt`; otherwise pin a literal version (e.g. `"v1.29.0"`). |
| `kubectl_path`            | `/usr/local/bin/` (on Linux) | Directory where the `kubectl` binary is installed.                                                                                 |
| `kubectl_checksum_verify` | `true`                       | When enabled, the downloaded binary is checked against the SHA256 published at `https://dl.k8s.io/release/<version>/bin/linux/<arch>/kubectl.sha256`. Set to `false` to skip verification (e.g. air-gapped environments). |

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - role: diodonfrost.kubectl

Local Testing
-------------

This project uses [Molecule](http://molecule.readthedocs.io/) to aid in the
development and testing.

To develop or test you'll need to have installed the following:

* Linux (e.g. [Ubuntu](http://www.ubuntu.com/))
* [Docker](https://www.docker.com/)
* [Python](https://www.python.org/) (including python-pip)
* [Ansible](https://www.ansible.com/)
* [Molecule](http://molecule.readthedocs.io/)
* [Libvirt](https://libvirt.org/) (linux scenario only)
* [Vagrant](https://www.vagrantup.com/downloads.html) (linux scenario only)

Testing with Docker
-------------------

```shell
# Install requirements
pip install -r requirements-dev.txt

# Test ansible role with ubuntu 24.04
molecule test

# Test ansible role with ubuntu 26.04
image=ansible-ubuntu:26.04 molecule test

# Test ansible role with alpine latest
image=ansible-alpine:latest molecule test

# Create rockylinux 9 instance
image=ansible-rockylinux:9 molecule create

# Apply role on rockylinux 9 instance
image=ansible-rockylinux:9 molecule converge

# Launch tests on rockylinux 9 instance
image=ansible-rockylinux:9 molecule verify
```

Testing with Vagrant and Libvirt
--------------------------------

```shell
# Test ansible role with ubuntu 22.04
molecule test -s linux
```

License
-------

Apache Software License 2.0

Author Information
------------------

This role was created in 2023 by diodonfrost.
