September TechOPS delivery Plan

## introduction 


## Meta Considerations 

	⁃	full SDLC 
	⁃	I’m architect / manager / escalated technical subject matter expert 
	⁃	We’ve been too fast / loose with building out production infrastructure. My fault. Fixing that now with this prompt. 

## Redmine considerations 

	⁃	full SDLC support (new trackers / statuses etc )
	⁃	Sub projects (IAC, networking , datacenter etc ) 
	⁃	Maybe split along CMMC boundaries / IT functional areas and levels (admin / engineer / architect )? 
	⁃	Need to think about AI staff (individual Hermes agents ) with cloudron accounts and being scoped to their respective Redmine projects only. 
	⁃	We really need an ITSM tool / system / workflow engine (discourse ? Windmill ? Nextcloud ?)

## Meta points 

The three bodies of work below can proceed in parallel , almost 100%. K8S and its prerequisite dependencies being deployed (as part of BOW1) is the only blocker for some of the work in BOW2 (and hosting the AI middleware in BOW3). 

## Body of work 1 

——————————————————-

TechOPS

See this git repo for some broad historical context : 

https://git.knownelement.com/KNEL/LegacyTechops

And this repo for lots of things that will be useful for proxmox hosts and (all systems) IAC work planning:

https://git.knownelement.com/KNEL/KNELServerBuild

This should be executed in mostly sequential order , intermixed as it makes sense and parallel where it makes sense. 

For example , IAC and security work will run in parallel with all the below sub bodies of work. 

### BOW1-S1 Physical plant 

This is mostly done.  See existing redmine tickets. 

Odds and ends exist for instrumentation of the environmental data , some hardware work etc remain. 99% will be wrapped up by 9/1, the rest by 9/8 (need to order parts). 

One big remaining deliverable is end to end full stack performance tuning. A baseline of current setup is needed (cpu , gpu, ram , disk , network). Then tuning. Then another audit. Repeat till fully optimized. Keeping in mind that many VM disks are on NFS mounted storage. So network performance is the most important thing , as disk I/o slow downs will grind everything to a halt. 

Utilize fio and other tooling (ideally , in all the guest VMs / non Proxmox physical hosts )the exact same (custom made , host it on gitea registry , make it its own FLO licensed repository under KNEL) docker container . On Proxmox hosts , LXC container image. So that we have a reusable artifact and standardized tooling end to end. As part of the work , produce a proposal for capital deployment. 

A solid physical plant foundation is key for everything. Some software work todo here , and also IAC so we can nuke / repave Proxmox hosts and non Proxmox hosts as needed. 

### BOW1-S2  enterprise IT services / 

UCS
DNS
DHCP
NTP (including GPS time server)
Dell Open Manage Enterprise 
CA
VoIP system 

### BOW1-S2-S1 Operations and management 

