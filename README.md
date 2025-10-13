# Cloud Computing — Quick Revision
*Author: Khondoker Ali Asgor Pavel — International Standard University*

---

## Session Outline
- Traditional IT Deployment Models
- Defining Cloud Computing (NIST)
- Cloud Characteristics
- Service Models: IaaS, PaaS, SaaS, XaaS
- Deployment Models: Public, Private, Community, Hybrid
- Advantages of Cloud Computing

---

## 1. Traditional IT Deployment Models

### On-Premises (CPE)
- All equipment is located and owned by the organization.
- Clear lines of responsibility; expensive CapEx; deployment takes time.
- Requires redundancy planning (power, cooling, backup).

### Colocation (Colo)
- Rent space in a data center; provider supplies power, cooling, and security.
- Customer owns hardware and is responsible for equipment maintenance.
- Costs: CapEx for equipment + OpEx for colo fees.

---

## 2. Server Virtualization
Virtualization allows multiple virtual machines to run on one physical server, increasing utilization and enabling resource pooling.

### Hypervisor Types
- **Type 1 (Bare-metal):** VMware ESXi, Hyper-V, KVM, XenServer.
- **Type 2:** VirtualBox, VMware Workstation, QEMU.

---

## 3. Defining Cloud Computing (NIST)
> "Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction."

---

## 4. Essential Characteristics of Cloud Computing (NIST)
1. **On-Demand Self-Service** — Users provision resources without human provider interaction.
2. **Broad Network Access** — Accessible from many device types via standard mechanisms.
3. **Resource Pooling** — Multi-tenant model; resources dynamically assigned.
4. **Rapid Elasticity** — Scale resources up/down quickly to meet demand.
5. **Measured Service** — Metering of resource usage for transparency and billing.

---

## 5. Cloud Service Models

### IaaS — Infrastructure as a Service
Provides virtualized compute, storage, and networking. Users control OS, applications, and data; provider manages physical infrastructure.

#### IaaS Flavours
- VMs on shared physical servers (cheapest, fastest to provision)
- VMs on dedicated physical servers (private hardware for one customer)
- Dedicated bare-metal servers (no provider hypervisor; most control and cost)

---

*Good luck on your exam!*
