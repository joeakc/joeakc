# Joe Abi Khalil

**DevOps / Platform engineer** · Kubernetes · Azure · Terraform · GitLab CI · Go · AI agent infrastructure
France · English and French · [LinkedIn](https://www.linkedin.com/in/joe-abi-khalil-a2a696b3)

I run Kubernetes in production on Azure (AKS): about 10 applications on 5
clusters, built with Terraform, deployed with Helm and GitLab CI, watched with
Prometheus and Grafana. On my own time I build small, single-binary Go tools
for the problems I meet in operations, a homelab to learn how AI agents and
self-hosted models run on Kubernetes, and a playbook of the methods behind
them.

> This page shows the projects. Their source code is private for now; I'm
> happy to walk through any of it in an interview, or share access with a
> reviewer.

```text
 operations problem                     tool I built
 ──────────────────                     ────────────
 "can an AI agent fix things in my      opsgate     MCP approval gate: agents propose,
  cluster without a human losing          humans approve, locked and audited
  control?"
 "what does it take to run agents       homelab     kagent + Agent Substrate + a self-hosted
  and a model on Kubernetes myself?"                 model on k3s, on a laptop
 "four services are red, which one      healthmap   dependency-aware status page
  is actually broken?"
 "what runs on these servers, and       hostscan    read-only SSH inventory + weekly diff
  what changed since last week?"
 "what should each team fix in its      teamradar   one page per team from the GitLab API
  GitLab projects this week?"
 "is our TLS / SSH ready for            pqdrift     post-quantum key-exchange scanner
  post-quantum key exchange?"
 "can we show the evidence the EU       cratrail    SBOM and CRA evidence checks in CI
  Cyber Resilience Act asks for?"
 "how do I start a platform mission?"   devops-playbook  method + 60 runnable examples
```

## opsgate: before an AI agent touches the cluster, a human says yes

AI agents can now diagnose an incident and propose a fix. Letting them run it
is the hard part. opsgate is an MCP server between agents and Kubernetes:
agents read what they need and propose actions, a policy decides, a human
approves, and only then does opsgate run the change.

![Flow: an AI agent proposes a fix, a policy decides, a human approves, then Kubernetes runs it once, locked and audited](images/opsgate-flow.png)

```text
 AI agent ──MCP──► opsgate ──(its own service account)──► Kubernetes
   read: overview, describe, logs (secrets redacted)
   propose: restart · scale · rollback · delete a pod
              ▼
   policy: refuse / runs alone (staging) / needs N humans
              ▼
   human sees the plan (diff, blast radius, warnings) and approves with their own token
              ▼
   execute: re-check policy · hourly budget · lock the Deployment (Kubernetes Lease)
            refuse if the object changed since the plan · cooldown · audit log
```

- Agents never hold Kubernetes credentials and have no tool to approve anything
- A lock and cooldown per Deployment, so two agents cannot undo each other's fixes
- Secrets never reach the agent; log lines are redacted and marked as untrusted text
- Go, the official MCP SDK and client-go; stdio or HTTP with bearer tokens and TLS
- End-to-end test on a throwaway k3d cluster: two agents in separate processes fix a
  broken rollout through an approved rollback; 39 checks (locks, stale state, budget,
  redaction, audit chain) pass
- An independent security review found 7 must-fix issues; all are fixed and tested

## Homelab: AI agents and a self-hosted model on Kubernetes

To learn what running agents really takes, I built a small AI platform on my
laptop, with no cloud and no bill.

```text
 kagent CLI ──► kagent (agent "helpdesk" defined in YAML)
                   │ model calls                     │ agent runtime
                   ▼                                 ▼
 Ollama + Qwen 2.5 (self-hosted model)     Agent Substrate: agents sleep between
   PVC keeps the model, Service in front     requests and wake on any free worker pod
                   │                                 │
 ───────────────── k3s cluster (k3d), Cilium as the network ─────────────────────
```

- kagent 1.0 runs the agent; Agent Substrate suspends it after each turn and restores it on demand
- The model runs in the cluster: Qwen 2.5 0.5B on CPU in the reproducible version, 3B on the
  laptop's 4 GB GPU. Measured: about 0.4 tokens per second on CPU, answers in seconds on the GPU
- Lessons written down: the agent's sandbox needs full service names (no DNS search domains),
  the model needs a volume to survive restarts, egress is denied unless allowed
- Every step is scripted and documented so a person can rebuild it without AI assistance

## healthmap: which service is broken, and which is only impacted

Services, checks (HTTP, TCP, Prometheus queries) and dependencies live in one
YAML file. healthmap works out the impact along the dependency graph, so
on-call sees one root cause instead of four red services, and can ask "what
breaks if Payments goes down?" before a maintenance.

- Go, single binary; status page, JSON API, Prometheus metrics
- Anti-flap confirmation; missing monitoring data shows "no data", never a false outage
- Helm chart (non-root, read-only filesystem) tested on a throwaway k3d cluster;
  Docker Compose demo where you stop a service and watch the impact

![healthmap: the bank gateway is down; payments, checkout and storefront are impacted](images/healthmap.png)

## hostscan: read-only inventory of Linux servers over SSH

No agent, no root, no sudo: it sends a short, reviewable script over SSH with
strict host-key checking and reports operating systems out of support, pending
security updates, reboots waiting, full disks, databases listening on all
interfaces and containers on `:latest`. `hostscan diff` shows what changed on
the fleet between two scans.

- Support dates from endoflife.date, embedded and refreshable
- Table, JSON, CSV, Markdown and HTML output
- End-to-end test against real Ubuntu, Debian, Rocky and Alpine SSH servers in containers

![hostscan report: one host out of support, one scan refused because its host key is unknown](images/hostscan.png)

## teamradar: what each team should look at this week

Reads the GitLab API with a read-only token and writes one page per team for
GitLab Pages, or a digest for a team channel: failing default branches, merge
requests waiting for review, unprotected branches, runtimes past end of
support, images on moving tags.

- A team whose data could not be read shows "incomplete", never "nothing to do"
- CI mode fails on findings at or above a chosen severity, and on missing data

![teamradar: a team page with a failing pipeline, runtimes out of support and waiting merge requests](images/teamradar.png)

## pqdrift: is the key exchange post-quantum?

Connects to TLS endpoints and SSH servers (handshakes only), finds the TLS
endpoints of a Kubernetes cluster and reads the Go version of binaries, then
reports what still uses only classical key exchange and how to fix it, in
English or French. It writes a CycloneDX cryptography inventory (CBOM) and
compares two scans so progress is visible.

- Tested against nginx with OpenSSL 3.0 and 3.5, and OpenSSH 8.2, 9.2 and 10.0
- Priority score, owners, an exception register with expiry dates, and a CI gate that fails on regressions only
- A browser checker: the same Go rules compiled to WebAssembly, running offline in the page (below)

![pqdrift browser checker: an OpenSSH 9.2 server offers only the older post-quantum hybrid](images/pqdrift.png)

## cratrail: evidence for the EU Cyber Resilience Act, from CI

From a product manifest, the repository and each release's SBOM, it checks the
evidence the CRA asks for, checks SBOMs against the German BSI TR-03183-2
fields, watches released SBOMs against OSV, CISA KEV and the ENISA exploited
list, and keeps an append-only, hash-chained evidence log. It runs as a Go
binary or a GitLab CI/CD component.

- CycloneDX 1.5–1.7, SPDX 2.2/2.3 and SPDX 3.0 input
- A browser SBOM checker built the same way as pqdrift's (below)

![cratrail SBOM checker: 26% of the required component fields present, with the to-do list](images/cratrail.png)

## devops-playbook: the method behind the tools

A playbook for DevOps, SRE and platform missions (audit, greenfield,
migration, incident, hardening): a 7-phase method, a maturity scorecard,
deliverable templates, 54 architecture decision records, and 60 runnable
examples, each with a `verify.sh` that a person can run without any AI
assistant. Topics include GitOps with Argo CD, Kubernetes security,
observability, backup and disaster recovery, Terraform, a CMDB with impact
analysis, and AI-platform infrastructure.

## How I build

- Small single binaries with few dependencies; versions resolved from upstream and pinned by digest
- Unit tests, an end-to-end run on throwaway containers or clusters, then an independent review before merge
- GitLab CI on a self-hosted runner; every repository builds and tests on each push

## Certifications

Exam preparation completed: CKA, CKS, AZ-104.