This is a bit enough body of work , I made it a sub section. It’s well underway , see existing tickets. It ties in heavily with security / compliance (without a solid comprehensive inventory / CMDB / monitoring and alerting infrastructure, you won’t know what’s going on or have the ability to be paged about it. 

Librenms 
Phpipam
Netdisco
Oxidized 
Baszel
Uptime Kuma 
Prometheus 
Grafana
Home Assistant
Cloudron hosted ntfy.sh to replace pushover
Wazuh 
Self hosted pager duty (see cloudron section below for more on that )




### BOW-1-S3 K8S

K8S will be what all business / end user facing applications at PFV will run on. All the above systems / applications (with exception of VOIP) are IT only and are “pets” ( but will be able to be re deployed via Ansible ).

This is a pretty major core strata. It sits between enterprise IT stuff that the previous BOw covered and business applications / control plane. 

How we do K8S is a complex discussion and we need to handle it via discourse back and forth , and then redmine tickets and gitea pull requests . We will need gitops . Also multi tenancy . Hosting mixed workloads at different security levels (from public to TS/SCI) across two physical sites (and eventually hundreds of physical sites that we have zero control over). (PFV and SATX are core sites high trust and fully vetted and controlled by KNEL).  RackRental will run on hundreds of physical sites and millions of cloud / VPS (of franchieese systems).

##  vcluster 

I want to utilize VCluster to slice up compute in a secure and scaleable manner. I have a variety of workloads , tenants and security requirements. 

## rancher

I need humans , AI agents to be able to work together on the clusters in a RBAC, OIDC SSO 2fa enforced , fully logged and audited way. Via cli , clickops , API . Rancher Platform seems to be the best way to do that. 


	⁃	auth to OIDC/cloudron/keycloak. 
	⁃	multi tenancy 
	⁃	different security levels
	⁃	ITAR
	⁃	SCIF

## Workloads 

	⁃	RackRental (on demand network labs SAAS). Via container lab. This will have sub tenants who are franchisees with a revenue share agreement. They’ll provide compute / power / bandwidth , hook up to NetBird.  This is the lowest confidentialliry environment, but the highest risk (essentially unknown counter parties (both the franchiseees (who probably aren’t hostile as they want to make money , but they may not be overly sophisticated operators ) and the customers (who we must presume are actively hostile and using the most advanced offensive cyber capabilities). As we are running essentially a horizontally scaled distributed cloud , it will be attacked by transnational criminal organizations looking to utilize it for large scale criminal operations. 
	⁃	Suborbital Systems. Engineering workloads. Ranging from FLO (MorsePod , consumer electronics product which will be the entry point to the CommonsNet) to proprietary 
	⁃	HFNOC 
	⁃	HFNFC
	⁃	RWSCP 
	⁃	TCTC (The Campus Trading Company).
	⁃	and RedWFO (RWSCP Family Office) . Workloads of these two entities are mission critical Highly sensitive and proprietary and can pre empt other workloads. 
	⁃	Starting Line Productions .
	⁃	Rogue Technologies . They run a franchisee instance of RackRental and STLP. They provide compute / storage / network . They also have engineering workloads for customers. 
	⁃	OpenSearch for use by Nextcloud , Discourse etc 

### IAC


### Security / Compliance 

## overall 

	⁃	CMMC level 3 is the goal (with ITAR , TS/SCI for DOD and DOE) ultimately . Crawl walk run from CMMC1 to 3 and then facilities clearance prep etc 
	⁃	All on Debian 
	⁃	Zero trust (NetBird ) (tailscale) (nested solution ) (mention Apple account)
	⁃	All FLO
	⁃	All reproducible 
	⁃	Eventually productized as a YDN offering 
	⁃	Full compliance with highest level of STIG (mission critical classified). 
	⁃	CUi minimum absolutely everywhere 
	⁃	Multi tenant 
	⁃	ITAR 
	⁃	Proprietary inflammation
	⁃	Remote accsss SCIF 
	⁃	Cryptpad 
	⁃	Internal repos 
	⁃	FOCI concerns due to Netcup being a German company , even though we host in Reston
	⁃	Can we mitigate via attestation back to PFV (can a VPS attest?) . 
	⁃	Need todo a custom Ubuntu 24.04 ISO for cloudron base 
	⁃	Work closely with VpTechOps on reduction to practice . Create dedicated agent reporting to VpTechOps as directly responsible individual . Will need own cloudron identity (as will VpTechOps and VpSecops and Comploance) (can’t operate under any human identity)
	⁃	Heavy use of redmine, discourse , gitea 
	⁃	Request reachableCEO transfer ownership / accept transfer requests of all the content he has bootstrapped in redmine , gitea , discourse to the AI agent identities.  Or (in Redmine for example ) he can remain the requestor (as founder / CTO) of these work streams. 


A bit of context about ssh private keys 

Currently it’s a mix of :

	⁃	Windows 11 Surface laptop go 2 called Ultix-highside with no local admin account. Uses Zoc term . Has a private OpenSSH key on disk that is present on every single system (except for the few I deployed this past week / weekend (7/31 - 8/4 or so) .  I would like to migrate away from that on disk key and use the Bitwarden SSH private key and the Bitwarden agent. I’ve used that under Linux successfully. Haven’t yet gotten it working on windows.  So , I want just one private key on that machine , residing in Bitwarden . I access the laptop via Jump from my iPad. Highside is 100% dedicated to system admin activities. It’s a physical machine intentionally , with the intent it can be used to bootstrap the server room privileged access if needed. 
	⁃	The key on this vm. It’s on a subset of machines. I’m adding it to more as I have you access more systems to do more work. It needs to be replaced with Bitwarden key / agent. 
	⁃	Secure Enclave key on my iPad , used via Blink. I believe you’ve put its corresponding public key on all systems that you could access. 

I want to end up with just two broad access ssh keys 

	⁃	IPad enclave key
	⁃	Bitwarden key 

I want no key material on disk 

Normal day to day operations should be via Ansible and using ssh certifactes 

## IDP

	⁃	cloudron 
	⁃	Simple groups 
	⁃	Lack of granular permission levels at least via GUI

## IAM

	⁃	keycloak deployed 
	⁃	Initial setup worked on for NetBird 

## A note on CA 

	⁃	nitrokey HSM 

### NTP
### badge reader 

## A note on BitWarden and vault 

	⁃	three accounts 
	⁃	RCEO owns all creds / orgs / collections 
	⁃	Envwarden 

## a note about business continuity 

Patti iPad 
Remy iPhone 
Albert (COO) broad Bitwarden access 



## Body of work 2 

——————————————————-

Applications

### BOW2-S1 Cloudron 

See the git repo https://git.knownelement.com/KNEL/TSYSDevStack-SupportStack-Cloudron

Cloudron will run all web facing applications. It will host things like Jenkins which will orchestrate workloads at PFV. It will also host things like KillBill , Hyperswitch etc. 

A massive amount of software will need to be turned into packages for Cloudron. This is very much “grind” work that can run 24x7 until done with no dependencies on the other bodies of work. 

### BOW2-S2 K8S

See the git repo (…)



## Body of work 3 

——————————————————-

AI/API middleware for all systems and applications 

See the git repo (…)

MCP will need to be packaged up and deployes on K8S for all of the software deployed in BOW2. 

And / or API gateway configured / wired up to all of the software in BOW2.

Also , things like SQL proxy / gateway need to be wired up. 

The API gateway , and SQL proxy / gateway work in BOW-S1 will need to flip to green early to enable all the work in BOW3.


