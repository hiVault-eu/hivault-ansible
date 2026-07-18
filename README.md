# hiVault Ansible Collection

Securely retrieve and use secrets, credentials, API keys, and certificates from hiVault in Ansible automation.

> [!IMPORTANT]
> This project is under active development and is not yet ready for production use. The public interfaces and examples described below may change before the first stable release.

## Overview

`hivault-ansible` is an open-source Ansible Collection for integrating infrastructure automation with hiVault. It is intended to let playbooks obtain narrowly scoped secrets at execution time without storing sensitive values in repositories, inventory files, roles, or reusable deployment artifacts.

The collection is designed for teams that use Ansible to provision servers, configure applications, deploy containers, manage DNS, or operate infrastructure for services such as hiDNSService.net.

## Goals

- Make the first hiVault integration possible in a few minutes.
- Retrieve secrets on the Ansible control node over authenticated HTTPS.
- Support tenant-aware and scope-restricted machine identities.
- Prevent secret values from being exposed in normal module output.
- Provide predictable, idempotent modules that follow Ansible conventions.
- Keep authentication, transport, error handling, and retry behavior consistent across plugins.
- Record secret access in the hiVault audit trail.

## Planned capabilities

- A lookup plugin for retrieving a secret by path or identifier.
- Modules for reading secret metadata and managing secret versions.
- Modules for API keys and certificates where supported by the public hiVault API.
- Short-lived service-token authentication.
- Tenant and scope selection.
- TLS certificate validation with secure defaults.
- Optional secret-version pinning.
- Safe retry handling for transient failures.
- Check mode and diff mode where they can be supported without revealing sensitive data.
- Unit, integration, and Molecule tests.

## Collection name

The planned Ansible Galaxy collection name is:

```text
hivault.hivault
```

The final namespace will be confirmed before the first public release.

## Installation

After the collection is published to Ansible Galaxy, install it with:

```bash
ansible-galaxy collection install hivault.hivault
```

To install a specific version:

```bash
ansible-galaxy collection install hivault.hivault:==0.1.0
```

Installation commands will become usable after the first package is published.

## Authentication

Ansible should authenticate to hiVault with a dedicated machine identity. Do not use a personal administrator token in playbooks or CI/CD jobs.

The initial client configuration is expected to support environment variables similar to:

```bash
export HIVAULT_URL="https://vault.example.com"
```

```bash
export HIVAULT_TOKEN="REPLACE_WITH_A_SHORT_LIVED_SERVICE_TOKEN"
```

```bash
export HIVAULT_TENANT_ID="REPLACE_WITH_TENANT_ID"
```

The exact variable names and supported authentication methods will be finalized together with the stable hiVault public API.

Recommended access policy:

- create a separate identity for each automation workload,
- grant read access only to the secret paths required by that workload,
- use short-lived credentials whenever possible,
- rotate credentials regularly,
- never share development, staging, and production identities,
- review the hiVault audit log for unexpected access.

## Quick start

The following examples show the intended public interface. They are illustrative until the first collection release.

### Retrieve a secret

```yaml
- name: Configure an application with a secret from hiVault
  ansible.builtin.template:
    src: application.env.j2
    dest: /etc/example/application.env
    owner: root
    group: root
    mode: "0600"
  vars:
    database_password: "{{ lookup('hivault.hivault.secret', 'applications/example/database/password') }}"
  no_log: true
```

### Select a tenant explicitly

```yaml
- name: Retrieve a tenant-scoped API token
  ansible.builtin.set_fact:
    dns_api_token: "{{ lookup('hivault.hivault.secret', 'infrastructure/dns/api-token', tenant_id=hivault_tenant_id) }}"
    cacheable: false
  no_log: true
```

Avoid storing a retrieved value in a fact when it can be passed directly to the consuming module. If a fact is necessary, keep fact caching disabled and mark every task that handles the value with `no_log: true`.

### Use a secret in a deployment task

```yaml
- name: Deploy a container without logging its registry password
  community.docker.docker_login:
    registry_url: registry.example.com
    username: deployment-service
    password: "{{ lookup('hivault.hivault.secret', 'infrastructure/registry/password') }}"
  no_log: true
```

## Example playbook

