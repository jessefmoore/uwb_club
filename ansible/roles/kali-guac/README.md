# Ansible Role: kali-guac

Wires up **per-user access** on top of a Bad Sector Labs Apache Guacamole
deployment. It does **not** install Guacamole and it does **not** create the
connections — those are done by the `ludus_guacamole_server` and
`ludus_guacamole_client` roles. `kali-guac` runs afterwards and, talking to the
Guacamole REST API as `guacadmin`, it:

1. Creates a **`Kali` connection group** and moves every Kali connection into it.
2. Creates an **admin** user (default `jesse` / `changme`, forced to change the
   password at first login) with full `ADMINISTER` rights and READ on the group.
3. Creates one **student** user per Kali — `kali1`, `kali2`, … `kali15` — each
   with a unique password. Each student gets `READ` on the `Kali` group (so it
   renders in their tree) plus `READ` on **only its own** Kali connection. So
   `kali7` logs in and sees just the `kali7` box inside the `Kali` group; the
   admin sees the whole group.

## How it maps users to connections

The `ludus_guacamole_client` role names each connection after the VM's hostname
(e.g. `JM-kali7`). `kali-guac` matches student `kali7` to the connection whose
name ends in `kali7`. Name your Kali VMs `<something>-kali1 … <something>-kali15`
and the mapping is automatic. The role waits (polls the connections API) until
all `kali_guac_count` connections exist, so it is safe against deploy ordering.

## Requirements

- A VM running `ludus_guacamole_server` (this role should run **on that VM**).
- Each Kali VM running `ludus_guacamole_client` so its connection exists.

## Role Variables

| Variable | Default | Meaning |
|----------|---------|---------|
| `guac_password` | `doubleguacplease` | guacadmin password — **must match** the server role's `guac_password`. |
| `guacamole_url` | `https://{{ ansible_default_ipv4.address }}` | Guacamole base URL (this VM's own IP). |
| `kali_guac_admin_username` | `jesse` | Admin username. |
| `kali_guac_admin_password` | (required) | Admin password. **Set a strong password.** |
| `kali_guac_admin_force_reset` | `true` | Force admin to reset password at first login. |
| `kali_guac_count` | `15` | Number of Kali students (`kali1..kaliN`). |
| `kali_guac_username_prefix` | `kali` | Student username prefix. |
| `kali_guac_password_prefix` | (required) | Student password prefix. Passwords generated as `<prefix>1`, `<prefix>2`, etc. **Use a strong prefix.** |
| `kali_guac_user_force_reset` | `false` | Force students to reset password at first login. |
| `kali_guac_wait_retries` / `kali_guac_wait_delay` | `60` / `15` | Poll budget waiting for connections to appear (15 min). |

## Install

```bash
ludus ansible role add -d ./kali-guac
```

## Usage

Add `kali-guac` as the **last** role on the Guacamole server VM. See
[example-range.yml](./example-range.yml).

```yaml
    roles:
      - ludus_guacamole_server
      - kali-guac
    role_vars:
      guac_password: guacpassword
      kali_guac_count: 15
```
