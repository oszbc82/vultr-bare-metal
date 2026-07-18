# Vultr Bare Metal Server Complete Guide: How to Deploy Single-Tenant Dedicated Servers? Which Plan Fits AI Workloads vs CPU Compute? Pricing, Promo Codes & Setup Tutorial Explained

If you've been poking around hosting options for anything heavier than a WordPress blog, you've probably hit the same wall everyone does. Shared VPS feels cheap until a noisy neighbor tanks your latency right when a customer is checking out. Dedicated servers in colo give you the muscle, but the lead time and contract lock you in for months. That middle ground — raw hardware you control, billed by the hour, deployed in minutes — is exactly the gap **Vultr bare metal server** slots into, and it's worth understanding before you swipe the company card.

I've spent the last few weeks pulling apart Vultr's bare metal lineup, comparing it against AWS, Hetzner, OVHcloud, and the usual suspects, and reading through the layers of Reddit threads, Trustpilot reviews, and official docs. This is what I found — told plainly, with the prices, the configs, the gotchas, and the promo codes that actually still work.

## What a Vultr Bare Metal Server Actually Is (And Why That Matters)

A bare metal server is a physical machine — real CPU, real RAM, real NVMe drives — rented to one tenant. No hypervisor sitting between your operating system and the hardware. No virtualization layer stealing cycles. No other customer's container scheduler quietly chewing through the L3 cache next to yours.

Vultr calls their version **"Bare Metal Simplified™"** and markets it as "single-tenant dedicated servers" accelerated by AMD Instinct and NVIDIA GPUs, alongside Intel Xeon and AMD EPYC CPUs. The pitch is straightforward: cloud-style provisioning (API, Terraform, CLI, web console) married to dedicated hardware performance. You can deploy in seconds, pay hourly, and shut it down when the job's done.

Why does this matter in practice? Because the workloads that push people toward bare metal — large language model fine-tuning, in-memory analytics, real-time rendering, regulated databases — are exactly the workloads where a 5% virtualization tax or a sudden noisy-neighbor spike turns into a real, measurable cost. When you're training a model on an 8x H100 box, you're not in the mood to share.

## Where Vultr Bare Metal Wins, And Where It Doesn't

Before we get into plan-by-plan pricing, here's the honest landscape based on what competitors and users actually say.

**Strengths that come up repeatedly:**

- Hourly billing on real dedicated hardware — most providers force monthly commitments on bare metal, which kills the "spin it up for a 3-day benchmark, tear it down" workflow.
- 32 cloud regions including Johannesburg, Tel Aviv, Mumbai, and São Paulo — coverage that OVHcloud and Hetzner can't match outside Europe and North America.
- Developer-friendly surface: clean REST API, official Terraform provider (`vultr/vultr`), cloud-init support, and a Marketplace of one-click stacks.
- Free BYOIP and BGP announcement across all locations — a feature that, as one Reddit user put it, "is the only real differentiator left" for Vultr against the budget European hosts.
- DDoS mitigation on Layer 3/4 included, not a paid add-on.

**Where it gets uncomfortable:**

- GPU pricing is competitive but not the cheapest. Hetzner's H100 rentals sit lower on raw hourly cost; you trade that for fewer regions and a thinner ecosystem.
- Support is self-serve oriented. The Trustpilot reviews cluster around two camps — developers who love the speed and a vocal minority who hit billing or content-policy issues and felt the response was robotic.
- A 2024 controversy around Vultr's terms of service (since revised) left a mark in self-hosted communities; some users migrated to OVHcloud purely on principle.

Net: if you're a builder who wants fast, predictable, hourly-billed dedicated hardware across a genuinely global footprint, Vultr sits in a sweet spot. If you want a managed enterprise SLA with a TAM call, you're looking at the wrong product.

## The Workloads That Justify Going Bare Metal

Not every project needs dedicated silicon. Most don't. Here's where the math flips in favor of bare metal on Vultr:

1. **AI/ML training and inference** — Large model fine-tuning on multi-GPU boxes, batch inference for production traffic, RAG pipelines where retrieval latency is the whole game.
2. **Data analytics and in-memory databases** — ClickHouse, Redis-on-steroids, SAP HANA, large PostgreSQL workloads where you need the full memory channel, not a slice of it.
3. **High-performance computing** — CFD, Monte Carlo simulations, genomics, anything that pegs every core for hours.
4. **Rendering and media processing** — Blender farms, video transcoding pipelines, real-time streaming ingest.
5. **Regulated and compliance-bound workloads** — Single-tenant isolation matters when your auditor asks who else has access to the physical host running the ePHI database.
6. **Gaming infrastructure** — Game servers where tick rate consistency is non-negotiable; the noisy-neighbor problem is a literal player-experience bug here.

