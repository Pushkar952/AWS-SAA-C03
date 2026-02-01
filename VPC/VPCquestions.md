## How to solve any networking question (repeatable template)

1. **Identify direction:** Ingress or Egress
2. **DNS involved?** (Route 53 public vs private hosted zone)
3. **Entry mechanism:** IGW / VPN / DX / Peering / TGW
4. **Subnet & routing:** Route table + **Longest Prefix Match**
5. **Security order:**

   * Ingress: **NACL → Route → SG**
   * Egress: **SG → Route → NACL**
6. **Destination type:** Internet vs AWS service vs other VPC/on-prem
7. **Observability:** Flow Logs / CloudWatch / Mirroring if asked

---

## Scenario 1 — Private subnet to S3 without Internet

**Question**
An EC2 instance in a **private subnet** must access **S3**. The company wants **no internet exposure** and to avoid NAT costs. What should you configure?

**Step-by-step**

1. Direction: **Egress**
2. DNS: not required for decision
3. Entry mechanism: not relevant (already in VPC)
4. Destination type: **AWS service (S3)**, no internet required
5. Correct construct: **Gateway VPC Endpoint** (S3/DynamoDB only)
6. Route table update: add S3 prefix route to the **gateway endpoint**
7. (Optional hardening) add **Endpoint Policy** to restrict buckets/actions

**Answer**
Create a **Gateway VPC Endpoint for S3** and associate it with the private subnet route table.

---

## Scenario 2 — Private subnet to “most AWS services” without Internet

**Question**
A private subnet app must call **SQS** and **Secrets Manager** without using NAT or the public internet. What should you use?

**Step-by-step**

1. Direction: **Egress**
2. Destination: AWS services other than S3/DynamoDB
3. Correct construct: **Interface VPC Endpoints**
4. Note: interface endpoints create **ENIs** in your subnets
5. Ensure security groups allow HTTPS to endpoint ENIs (if asked)

**Answer**
Create **Interface Endpoints** for SQS and Secrets Manager.

---

## Scenario 3 — Public website ingress to EC2 behind ALB

**Question**
Users on the internet must reach a web app on EC2. You need TLS and HA across AZs. What is the correct high-level setup?

**Step-by-step**

1. Direction: **Ingress**
2. DNS: Route 53 public zone → alias to **ALB**
3. Entry mechanism: Internet → **IGW**
4. Subnets: **ALB in public subnets**, EC2 in private or public depending design
   (best practice: EC2 in **private**, ALB public)
5. Security order (ingress):

   * NACL inbound should allow 80/443 (or ephemeral if strict)
   * Route table sends 0.0.0.0/0 to IGW for public subnet
   * SG inbound: ALB SG allows 443 from internet; EC2 SG allows from ALB SG

**Answer**
Route 53 → **Internet-facing ALB** in public subnets → EC2 in private subnets, secured by SG references.

---

## Scenario 4 — “SG allows but still no traffic” (NACL trap)

**Question**
An EC2 instance is not reachable. The Security Group allows inbound 443 from 0.0.0.0/0. What is the most likely VPC cause?

**Step-by-step**

1. Direction: **Ingress**
2. Security order: **NACL first**, then route table, then SG
3. If SG is open but traffic fails, likely:

   * NACL inbound denies 443 or ephemeral return ports
   * Route table missing IGW route for public subnet (if internet ingress)

**Answer**
A **Network ACL** rule (or missing return ephemeral ports) is blocking traffic (or route table/IGW missing). In exam-style, **NACL** is the common catch.

---

## Scenario 5 — Longest Prefix Match overrides your “default” route

**Question**
A subnet route table has:

* `10.0.0.0/8 → Transit Gateway`
* `10.1.0.0/16 → VPC Peering`
* `0.0.0.0/0 → NAT`
  Traffic to `10.1.2.50` goes where?

**Step-by-step**

1. Direction: **Egress**
2. Route table lookup: multiple matches:

   * `10.0.0.0/8` matches
   * `10.1.0.0/16` matches (more specific)
   * `0.0.0.0/0` matches (least specific)
3. Longest prefix wins: `/16` over `/8` over `/0`

**Answer**
Traffic goes to **VPC Peering (10.1.0.0/16)** due to **Longest Prefix Match**.

---

## Scenario 6 — “Peering isn’t transitive” (classic)

**Question**
VPC-A is peered to VPC-B, and VPC-B is peered to VPC-C. Instances in A cannot reach C. What should you do?

**Step-by-step**

1. Concept: VPC peering has **no transitive routing**
2. A→C through B won’t work, regardless of routes
3. Fix options:

   * Create **direct peering** A↔C (small scale)
   * Use **Transit Gateway** for hub-and-spoke (scale)

