# Joe Abi Khalil

**DevOps / Platform engineer** · Kubernetes · Azure · Terraform · GitLab CI · Go · AI agent infrastructure

📍 France · English and French · [LinkedIn](https://www.linkedin.com/in/joe-abi-khalil-a2a696b3)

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

![Terminal: an agent proposes scaling to 3 replicas, a human approves, it runs; an unapproved proposal is refused; a request for 10 replicas is denied; the audit log is intact](images/opsgate-terminal.png)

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

## Homelab: AI agents that ask before they act

To learn what running agents in production really takes, I built a small AI
platform on my homelab: one k3s cluster, one small GPU, and opsgate in front of
the cluster. Tested end to end on 29 December 2026.

![Sketch: a kagent agent in a k3s cluster proposes fixes over MCP to opsgate; a human approves; only opsgate can reach the Kubernetes API; the agent has no Kubernetes token; the model runs on the host GPU](images/homelab-sketch.png)

```text
 me ──► agent "sre" (kagent) ── "web has 1 replica, propose scaling it to 3"
          │ MCP, token injected by Agent Substrate's egress gateway (the agent never sees it)
          ▼
        opsgate: plan (1 → 3, API-server dry-run), blast radius ──► PENDING
          │ I read the plan and approve with my own token: replicas still 1
          ▼
        agent ──► execute ──► opsgate re-checks policy, lock, object unchanged ──► web: 3/3 ready
```

| Test | Result |
|---|---|
| The agent proposes, a human approves, the agent executes | web scaled 1 → 3, then 3 → 5 |
| An agent claims "it was approved" when it was not | opsgate refuses (`execute-refused` in the audit log) |
| An agent asks for 10 replicas | denied: outside the policy's 1–5 range |
| Between turns | every agent session is suspended by Agent Substrate (scale to zero) |
| Audit | `opsgate audit -show`: the whole story per proposal, hash chain intact |

- kagent 1.0 defines the agent as Kubernetes resources; Agent Substrate runs it in a gVisor
  sandbox only while it answers, then snapshots it
- The model, Qwen 2.5 3B, runs in Ollama on the host GPU (about 2.1 GB of 4 GB), next to the
  cluster; one agent turn takes about 15 s
- Found on the way: a 3B model gets tool arguments wrong without exact examples (opsgate's
  schema validation refused them); the agent sandbox needs full service names; kagent cannot
  trust a custom CA for MCP servers yet, so the lab uses plain HTTP inside the cluster
- Every step is written down so a person can rebuild it without AI assistance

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
