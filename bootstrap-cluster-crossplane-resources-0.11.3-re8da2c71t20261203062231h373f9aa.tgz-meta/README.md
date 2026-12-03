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
    branch["Create branch<br/><code>&lt;name&gt;-init-&lt;provider&gt;</code><br/>to the CMC repo"]
    init["<b>mctl init</b><br/>manifest with placeholders"]
    initpr["Init PR<br/>(CMC repo)"]
    patch["<b>/init &lt;flags&gt;</b><br/>real values into the manifest"]
    config["<b>/config</b><br/>mctl config --ci: credentials and config"]
    prs["CCR PR · installations PR<br/>+ secrets on the init PR branch"]
    createmc["<b>/create-mc</b><br/>merges the CCR PR"]
    tekton["Tekton pipeline<br/><code>mctl-create-mc</code>"]
    boot["mctl create mc:<br/>bootstrap cluster → MC created"]
    pivot["pivot: CAPI moves to the MC<br/>Flux set up on the MC"]
    verify["verify<br/>bootstrap cluster deleted"]
    merge["Merge the init PR<br/>(gated by <code>mctl/ready-to-merge</code>)"]
    cascade["Merge cascade:<br/>installations PR merged,<br/>teleport-fleet PR auto-merge"]

    branch --> init --> initpr --> patch --> config --> prs --> createmc --> tekton --> boot --> pivot --> verify --> merge --> cascade
```

| Step | What happens |
|---|---|
| Branch | Creating `<name>-init-<provider>` in the CMC repo runs `mctl init` with placeholder values and opens the init PR. |
| `/init <flags>` | Re-runs `mctl init` on the same branch with the provider values (region, account, network …). |
| `/config` | Runs `mctl config --ci`: generates keys, tokens and cloud credentials, commits encrypted config to the init PR branch, and opens PRs in the configs (CCR) and installations repositories. |
| `/create-mc` | Merges the CCR PR, so Flux can read it, then starts the Tekton `mctl-create-mc` pipeline. |
| Tekton | Runs `mctl create mc --ci`: a temporary bootstrap cluster creates the MC, CAPI pivots onto the MC, Flux takes over, `verify` checks the result, and the bootstrap cluster is deleted. The result is posted on the init PR. |
| Merge | Once `mctl/ready-to-merge` is green, merging the init PR merges the installations PR and arms auto-merge on the teleport-fleet PR. Closing it unmerged closes those PRs instead. |

The full walkthrough, including the two steps CI cannot do (Dex consent and
the Slack token), is in [Create an MC from CI](docs/ci.md).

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
