# Task: Write a rebuild blueprint of this repo's LLM-serving stack

This repo configures our LLM inference platform on AWS EC2 GPU machines. The stack includes KServe, vLLM,
llm-d, Envoy (Gateway / AI Gateway), LMCache and related pieces. I need to rebuild an equivalent copy of
this repo on another machine for experiments. I can't move files off this machine. Instead I will take
screenshots of the Markdown file you write, and someone will rebuild the repo from those screenshots
alone. The file therefore has to be complete, accurate, sanitized and easy to read in a screenshot.

**Output:** one file, `REPO_BLUEPRINT.md`, at the repo root.

---

## Ground rules

1. **Read-only.** Do not modify, move or delete any existing file. Do not run `git add`, commit or push.
   The only file you create is `REPO_BLUEPRINT.md`.
2. **No guessing.** Every version, flag and value must come from a file you read (cite its path) or from
   the output of a read-only command. If you can't find a value, write `UNKNOWN` and add it to Open
   Questions. If you inferred a value, mark it `(inferred)`.
3. **Explore everything before you write.** Run `git ls-files`, or `find` while skipping .git,
   node_modules, .venv and similar folders. Read every README, doc, Makefile and script. Then read every
   file related to the serving stack all the way through, not only its first lines.
4. **Relevance filter.** Include everything in the request path, plus everything needed to deploy, run or
   test it:
   - provisioning of the EC2 GPU nodes, cluster setup, GPU drivers and operator
   - KServe, vLLM, and llm-d (inference scheduler/EPP, prefill/decode split, routing sidecar, charts)
   - Gateway API and the Inference Extension (InferencePool and related resources), Envoy, LMCache
   - model storage and download, autoscaling, observability, benchmarks and tests, CI that builds images

   List anything unrelated in an "Excluded" list, one line each.
5. **Optional live inspection.** Do this only if kubectl, helm or aws is already set up, and run only
   strictly read-only commands:
   - allowed: `kubectl get` and `kubectl describe` (never on Secrets), `kubectl version`,
     `kubectl get crd`, `helm list -A`, `helm get values <release>` (redact the output), `nvidia-smi`
   - never: apply, patch, edit, delete, scale, rollout, exec, port-forward, or reading Secret contents

   If you're not sure a command is read-only, don't run it. If the repo and the live state differ,
   report both.

---

## Sanitization (mandatory)

Replace sensitive values with placeholders written as `<UPPER_SNAKE_CASE>`. Use them consistently: the
same real value always maps to the same placeholder.

- **Replace:** secrets, tokens, passwords, API keys, private keys, certificates, kubeconfig contents and
  HF tokens. Also replace AWS account IDs, ARNs, and VPC, subnet, security group and AMI IDs. Also IAM
  role names, S3 bucket names, EFS and FSx IDs, internal hostnames, domains and IPs. Also internal
  registry and image paths, git remote URLs, people's names, emails, and internal team or project
  codenames.
- **Keep as-is** (needed to rebuild): public image names and tags (e.g. `vllm/vllm-openai:v0.x.y`),
  public Helm repo URLs and chart versions, Hugging Face model IDs, and CRD apiVersions. Also ports,
  resource requests and limits, all vLLM, LMCache and EPP/scheduler flags and tuning values, and EC2
  instance types.
- List every placeholder in the Placeholders table (S8) with what it means and a fake example of its
  format. Never include the real value.
- Before you finish, grep `REPO_BLUEPRINT.md` for leaks and fix any you find. Check for: `AKIA`, `hf_`,
  `sk-`, `BEGIN .*PRIVATE`, `password`, `token:`, `arn:aws`, 12-digit numbers, `.internal`, private
  IP ranges (10.x, 172.16-31.x, 192.168.x), and the org's domain name.

---

## Screenshot-friendly formatting

- Start each section with a `---` rule and a numbered heading, such as
  `## S3 / 15 — Component & Version Matrix`, so the screenshots can be put back in order.
- Every file copied verbatim gets this header:
  - `### FILE: <repo-relative path>`
  - `Lines: <N> | Purpose: <one line>`
  - then a fenced code block with the right language tag (yaml, bash, dockerfile, hcl, python, ...)
- Copy verbatim contents exactly, after sanitization. Keep indentation, comments and key order. Use
  spaces in the output. If the original depends on tabs (Makefiles), say so in the file header.
- Keep prose and tables to about 110 characters per line, and tables to 5 columns or fewer. Never reflow
  code or YAML.
- Draw diagrams in ASCII, not Mermaid. Use plain Markdown only: no HTML and no `<details>` blocks.

---

## Required sections, in this order

