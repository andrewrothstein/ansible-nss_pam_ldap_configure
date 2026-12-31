andrewrothstein.nss_pam_ldap_configure
======================================
![Build Status](https://github.com/andrewrothstein/ansible-nss_pam_ldap_configure/actions/workflows/build.yml/badge.svg)

Configure NSS/PAM for LDAP.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.nss_pam_ldap_configure
  src: https://github.com/andrewrothstein/ansible-nss_pam_ldap_configure.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-nss_pam_ldap_configure/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.nss_pam_ldap_configure
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------
```yml
- hosts: servers
  roles:
    - andrewrothstein.nss_pam_ldap_configure
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
