# hostman cloud: Pricing, Hidden Costs, Restrictions and Who Should Buy It

**hostman cloud is a strong fit for straightforward Linux servers, web apps, bots and private backend systems—especially if you value responsive support and hourly billing.** It is a poor choice for a personal VPN, a torrent box, an SMTP mail server that must work immediately, or anyone who expects unused hosting fees to be refundable.

The headline VPS price is **$7/month**, but that is not necessarily what leaves your account. Public IPv4 is optional and costs extra, automatic backups can be enabled by default in the creation wizard, and deleting a server does not automatically remove its IP address or stored backups.

I earn a commission if you buy through the links in this article, at no extra cost to you. I have included the billing traps and acceptable-use restrictions below because they matter far more to your renewal bill than a polished dashboard tour.

If you already know you want a Linux VPS, you can go straight to configuration and see the hourly and monthly total before creating anything:

👉 [Open Hostman Cloud and configure your server](https://hostman.com/r/bs014072)

## Hostman Cloud server plans and prices

Hostman’s official cloud-server page currently displays these six presets. You can also define region, vCPU, RAM and NVMe storage yourself. Documentation-based checks describe fixed configurations reaching **32 vCPU, 64 GB RAM and 1,280 GB NVMe**, so the six-row table should not be mistaken for the absolute upper limit of the product.

| Configuration | Hourly price | Listed monthly price | Key difference and who it suits | Buy |
| --- | ---: | ---: | --- | --- |
| 2 vCPU, 2 GB RAM, 60 GB NVMe | $0.00956 | $7.00 | Entry preset; small sites, bots and light internal tools | [Buy the 2 GB Cloud Server](https://hostman.com/r/bs014072) |
| 2 vCPU, 4 GB RAM, 80 GB NVMe | $0.01366 | $10.00 | Doubles RAM and adds 20 GB disk without adding CPU cores | [Buy the 4 GB Cloud Server](https://hostman.com/r/bs014072) |
| 4 vCPU, 8 GB RAM, 160 GB NVMe | $0.03005 | $22.00 | Doubles both compute and RAM over the 4 GB preset | [Buy the 8 GB Cloud Server](https://hostman.com/r/bs014072) |
| 8 vCPU, 16 GB RAM, 320 GB NVMe | $0.06557 | $48.00 | For heavier application workloads and more concurrent services | [Buy the 16 GB Cloud Server](https://hostman.com/r/bs014072) |
| 12 vCPU, 24 GB RAM, 480 GB NVMe | $0.10383 | $76.00 | Adds RAM and storage without doubling CPU again | [Buy the 12-vCPU Cloud Server](https://hostman.com/r/bs014072) |
| 16 vCPU, 32 GB RAM, 640 GB NVMe | $0.13934 | $102.00 | Largest preset shown on the official cloud-server page | [Buy the 16-vCPU Cloud Server](https://hostman.com/r/bs014072) |

Every preset includes **full root access, NVMe storage and a 200 Mbps connection**. Hostman places its servers in **Tier III data centers**. The product page’s marketing headline still mentions VPS hosting “from $5/month,” while the actual preset table starts at **$7/month**. Budget from the table and the price shown in the configurator, not from that banner.

One specification detail is easy to miss: the official preset table labels the CPUs as **3.3 GHz**, while documentation-based regional checks report **4 GHz CPUs in New York** and **3.3 GHz elsewhere**. Do not choose New York or another region assuming clock speeds are identical everywhere; check the configuration screen for the region you actually select.

## The real cost is plan price plus IP, backups and tax treatment

A cheap monthly plan becomes less cheap if you add paid items without noticing them.

### Public IPv4 is optional—and extra

You can untick the public IP during setup and keep the server on a private network. Private networking is free, while public IPv4 costs extra. That makes a public-IP-less server useful as an internal worker or database node, but it is not the right setup for a website that visitors must reach directly.

The important complication comes later: **a public IP can remain attached to your account after you delete the server, and it continues to be billed even when it is not attached.** To stop that charge, remove it separately under **Networks → Public IP → Remove IP address**.

Hostman does not publish a standalone IPv4 price on the pages reviewed here. The pricing interface has a **Public IP** switch enabled by default, and prices displayed with it enabled come out above the bare plan prices. Also, the configurator can convert prices into your local currency. Compare the complete order summary, rather than multiplying a headline dollar rate and assuming that is the checkout figure.

### Backups cost money by stored capacity

Paid automatic backups provide recurring restore points. Independent checks of Hostman’s documentation found automatic backups pre-ticked in the server wizard and storage priced at **$0.07 per GB**, without the source naming the billing period for that rate.

If 80 GB of backup storage is billed at that rate, the storage component is **80 × $0.07 = $5.60** for the applicable billing period. Because the period is not clearly stated there, verify the figure in your own order summary before leaving backups enabled.

You are charged for retaining backup copies, not merely for creating them. Deleting the server therefore does not clean up backup storage charges: delete the backups themselves as well.

Snapshots are the cheaper alternative for a short, specific rollback. Hostman describes them as free and recommends taking one before a risky change. Documentation-based checks describe a limit of **one snapshot per server**, disappearing after **seven days**. Treat a snapshot as a convenient pre-upgrade restore point, not as your long-term backup strategy.

### VAT is not clearly answered

HOSTMAN LTD is VAT-registered in Cyprus, but the reviewed pricing and documentation pages do not clearly state whether displayed prices include or exclude VAT. EU customers should check the first invoice instead of assuming the order-page number is the final tax-inclusive cost.

### The monthly figure is not a permission to forget about the balance

Billing is hourly, with charges deducted from a prepaid account balance. Hostman’s official page says you see hourly and monthly prices before server creation. It does not, on that page, promise a separate hard monthly spending cap.

A server that is switched off still holds resources, so **hourly billing continues**. Only deletion stops the server’s own meter—and then only after you deal with any remaining IP addresses and backups.

## How billing works, including automatic top-ups

You pay by credit or debit card or PayPal. Card payments go through Stripe. Hostman’s documentation does not list cryptocurrency or bank transfer as payment methods.

A default-looking checkbox deserves attention: when you make a card payment, **Link your card** is selected by default. Leaving it selected saves the card and enables automatic top-ups.

The documented automatic top-up behavior is unusual enough to be worth reading twice:

- Hostman attempts to charge the saved card seven days before the balance would run out.
- If your previous payment covered roughly a year, it charges that larger amount again; otherwise it uses a month’s amount.
- Successful charges and failed attempts trigger emails.
- Failed charges are retried every six hours.

If you only wanted to make one prepayment, remove the saved card under **Billing → Settings**. Do not rely on “I only paid once” as evidence that automatic top-ups are off.

When the balance reaches zero and billing fails, services are suspended. You then have **seven days** to top up, after which unpaid services and data are deleted permanently. Adding funds during that window resumes services automatically.

For bare-metal servers there is an additional creation rule: your balance must contain **one full month of the server’s price** before Hostman will provision it.

## Refunds, trials and what happens if you change your mind

Hostman’s Terms state that paid subscription fees are **non-refundable except where required by law**. The Terms also say that fees already paid remain non-refundable if Hostman terminates your account, with outstanding amounts becoming immediately due.

Hourly billing therefore reduces how much you can spend while testing, but it does **not** create a money-back guarantee. Once money has been consumed, you should not assume it will come back.

Recent documentation-based checks also report a **free trial for new accounts, available on request and without a card**. Since this is not presented as prominently as ordinary paid pricing on the public product pages, ask Hostman support before funding an account if trying before paying is important to you. Support is available around the clock.

Hostman can change subscription prices with reasonable prior notice, effective at the end of the current billing cycle. If you are running something business-critical, monitor billing notices rather than treating today’s listed price as permanent.

## Locations, performance and reliability: what you actually get

Cloud regions are:

- **Amsterdam, Netherlands**
- **Frankfurt, Germany**
- **New York, United States**
- **San Jose, United States**

That is useful European and US coverage, but it is not a global multi-continent footprint. If your users are primarily in Asia, Oceania or South America, another provider with a genuinely nearby region may give you better latency. Amsterdam and Frankfurt are the natural choices for EU workloads; for US users, compare New York and San Jose against where your customers and other services are located.

Every available region has data-center-level DDoS mitigation. Other published infrastructure points include:

- **99.98% annual SLA**, excluding scheduled maintenance
- **24/7 support**, with Hostman stating first replies in minutes by live chat and within **15 minutes by ticket**
- **ISO/IEC 27001:2022** certification, with the certificate and its scope available for vendor and security reviews

The SLA is an availability commitment, not a promise that every application will never go down. It excludes scheduled maintenance, and service credits normally have to be claimed rather than appearing automatically. Keep your own monitoring if downtime affects revenue.

Support is one of Hostman’s more convincing arguments. Official support promises are specific, and the company emphasizes staying with customers until an issue works rather than simply directing them to documentation. That does not guarantee that support will manage your application for you—you still have full root control and responsibility for what runs inside the VM.

## What creating a server is like

The documented setup flow has eight parts:

1. **Choose a region:** Amsterdam, Frankfurt, New York or San Jose.
2. **Choose an image:** an operating system, a Marketplace application, or your own custom Unix image.
3. **Choose a configuration:** a fixed plan or custom CPU, RAM and disk. You can create several identical servers together if the balance covers them.
4. **Configure networking:** decide on public IP, join or create a private network, and set a hostname.
5. **Configure backups:** review the Security section carefully instead of accepting its preselected state.
6. **Set authorization:** root password by default, with an SSH key option and the ability to disable password login.
7. **Add cloud-init:** scripts must begin with `#cloud-config` or `#!/bin/sh`.
8. **Finalize:** name the server, add a comment or project, and select Create.

Hostman documents **8 operating systems** and **80+ Marketplace applications**. Marketplace deployments include automatic SSL setup, which is useful for standard application stacks where you do not want to configure certificates manually. Windows does not appear among the documented images, and IPv6 is not covered in the reviewed server documentation. If either is mandatory, confirm with support before paying.

After installation, which Hostman’s documentation describes as taking a couple of minutes, you receive an email. The server dashboard shows the IP, root password and a ready SSH command. A browser console is available for situations where SSH itself is unreachable.

## Dashboard controls, upgrades and private networking

The control panel handles ordinary operations without opening support tickets.

You can resize CPU and RAM while keeping the server’s IP addresses and data. Resizing reboots the VM. **NVMe storage can only grow**, and the documentation says plans can be upgraded but not downgraded. Some FAQ-style answers have claimed downgrades are possible, so follow the stricter documentation rule: never provision a large disk assuming you can later shrink it.

Private networks are free, and firewall rules let you control inbound traffic. Combine private networking with carefully scoped public exposure: a web server may need a public IP, while a database or worker on the same private network often does not.

For recovery, you get paid automatic backups and free snapshots. For networking reliability, private connectivity does not replace an application-level redundancy design. A single VM remains a single point of failure.

## The restrictions that could make this the wrong VPS for you

This is the section many hosting reviews soften or omit. Hostman’s acceptable-use terms are stricter than those of providers that allow general-purpose proxy workloads.

Documentation-based checks identify bans on:

- VPN services and proxy servers
- Torrents
- Cryptocurrency mining
- Gambling
- Doorway pages, scanners and traffic bots

That means the advice common in cheap-VPS roundups—“just rent a small server and run your own VPN”—is **bad advice here**. Do not buy Hostman for that purpose and hope enforcement is relaxed.

New servers also block **ports 25, 465, 587 and 2525**, along with **3389, 389 and 53413**. Support can unblock ports through chat when the use is legitimate. If you intend to run mail infrastructure, ask before deployment and do not build your launch schedule around an instant unblock.

A bot for an ordinary application is not automatically a “traffic bot” under the restrictions, but the wording gives you reason to describe an automated or high-volume workload clearly to support. When your revenue depends on the workload, get written confirmation rather than interpreting the terms optimistically.

## Hostman beyond VPS: useful pieces, but check whether you need them

Hostman also sells managed services, which can make sense when you would rather not administer everything yourself:

| Service | Official starting price | What it is for |
| --- | ---: | --- |
| Bare Metal | $190/month | Dedicated physical servers for databases, virtualization and compute-heavy work |
| Managed Databases | $6/month | PostgreSQL, MySQL, Valkey, ClickHouse, OpenSearch, RabbitMQ or Kafka, with provisioning and maintenance handled by Hostman |
| Managed Kubernetes | $4/month | Clusters without managing the control plane, with node-group autoscaling and autohealing |
| Load Balancers | $6/month | Traffic distribution, health checks and removal of failed instances from rotation |
| S3 Object Storage | $1/month | Backups, media, logs and application assets through the standard S3 API |
| Backend Apps | $4/month | APIs, workers and scheduled jobs deployed from source code or Docker images, billed hourly |
| Frontend Apps | $0.55 per 100k requests | Static sites and frontend apps deployed from Git, with automatic build/deploy on push and custom domains with SSL |
| AI Agents | $0.48 per 1M tokens | Agents with models, knowledge bases, MCP servers and web search |

“From” prices do not include every resource your production setup might consume. A database’s compute and storage, Kubernetes worker nodes, load-balancer capacity and application requests can all affect the bill. Do not compare a $4 managed Kubernetes starting price directly with a complete self-managed VPS setup as though they were equivalent products.

Startups can apply for **up to $10,000 in Hostman Cloud credits**, with hands-on engineering help. Credits are a reason to apply, not a reason to build an architecture you otherwise would not use. Documentation-based checks report exclusions for bare metal, GPU and AI services and limited validity, so read the current credit terms before making a plan around them.

## Who should buy Hostman—and who should choose something else

**Hostman is a sensible buy when:**

- You want a Linux VPS with full root access and NVMe storage.
- Your workload fits one of the six transparent presets or a custom configuration.
- You value hourly billing for short-lived tests, provided you understand the non-refund policy.
- Your users are near Amsterdam, Frankfurt, New York or San Jose.
- You want live-chat and ticket support with published response targets.
- You are comfortable managing Linux, security updates and application backups.
- You may later benefit from private networks, managed databases, S3 storage or load balancing in the same ecosystem.

**Choose another provider when:**

- You need a personal VPN or proxy, torrenting, mining or another explicitly prohibited workload.
- You require Windows images, documented IPv6 or payment by crypto or bank transfer.
- You need servers closer to users outside Hostman’s four cities.
- You need a guaranteed money-back window after using paid service.
- You want to freely shrink disks as well as enlarge them.
- You want a provider whose default setup minimizes add-ons rather than one where you must actively review public IP and backup selections.

Against general-purpose budget VPS providers, Hostman’s appeal is less about being the absolute cheapest line item and more about NVMe-based presets, hourly metering, European roots, a broad managed-service catalogue and comparatively specific support promises. A bare-bones host can be a better value if you never contact support and want the lowest base price. A provider with a wider global footprint can be better for geographically distributed users. For ordinary EU or US application hosting, Hostman belongs on the shortlist.

## A five-minute pre-payment checklist

Before clicking Create:

1. **Select the correct region**, and check the CPU details shown for that region.
2. **Turn public IP on or off deliberately**, not according to the default switch.
3. **Review the backup checkbox** and estimate storage cost using the rate shown to you.
4. **Turn off unnecessary automatic card top-up behavior**, or plan for it explicitly.
5. **Confirm your use is allowed**, especially for email, proxies, automation and high-volume traffic.
6. **Keep the initial balance modest.** Because fees are generally non-refundable, small tests are safer than large prepayments.
7. **Record the real deletion procedure:** delete the server, remove any remaining public IP under Networks, and delete stored backups.

Used with those habits, hostman cloud is a credible VPS platform rather than a bargain with an asterisk. Used carelessly, it is also very good at continuing to bill for resources you thought were gone.

👉 [Configure Hostman Cloud and check the full price before creating a server](https://hostman.com/r/bs014072)