**S0 — Header.** Repo name (use a placeholder if it's internal), branch, short commit SHA, date, number
of verbatim files, and an index of the sections.

**S1 — Summary.** What the platform does, in 5–10 bullets.

**S2 — Architecture & request flow.** Start with an ASCII diagram from the client to the GPU and back.
Then walk through a single `/v1/chat/completions` request, step by step:
- the entry point (load balancer, Envoy Gateway listener) and the routes (HTTPRoute, AIGatewayRoute, ...)
- how an endpoint is picked: the EPP or llm-d scheduler, its filters, and its scorers and their weights
  (prefix-cache, KV-cache usage, queue depth, ...)
- the KServe resources (InferenceService, LLMInferenceService, ServingRuntime) and the deployment mode
  (RawDeployment or Serverless, and whether Knative or Istio is used)
- the vLLM pod layout: containers, sidecars, init containers, ports, volumes
- whether prefill and decode are split, and how the KV cache moves between them (NIXL, LMCache, ...)
- how LMCache is set up: in-process connector or a separate server; CPU, disk and remote backends and
  their sizes; whether Redis or Valkey is used; every `LMCACHE_*` setting
- where KV-cache events and metrics flow

**S3 — Component & version matrix.** Columns: Component | Version/tag | Install method | Upstream
source | Repo file(s). Cover these:
- the k8s distro and version, Gateway API CRDs, the Inference Extension
- Envoy Gateway, Envoy AI Gateway, the Envoy proxy
- KServe, Knative or Istio (if used), cert-manager
- llm-d parts (inference-scheduler, routing-sidecar, modelservice and infra charts) and LeaderWorkerSet
- the vLLM image, the LMCache version
- the NVIDIA GPU operator or device plugin, driver and CUDA versions
- Prometheus, Grafana, KEDA or HPA
- anything else in the stack

**S4 — Infrastructure.** Cover:
- how the EC2 GPU nodes are provisioned (Terraform, eksctl, CloudFormation, scripts or by hand)
- instance types, GPU model, count and memory, node groups, labels, taints and tolerations
- AMI type (not its ID) and disk sizes
- how model weights are stored and loaded (S3, EFS, PVC, hostPath, or downloaded from HF at startup)
  and how they're cached
- networking: load balancer type, ports, and security group rules described in general terms
- the IAM permissions needed (describe them, no ARNs), and EFA or RDMA if used

**S5 — Models served.** A table: Model (HF id) | GPUs / TP / PP | Key vLLM args | Served name / route |
Notes. Then the full vLLM argument list and env vars for each model.

**S6 — Annotated repo tree.** A tree of the relevant paths. Give each one a `# purpose` comment and one
of these tags:
- `[V]` copied verbatim in S9
- `[D]` described only
- `[U]` upstream or vendored, can be re-downloaded (see S10)
- `[G]` generated

After the tree, add the "Excluded" list.

**S7 — Deployment sequence.** The exact steps the repo uses, in order: commands, make targets, scripts,
helmfile, kustomize or Argo CD. Include prerequisites (CLIs and their versions), what must happen before
what (e.g. CRDs before CRs, cert-manager before KServe), readiness waits and checks, and teardown.

**S8 — Placeholders & env vars.** A table: Placeholder | Meaning | Format (fake example) | Used in.
Then the secrets and env vars that must be created, and how, e.g. `kubectl create secret ...` written
with placeholders.

**S9 — Verbatim files.** Every `[V]` file, in deployment order. This must include every hand-written
file of these kinds:
- K8s manifests and CRs, Helm values overrides, kustomizations, helmfile
- Dockerfiles, entrypoint and startup scripts
- the LMCache config, the EPP or scheduler config (plugins, scorers, weights), Envoy configs and policies
- Makefiles, install, test and benchmark scripts
- Terraform or eksctl files for the GPU nodes, and CI files that build images

A file over about 400 lines that is mostly upstream boilerplate is the one exception. For those, copy
the customized parts verbatim and describe the rest exactly (which upstream file it came from, at what
version).

**S10 — Upstream / vendored artifacts.** For each `[U]` item give:
- what it is
- its exact URL or repo, and its version, tag or commit
- how to fetch it (`helm pull`, `curl`, `git clone`)
- any local changes made to it, shown as a diff if they're small

**S11 — Testing & verification.** Health checks, and sample curl requests written with placeholders,
along with the shape of the expected output. Smoke tests. The benchmark tools used (vllm bench,
guidellm, ...) with their exact commands and parameters, plus any results or numbers recorded in the
repo.

**S12 — Observability.** Metrics endpoints, ServiceMonitors and PodMonitors, and dashboards (name and
source only; don't paste large JSON files). The key metrics to watch, and how logging works.

**S13 — Gotchas & tribal knowledge.** Workarounds, pinned versions and the reasons for them, configs left
commented out, and TODO, FIXME and HACK notes (with file:line). Known failure modes from docs and commit
messages; run `git log --oneline -50` for context.

**S14 — Minimal experiment path.** Recommend the smallest setup that is still faithful to the repo, for
example a single GPU node and one small model. Say which components are essential and which are
optional, which files and values would change, and roughly how much GPU memory it needs. Keep this
section clearly separate from what the repo actually does.

**S15 — Reconstruction checklist & open questions.** A numbered list of every file to create, in the
order to create them, each mapped as path → the section that holds its content. Then list everything
marked `UNKNOWN` or `(inferred)`.

---

## Finish

When the file is written, check that:
- every `[V]` file in S6 appears in S9
- every path in S15 appears in S6
- the sanitization grep comes back clean

Then reply with: the output path, the total line count, the number of verbatim files, the list of
placeholders, and the open questions.
