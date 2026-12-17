# AAP automation: Satellite, vCenter, Windows and ESXi

This repository holds the playbooks and the execution environment (EE) definition for Red Hat Ansible Automation Platform (AAP) 2.7. One EE, `ee-sat-vmware-win`, runs everything:

- RHEL host maintenance, with hosts from a Red Hat Satellite inventory.
- vCenter snapshots: snapshot the VM behind each host before an update, restore it if the change is rejected.
- Windows updates over WinRM.
- ESXi host reports and a service baseline, through vCenter.

AAP itself is configured through playbooks: `setup/configure_templates.yaml` creates every job template and workflow of this demo in the controller ([section 4](#4-configure-aap-from-playbooks)).

```mermaid
flowchart LR
  EE[EE: ee-sat-vmware-win] --> L[Linux jobs<br/>Satellite inventory]
  EE --> W[Windows jobs<br/>over WinRM]
  EE --> V[vCenter snapshot<br/>and restore jobs]
  EE --> E[ESXi jobs<br/>through vCenter]
```

```text
.
├── README.md                    # this file
├── ee/                          # execution environment definition (ee-sat-vmware-win)
│   ├── execution-environment.yml
│   └── ansible.cfg              # Automation Hub server URLs, no secrets
├── inventory/
│   ├── vcenter.vmware_vms.yml   # vCenter VMs as inventory hosts (inventory source file)
│   └── esxi.vmware_esxi_hosts.yml  # ESXi hosts as inventory hosts
├── setup/
│   └── configure_templates.yaml # creates all job templates and workflows in AAP
└── playbooks/
    ├── ping.yaml                # connectivity and sudo check
    ├── ping_windows.yaml        # connectivity and admin check over WinRM
    ├── check_httpd.yaml         # httpd and web server pre-check and post-check
    ├── httpd_service.yaml       # stop or start httpd
    ├── update_packages.yaml     # install or update packages, reboot if needed
    ├── update_packages_windows.yaml  # Windows updates over WinRM
    ├── insights_enable.yaml     # install and register insights-client
    ├── insights_report.yaml     # Insights Advisor recommendations via the API
    ├── snapshot_before_update.yaml  # vCenter snapshot of each targeted inventory host
    ├── restore_snapshot.yaml    # power off, revert to the pre-update snapshot, power on
    ├── esxi_info.yaml           # report ESXi host and service state
    ├── esxi_baseline.yaml       # enforce ESXi service baseline (ntpd, TSM-SSH)
    ├── check.yml  create_vm.yaml  snapshot.yml  delete.yml   # vCenter VM lifecycle (out of scope)
    ├── tasks/lookup_vm.yml      # shared vCenter VM lookup
    └── vars/site.yml            # vCenter placement and guest variables
```

Contents:

1. [Demo use cases](#1-demo-use-cases)
2. [Prerequisites](#2-prerequisites)
3. [One-time AAP setup](#3-one-time-aap-setup)
4. [Configure AAP from playbooks](#4-configure-aap-from-playbooks)
5. [Job templates and workflows](#5-job-templates-and-workflows)
6. [Troubleshooting](#6-troubleshooting)

## 1. Demo use cases

| # | Use case | What it shows | AAP object |
| --- | --- | --- | --- |
| a | Linux: update packages, reboot if needed, web server check before and after | dnf update; `dnf needs-restarting -r` decides and the host reboots when the update requires it; httpd health check before and after | Workflow **Linux · Update web server** |
| b | Linux: the same, with rollback | vCenter snapshot before the update, manual approval after the post-check, snapshot restore when the approval is denied | Workflow **Linux · Update w/ rollback** |
| c | Windows: install updates over WinRM | `ansible.windows.win_updates`, reboots handled inside the job | Job template **Windows · Update** |
| d | Windows: the same, with rollback | Snapshot, approval, snapshot restore — the restore waits for WinRM on port 5985, so it only succeeds when the hosts answer again | Workflow **Windows · Update w/ rollback** |
| e | ESXi: report and enforce a service baseline | `ntpd` on, `TSM-SSH` off; check-mode drift detection before the change | Job templates **ESXi · Report / Baseline check / Baseline apply**; workflow **ESXi · Baseline** |
| f | Insights: enable and report | Installs and registers `insights-client`, then queries the Advisor API: the job output lists each host's recommendations with their risk (4 = critical, 1 = low) | Job templates **Insights · Enable / Insights · Report** |

The workflow definitions are in [section 5](#5-job-templates-and-workflows).

## 2. Prerequisites

### 2.1 Network

| Source | Destination | Purpose |
| --- | --- | --- |
| AAP execution nodes | EE registry (private automation hub), typically TCP 443 | Pull the execution environment |
| AAP project sync environment | Internal Git, TCP 443 for HTTPS or 22 for SSH | Retrieve the project |
| AAP execution nodes | Satellite FQDN, TCP 443 | Inventory sync |
| AAP execution nodes | Managed RHEL hosts, TCP 22 | Host maintenance jobs |
| AAP execution nodes | Web servers, on the port that `check_httpd.yaml` tests | HTTP reachability check |
| AAP execution nodes | Windows hosts, TCP 5985 or 5986 | WinRM for update jobs |
| AAP execution nodes | vCenter FQDN, TCP 443 | Snapshot, restore and ESXi jobs |
| Managed RHEL hosts | cloud.redhat.com and cert.console.redhat.com, TCP 443 | Insights registration and uploads ([3.7](#37-red-hat-insights)) |
| AAP execution nodes | sso.redhat.com and console.redhat.com, TCP 443 | Insights Advisor API for the report job ([3.7](#37-red-hat-insights)) |

### 2.2 Project

1. This repository is published at `https://github.com/iconeb/aap-poc.git`; sync or mirror it to the internal Git that AAP can reach.
2. Go to **Automation Execution → Projects → Create project**. Choose **Git**, name it `PoC`, set the URL and branch, and select an SCM credential if the repository is private.
3. Sync the project. Job templates list the playbooks with their repository path, for example `playbooks/ping.yaml`.

### 2.3 Permissions

Give operator teams **Execute** on their job templates and workflows. Restrict editing of the project, credentials, inventories, placement variables and templates to maintainers. Grant the vCenter delete template only to the team allowed to destroy VMs.

## 3. One-time AAP setup

### 3.1 Execution environment

Build and publish the EE once; the build and publish commands are part of the internal project notes kept next to this repository. Register it under **Automation Execution → Infrastructure → Execution Environments → Create execution environment**: set **Image** to the reference in your container registry, for example `<hub-fqdn>/ee-sat-vmware-win:poc-1`, and select a **Container Registry** credential for pull access. Every job template, inventory source and the setup playbook in this demo use this one EE.

### 3.2 Private CA trust

The EE images contain no private CA certificates. AAP mounts the trust store of the node that runs the job into the job container: the default of **Settings → Job → Paths to expose to isolated jobs** is:

```json
["/etc/pki/ca-trust:/etc/pki/ca-trust:O", "/usr/share/pki:/usr/share/pki:O"]
```

The `:O` overlay mount lets the job read the host certificates but not change them. The same mount serves project syncs from Git, Satellite inventory syncs and every job template, with any EE.

To trust a private CA, such as the issuer of the vCenter, Satellite, WinRM HTTPS or Git server certificate, run on **every execution and hybrid node**:

```bash
cp issuing-root-ca.crt /etc/pki/ca-trust/source/anchors/
update-ca-trust
```

No EE rebuild or AAP restart is needed. A node without the CA fails TLS validation only for jobs that run on that node.

### 3.3 Satellite inventory

AAP has a built-in **Red Hat Satellite 6** inventory source. It runs the `redhat.satellite.foreman` inventory plugin inside the EE and imports Satellite hosts, groups and variables.

1. **Service account.** In Satellite, go to **Administer → Users → Create User**, for example `svc-aap-inventory`. Assign the organizations and locations whose hosts belong in the inventory, and the built-in role **Ansible Tower Inventory Reader**. Optional: create a **Personal Access Token** for the user and use it instead of the password.
2. **Credential.** Go to **Automation Execution → Infrastructure → Credentials → Create credential**: type **Red Hat Satellite 6**, Satellite 6 URL `https://satellite.example.com`, user name and password (or the token as the password). At sync time AAP passes these values to the plugin as `FOREMAN_SERVER`, `FOREMAN_USER` and `FOREMAN_PASSWORD`.
3. **Inventory and source.** Go to **Inventories → Create inventory**, name it `RHEL Clients`, select the organization and save. On its **Sources** tab, select **Create source**:
   - **Source**: **Red Hat Satellite 6**, **Credential**: the Satellite credential.
   - **Execution environment**: `ee-sat-vmware-win`.
   - **Options**: enable **Overwrite** (removes hosts deleted in Satellite), **Overwrite variables** and **Update on launch**, with a cache timeout such as 300 seconds. A sync schedule on the **Schedules** tab is an alternative to update on launch.
   - **Source variables**: AAP adds the `plugin:` line. Start with:

```yaml
validate_certs: true
use_reports_api: true          # default; fast, uses the Satellite Ansible plugin
host_filters: 'organization="Default Organization"'   # optional, Satellite search syntax
want_facts: true               # adds the foreman_facts host variable
want_params: true              # Satellite host and host group parameters become host variables
want_hostcollections: true     # adds foreman_hostcollection_<name> groups
group_prefix: foreman_
hostnames:
  - name                       # FQDN as registered in Satellite
compose:
  ansible_host: foreman_ipv4 | default(inventory_hostname)
keyed_groups:
  - key: foreman_facts['os::family'] | default('unknown') | lower
    prefix: os
    separator: "_"
# max_timeout: 600             # raise for very large estates
```

4. Save the source and select **Sync**. Watch the job output for TLS errors or HTTP 401 and 403 responses; if the sync fails, see [Troubleshooting](#6-troubleshooting).

The plugin creates groups for Satellite host groups (keeping the hierarchy, for example `foreman_rhel9/web`), organizations, locations, lifecycle environments, content views and host collections. Open a host's **Variables** tab after the first sync: host variable names, such as `foreman_ipv4`, depend on the Satellite version, so adjust `compose` and `keyed_groups` to the names you see.

5. **Machine credential.** Go to **Credentials → Create credential**, type **Machine**, name it `RHEL Clients`, and enter the SSH user and private key; set **Privilege escalation password** if sudo asks for one. The user needs sudo rights on the managed hosts.

### 3.4 vCenter

The vCenter job templates snapshot the VM behind each inventory host before an update and roll it back if the change is rejected. They call the vCenter API from inside the EE, using a VMware vCenter credential; they never connect to the hosts themselves. Creating and deleting VMs is out of scope for this demo.

#### Prepare vCenter and the service account

1. Make sure the execution nodes resolve the vCenter FQDN and reach it on TCP 443. Use the DNS name on the vCenter HTTPS certificate, and add its issuing CA to the node trust store ([3.2](#32-private-ca-trust)).
2. Create a service account such as `svc-aap-vcenter@vsphere.local`. In **Administration → Access Control → Roles**, create roles with the privileges below and assign them on the listed objects. The account needs read visibility along every inventory path it searches.

| Operation | Object | Privileges to start with |
| --- | --- | --- |
| Find VMs | Datacenter and the folders that hold the target VMs | Read visibility |
| Power off and on | Target VMs | `VirtualMachine.Interact.PowerOn`, `VirtualMachine.Interact.PowerOff` |
| Create snapshot | Target VMs | `VirtualMachine.State.CreateSnapshot` |
| Revert snapshot | Target VMs | `VirtualMachine.State.RevertSnapshot` |

For permission errors, look up the privilege ID and inventory object in vCenter **Recent Tasks** and extend the role.

#### AAP resources

| AAP resource | Configuration |
| --- | --- |
| Credential | **Credentials → Create credential**, type **VMware vCenter**, name it `vCenter Service Account`. Enter the vCenter FQDN and the service account user name and password. Enable certificate validation if the field is shown; the playbooks also set `validate_certs: true`. |
| Execution environment | `ee-sat-vmware-win` ([3.1](#31-execution-environment)). |

The `vCenter Service Account` credential injects `VMWARE_HOST`, `VMWARE_USER`, `VMWARE_PASSWORD` and `VMWARE_VALIDATE_CERTS` at job launch; the `vmware.vmware` modules read them directly. The snapshot and restore playbooks set `playbooks/vars/site.yml` as their variable file and read `vc_datacenter` from it; check that the value matches your vCenter datacenter name.

#### Link vCenter VMs to inventory hosts

To snapshot the VM behind a host before an update, each inventory host must identify its vCenter VM. `snapshot_before_update.yaml` works with either option below; it never connects to the hosts, and it fails for a host that has no VM information before it changes anything.

**Option A — host variable (primary).** In AAP, open the inventory, go to **Hosts**, select the host and set the VM's vCenter instance UUID in its **Variables**. The instance UUID survives renames and moves:

```yaml
vcenter_instance_uuid: 5002abcd-1234-5678-9abc-def012345678
```

The instance UUID is the `vc.uuid` entry in the VM's configuration parameters (vSphere Client: **Edit Settings → VM Options → Advanced → Edit Configuration**).

**Option B — vCenter project-file source (automatic).** AAP merges hosts that have the same name in the same inventory, even when different sources created them. Adding a second source to the `RHEL Clients` inventory imports the vCenter VMs under the names of their Satellite hosts, so merged hosts get `vcenter_instance_uuid` without manual work.

```mermaid
flowchart LR
  SAT[Source: Red Hat Satellite 6<br/>host web01.example.com] --> H
  VCS[Source: vCenter project file<br/>VM with guest FQDN web01.example.com] --> H
  H[One merged host<br/>Satellite variables + vcenter_instance_uuid]
  H --> SNAP[snapshot_before_update.yaml]
```

On the **Sources** tab, select **Create source**: **Source** = **Sourced from a Project**, **Inventory file** = `inventory/vcenter.vmware_vms.yml`, **Credential** = the `vCenter Service Account` credential, **Execution environment** = `ee-sat-vmware-win`, **Options** = **Overwrite** and **Update on launch**, with **Overwrite variables** disabled so that the source does not remove variables that other sources set.

Satellite names hosts by FQDN. The project file names VMs by the lowercase guest host name that VMware Tools reports, and falls back to the vCenter VM name. For a host that does not match (VMware Tools not running, an FQDN that differs from the Satellite name, or a VM that is not in Satellite), use option A for that host. AAP's built-in **VMware vCenter** source is an alternative; its naming and compose caveats are in the internal project notes.

#### Snapshot before an update

**vCenter · Snapshot before update** runs once for every host in scope, so the **Limit** of the job or workflow decides which VMs are snapshotted. Each snapshot is named `<snapshot_prefix>-<UTC timestamp>`, for example `pre-update-20261209T101500Z`, and its description holds the AAP job ID. By default it has no memory and no quiescing, so it is crash-consistent; set `snapshot_quiesce: true` as an extra var if VMware Tools should quiesce the guest file system first.

Snapshots grow as the VM changes, and a long-lived snapshot slows the VM. Delete the snapshot after the post-check succeeds.

### 3.5 ESXi hosts

The ESXi playbooks report on and set a small service baseline (`ntpd`, `TSM-SSH`) on ESXi hosts, through vCenter, using only Red Hat certified content. `vmware.vmware` (>= 2.12.0, in the EE) covers:

- `vmware.vmware.esxi_info` — host facts: power state, connection state, version, cluster, datastores.
- `vmware.vmware.esxi_service_info` / `esxi_service` — read and set a service's running state and startup policy.
- `vmware.vmware.esxi_maintenance_mode` — enter or leave maintenance mode.
- `vmware.vmware.esxi_hosts` inventory plugin — list ESXi hosts from vCenter as inventory hosts.

It does not cover virtual switches or port groups: there is no certified `vSwitch` or port group module in `vmware.vmware`. Managing those needs `community.vmware` (`vmware_vswitch`, `vmware_portgroup`), which is not Red Hat certified and is out of scope for this demo.

| AAP resource | Configuration |
| --- | --- |
| Credential | The `vCenter Service Account` credential of [3.4](#34-vcenter). It injects `VMWARE_HOST`, `VMWARE_USER`, `VMWARE_PASSWORD` and `VMWARE_VALIDATE_CERTS`, which the inventory plugin and the playbooks read directly. |
| Execution environment | `ee-sat-vmware-win`. |
| Inventory | Create an inventory named `Infrastructure`. Add a source: **Source** = **Sourced from a Project**, **Project** = the project, **Inventory file** = `inventory/esxi.vmware_esxi_hosts.yml`, **Credential** = the `vCenter Service Account` credential, **Execution environment** = `ee-sat-vmware-win`. Enable **Overwrite** and **Update on launch**. |

The service account needs ESXi host configuration privileges to read and set service state and startup policy, and host read privileges for `esxi_info`. Start least-privileged, run **ESXi · Baseline check** first, and add privileges from permission-denied errors in vCenter **Recent Tasks**.

| Job template | Playbook | Job type | Result |
| --- | --- | --- | --- |
| ESXi · Report | `playbooks/esxi_info.yaml` | Run | Prints one line per host with power state, connection state, version, and `ntpd`/`TSM-SSH` running state and policy. Makes no changes. |
| ESXi · Baseline check | `playbooks/esxi_baseline.yaml` | **Check** | Reports which hosts would change (drift) without applying anything. |
| ESXi · Baseline apply | `playbooks/esxi_baseline.yaml` | Run | Sets `ntpd` to started/`on` and `TSM-SSH` to stopped/`off` on every targeted host. |

Narrow the target with the **Limit** field.

Demo script, showing drift:

1. In the vSphere Client, open an ESXi host's **Configure → Services** tab and stop `ntpd` by hand.
2. Launch **ESXi · Baseline check** against that host. The job output shows `ntpd` as changed, because the running state differs from the baseline (drift), and nothing on the host changes.
3. Launch **ESXi · Baseline apply** against the same host. The job output shows `ntpd` as changed, and `ntpd` is now running on the host.
4. Launch **ESXi · Baseline check** again. The job output shows no change, confirming the host matches the baseline.

### 3.6 Windows hosts

The Windows playbooks connect to the hosts over WinRM. Onboarding a Windows host has three parts: enable WinRM on the host, add it to the `Windows Clients` inventory in AAP with the connection variables, and give the Windows job templates a Machine credential with the WinRM user.

#### Enable WinRM on the host

Domain-joined hosts usually get WinRM and the firewall rule from Group Policy (**Computer Configuration → Administrative Templates → Windows Components → Windows Remote Management**); check a host with `winrm enumerate winrm/config/Listener`. To enable it by hand, run in an elevated PowerShell on the host:

```powershell
# HTTP listener (5985), service autostart, firewall rules
Enable-PSRemoting -Force
Set-Service WinRM -StartupType Automatic

# HTTPS listener (5986)
$dnsName = [System.Net.Dns]::GetHostByName($env:COMPUTERNAME).HostName
$cert = New-SelfSignedCertificate -DnsName $dnsName -CertStoreLocation Cert:\LocalMachine\My
New-Item -Path WSMan:\localhost\Listener -Transport HTTPS -Address * -CertificateThumbPrint $cert.Thumbprint -Force
New-NetFirewallRule -DisplayName "WinRM HTTPS" -Direction Inbound -Protocol TCP -LocalPort 5986 -Action Allow
```

On a workgroup host with a Public network profile, `Enable-PSRemoting` refuses to enable the firewall rules; add `-SkipNetworkProfileCheck` or set the profile to Private first.

Use a certificate from your internal CA instead of the self-signed one when you can: request it for the host FQDN, import it into `Cert:\LocalMachine\My` and pass its thumbprint to the `New-Item` call. The EE validates the listener certificate against the trust store of the node that runs the job ([3.2](#32-private-ca-trust)), so a certificate from a CA in that store needs no extra variables. For a lab host that keeps the self-signed certificate, add `ansible_winrm_server_cert_validation: ignore` to the connection variables below.

Most Windows modules need administrative rights. Create a service account such as `svc-aap-win` and add it to the local **Administrators** group on the target hosts (restricted groups in Group Policy; Domain Admins is not required). For a local, non-domain account, allow remote administrative tokens first, otherwise the account connects with a filtered token:

```powershell
New-ItemProperty -Path HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System -Name LocalAccountTokenFilterPolicy -Value 1 -PropertyType DWord
```

#### Add the host to the Windows Clients inventory

Satellite inventories the RHEL hosts only; Windows hosts are added to AAP directly, into an inventory named `Windows Clients`:

1. Create the inventory: **Automation Execution → Inventories → Create inventory**, name it `Windows Clients`, select the organization and save.
2. Add the host: on the inventory's **Hosts** tab, select **Add host**, enter the FQDN as the name and save.
3. Set the WinRM connection variables in the host's **Variables**:

```yaml
ansible_connection: winrm
ansible_port: 5986        # 5985 for plain HTTP WinRM
ansible_winrm_transport: ntlm
```

   As an alternative, create a group in the inventory, for example `windows`, set the variables above on the group and add each host to it; new hosts then need no variables of their own.

NTLM encrypts the payload itself, so the demo also works over plain HTTP on port 5985.

4. For the snapshot and rollback workflows, the host also needs `vcenter_instance_uuid` in **Variables** ([3.4](#34-vcenter)) — set it by hand (option A) or attach the same vCenter project-file source to this inventory (option B).

The **Windows · Update** job template then runs `update_packages_windows.yaml` against this inventory over WinRM. In the rollback workflow, **vCenter · Restore snapshot** waits on the WinRM port (5985) instead of SSH ([section 5](#5-job-templates-and-workflows)).

#### Machine credential

WinRM needs a user name and password, not an SSH key, and the WinRM service account is a different account than the RHEL SSH user, so Windows gets its own Machine credential: **Credentials → Create credential**, type **Machine**, name it `Windows Clients`, user name `svc-aap-win`, fill **Password**, leave the SSH key and privilege escalation fields empty. The playbook binds it to the Windows job templates (`windows_credential`); AAP injects it as `ansible_user` and `ansible_password`. The `RHEL Clients` credential of [3.3](#33-satellite-inventory) stays for SSH on the RHEL hosts: one Machine credential holds a single user name, and its **Password** field doubles as the SSH password, so sharing one credential across the two OSes only works when the same account serves both.

#### First connection

Launch **Windows · Ping** against the `Windows Clients` inventory with **Limit** set to one host. A 401 error means the credential or the NTLM configuration is wrong; a timeout on port 5986 means the listener or the firewall rule is missing; a certificate error means the CA is missing on the execution node ([3.2](#32-private-ca-trust)).

### 3.7 Red Hat Insights

The Insights jobs manage Red Hat Insights on the RHEL hosts of the `RHEL Clients` inventory. **Insights · Enable** installs and registers `insights-client`; **Insights · Report** reads the Advisor API on console.redhat.com and prints each host's recommendations with their risk. Both playbooks use only `ansible.builtin` modules, so the single EE needs no change.

#### Red Hat service account

The report job authenticates to the Insights API with a Red Hat service account; the hosts themselves need no extra credentials for it.

1. In console.redhat.com, open the user menu and select **Service Accounts**, create `svc-aap-insights` and copy the client ID and client secret — the secret is shown only once.
2. Create the credential type the credential is based on: **Automation Execution → Infrastructure → Credential Types → Create credential type**, name `Red Hat Service Account`, input configuration:

```json
{
  "fields": [
    {"id": "client_id", "type": "string", "label": "Client ID"},
    {"id": "client_secret", "type": "string", "label": "Client Secret", "secret": true}
  ],
  "required": ["client_id", "client_secret"]
}
```

   and injector configuration:

```json
{
  "env": {
    "RH_CLIENT_ID": "{{ client_id }}",
    "RH_CLIENT_SECRET": "{{ client_secret }}"
  }
}
```

3. **Credentials → Create credential**, type **Red Hat Service Account**, name `Red Hat Service Account`, fill the client ID and client secret.

#### Hosts

`insights-client` comes from the repositories the hosts already receive through Satellite; no extra repository is needed. The host talks to cloud.redhat.com and cert.console.redhat.com directly on TCP 443 ([2.1](#21-network)); if the hosts have no direct internet access, let Satellite proxy the Insights traffic or use its Insights connector — see the internal project notes.

#### Jobs

| Job template | Playbook | Result |
| --- | --- | --- |
| Insights · Enable | `playbooks/insights_enable.yaml` | Installs `insights-client`, registers the host (`insights-client --register`, includes the first upload) and enables the daily upload timer. Prints the registration status. Idempotent. |
| Insights · Report | `playbooks/insights_report.yaml` | Runs on the execution node and never connects to the hosts: queries the Advisor API for every host in the **Limit** and prints the top recommendations sorted by risk (4 = critical, 1 = low). Hosts that Insights does not know are reported as unregistered. |

The report matches the Satellite FQDN of each inventory host against the Insights `hostname`. If a host shows as unregistered although **Insights · Enable** ran, compare the host name in console.redhat.com (Advisor → Systems) with the Satellite FQDN.

Applying remediations is the follow-up use case: recommendations that ship an Ansible remediation playbook can be run from AAP with the certified `redhat.insights` collection (`insights_remediation`), which requires adding the collection to the EE and a rebuild ([3.1](#31-execution-environment)). Until then, generate the remediation playbook in console.redhat.com (Advisor, select the recommendations, **Remediate**) and run it by hand against the `RHEL Clients` inventory.

## 4. Configure AAP from playbooks

`setup/configure_templates.yaml` creates every job template and workflow of [section 5](#5-job-templates-and-workflows) in the AAP controller, so the platform setup is code instead of manual clicking. It runs locally (`hosts: localhost`, `connection: local`) and talks to the controller API with the `ansible.controller` collection.

1. Install the collection: `ansible-galaxy collection install ansible.controller`.
2. Create an API token in the AAP UI: log in, open the user menu in the top-right corner and select **User Details**, open the **API tokens** tab, create a token with scope **Write**, and copy it — it is shown only once.
3. Authenticate. Either export environment variables:

```bash
export CONTROLLER_HOST=https://<gateway-fqdn>
read -rs CONTROLLER_OAUTH_TOKEN; export CONTROLLER_OAUTH_TOKEN
```

   or pass extra vars: `-e controller_hostname=<gateway-fqdn> -e controller_oauthtoken=<token>`.

   **Use the platform gateway URL** — the same FQDN you use for the AAP web UI, not a controller node address. Since AAP 2.5 the controller API is served through the platform gateway at `/api/controller/v2/`, and that is the path the `ansible.controller` collection requests by default; pointing the tool at the controller directly fails. A quick check before running the playbook:

```bash
curl -sk -H "Authorization: Bearer $CONTROLLER_OAUTH_TOKEN" \
  https://<gateway-fqdn>/api/controller/v2/ping/
```

   A JSON answer with `ha: true` or similar confirms URL and token; an HTML page or a redirect means the URL is not the gateway.
4. Run from the repository root:

```bash
ansible-playbook setup/configure_templates.yaml
```

The playbook is idempotent: re-running it realigns the AAP objects with this repository. Resource names are overridable variables with the defaults used throughout this document: organization `Default`, project `PoC`, inventories `RHEL Clients` (from Satellite), `Windows Clients` and `Infrastructure`, execution environment `ee-sat-vmware-win`, credentials `RHEL Clients` and `Windows Clients` (both type Machine), `vCenter Service Account` (type VMware vCenter) and `Red Hat Service Account` (credential type from [3.7](#37-red-hat-insights)), and approval nodes with a 3600 second timeout. The playbook refers to the credentials, inventories, project and EE by name, so create them as in [section 3](#3-one-time-aap-setup) before the first run.

## 5. Job templates and workflows

Every job template uses the project and the `ee-sat-vmware-win` execution environment. All host maintenance playbooks target `hosts: all`; the RHEL ones escalate to root with sudo, the Windows ones run as the WinRM user, so set **Limit** at launch (enable **Ask limit on launch** on the template or workflow to prompt for it), for example to a Satellite host group.

### 5.1 Job templates

| Job template | Playbook | Inventory | Credentials | Notes, extra vars, survey |
| --- | --- | --- | --- | --- |
| Hosts · Ping | `playbooks/ping.yaml` | RHEL Clients | RHEL Clients | Tests SSH connectivity and confirms that tasks run as root. |
| Windows · Ping | `playbooks/ping_windows.yaml` | Windows Clients | Windows Clients | Tests WinRM connectivity and confirms that the WinRM user has administrative rights. |
| httpd · Check | `playbooks/check_httpd.yaml` | RHEL Clients | RHEL Clients | Asserts that httpd is installed, running and enabled, and expects HTTP 200 on the endpoint. Variables: `httpd_service`, `web_scheme`, `web_port`, `web_path`, `web_expected_status`, `web_timeout`. |
| httpd · Stop | `playbooks/httpd_service.yaml` | RHEL Clients | RHEL Clients | Extra var `httpd_state: stopped`. Standalone; no workflow uses it. |
| httpd · Start | `playbooks/httpd_service.yaml` | RHEL Clients | RHEL Clients | Extra var `httpd_state: started`. Standalone; no workflow uses it. |
| Packages · Update | `playbooks/update_packages.yaml` | RHEL Clients | RHEL Clients | Installs missing packages and updates installed ones; `ALL` upgrades every installed package. Reboots the host when `dnf needs-restarting -r` requires it (`update_reboot`, default `true`). Batching with `update_serial` (see [5.6](#56-parallel-or-sequential-execution)). Prompts for extra variables: `packages` (list, or names separated by spaces, for example `openssl tmux` or `ALL`), `update_serial`. |
| Windows · Update | `playbooks/update_packages_windows.yaml` | Windows Clients | Windows Clients | Installs Windows updates over WinRM and reboots during the job when an update needs it. Batching with `update_serial` (see [5.6](#56-parallel-or-sequential-execution)). Prompts for extra variables: `win_update_categories` (comma-separated, default security and critical), `win_update_reboot`, `win_update_reboot_timeout`, `update_serial`, `win_update_log_path` (path on the host for the Windows Update log, default `C:\Windows\Temp\ansible-win-updates.log`). Verbosity can be raised at launch for module-level detail. |
| vCenter · Snapshot before update | `playbooks/snapshot_before_update.yaml` | RHEL Clients | vCenter Service Account | Takes the pre-update snapshot ([3.4](#34-vcenter)). Needs `vcenter_instance_uuid` per host. Extra vars: `snapshot_prefix` (default `pre-update`), `snapshot_quiesce` (default `false`). |
| vCenter · Restore snapshot | `playbooks/restore_snapshot.yaml` | RHEL Clients | vCenter Service Account | Power off, revert to the pre-update snapshot, power on, wait for the service port. Uses the workflow artifact `pre_update_snapshots`; launched alone, the newest `<snapshot_prefix>-*` snapshot. Extra vars: `snapshot_prefix`, `restore_ssh_timeout` (default 600), `restore_wait_port` (default 22), `restore_wait_regex` (default `OpenSSH`; empty for a port-only check). |
| ESXi · Report | `playbooks/esxi_info.yaml` | Infrastructure | vCenter Service Account | Report only, no changes. |
| ESXi · Baseline check | `playbooks/esxi_baseline.yaml` | Infrastructure | vCenter Service Account | Job type **Check**: reports drift, changes nothing. |
| ESXi · Baseline apply | `playbooks/esxi_baseline.yaml` | Infrastructure | vCenter Service Account | Enforces `ntpd` on and `TSM-SSH` off. |
| Insights · Enable | `playbooks/insights_enable.yaml` | RHEL Clients | RHEL Clients | Installs `insights-client`, registers the host (`insights-client --register` with the first upload) and enables the daily upload timer. Idempotent. |
| Insights · Report | `playbooks/insights_report.yaml` | RHEL Clients | Red Hat Service Account | Runs on the execution node and never connects to the hosts: queries the Advisor API for each host in the **Limit** and prints the top recommendations sorted by risk (4 = critical). |

### 5.2 Workflow: Linux · Update web server

```mermaid
flowchart LR
  S((Start)) --> A[httpd · Check]
  A -->|success| B[Packages · Update]
  B -->|success| C[httpd · Check]
  C -->|success| D((Done))
```

| Node | Template | Notes |
| --- | --- | --- |
| 1 | httpd · Check | Stops the workflow before any change if httpd is already unhealthy. |
| 2 | Packages · Update | Set `packages` (for example `ALL`) as extra data on the node. Reboots the host when the update requires it. |
| 3 | httpd · Check | Confirms the service and the HTTP endpoint after the update. |

### 5.3 Workflow: Linux · Update w/ rollback

```mermaid
flowchart LR
  S((Start)) --> A[httpd · Check]
  A -->|success| B[vCenter · Snapshot before update]
  B -->|success| C[Packages · Update]
  C -->|success| D[httpd · Check]
  D -->|success| P{{Approval}}
  P -->|approved| F((Done))
  P -->|denied or timed out| R[vCenter · Restore snapshot]
  R -->|success| E[httpd · Check]
```

| Node | Template | Notes |
| --- | --- | --- |
| 1 | httpd · Check | Stops the workflow before any change if httpd is already unhealthy. |
| 2 | vCenter · Snapshot before update | Publishes each host's snapshot ID as the workflow artifact `pre_update_snapshots`. |
| 3 | Packages · Update | Set `packages` as extra data on the node. |
| 4 | httpd · Check | Confirms the service and the HTTP endpoint after the update. |
| 5 | Approval | An operator checks the application and approves or denies. Timeout 3600 s; a timeout counts as a denial and follows the failure path. |
| 6 | vCenter · Restore snapshot | On the approval's failure path. Powers each VM off, reverts it to the snapshot from node 2, powers on and waits for SSH. |
| 7 | httpd · Check | Confirms httpd works after the rollback. httpd is enabled, so it starts when the VM powers on. |

If the update (node 3) or the post-check (node 4) fails, the workflow stops before the approval, with the snapshot in place; recover by hand with **vCenter · Restore snapshot** or **httpd · Start**. Snapshots are kept after approval and after a restore; delete them in vCenter once the change is accepted.

### 5.4 Workflow: Windows · Update w/ rollback

```mermaid
flowchart LR
  S((Start)) --> B[vCenter · Snapshot before update]
  B -->|success| C[Windows · Update]
  C -->|success| P{{Approval}}
  P -->|approved| F((Done))
  P -->|denied or timed out| R[vCenter · Restore snapshot]
  R -->|success| F
```

| Node | Template | Notes |
| --- | --- | --- |
| 1 | vCenter · Snapshot before update | Publishes each host's snapshot ID as the workflow artifact `pre_update_snapshots`. |
| 2 | Windows · Update | Installs the updates; reboots the host during the job when an update needs it. Pass `win_update_categories` as extra data on the node to narrow the categories. |
| 3 | Approval | Timeout 3600 s; a timeout counts as a denial and follows the failure path. |
| 4 | vCenter · Restore snapshot | On the approval's failure path. Node extra data: `restore_wait_port: 5985` and `restore_wait_regex: ''`, so the wait checks the WinRM port instead of the SSH banner; the restore succeeds only when the hosts answer on that port. |

The workflow runs against the `Windows Clients` inventory ([3.6](#36-windows-hosts)): the snapshot and restore nodes take their hosts from it, so set **Limit** at launch to the hosts in scope.

### 5.5 Workflow: ESXi · Baseline

```mermaid
flowchart LR
  R1[ESXi · Report] --> A[ESXi · Baseline apply]
  A --> R2[ESXi · Report]
```

| Node | Template | Notes |
| --- | --- | --- |
| 1 | ESXi · Report | Before state. |
| 2 | ESXi · Baseline apply | Enforces `ntpd` on and `TSM-SSH` off. |
| 3 | ESXi · Report | After state, visible in the job output. |

### 5.6 Parallel or sequential execution

Every host maintenance playbook targets `hosts: all`, so the **Limit** decides which hosts run. How those hosts execute against each other:

- **Parallel (default).** All targeted hosts run in the same batch, as concurrently as the forks allow. The degree of parallelism is the job template's (or workflow's) **Forks** setting — AAP's default is 5, so with more than 5 targeted hosts, 5 run at a time. Raise **Forks** on the job template for more parallelism; it cannot exceed the **Maximum forks** in **Settings → Job**.
- **Sequential — one server at a time.** Launch the job (or the workflow) with the extra variable `update_serial: 1`. The **Packages · Update** and **Windows · Update** playbooks batch their hosts with it: each host finishes its whole run — update, reboot if needed, reconnection — before the next host starts. A failed host stops the remaining hosts, which is usually what you want for a careful rollout. `update_serial: 5` would process the targets in batches of 5.
- **Per-host launches.** Without `update_serial`, launching the job once per host with a different **Limit** gives the same effect by hand, with a human decision between hosts — useful for the rollback workflows, where you may want to approve each server separately.

`update_serial` is a play-level batch setting; it applies to a job template launched on its own and to every job node of a workflow that receives it as a workflow variable.

## 6. Troubleshooting

| Symptom | Check |
| --- | --- |
| `CERTIFICATE_VERIFY_FAILED` towards Satellite, vCenter or Git | The execution node's trust store is missing the CA. See [Private CA trust](#32-private-ca-trust). |
| `couldn't resolve module/action 'vmware.vmware.vm_info'` (or another `vmware.vmware` module) | The job runs in an EE without the collection. Select `ee-sat-vmware-win`. |
| vCenter job fails with `NoPermission` | The failing object in vCenter **Recent Tasks**; the service account's privileges ([3.4](#34-vcenter)). |
| `... has no vcenter_instance_uuid` | The host has no VM information. See [Link vCenter VMs to inventory hosts](#link-vcenter-vms-to-inventory-hosts). |
| Satellite sync returns too few or no hosts | The service account's organization and location scope, or a `host_filters` value that is too narrow. |
| `ESXi · Baseline check` and `ESXi · Baseline apply` disagree after a run | Something else changed the service between the two jobs (manual change, DRS, another automation). Re-run **ESXi · Baseline check**. |
| `Check whether the host must restart` fails during a package update | `dnf needs-restarting` did not answer cleanly: dnf-plugins-core is missing (it is standard on RHEL 9 and 10) or a repository error stopped dnf. The job output shows dnf's message. |
| `Insights · Report` prints a host as not registered in Insights | The Insights hostname differs from the Satellite FQDN, or **Insights · Enable** has not run. Compare the names in console.redhat.com ([3.7](#37-red-hat-insights)). |
| `Insights · Report` fails with HTTP 401 or 403 | The `Red Hat Service Account` credential: client ID or secret is wrong, or the service account lacks the Insights role ([3.7](#37-red-hat-insights)). |
| `Windows · Update` fails while searching for updates (Windows Update Agent error, for example HRESULT `0x80072EE2` or `0x8024402C`) | The host cannot reach its update source: check the WSUS or proxy configuration in Group Policy, `netsh winhttp show proxy` and the `wuauserv` service on the host; the decoded Windows Update log (`Get-WindowsUpdateLog`) has the detail. |

More symptom tables: internal project notes, kept next to this repository.

References: [cloud-init VMware datasource](https://cloudinit.readthedocs.io/en/latest/reference/datasources/vmware.html) · [cloud-init network config v2](https://cloudinit.readthedocs.io/en/latest/reference/network-config-format-v2.html) · [vmware.vmware collection](https://github.com/ansible-collections/vmware.vmware) · [deploy_folder_template](https://docs.ansible.com/projects/ansible/latest/collections/vmware/vmware/deploy_folder_template_module.html) · [vm_advanced_settings](https://docs.ansible.com/projects/ansible/latest/collections/vmware/vmware/vm_advanced_settings_module.html) · [vm_snapshot](https://docs.ansible.com/projects/ansible/latest/collections/vmware/vmware/vm_snapshot_module.html)
