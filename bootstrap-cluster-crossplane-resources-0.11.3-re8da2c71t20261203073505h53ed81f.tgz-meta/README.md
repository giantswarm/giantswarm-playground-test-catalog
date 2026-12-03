# mctl

`mctl` creates Giant Swarm management clusters (MCs). It replaces
[mc-bootstrap](https://github.com/giantswarm/mc-bootstrap).

Everything `mctl` generates goes through pull requests: the cluster manifest,
the secrets and the configuration are reviewed in GitHub before anything is
applied. The usual way to run it is from the customer's management-clusters
(CMC) repository, driven by PR comments.

## How an MC is created

```mermaid
flowchart TD
    init["Create branch name-init-provider: mctl init opens the init PR"]
    patch["/init flags: real values into the manifest"]
    config["/config: mctl config --ci opens the CCR and installations PRs"]
    createmc["/create-mc: merges the CCR PR"]
    tekton["Tekton: mctl create mc --ci (bootstrap, pivot, verify)"]
    merge["Merge the init PR: merge cascade lands the other PRs"]

    init --> patch --> config --> createmc --> tekton --> merge
```

After the branch, each step is a comment on the init PR in the customer's CMC
repository. The full walkthrough, including the two steps CI cannot do (Dex consent and the
Slack token), is in [Create an MC from CI](docs/ci.md).

## Running locally

The same three commands run on a laptop. Credentials come from 1Password via
`op run`; `GITHUB_TOKEN` comes from your shell:

```sh
export GITHUB_TOKEN=$(gh auth token)
mctl init --installation test-mc --provider capa --base-domain test.example.com \
  --region eu-west-1 --account-id 123456789012
op run --env-file .env.tpl -- mctl config --installation test-mc
op run --env-file .env.tpl -- mctl create mc \
  --values-file management-clusters/test-mc/cluster-app-manifests.yaml
```

Locally, `init` opens the PR from branch `<name>-init`, and `create mc` starts
the bootstrap cluster in Docker (vind), asks before it merges the CCR PR, and
keeps the bootstrap cluster afterwards.
`--dry-run` prints what `init` and `config` would do without writing anything.
See the [runbook](docs/runbook.md).

## Documentation

Creating MCs:

- [Create an MC from CI](docs/ci.md): the PR-comment flow, step by step
- [Runbook](docs/runbook.md): local runs, every command and flag, merge gate and cascade, troubleshooting
- [CMC repository setup](docs/cmc-repo-setup.md): one-time setup of a customer's CMC repo
- [Configuration reference](docs/configuration.md): manifest annotations, environment variables, mc-bootstrap mapping
- [Local bootstrap cluster](docs/local-bootstrap.md): Docker Desktop and Colima for a local `create mc`
- [Ephemeral MCs](docs/ephemeral.md): `create mc --ephemeral` for nightly test MCs
- [Cleaning up a test run](docs/clean.md): `mctl clean`

Providers:

- CAPA: [AWS credentials](docs/capa/aws-credentials.md), [DNS](docs/capa/dns.md), [base domain](docs/capa/base-domain.md), [IRSA](docs/capa/irsa.md)
- CAPZ: [DNS](docs/capz/dns.md)
- [vSphere](docs/vsphere.md) and [Cloud Director](docs/cloud-director.md): create a test MC locally

How it works:

- [Teleport](docs/teleport.md): tokens, bots and the CI credential
- [etcd backups](docs/etcd-backup.md): the AWS resources `mctl config` creates on every provider
- [GitOps encryption and branches](docs/gitops.md)
- [Architecture decisions](docs/adr/)
