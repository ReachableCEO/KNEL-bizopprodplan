# PMO Working Notes — September TechOPS Delivery Plan (NEVER COMMIT)

## Session log

### 2026-08-28 — Initial read of SeptemberPlan.md (235 lines, complete)

**Structure observed:**
- Intro: empty stub
- Meta: full SDLC; founder = architect/manager/escalated SME; admission of fast/loose prod infra, correcting now
- Redmine considerations: full SDLC support (new trackers/statuses), sub-projects (IAC, networking, datacenter), possible split along CMMC boundaries / IT functional areas / levels (admin/engineer/architect), AI staff (individual Hermes agents) with own Cloudron accounts scoped to their Redmine projects, ITSM tool question (Discourse? Windmill? Nextcloud?)
- BOW1 TechOPS: S1 physical plant (99% by 9/1, rest by 9/8; perf tuning via standardized fio docker/LXC container hosted on Gitea registry, FLO-licensed, capital deployment proposal); S2 enterprise IT (UCS, DNS, DHCP, NTP+GPS, DOME, CA, VoIP); S2-S1 ops/mgmt (LibreNMS, phpIPAM, Netdisco, Oxidized, Bazsel, Uptime Kuma, Prometheus, Grafana, HomeAssistant, Cloudron ntfy, Wazuh, self-hosted PagerDuty); S3 K8S (vcluster slicing, Rancher RBAC/OIDC/SSO/2FA/audit, workloads: RackRental, Suborbital, HFNOC, HFNFC, RWSCP, TCTC, RedWFO, STLP, RogueTech, OpenSearch; gitops; multi-tenant; security levels public->TS/SCI; PFV + SATX core sites, RackRental = hundreds of uncontrolled sites)
- Security/Compliance (BOW1-adjacent): CMMC L3 goal (crawl/walk/run 1->3), Debian everywhere, zero trust (NetBird/Tailscale nested), all FLO, reproducible, YDN productization, STIG mission-critical-classified, CUI minimum, ITAR, SCIF remote access, Cryptpad, FOCI (Netcup/German, Reston hosting, VPS attestation question), custom Ubuntu 24.04 ISO for Cloudron base, dedicated agent reporting to VpTechOps as DRI (own Cloudron identity; VpTechOps/VpSecops/Compliance too), heavy Redmine/Discourse/Gitea, ownership transfer from reachableCEO to agent identities (or founder remains requestor in Redmine)
- SSH key context: Ultix-highside Win11 laptop (on-disk key everywhere, migrate to Bitwarden key/agent), VM key (replace), iPad Secure Enclave via Blink. Target state: only 2 broad keys (iPad enclave + Bitwarden), no key material on disk, day-to-day via Ansible + SSH certificates
- IDP: Cloudron, simple groups, lacks granular GUI permissions. IAM: Keycloak deployed, NetBird integration underway. CA: Nitrokey HSM. Bitwarden: 3 accounts, RCEO owns all, Envwarden. Business continuity: Patti iPad, Remy iPhone, Albert (COO) broad Bitwarden access
- BOW2 Applications: S1 Cloudron (all web-facing apps; Jenkins orchestration; KillBill/Hyperswitch; massive packaging "grind" 24x7, no dependencies); S2 K8S — STUB "See the git repo (…)" (repo unnamed)
- BOW3 AI/API middleware: repo "(…)" stub; MCP packaged/deployed on K8S for BOW2 software; API gateway wired to BOW2 software; SQL proxy/gateway; API gateway + SQL proxy in BOW-S1 (likely means BOW2-S1) must flip green early to enable BOW3
- Meta: three BOWs parallel ~100%; only blocker = K8S + prereqs (BOW1) blocks some BOW2 work and AI middleware hosting (BOW3)

**Founder-stated completeness:** ~60%. Three BOWs covered well.

**Gaps per role brief (WHO + HOW):**
1. WHO: no agent-org mapping (IC1 implements / IC2 reviews / manager review / director review) per BOW/sub-BOW; escalation ladder director->VP->SVP->COO->human not reflected; several named agent identities undefined (VpTechOps DRI agent, VpSecops, Compliance agents)
2. HOW: no TDD SDLC process definition (ticket -> failing test -> impl -> IC2 review -> manager review -> director review -> deploy -> Discourse doc -> Redmine closure); Redmine tracker/status model not designed; Discourse documentation flow undefined; two repo placeholders unresolved (BOW2-S2 K8S, BOW3 middleware)
3. WHEN: no calendar/schedule; dependency K8S(BOW1)->BOW2/BOW3 acknowledged but not sequenced; no milestones; no plan-vs-Redmine reconciliation yet

**Open questions for founder (asked in greeting):**
- Agent roster available in September (which COO-stack agents exist now vs to-be-built) for RACI mapping
- Approval to run read-only Redmine #55 pull for reconciliation
- Repo names for BOW2-S2 / BOW3 placeholders; September target date(s) (9/30?)

**Constraints honored:** PROPOSE ONLY. Cloudron agent-stack buildout = TRACK ONLY, never execute. This file never committed (not in .gitignore — flag as proposal candidate, do not edit .gitignore without explicit founder write request).

## Track-only register
- Cloudron agent-stack buildout — driven in dedicated sessions; PMO tracks status only.

## Pending founder inputs
- [ ] Agent roster for RACI
- [ ] Redmine #55 read-only reconciliation approval
- [ ] BOW2-S2 / BOW3 repo names
- [ ] September delivery targets/dates