**Answer**
VPC peering is non-transitive. Use **Transit Gateway** (or add direct A↔C peering if few VPCs).

---

## Scenario 7 — Cross-account private service exposure (PrivateLink)

**Question**
A provider account hosts a service behind an NLB. A consumer account wants to access it privately without peering, and without overlapping CIDR concerns. What should be used?

**Step-by-step**

1. Requirement: cross-account, private, no peering
2. Correct construct: **PrivateLink**
3. Provider: create **Endpoint Service** (backed by NLB)
4. Consumer: create **Interface Endpoint** to that service
5. Optionally use endpoint policies and SG restrictions

**Answer**
Use **AWS PrivateLink** (NLB endpoint service + consumer interface endpoint).

---

## Scenario 8 — Cross-region connectivity decision

**Question**
You have workloads in two regions that must communicate privately. You expect growth to many VPCs in each region and centralized routing. What’s best?

**Step-by-step**

1. Cross-region, multi-VPC, scalable hub needed
2. Choose **Transit Gateway** in each region + **TGW peering**
3. Avoid explosion of peerings as VPC count grows

**Answer**
Use **Transit Gateway peering across regions**.

---

## Scenario 9 — On-prem to VPC, quick secure setup

**Question**
A company needs connectivity from on-prem to AWS quickly using encrypted tunnels over the internet. What should you use?

**Step-by-step**

1. Source: **On-prem**
2. Connectivity: “encrypted over internet” + “quick”
3. Use **Site-to-Site VPN**
4. Attach to **VGW** for single VPC or **TGW** for many VPCs

**Answer**
**Site-to-Site VPN** (VGW/TGW depending on scale).

---

## Scenario 10 — On-prem to VPC, consistent low latency + high throughput

**Question**
A trading platform needs stable, low-latency connectivity from on-prem to AWS and can pay for dedicated connectivity. What should you use?

**Step-by-step**

1. Source: **On-prem**
2. Requirement: consistent performance, high throughput
3. Use **Direct Connect**
4. If encryption required, add **VPN over DX** or MACsec (not always in SAA)

**Answer**
**AWS Direct Connect** (often with VPN for encryption/failover).

---

## Scenario 11 — Hybrid DNS: how Route 53 “chooses the VPC”

**Question**
On-prem clients query `db.corp.internal` and must resolve to a **private IP** in a VPC. How is this typically done?

**Step-by-step**

1. DNS is the first decision
2. Use a **Private Hosted Zone** for `corp.internal`
3. Associate the private hosted zone with the target **VPC(s)**
4. On-prem DNS uses **conditional forwarding** to **Route 53 Resolver inbound endpoint**
5. Resolver answers from that private hosted zone, returning **private IPs** in that VPC

**Answer**
Use **Route 53 Private Hosted Zone + Route 53 Resolver inbound endpoint + on-prem conditional forwarding**, and associate the zone to the intended VPC(s).

---

## Scenario 12 — Outbound internet from private subnets, HA across AZs

**Question**
Instances in private subnets in two AZs need outbound internet access. What architecture avoids single-AZ dependency?

**Step-by-step**

1. Direction: **Egress**
2. Private subnet → internet requires **NAT**
3. NAT Gateway is **AZ-scoped**
4. Best practice: **one NAT Gateway per AZ**
5. Each private subnet routes 0.0.0.0/0 to NAT in the **same AZ**

**Answer**
Deploy **NAT Gateway per AZ** and route private subnets to the NAT in their own AZ.

---

## Scenario 13 — “I need to see why traffic is failing”

**Question**
Traffic intermittently fails between subnets. You need to identify whether packets are being accepted or rejected at the VPC level. What do you enable?

**Step-by-step**

1. Requirement: accept/reject visibility
2. Use **VPC Flow Logs**
3. Publish to CloudWatch Logs or S3, query with Athena if needed
4. If they ask for deep packet payload, that’s **Traffic Mirroring** (different)

**Answer**
Enable **VPC Flow Logs**.

---

## Scenario 14 — Mixed private routes: endpoint vs NAT vs peering (the big combo)

**Question**
A private subnet has these needs:

* Access S3 privately
* Access an external API on the internet
* Access another VPC privately
  What components do you configure?

**Step-by-step**

1. Destination types:

   * S3 → **Gateway Endpoint**
   * Internet API → **NAT Gateway**
   * Another VPC → **Peering** or **TGW**
2. Route table needs:

   * S3 prefix → Gateway endpoint
   * Other VPC CIDR → peering/TGW
   * 0.0.0.0/0 → NAT
3. Longest prefix ensures private CIDRs don’t leak to NAT

**Answer**
Configure **S3 Gateway Endpoint + NAT Gateway + Peering/TGW**, with correct route table entries.

---
