# Architecture Decision Log

Decisions made throughout the life of this project, with rationale and context.

---

## 1. Use Talos Linux as the node OS

- **Date:** 2026-02-22
- **Status:** Accepted
- **Context:** Initial project setup and cluster bootstrap.
- **Decision:** Deploy Talos Linux on all 6 nodes (3 control-plane, 3 workers) rather than Ubuntu/CentOS.
- **Rationale:** Talos is purpose-built for Kubernetes — immutable, minimal attack surface, declarative config management via TalosMachineImages, and tight integration with the Kubernetes API.

## 2. Run Ceph natively on Proxmox, consumed externally by Kubernetes

- **Date:** 2026-02-22
- **Status:** Accepted
- **Context:** Storage layer design.
- **Decision:** Ceph runs natively on Proxmox (MGR endpoints at `192.168.30.5`, `192.168.30.6`, `192.168.30.10`). Kubernetes consumes it via Rook as an **external** Ceph cluster.
- **Rationale:** Avoids the complexity of running Ceph inside Kubernetes on top of Proxmox-managed Ceph, which would result in ~9x storage usage (Ceph-in-Ceph). Keeps storage management in one place (Proxmox) while still providing dynamic PV provisioning via Rook's `ceph-block` and `ceph-filesystem` StorageClasses.

## 3. Use Flux for GitOps

- **Date:** 2026-02-22
- **Status:** Accepted
- **Context:** Continuous delivery mechanism.
- **Decision:** Use Flux (not ArgoCD) as the GitOps controller, watching the `main` branch of this repository.
- **Rationale:** Flux integrates well with Kustomize, has native OCI repository support, and its event-driven reconciliation model fits the home lab use case well.

## 4. Use per-service PostgreSQL clusters via CloudNativePG

- **Date:** 2026-02-22
- **Status:** Accepted
- **Context:** Database architecture.
- **Decision:** Each application gets its own CloudNativePG `PGCluster` rather than sharing a multi-tenant database.
- **Rationale:** Isolation (crash recovery, backups, scaling are independent per app), simpler operations (no cross-app dependency concerns), and aligns with CloudNativePG's design philosophy.

## 5. Use SOPS + age for bootstrap secrets

- **Date:** 2026-02-22
- **Status:** Accepted
- **Context:** Encryption for sensitive bootstrap data.
- **Decision:** Use Mozilla SOPS with age encryption keys for all bootstrap secrets (domain names, cluster settings, TLS CA certs).
- **Rationale:** Age is simpler and more modern than PGP. SOPS integrates well with Flux's Kustomize workflow, allowing encrypted files to be committed to the repo and decrypted at runtime.

## 6. Use Prometheus + Grafana + Loki + Thanos for observability

- **Date:** 2026-02-22
- **Status:** Superseded by #26 (VictoriaMetrics + VictoriaLogs, 2026-08-31)
- **Context:** Monitoring and observability stack.
- **Decision:** Deploy Prometheus (metrics), Grafana (dashboards), Loki (logs), and Thanos (long-term storage) as the core observability stack, with Grafana Alloy as the collector.
- **Rationale:** Industry-standard open-source stack. Thanos provides long-term metrics retention with S3-compatible storage (Ceph ObjectStore). Alloy replaces older exporters with a unified metrics + log collector.

## 7. Use Renovate for dependency automation

