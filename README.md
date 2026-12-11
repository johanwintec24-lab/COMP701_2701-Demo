# COMP701_2701-Demo
# Engineer's Journal Entry #[Entry Number]: [Brief Descriptive Title]

## 1. Document Control & Session Metadata
| Attribute | Details |
| :--- | :--- |
| **Date & Time** | [YYYY-MM-DD HH:MM UTC/NZST] |
| **Author / Student Name** | [Full Student Name] |
| **Student ID** | [Institutional ID Number] |
| **Course Code & Title** | COMP701 / NET701: Networking with NetDevOps & AIOps |
| **Assessment Component** | Assessment 1 - Milestone #[1 / 2 / 3 / 4] |
| **Target Enterprise Domain** | [Campus LAN / WAN Edge / Datacentre CLOS] |
| **Primary Platform(s)** | [Cisco Packet Tracer / ContainerLab / EVE-NG / AWS] |
| **Git Feature Branch** | [e.g., feature/campus-hsrp-setup] |
| **Git Commit Hash** | [e.g., 7a8b9c0d1e2f] |
| **GitHub Pull Request Link** | [e.g., Pull Request ID or Link] |
| **Collaborator / PM Reviewer** | [Project Manager / Tutor Name] |

---

## 2. Investigative Objective & Problem Statement
* **Technical Focus**: [Define the specific protocol, service, or automation workflow being constructed, e.g., "Implementing HSRP gateway redundancy across DSW1 and DSW2 in the Campus LAN."]
* **Context & Scope**: [Describe the enterprise requirement, e.g., "Ensuring high availability for VLAN 10 (STUDENTS) and VLAN 20 (STAFF) to eliminate single-point-of-failure default gateway outages."]
* **Key Deliverables Target**: [e.g., Packet Tracer topology file, Ansible playbook execution log, Grafana metric capture.]

---

## 3. Engineering Hypothesis & Expected Operational Behavior
* **Hypothesis Statement**: [State expected technical outcome prior to execution, e.g., "Configuring HSRP Group 10 on DSW1 with priority 110 and preemption will establish DSW1 as Active gateway, while DSW2 (priority 100) remains in Standby."]
* **Validation Criteria**:
  1. [Criterion 1: Verification command show standby brief on DSW1 displays Active role for Group 10.]
  2. [Criterion 2: Disabling DSW1 uplink triggers automatic failover to DSW2 within 3-10 seconds without continuous ICMP packet loss.]
  3. [Criterion 3: Re-enabling uplink causes DSW1 to preempt and reclaim the Active role.]

---

## 4. Step-by-Step Execution Log

### 4.1 Topology & Addressing Setup
* **Topology Reference**: [Path to topology file, e.g., topologies/campus_3tier.pkt or topologies/dc_clos.clab.yml]
* **Addressing Plan**: [Table or list detailing IP addresses, subnets, VLAN IDs, and interface assignments.]

### 4.2 Configuration Commands & Automation Snippets
```text
# Command Sequence: Switch / Router CLI or Terminal Commands
DSW1(config)# interface Vlan10
DSW1(config-if)# ip address 192.168.10.2 255.255.255.0
DSW1(config-if)# standby 10 ip 192.168.10.1
DSW1(config-if)# standby 10 priority 110
DSW1(config-if)# standby 10 preempt