```yaml
---
- name: Deploy an application with secrets from hiVault
  hosts: application_servers
  become: true
  gather_facts: false

  tasks:
    - name: Render the protected application configuration
      ansible.builtin.template:
        src: application.env.j2
        dest: /opt/example/application.env
        owner: example
        group: example
        mode: "0600"
      vars:
        database_connection_string: "{{ lookup('hivault.hivault.secret', 'applications/example/database/connection-string') }}"
        external_api_key: "{{ lookup('hivault.hivault.secret', 'applications/example/external-api/key') }}"
      no_log: true

    - name: Restart the application service
      ansible.builtin.service:
        name: example
        state: restarted
```

## Security model

The lookup plugin runs on the Ansible control node. A secret should be transferred to a managed host only when the target service needs the plaintext value.

The collection will follow these security principles:

- HTTPS validation is enabled by default and cannot be silently downgraded.
- Authentication headers and secret values are excluded from diagnostic output.
- Returned values are not cached unless the user explicitly enables a supported cache mechanism.
- Read-only operations are separated from secret-management operations.
- Service identities use least-privilege scopes and tenant isolation.
- Retry behavior does not repeat unsafe write operations without idempotency protection.
- Error messages include request identifiers but exclude credentials and response bodies containing secrets.

Using `no_log: true` is still required on tasks that pass a secret to another Ansible module. The collection cannot prevent a consuming module, template, callback plugin, or custom task from exposing a value after it has been returned.

## What not to do

Do not put hiVault tokens or retrieved secrets in:

- playbooks,
- Git repositories,
- inventory files,
- `group_vars` or `host_vars` committed to source control,
- command-line arguments visible to other processes,
- cached Ansible facts,
- CI/CD logs,
- unprotected temporary files,
- container images.

Do not disable TLS certificate validation to work around an invalid staging or production certificate.

## Proposed repository structure

```text
ansible_collections/hivault/hivault/
├── galaxy.yml
├── meta/
│   └── runtime.yml
├── plugins/
│   ├── lookup/
│   │   └── secret.py
│   ├── module_utils/
│   │   └── client.py
│   └── modules/
├── roles/
├── tests/
│   ├── unit/
│   └── integration/
├── changelogs/
├── docs/
└── README.md
```

## Development

Clone the repository and place it in an Ansible collection path matching the namespace and collection name:

```text
ansible_collections/hivault/hivault
```

Run sanity tests from the collection root:

```bash
ansible-test sanity
```

Run unit tests:

```bash
ansible-test units
```

Run integration tests only against a dedicated hiVault test environment containing synthetic data:

```bash
ansible-test integration
```

Never run integration tests against a production tenant.

## Versioning and compatibility

The collection will use Semantic Versioning. Versions below `1.0.0` may contain breaking changes as the public API is stabilized.

A compatibility matrix covering Ansible Core, Python, and hiVault API versions will be published with the first release. Each stable collection release will document the supported hiVault API range.

## Roadmap

- [ ] Stabilize the hiVault public API and OpenAPI contract.
- [ ] Implement the shared Python HTTP client.
- [ ] Implement service-token authentication.
- [ ] Add the `hivault.hivault.secret` lookup plugin.
- [ ] Add tenant and scope enforcement tests.
- [ ] Add secret-version support.
- [ ] Add secret-management modules.
- [ ] Add certificate and API-key modules.
- [ ] Add Molecule scenarios.
- [ ] Publish the collection to Ansible Galaxy.
- [ ] Publish signed release artifacts and a software bill of materials.

## Contributing

Contributions will be welcome after the initial repository structure and contribution policy are published. Before submitting a change:

1. Open an issue describing the problem or proposed feature.
2. Keep changes focused and covered by tests.
3. Do not include real credentials, customer data, or production endpoints.
4. Run sanity, unit, and relevant integration tests.
5. Document user-visible behavior and security implications.

See `CONTRIBUTING.md` when it becomes available.

## Reporting security vulnerabilities

Do not disclose security vulnerabilities in public GitHub issues. Follow the private reporting process described in `SECURITY.md` when it becomes available.

## Support

Use GitHub Issues for reproducible bugs and feature requests. Do not include access tokens, secret values, private endpoints, customer identifiers, or unredacted logs in an issue.

Commercial support options for the hosted hiVault service will be documented separately.

## License

This project is intended to be released under the Apache License 2.0. Add the final `LICENSE` file before publishing the first public release.