- **Date:** 2026-02-23
- **Status:** Completed (PR #2)
- **Context:** Dependency update automation.
- **Decision:** Use Renovate (not Dependabot) for automated dependency updates across Docker images, Helm charts, and GitHub Actions.
- **Rationale:** Renovate offers more granular control over update grouping, versioning schemes, and schedule. Grouped updates (e.g., rook + ceph) reduce PR noise.

## 8. Dev cluster for pre-production validation

- **Date:** 2026-02-22
- **Status:** Completed
- **Context:** Environment strategy.
- **Decision:** Maintain a `dev` cluster alongside `production` for validating changes before merging to main.
- **Rationale:** Home infrastructure has no SLA but still needs reliability. The dev cluster catches configuration errors, Helm chart incompatibilities, and network policy issues before they affect production services.

## 9. Deploy Netbird for remote access

- **Date:** 2026-02-26
- **Status:** Completed (PR #39) — Superseded by #25 (Netbird removed, 2026-08-11)
- **Context:** Remote access to internal services.
- **Decision:** Deploy Netbird as a WireGuard-based overlay VPN for remote access.
- **Rationale:** Provides mesh networking, NAT traversal, and per-app access control without exposing services to the public internet.

## 10. Move management node services from Terraform to Doco-CD

- **Date:** 2026-03-08
- **Status:** Completed (PR #62)
- **Context:** Non-Kubernetes services running on the Proxmox management node.
- **Decision:** Move management node services from Terraform to Doco-CD (Docker Compose continuous delivery).
- **Rationale:** Doco-CD provides GitOps-style automated deployment for Docker Compose stacks, matching the GitOps philosophy used for Kubernetes workloads. Eliminates the need for separate Terraform state management for simple container deployments.

## 11. Deploy External DNS with RFC2136 for internal DNS

- **Date:** 2026-04-07
- **Status:** Completed
- **Context:** DNS management.
- **Decision:** Use External DNS to sync DNS records to an internal RFC2136 DNS server for all HTTPRoute hostnames.
- **Rationale:** Automates DNS record creation/deletion based on Gateway API routes. Eliminates manual DNS management for internal services.

## 12. Deploy Rook/Ceph on the dev cluster

- **Date:** 2026-04-05
- **Status:** Completed
- **Context:** Dev cluster infrastructure.
- **Decision:** Deploy Rook/Ceph operator on the dev cluster (separate from the external Proxmox Ceph) for dev-only storage.
- **Rationale:** Dev cluster needs its own storage backend for testing CNPG and dynamic PV provisioning independently of the production Ceph cluster.

## 13. Migrate to Gateway API, DragonflyDB, Infisical, and per-service Kustomization structure

- **Date:** 2026-04-14
- **Status:** Completed (PR #153)
- **Context:** Major infrastructure overhaul developed and validated on a dev cluster before merging to production. Touches four distinct areas:

### 13a. Replace Traefik with Envoy Gateway for ingress

- **Decision:** Replace Traefik with Envoy Gateway, using Gateway API (`HTTPRoute`, `TLSRoute`, `TCPRoute`) instead of Ingress resources.
- **Rationale:** Gateway API is the Kubernetes-standard approach (replacing the legacy Ingress API). Envoy provides strong performance, mature feature set (rate limiting, retries, fault injection), and better alignment with cloud-native standards. Includes `HTTPRoute` HTTP→HTTPS redirect, `BackendTLSPolicy` for TLS re-encryption, and `TLSRoute` for non-HTTPS protocols (e.g., Authentik LDAP on port 636).

### 13b. Replace Redis Operator with DragonflyDB

- **Decision:** Replace the Redis Operator (RedisReplication + RedisSentinel) with DragonflyDB for all application caches.
- **Rationale:** DragonflyDB offers higher performance (multi-threaded, Redis-compatible protocol), simpler operational model (single CR vs. separate Replication + Sentinel resources), and built-in clustering. Used by: Harbor, Netbox, Paperless, Searxng, OpenWebUI, Immich.

### 13c. Replace HashiCorp Vault with Infisical for secrets management

- **Decision:** Migrate all `ExternalSecret` resources from HashiCorp Vault to a self-hosted Infisical instance, synced via External Secrets Operator.
- **Rationale:** Infisical provides a more modern secret management UX, native OIDC integration, and eliminates the operational overhead of managing a HashiCorp Vault cluster. Runtime secrets are stored in Infisical and synced into the cluster; bootstrap secrets are SOPS-encrypted with age and stored directly in the repo.

### 13d. Restructure infrastructure from flat `controllers/` + `configs/` to `base/` + `overlays/`

- **Decision:** Restructure from a flat `controllers/` + `configs/` layout to a `base/` + `overlays/` Kustomize pattern with per-service `ks.yaml` Flux Kustomizations.
- **Rationale:** The new structure provides better environment separation (dev vs. prod), clearer ownership per service, and follows the [Kustomize multi-env pattern](https://kubectl.docs.kubernetes.io/guides/common_problems/multitenancy/) more closely. All HelmRelease and Namespace names are preserved to ensure in-place upgrades.

## 14. Expose services via Netbird

- **Date:** 2026-04-16
- **Status:** Completed (PR #172) — Superseded by #25 (Netbird removed, 2026-08-11)
- **Context:** Remote access to internal services.
- **Decision:** Add `netbird.io/expose: true` annotation to selected HelmReleases and add Netbird ingress allow rules to `CiliumNetworkPolicy` for each exposed app.
- **Rationale:** Since Netbird was already deployed for other services, opted to use it as a unified remote access solution (replacing Pangolin) for a single solution for everything. However, this migration is still incomplete due to some missing features on the Netbird side.

## 15. Replace dockhand with Arcane

- **Date:** 2026-04-19
- **Status:** Completed (PR #192)
- **Context:** Management node container management.
- **Decision:** Replace dockhand with Arcane (Docker management UI with OIDC SSO).
- **Rationale:** Arcane provides better security (OIDC integration), a more modern UI, and PostgreSQL-backed state management.

## 16. Delete HashiCorp Vault

- **Date:** 2026-04-20
- **Status:** Completed (PR #195)
- **Context:** Post-Infisical migration.
- **Decision:** Remove the HashiCorp Vault deployment from the cluster after migrating all secrets to Infisical.
- **Rationale:** Eliminates operational overhead of maintaining a Vault cluster when Infisical now serves as the secrets provider.

## 17. Migrate all PGClusters to Ceph-backed storage

- **Date:** 2026-04-26
- **Status:** Completed (PR #204)
- **Context:** Database storage layer.
- **Decision:** Migrate all CNPG clusters from `local-path` to Ceph-backed `ceph-block` StorageClass via ObjectStore (barman-cloud) for backups.
- **Rationale:** Reduces the number of replicas per cluster, thereby reducing the amount of resources used per cluster. Eliminates the need for per-app local storage and provides consistent, high-performance block storage.

## 18. Deploy Apache Tika as a central shared-utility service

- **Date:** 2026-07-10
- **Status:** Accepted
- **Context:** Open WebUI needs a content-extraction engine for its RAG pipeline (parsing PDFs, Office docs, etc. into text). Open WebUI supports Apache Tika via `CONTENT_EXTRACTION_ENGINE=tika` + `TIKA_SERVER_URL`. Paperless also _optionally_ supports Tika but currently uses its own native Tesseract OCR (`PAPERLESS_OCR_*`) and is not yet a Tika consumer. Tika is completely stateless (HTTP request → extracted text, no persistence) and fairly heavy (JVM + ~1000 parsers + bundled Tesseract OCR, ~512MB–1GB resident).
- **Decision:** Deploy Tika as a standalone app in its own namespace (`kubernetes/apps/base/tika/`), 2 replicas, ~1Gi memory. The container listens on its native port 9998, but the Kubernetes Service exposes port 80 (mapping to the container's 9998) so consumers use the bare URL `http://tika.tika.svc.cluster.local` without a port suffix. Open WebUI points to this central endpoint. Paperless can opt in later by setting `PAPERLESS_TIKA_ENABLED=true` + `PAPERLESS_TIKA_ENDPOINT` without any Tika-side change.
- **Rationale:** Tika is stateless, so a single instance can serve multiple consumers — consistent with the existing shared-utility pattern used for SearXNG (cross-namespace `searxng.searxng.svc.cluster.local`). Centralizing avoids duplicating the heavy JVM/Tesseract footprint per app (a per-app sidecar would ~2x memory for zero functional gain). 2 replicas mitigate the risk that a future Paperless bulk-OCR run starves Open WebUI's interactive parsing. The per-app sidecar pattern (suggested by Open WebUI's Tika PR author) optimizes for security isolation, but in this trusted internal cluster behind Cilium policies that benefit is marginal and not worth the duplicate footprint. Chose central-now over per-app-now-extract-later because the shared-utility pattern is already established here and Paperless opting in later is a two-env-var change.

---

## 19. Migrate WireGuard VPN from wireguard-native to wg-easy, moved into this repo

- **Date:** 2026-07-22
- **Status:** Accepted
- **Context:** The home network was already served by a wireguard-native deployment (manual `wg0.conf` on the management node) providing no-NAT remote access. Management was manual (hand-editing config, adding peers by hand) and the deployment lived outside this repo, so it received no Renovate dependency updates and diverged from the Doco-CD managed management-node stack. The initial setup exposed its WireGuard admin UI through Cloudflare Tunnels.
- **Decision:** Migrate from wireguard-native to `wg-easy` v15, deployed via Docker Compose under `docker/vpn/wireguard/` and managed by Doco-CD. Same no-NAT routing design is preserved: host networking with tun device and `NET_ADMIN`/`NET_RAW`/`SYS_MODULE` caps, IPv6 disabled. A compose-based Traefik fronts the wg-easy UI, and a compose-based Netbird is added under `docker/vpn/` alongside it. The wg-easy admin UI is now exposed through Netbird instead of Cloudflare Tunnels, making it uniform with how other services are exposed. The existing OPNsense no-NAT design (static route for the VPN subnet via the management-node gateway, plus Hybrid Outbound NAT for the VPN subnet at the WAN edge for internet egress) is unchanged.
- **Rationale:** wg-easy provides a web UI for peer/client management (add, remove, generate QR/config) replacing manual `wg0.conf` edits, while keeping the same WireGuard data plane and the existing no-NAT routing — so no OPNsense-side or client-side reconfiguration of the routing/NAT design was needed. Moving the deployment into this repo under `docker/vpn/` brings it under Doco-CD and Renovate, so the wg-easy image and Traefik/Netbird images get automated updates like the rest of the stack. Routing the admin UI through Netbird instead of Cloudflare Tunnels keeps service exposure consistent across the stack.

---

## 20. Deploy the renovate-operator for cluster-managed dependency updates

- **Date:** 2026-10-04
- **Status:** Completed (PR #817)
- **Context:** Dependency updates for the cluster are currently driven by the Mend-hosted Renovate GitHub App. A CRD-based operator (mogenius/renovate-operator) runs self-hosted Renovate in-cluster with declarative scheduling, a web UI, Prometheus metrics, webhook-triggered runs, and topic-based self-service onboarding, keeping the automation bound to infrastructure under our GitOps control instead of a third-party SaaS.
- **Decision:** Deploy the operator via its Helm chart (6.4.0, `oci://ghcr.io/mogenius/helm-charts/renovate-operator`) under `kubernetes/infrastructure/base/platform/renovate-operator`, CRDs rendered in `template` mode (helm-controller ignores Helm hooks). Authentication runs as a GitHub App through the operator's native integration: Infisical holds the App ID, installation ID and private key (`/renovate/*`), synced into a `github-app-credentials` secret via External Secrets; the operator exchanges them for short-lived installation tokens itself — no long-lived PAT exists anywhere. The single platform-wide `RenovateJob` discovers repositories tagged with the `renovate` topic, so opt-in is per-repository and does not conflict with the hosted Renovate app until we migrate a repo. UI exposed internally at `renovate.${INTERNAL_DOMAIN}` via Envoy Gateway, while webhook deliveries are published through Pangolin at `renovate-webhook.${EXTERNAL_DOMAIN}` (its own hostname, keeping `renovate.${EXTERNAL_DOMAIN}` free for the UI in case it is later opened outside; Pangolin terminates public TLS and routes `/webhook/v1/*` into the cluster; the chart's own webhook route stays off and `webhook.baseUrl` names the public delivery host so the chart allowlists it for the policy engine). GitHub hook deliveries authenticate through a random token from Infisical as the GitHub hook secret (X-Hub-Signature-256), and webhook sync auto-manages the operator hook on every discovered repository. Last-run logs and the Renovate repository cache persist on the rook-ceph object store: a declarative ObjectBucketClaim (generated bucket name, 10G cap, auto-provisioned RGW user) plus the harbor-style namespaced Kubernetes SecretStore translating the OBC's `AWS_*` keys into the chart's `access-key-id`/`secret-access-key`; the bucket name is consumed at runtime from the OBC's generated ConfigMap (`BUCKET_NAME`) through the operator's `S3_BUCKET` env, which also drives the `s3://` cache URL for executor jobs, so nothing is hardcoded except the objectstore's own fixed in-cluster RGW endpoint. In-cluster plain-http RGW endpoint with path-style, mirroring the sure/harbor pattern. The UI authenticates against authentik via OIDC by default (both clusters): the OIDC block is merged into the chart values through `HelmRelease.valuesFrom`, with the values file and client secret rendered by External Secrets from Infisical (`/renovate/OIDC_*`) — client ID, client secret and redirect targets never appear in git. Production is the base configuration, not an overlay.
- **Rationale:** Keeps dependency automation as code in our own infrastructure — schedules, parallelism, and credentials are declarative and reviewable. The App-based flow provides 1-hour expiring installation tokens with permission scoping instead of a forever-valid PAT, and the native token lifecycle keeps ESO's role purely secret _delivery_. Topic discovery makes onboarding a repo-owner action (add a topic) with no PR against this repo; cluster-side security (policy engine allowlists, service accounts) stays with platform admins. The staged rollout (opt-in topic, hosted Renovate still active) avoids duplicated dependency PRs until we choose repositories to migrate.

---

_This log is maintained to provide context for architectural decisions and onboarding._

## 21. Centralize DragonflyDB into one shared instance

- **Date:** 2026-07-23
- **Status:** Accepted
- **Context:** Every app (Harbor, Immich, LiteLLM, Netbox, OpenWebUI, Paperless, Searxng, Sure) ran its own Dragonfly CR with `replicas: 2` and `proactor_threads=2`, totaling ~16 pods. The data held is ephemeral (cache, job queues, sessions) and each instance's actual memory usage was a small fraction of its reserved limits, making the per-app footprint mostly idle overhead.
- **Decision:** Replace the eight per-app Dragonfly instances with a single centralized instance (2 replicas, topology-spread, `proactor_threads=4`, 2Gi memory requests/limits) deployed via the Dragonfly Operator in the `dragonfly` namespace at `kubernetes/infrastructure/base/databases/dragonfly/cluster/`, exposed as `dragonfly.dragonfly.svc.cluster.local:6379`. All consumers are repointed to it, with one shared password (`/dragonfly/DRAGONFLY_PASSWORD` via Infisical; the instance's auth secret, plus per-app ExternalSecrets for Harbor and Netbox whose charts require a same-namespace secret). Cilium policies were flipped accordingly: cluster-wide ingress allowlist on the instance, per-app egress rules, and per-instance ingress policies removed. Per-app dragonfly PodMonitors were replaced by one PodMonitor for the shared instance. The instance runs with `--default_lua_flags=allow-undeclared-keys` since BullMQ-based consumers (Immich, Paperless, Sure, OpenWebUI) need it.
- **Rationale:** A single shared instance follows the same shared-utility pattern as Tika (#18) and fits Dragonfly's multi-tenant design; the trade-offs are accepted deliberately: cache data is ephemeral so no migration was needed, key collisions between consumers are the real risk — each consumer is assigned compact, incremental logical DB indexes (Dragonfly supports 16 by default), all set explicitly in the app configs: harbor 0/1/2/3 (core pinned at 0 upstream, trivy adapter moved off the default 5), openwebui 4+5, immich 6, litellm 7, netbox 8+9, paperless 10, searxng 11, sure 12. A single HA instance removes ~14 pods plus their schedulable request overhead. The operator's `authentication` field supports only one password per instance, so per-app secrets are no longer possible without ACLs; a single shared password across namespace boundaries is acceptable in this trusted cluster behind Cilium policies.

---

## 22. Grant read-only AI-debugger access for cluster debugging

- **Date:** 2026-11-07
- **Status:** Accepted
- **Context:** Cluster debugging requires running kubectl diagnostics (pods, logs, events, workloads, storage, network state, metrics). The AI coding agent was doing this under ambient admin credentials, which violates least privilege for what is fundamentally read-only work, and leaves no auditable identity for agent-originated API calls.
- **Decision:** Deploy an `ai-debugger` ServiceAccount (default namespace) bound via the `ai-debugger-readonly` ClusterRole under `kubernetes/infrastructure/base/platform/ai-debugger/`, managed by Flux like the rest of the platform. The role grants only `get`/`list`/`watch` on non-secret resources (core workloads/nodes/PVs/configmaps, apps, batch, autoscaling, networking, storage APIs), `get`/`list` on `metrics.k8s.io`, and discovery of `/version`, `/healthz`, `/readyz`. No secrets access and no write verbs anywhere.
- **Rationale:** A dedicated scoped identity is auditable (audit logs keyed to the ServiceAccount), prunable via GitOps, and read-only so the agent cannot modify cluster state; alternatives (reusing an admin kubeconfig, or a bound token with broader rights) were rejected as violating least privilege. ConfigMaps are exposed read-only, a known trade-off worth being aware of.

---

## 23. Use ordered LiteLLM model groups for same-model provider redundancy

- **Date:** 2026-11-21
- **Status:** Accepted
- **Context:** The LiteLLM proxy config carried ~16 `fallbacks` chains, most of them between deployments of the _same_ model across providers (Ollama Cloud, Qwen Cloud, OpenRouter, direct provider APIs). LiteLLM's fallbacks are designed for substituting a _different_ model; same-model provider redundancy is a model-group concern. The chains also required aliasing every clean name to a provider-specific primary and granting keys access to every fallback variant.
- **Decision:** Consolidate all deployments of the same model under one `model_name` (the clean name, e.g. `glm-5.3`) with `litellm_params.order` setting attempt priority (1 = preferred). Each order level gets its own retries before escalating to the next; per-deployment cooldowns skip failed providers on subsequent requests. `fallbacks` remain only for genuinely different models: `stt` → `whisper-1`, `imagen`/`imagedit` → Gemini image models, `clef` → `clef-flash` → `decision-model-preview`. The `model_group_alias` entries for names that became groups are removed. All models — including single-provider ones — use short, provider-less names (e.g. `clef-flash`, `tts-1`, `claude-sonnet-5.5`), so `model_group_alias` shrinks to the semantic shortcuts `tts`/`stt`/`imagen`/`imagedit`; Hindsight's `openai/<name>` lane strings resolve via LiteLLM team aliases in the DB, not config. `qwen3.8-max`/`qwen3.8-flash` (Qwen Cloud direct + OpenRouter) are grouped too, gaining failover they previously lacked.
- **Rationale:** This is the idiomatic LiteLLM pattern: ordered groups give per-order retries and per-deployment cooldowns (a down provider is skipped instead of being re-attempted as "primary" on every request, as with fallback chains), one clean addressable name per model for all clients (pi, Open WebUI, Paperless, Hindsight), and a much smaller config. Alternative considered: keeping the fallback chains — rejected because they conflate provider redundancy with model substitution. Accepted trade-offs: provider-specific names (`openrouter/…`, `ollama/…`, `:flex` variants) are no longer individually addressable (no client config references them); OpenRouter's `qwen3.8-max-0902` is a pinned snapshot vs the floating direct route, so failover can subtly change model behavior; per-deployment `model_info` capability flags remain heterogeneous within some groups (mitigated by `drop_params` and `enable_pre_call_checks`).

---

## 24. Deploy Presidio as an opt-in PII guardrail for LiteLLM

- **Date:** 2026-12-06
- **Status:** Accepted
- **Context:** Prompts routed through LiteLLM to third-party LLM providers can contain PII (emails, phone numbers, SSNs, credit cards, IBANs, IPs). The existing `decision-model-input-screen` guardrail only _logs_ `pii_request` — nothing prevents PII from leaving the cluster.
- **Decision:** Deploy Presidio analyzer + anonymizer (official `ghcr.io/data-privacy-stack/*` images, digest-pinned, bjw-s app-template 5.3.0, 2 replicas each) in a dedicated `presidio` namespace. The analyzer bundles spaCy `en_core_web_lg` at build time; Cilium policy allows ingress only from LiteLLM and denies all egress. LiteLLM gains a `presidio-en` guardrail (`pre_call`, `default_on: false`, `output_parse_pii: true`, `presidio_language: en`) masking EMAIL_ADDRESS, PHONE_NUMBER, US_SSN, CREDIT_CARD, IBAN_CODE, IP_ADDRESS — opt-in per key/team/request. A second guardrail `presidio-mcp` (`mode: [pre_mcp_call, post_mcp_call]`, `default_on: true`, same entities, no unmasking) covers MCP tool calls through the LiteLLM MCP gateway: tool arguments are masked before reaching MCP servers and tool results (including `structuredContent`) are masked before entering the model context; `default_on` is required because MCP sub-calls do not inherit per-key/request guardrail selection. LiteLLM egress targets container port 3000, since kubeProxyReplacement socket-LB DNATs the service port before egress policy.
- **Rationale:** Presidio is the standard open-source PII detector with a native LiteLLM guardrail integration (no custom code). Images come from the community-governed Data Privacy Stack org, which is where Presidio moved after its transition out of Microsoft; the legacy `mcr.microsoft.com/presidio-*` images are frozen for old tags only, so `ghcr.io/data-privacy-stack/presidio-*` is the current, updated source. Opt-in avoids a hard dependency on presidio for all LLM traffic and avoids masking breaking ordinary chats; `output_parse_pii` restores originals in responses (including streaming, which is buffered and re-emitted after unmasking) so masking is transparent to callers. Only high-precision regex entities are masked; NER entities (PERSON/LOCATION) are detected but not masked, to avoid false positives mangling prompts. MCP results stay masked (no `output_parse_pii` on the MCP guardrail) because unmasking would skip masking of new PII returned by tools; accepted trade-offs: masking can alter tool arguments that legitimately contain PII (e.g. a log query by email), and IP_ADDRESS masking may redact infrastructure data in MCP results. Alternative considered: extending the decision-model guardrail — rejected as probabilistic and log-only for PII.

---

## 25. Remove Netbird; consolidate remote access on wg-easy and Pangolin

- **Date:** 2026-08-11
- **Status:** Completed (commit `92e82adc` removed the Kubernetes helm release; `d331e233` removed the Docker Compose stack on 2026-08-16)
- **Context:** The Netbird exposure migration (#14) remained incomplete due to missing features on the Netbird side, leaving three overlapping remote-access paths: Netbird, the wg-easy WireGuard VPN (#19), and Pangolin tunnels.
- **Decision:** Remove Netbird entirely — both the in-cluster operator/helm release and the compose-based deployment on the VPN node. Private remote access goes through the wg-easy WireGuard VPN (no-NAT design per #19); public exposure of selected services (e.g. Renovate webhooks, Minecraft) goes through Pangolin with Newt tunnel clients.
- **Rationale:** Consolidates remote access on the two paths that were actually in use instead of maintaining a third, partially-migrated overlay. The wg-easy stack gained external authentication, covering the access-control role Netbird was meant to fill.

---

## 26. Replace Prometheus/Thanos and Loki with VictoriaMetrics and VictoriaLogs

- **Date:** 2026-08-31
- **Status:** Completed (PR #616 — Loki → VictoriaLogs; PR #617 — Prometheus + Thanos → VictoriaMetrics)
- **Context:** The observability stack from #6 (Prometheus + Thanos sidecar/object-store for metrics, distributed Loki for logs) carried significant operational and resource overhead for a home cluster: Thanos sidecar/compactor/store components plus S3 bucket management, and Loki's distributed deployment.
- **Decision:** Deploy single-node VictoriaMetrics (metrics) and single-node VictoriaLogs (logs), fed by Grafana Alloy. Keep kube-prometheus-stack as **operator + Alertmanager only** (`prometheus.enabled: false`, `thanosRuler.enabled: false`) for CRDs, ServiceMonitors/PodMonitors, default alerting rules and Alertmanager. Grafana queries VictoriaMetrics through a Prometheus-type datasource and VictoriaLogs through the victoriametrics-logs-datasource plugin. Loki and Thanos deployments were removed.
- **Rationale:** Single-node Victoria components replace multi-component distributed stacks with far less memory and operational surface while staying Prometheus-compatible (existing scrape configs, rules and Grafana dashboards keep working). Long-term retention no longer needs Thanos' S3 object-store pipeline.

---

## 27. Serve internal and external domains on a single Envoy gateway (split-horizon DNS)

- **Date:** 2026-12-12
- **Status:** Accepted
- **Context:** Externally exposed services are moving from `${INTERNAL_DOMAIN}` to `${EXTERNAL_DOMAIN}`. Split-horizon DNS will resolve those names to Envoy inside the LAN while public DNS keeps pointing at the external entrypoint (Pangolin); purely internal services stay on `${INTERNAL_DOMAIN}`. The open question was whether to add a dedicated `envoy-external` Gateway or extend `envoy-internal`.
- **Decision:** Keep the single `envoy-internal` Gateway. Add `*.${EXTERNAL_DOMAIN}` HTTP and HTTPS listeners (HTTPS terminates a new Let's Encrypt wildcard cert `external-domain-tls`), extend the `https-redirect` route to the new HTTP listener, and give external-dns a second `--domain-filter=${EXTERNAL_DOMAIN}` so one RFC2136 instance manages both zones. The LDAPS listener stays internal-only.
- **Rationale:** Envoy routes by `:authority`, so hostname-scoped listeners expose only matching routes — a second gateway adds no isolation. Both traffic paths already converge on the same Envoy (the Pangolin newt client runs in-cluster), and the shared Client/BackendTrafficPolicy targets all Gateways. A second gateway would cost another LB IP, Envoy deployment and cert, plus `parentRefs` migration across ~15 apps. Alternative considered: dedicated `envoy-external` gateway — rejected for now; revisit if internet-facing traffic needs a distinct XFF trust posture (per-gateway `trustedCIDRs`) or independent scaling/blast radius.

---

## 28. Route all LiteLLM consumer traffic through the Envoy HTTPRoute

- **Date:** 2026-12-15
- **Status:** Accepted
- **Context:** Hindsight, Paperless-ngx, Open WebUI and n8n called `http://litellm-gateway.litellm.svc.cluster.local:4000` directly, bypassing the `litellm` HTTPRoute. Each consumer needed its own ingress hole into the litellm namespace plus egress rules, and direct gateway access skipped the route's gateway/backend/UI path split.
- **Decision:** Point all consumer base URLs at `https://litellm.${EXTERNAL_DOMAIN}` (split-horizon DNS resolves it to Envoy in-cluster; Let's Encrypt wildcard cert). Remove the openwebui/hindsight/n8n/paperless ingress rules from litellm's Cilium policy and the matching litellm:4000 egress rules from each consumer's policy; n8n gains Envoy:10443 egress. Alloy's ServiceMonitor scraping) stays as the only direct ingress exception. n8n's LiteLLM credential lives in its database and must be updated in the n8n UI to the new URL.
- **Rationale:** One enforced path through the HTTPRoute, which recreates the chart's path table — management API calls land on litellm-backend, data plane on litellm-gateway — without consumers knowing the component topology, and litellm ingress shrinks to Envoy + Alloy. The shared BackendTrafficPolicy's `requestTimeout: 0s` already accommodates long LLM calls. Alternative considered: keeping per-app direct service access — rejected because it bypasses the path split and needs an ingress hole per consumer.

---

## 29. Deploy Open Terminal with built-in multi-user isolation for Open WebUI

- **Date:** 2026-12-17
- **Status:** Accepted
- **Context:** Open WebUI's Open Terminal feature gives models a real execution environment (files, shell, code). With multiple user accounts on the instance, a single shared terminal would put every user in the same shell and filesystem, exposing each user's files to all others.
- **Decision:** Run `ghcr.io/open-webui/open-terminal` as a second app-template controller (`terminal`) in the existing `openwebui` HelmRelease with `OPEN_TERMINAL_MULTI_USER=true`, giving each user a private Linux account and home directory under `/home` on a 10Gi ceph-block RWO PVC. Single replica with `Recreate` strategy; the machine is auto-registered through `MACHINE_CONNECTIONS` in the `openwebui-secret-env` ExternalSecret, with the API key stored in Infisical (`/openwebui/OPEN_TERMINAL_API_KEY`). The service is internal-only (no HTTPRoute); Open WebUI proxies all access. A dedicated Cilium policy restricts terminal ingress to the Open WebUI pods (port 8000) and egress to the internet only (cluster DNS remains allowed cluster-wide); the pre-existing namespace policies were scoped to the main controller so they cannot widen the terminal's access.
- **Rationale:** Built-in multi-user mode isolates files and commands per user with one setting, which fits a trusted home instance and the cluster's current compute budget. Users still share one container's kernel, process list and network namespace, and a motivated user could reach root inside it — acceptable for equally-trusted users. **Temporary measure:** the Terminals orchestrator (per-user pods, full isolation) is the target end state — its LICENSE includes a Personal Use Exception, so it is free for this personal cluster (the docs' "enterprise license required" wording applies to commercial/organizational use); it is deferred until the planned cluster compute expansion, because one pod per user exceeds the current nodes' capacity. Multiple replicas sharing `/home` on ceph-filesystem — rejected: per-user accounts and terminal sessions are container-local state, so replicas would diverge on uids and lose sessions. ceph-block (RBD) keeps `/home` on local-style storage as the Open Terminal docs recommend for multi-user homes.

---