## Full Vultr Bare Metal Plan Lineup: GPU and CPU Configurations

This is the part most comparison articles skim. I won't. Below is the complete current lineup pulled from Vultr's official bare metal product page — every GPU configuration and every CPU configuration, with hourly and monthly pricing, RAM, storage, network, and a deploy link for each.

### GPU Bare Metal Plans

The GPU tier is built around AMD Instinct and NVIDIA datacenter-class accelerators. Pricing is presented per-GPU-per-hour, which is the convention Vultr uses for pre-paid contract terms — on-demand billing is also available, contact sales for that path.

| Plan | GPU | Storage | CPU | RAM | Network | Starting Price | Deploy |
|------|-----|---------|-----|-----|---------|----------------|--------|
| AMD Instinct MI300X | 8x MI300X | 2x 960GB NVMe + 8x 3.84TB NVMe | 2x AMD EPYC 9534 (128c/256t @ 2.45GHz) | 2 TB | 100 Gbps, 15 TB bandwidth | $1.841/GPU/hr |  [Deploy MI300X](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| NVIDIA GH200 | 1x GH200 Superchip 96GB | 1x 960GB + 1x 3.84TB NVMe | NVIDIA Grace CPU (72 cores) | 480 GB | 25 Gbps, 15 TB bandwidth | $2.990/GPU/hr |  [Deploy GH200](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| NVIDIA HGX H100 | 8x H100 80GB SXM | 2x 480GB + 8x 3.84TB NVMe | 2x Intel Platinum 8480+ (112c/224t @ 2.0GHz) | 2 TB | 25 Gbps, 15 TB bandwidth | $2.300/GPU/hr |  [Deploy HGX H100](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| NVIDIA L40S | 8x L40S 48GB | 2x 480GB SSD + 4x 3.84TB NVMe | 2x Intel Gold 6448H (64c/128t @ 2.4GHz) | 2 TB | 25 Gbps, 15 TB bandwidth | $0.848/GPU/hr |  [Deploy L40S](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| NVIDIA HGX A100 | 8x A100 80GB SXM | 2x 960GB + 8x 3.84TB NVMe | 2x Intel Platinum 8480+ (112c/224t @ 2.0GHz) | 2 TB | 25 Gbps, 15 TB bandwidth | $1.490/GPU/hr |  [Deploy HGX A100](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| NVIDIA A100 PCIe | 4x A100 80GB PCIe | 2x 480GB SSD + 6x 1.6TB NVMe | 2x Intel Gold 6248R (48c/96t @ 2.8GHz) | 512 GB | 25 Gbps, 15 TB bandwidth | $1.290/GPU/hr |  [Deploy A100 PCIe](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |

The MI300X is the standout for memory-heavy GenAI workloads — 192GB of HBM3 per GPU gives it a real edge over the H100 on the largest models. The L40S is the budget play for inference and visual computing; it's roughly a third the per-GPU hourly cost of the H100, which makes it the default choice when you're serving rather than training.

### CPU Bare Metal Plans

The CPU lineup runs from a $120/month entry-level Intel box all the way up to dual-socket AMD EPYC servers with 2 TB of RAM. Pricing here is straight hourly and monthly — no per-GPU math required.

| Plan | Storage | CPU | RAM | Network | Hourly | Monthly | Deploy |
|------|---------|-----|-----|---------|--------|---------|--------|
| Intel E3-1270 | 2x 240GB SSD | 4c/8t @ 3.8GHz | 32 GB | 10 Gbps, 5 TB | $0.179/hr | $120/mo |  [Deploy E3-1270](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| Intel E-2286G | 2x 960GB SSD | 6c/12t @ 4GHz | 32 GB | 10 Gbps, 10 TB | $0.275/hr | $185/mo |  [Deploy E-2286G](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| Intel E-2288G | 2x 1.92TB NVMe | 8c/16t @ 3.7GHz | 128 GB | 10 Gbps, 10 TB | $0.521/hr | $350/mo |  [Deploy E-2288G](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| Intel E-2388G | 2x 1.92TB NVMe | 8c/16t @ 3.2GHz | 128 GB | 10 Gbps, 10 TB | $0.521/hr | $350/mo |  [Deploy E-2388G](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| AMD EPYC 7443P | 2x 480GB SSD + 2x 1.92TB NVMe | 24c/48t @ 2.85GHz | 256 GB | 25 Gbps, 10 TB | $1.079/hr | $725/mo |  [Deploy EPYC 7443P](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| AMD EPYC 9254 | 2x 480GB SSD + 2x 1.92TB NVMe | 24c/48t @ 2.9GHz | 384 GB | 25 Gbps, 10 TB | $1.228/hr | $825/mo |  [Deploy EPYC 9254](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| AMD EPYC 9354P | 2x 480GB SSD + 4x 6.4TB NVMe | 64c/128t @ 3.25GHz | 768 GB | 25 Gbps, 10 TB | $2.158/hr | $1,450/mo |  [Deploy EPYC 9354P](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| 2x AMD EPYC 9354 | 1x 480GB + 16x 6.4TB NVMe | 32c/64t @ 3.2GHz (per socket) | 1536 GB | 25 Gbps, 10 TB | $4.353/hr | $2,925/mo |  [Deploy Dual EPYC 9354](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |
| 2x AMD EPYC 7713 | 2x 480GB SSD + 10x 6.4TB NVMe | 128c/256t @ 2GHz | 2048 GB | 25 Gbps, 25 TB | $8.185/hr | $5,500/mo |  [Deploy Dual EPYC 7713](https://www.vultr.com/products/bare-metal/?ref=9738262-9J) |

The $185/month Intel E-2286G is the sweet spot for a small team that wants dedicated hardware for a database or staging environment without committing to a colo contract. The dual EPYC 7713 with 2 TB of RAM and 25 TB of bandwidth is the kind of box you bring in for a SAP migration or a serious in-memory analytics rollout — and the fact that you can rent it by the hour is the part that still surprises people coming from traditional dedicated hosting.

You can browse the full lineup and deploy any of these directly here: 👉 [Explore Vultr Bare Metal Plans](https://www.vultr.com/products/bare-metal/?ref=9738262-9J)

## Vultr Bare Metal vs Cloud Compute: When To Pick Which

This is the question that comes up most often in the webhosting subreddits, and the answer is more boring than people want: it depends on consistency, not peak throughput.

| Dimension | Cloud Compute (VPS) | Bare Metal |
|-----------|---------------------|------------|
| Hardware | Shared vCPUs on a hypervisor | Dedicated physical CPU, RAM, storage |
| Noisy neighbors | Possible | None |
| Provisioning | Seconds | Minutes (still fast) |
| Billing | Hourly, capped monthly | Hourly, capped monthly |
| Best for | Web apps, dev/test, small DBs, low-traffic sites | AI/ML, analytics, regulated workloads, HPC |
| Cost ceiling | ~$3,840/mo for 96 vCPU | $5,500/mo for dual EPYC; higher for GPUs |
| Hypervisor overhead | Yes (~3-5% typically) | None |
| BYOIP / BGP | Available | Available |

A common benchmark observation from the community: a high-frequency Vultr VPS at the 32-core tier can match a mid-tier bare metal box on synthetic CPU tests, but it loses on sustained workloads and on anything memory-bandwidth sensitive, because you're sharing the memory controller. If your workload runs hot for hours at a stretch, bare metal pays for itself in consistency alone.

## How To Deploy a Vultr Bare Metal Server

The deployment flow is genuinely simple, which is one of the real differentiators versus Equinix Metal (which is shutting down, by the way — a great reason to be reading this now) or AWS bare metal EC2.

**Step 1: Sign up and verify.** Create an account at 👉 [vultr.com](https://www.vultr.com/?ref=9738262-9J). Add a payment method and complete the standard verification. New accounts get promotional credit — more on that below.

**Step 2: Pick your plan.** In the control panel, navigate to **Products → Bare Metal**. Choose between GPU Compute and CPU Compute, then select the configuration that matches your workload. The interface shows live availability per region, which matters — the high-end GPU SKUs are not stocked in every data center.

**Step 3: Choose a region.** Vultr runs 32 regions including Amsterdam, São Paulo, Johannesburg, Mumbai, Seoul, and Tel Aviv. Pick the one closest to your users or your data sources. For AI training, latency to your data lake matters more than latency to your users.

**Step 4: Select OS or Marketplace app.** Vultr supports a long list of Linux distributions (Ubuntu, Debian, Rocky, AlmaLinux, FreeBSD) plus Windows Server. The Marketplace also has one-click stacks — Docker, Kubernetes, LAMP, GPU-ready CUDA images, TensorFlow stacks, and the like.

**Step 5: Configure networking and SSH keys.** Add your SSH public key, optionally attach a reserved IP, enable auto-backups, and set up a firewall. For GPU workloads, you'll usually want the 25 Gbps or 100 Gbps network enabled depending on whether you're doing distributed training.

**Step 6: Deploy.** Click deploy. Provisioning for CPU bare metal typically completes in a few minutes; GPU bare metal can take longer depending on inventory at your chosen region.

**Step 7: Automate (optional).** Use the [Vultr API](https://www.vultr.com/api/) or the official Terraform provider to manage instances as code. The `vultr_bare_metal_server` Terraform resource supports create, read, update, and delete operations, and cloud-init is supported for first-boot configuration.

Here's a minimal Terraform example to give you the shape of it:

hcl
terraform {
  required_providers {
    vultr = {
      source  = "vultr/vultr"
      version = "~> 2.29"
    }
  }
}

provider "vultr" {
  api_key = var.vultr_api_key
}

resource "vultr_bare_metal_server" "ml_box" {
  region            = "ewr"
  plan              = "vbm-4c-32gb"   # replace with the desired plan ID
  os_id             = 1742            # Ubuntu 22.04
  hostname          = "ml-training-01"
  label             = "ml-training-01"
  enable_ipv6       = true
  ssh_key_ids       = [vultr_ssh_key.main.id]
  user_data         = file("cloud-init.yaml")
}


Plan IDs map to the configurations listed above — the API docs enumerate them, and the control panel surfaces the same IDs when you inspect a deployed instance.

## Vultr Bare Metal Pricing vs The Competition

Pulling numbers from publicly listed pricing as of mid-2026:

| Provider | Entry Bare Metal | High-End Multi-GPU | Hourly Billing | Global Regions |
|----------|------------------|--------------------|----------------|----------------|
| Vultr | $120/mo (Intel E3-1270, 4c/32GB) | 8x H100 from $2.30/GPU/hr | Yes | 32 |
| Hetzner | ~€40/mo (AX41, Ryzen 5) | Pre-configured GPU dedicated, monthly only | Limited | ~6 (EU/US) |
| OVHcloud | ~$80/mo (Advance 1) | Custom GPU quotes | No (monthly) | ~40 |
| AWS EC2 bare metal | m5.metal from ~$3.91/hr | p5.48xlarge (8x H100) ~$98/hr | Yes | 30+ |
| Atlantic.Net | Custom quote | Custom quote | Mixed | ~6 |
| phoenixNAP | ~$0.14/hr entry | GPU available | Yes | ~15 |

The pattern is consistent: AWS gives you the deepest ecosystem at the highest price, Hetzner wins on raw €/compute if you can live with their footprint, OVHcloud is the enterprise European play, and **Vultr sits in the middle — slightly more expensive than Hetzner, dramatically cheaper than AWS, with global reach that the budget European hosts can't match**.

For teams running AI workloads, the practical comparison usually comes down to Vultr vs AWS p5 instances. A full 8x H100 box on Vultr's pre-paid terms works out meaningfully cheaper than the equivalent p5.48xlarge on-demand, and you get hourly flexibility that the hyperscaler's reserved-instance model doesn't match without a long commitment.

## Real User Reviews: What People Actually Say

Aggregating across Trustpilot, the r/Vultr and r/webhosting subreddits, and independent review sites, the patterns are clear:

**What people like:**

- *"Servers are fast and reliable. Got a small LAMP stack handling 1500 visitors a day with no issues for 2-3 months."* — typical Trustpilot feedback
- The hourly billing model gets repeated praise from teams running ephemeral workloads — pentesters, CI runners, ML experiment boxes.
- The API and Terraform provider are consistently described as clean and well-documented.
- Free BYOIP and BGP come up over and over as the feature that locked the decision.

**What people complain about:**

- A subset of users report frustration with billing disputes and account suspensions, particularly around content-policy enforcement. Vultr's AUP is on the stricter side, and the appeals process is not always fast.
- Support for non-paying or low-tier accounts is email-only and not always quick. Paying for higher tiers or enterprise contracts unlocks better channels.
- GPU inventory in some regions is tight — users report having to switch regions to get an H100 box during peak demand windows.

**The honest summary:** Vultr is beloved by builders who treat infrastructure as code and who value speed and flexibility over hand-holding. It frustrates people who expect managed-service responsiveness at self-serve prices. Know which camp you're in before you commit.

## Promo Codes and Free Credit (Currently Valid)

Vultr runs an active coupon program through their affiliate and referral network. As of the latest check, the following are listed on Vultr's official coupons page:

- **VULTRMATCH** — matched credit on signup
- **FLYTWOHUNDRED** — $200 free credit for eligible new accounts
- **250VULTRFLY** — additional credit offer
- Referral sign-ups typically grant $50–$100 credit to the new account, plus up to $300 in promo credit for qualifying first-time users

The cleanest path is to sign up through a referral link, which stacks the new-user credit with whatever promo code is currently being promoted. You can claim the current offers here:

👉 [Claim Vultr Promo Credit](https://www.vultr.com/?ref=9738262-9J)

A practical note: credit applies to all products including bare metal, so you can use the free balance to benchmark a $185/month E-2286G box for a few weeks of real workload before you commit. That's a much better evaluation strategy than reading another benchmark blog.

## Choosing the Right Plan: A Practical Decision Guide

Here's how I'd route the decision based on what you're actually doing:

**You're a solo dev or small team needing dedicated hosting for a database or API server:**
Go Intel E-2286G at $185/month. 6 cores, 32 GB RAM, 10 TB bandwidth. Solid baseline, hourly flexibility if you need to scale up to the E-2288G ($350/mo, 128 GB RAM) for a migration window.

**You're running a memory-heavy workload — large Redis, ClickHouse, or analytics:**
The AMD EPYC 9254 at $825/month (384 GB RAM) is the value pick. Step up to the EPYC 9354P ($1,450/mo, 768 GB) when you need the extra cores for parallel queries.

**You're doing serious in-memory work — SAP HANA, massive PostgreSQL:**
The 2x EPYC 9354 with 1.5 TB of RAM at $2,925/month is the target. The 2x EPYC 7713 with 2 TB of RAM at $5,500/month is the ceiling.

**You're training or fine-tuning large language models:**
Pick by VRAM budget. MI300X (192 GB HBM3 per GPU) wins on the largest model fits. HGX H100 is the safe default and the most documented. HGX A100 is the value play when you don't need FP8.

**You're serving inference at scale:**
NVIDIA L40S at $0.848/GPU/hr is the right starting point. Step up to A100 PCIe if you need SXM bandwidth for pipeline parallelism.

**You're a regulated industry needing single-tenant isolation:**
Any of the CPU bare metal plans satisfy the isolation requirement; pick by RAM and storage needs. The 32-region footprint also matters for data residency — you can keep EU data in Frankfurt or Warsaw, US data in New Jersey, APAC data in Tokyo or Seoul.

## Frequently Asked Questions

**Is Vultr bare metal really single-tenant?**
Yes. The entire physical machine is allocated to your account. No other customer has instances on that hardware.

**Can I run my own hypervisor on Vultr bare metal?**
Yes. Because there's no virtualization layer imposed, you can install VMware ESXi, Proxmox, KVM, or any other hypervisor on top. This is a common pattern for teams building private clouds on Vultr hardware.

**How does billing work?**
Bare metal is billed hourly with a monthly cap (typically 672 hours). You pay for the hours the server exists, whether it's powered on or not — destroying the server stops billing. GPU plans use per-GPU-per-hour pricing for pre-paid contract terms.

**What's the difference between Vultr Cloud Compute and Bare Metal?**
Cloud Compute runs on shared hardware with a hypervisor. Bare Metal gives you the entire physical machine with no virtualization layer. Bare Metal costs more per unit of compute but eliminates noisy-neighbor effects and hypervisor overhead.

**Does Vultr bare metal support IPv6?**
Yes, dual-stack IPv4 + IPv6 is supported on all plans. Reserved IPs are also available.

**Can I bring my own IP space?**
Yes — BGP announcement of your own IP space is supported across all Vultr regions at no extra charge.

**What compliance certifications does Vultr hold?**
Vultr maintains SOC 2 Type II, ISO 27001, and HIPAA compliance. Current attestations are on the Vultr Compliance page.

## The Bottom Line

The bare metal cloud category is genuinely useful, and within it, **Vultr's bare metal server lineup earns its place by combining hourly billing, a deep GPU catalog, genuinely global reach, and developer-grade automation tooling**. It is not the cheapest option on the market — Hetzner wins that title for CPU work — and it is not the most feature-complete — AWS wears that crown — but it lands in the practical middle where most engineering teams actually live.

If you're evaluating options right now, the cleanest move is to take the promo credit for a spin, deploy the plan that matches your real workload, and run your own benchmark against the alternative you're considering. Pricing pages and review blogs (this one included) can only take you so far. The numbers that matter are the ones your application produces on hardware your users will actually hit.

Get started here, claim the new-user credit, and pick a plan: 👉 [Deploy a Vultr Bare Metal Server](https://www.vultr.com/products/bare-metal/?ref=9738262-9J)
