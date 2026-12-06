# TotHost coupon code: is any code still valid, what each VPS plan costs, and how to still save 15% (full TOT K, TOT M, VDC and GT price tables)

If you copied TOTBDAY, BDAYJOY, CYBERFRI45 or TOTMON off a coupon site, all four are dead. The anniversary pair ran October 1 to 25, 2026; the Black Friday pair ran November 27 to 30, 2026. As of December 4, 2026, no publicly documented TotHost code has an open validity window, and TotHost has not published a December campaign. There is nothing to test at the checkout page except your own patience.

What follows is the part that still helps: the full monthly price list for TOT K, TOT M, TOT VDC and TOT GT, a dated ledger of every code that circulated this autumn so you can stop searching, the 15% long-billing discount that remains part of the standard price list, and the five points where orders actually go wrong.

## Which plan most people should start with

> **Light Linux site, dev box, proxy:** TOT K11 (1 core, 1GB RAM, 20GB SSD, 100Mbps shared, unlimited traffic) at **$3.56/month**.
> **Windows or several small sites:** TOT K24 (2 cores, 4GB RAM, 40GB SSD) at **$8.28/month**.
> **VMware with HA:** TOT M11 at **$5.80/month**.
> **Splitting one machine into several VPS:** TOT VDC-01 at **$25.80/month**.
> **Real bandwidth, not a shared port:** TOT GT-A, 250Mbps dedicated, **$23.68/month** including VAT.
>
> 👉 [Check current plan prices and stock in the TotHost store](https://billing.tothost.vn/aff.php?aff=501)

## TOT K: the KVM line, full price list

All TOT K plans run on KVM with SSD storage, a 100Mbps shared port and unlimited monthly traffic. Prices are the official monthly USD list prices.

| Plan | vCPU / RAM / SSD | Port and traffic | IP | Price/month | Order |
| --- | --- | --- | --- | --- | --- |
| TOT K11 | 1 / 1GB / 20GB | 100Mbps shared, unlimited | IPv4 + IPv6 | $3.56 | [ Order K11](https://billing.tothost.vn/aff.php?aff=501) |
| TOT K12 | 1 / 2GB / 20GB | 100Mbps shared, unlimited | IPv4 + IPv6 | $4.92 | [ Order K12](https://billing.tothost.vn/aff.php?aff=501) |
| TOT K22F | 2 / 2GB / 20GB | 100Mbps shared, unlimited | 1× IPv4 only | $6.40 | [ Order K22F](https://billing.tothost.vn/aff.php?aff=501) |
| TOT K22 | 2 / 2GB / 40GB | 100Mbps shared, unlimited | IPv4 + IPv6 | $7.20 | [ Order K22](https://billing.tothost.vn/aff.php?aff=501) |
| TOT K24F | 2 / 4GB / 20GB | 100Mbps shared, unlimited | IPv4 + IPv6 | $7.48 | [ Order K24F](https://billing.tothost.vn/aff.php?aff=501) |
| TOT K24 | 2 / 4GB / 40GB | 100Mbps shared, unlimited | IPv4 + IPv6 | $8.28 | [ Order K24](https://billing.tothost.vn/aff.php?aff=501) |
| TOT K44 | 4 / 4GB / 60GB | 100Mbps shared, unlimited | IPv4 + IPv6 | $12.00 | [ Order K44](https://billing.tothost.vn/aff.php?aff=501) |
| TOT K48 | 4 / 8GB / 120GB SSD-NVMe | 100Mbps shared, unlimited | IPv4 + IPv6 | $16.56 | [ Order K48](https://billing.tothost.vn/aff.php?aff=501) |
| TOT K816 | 8 / 16GB / 120GB SSD-NVMe | 100Mbps shared, unlimited | IPv4 + IPv6 | not published | [ Ask about K816](https://billing.tothost.vn/aff.php?aff=501) |

Two things in that table decide more orders than the price does. **K11 and K12 are Linux only.** Windows images start appearing from K22F upward, and even there the available list depends on the plan, so check the operating system dropdown in the cart rather than the marketing page. **K22F gives you a single IPv4 address** with no IPv6, which matters if you are running mail, multiple vhosts or anything that wants a second address. K22 costs $0.80 more and doubles the disk to 40GB while adding IPv6.

K816 is the odd row. It appeared in a third-party promotional table dated October 25, 2026 with a $11.20 reference price after a 60% discount, which implies a list price around $28, but TotHost has never published that number. Treat K816 as available on request through the store rather than as a listed plan with a known price.

## TOT M: VMware with HA, full price list

TOT M uses VMware with high availability and a 150Mbps shared port, also unmetered. It costs more per core than TOT K because you are paying for the hypervisor and the failover behaviour, not for more disk.

| Plan | vCPU / RAM / SSD | Port and traffic | Price/month | Order |
| --- | --- | --- | --- | --- |
| TOT M11 | 1 / 1GB / 20GB | 150Mbps shared, unlimited | $5.80 | [ Order M11](https://billing.tothost.vn/aff.php?aff=501) |
| TOT M12 | 1 / 2GB / 20GB | 150Mbps shared, unlimited | $7.80 | [ Order M12](https://billing.tothost.vn/aff.php?aff=501) |
| TOT M22 | 2 / 2GB / 40GB | 150Mbps shared, unlimited | $13.00 | [ Order M22](https://billing.tothost.vn/aff.php?aff=501) |
| TOT M24 | 2 / 4GB / 40GB | 150Mbps shared, unlimited | $16.60 | [ Order M24](https://billing.tothost.vn/aff.php?aff=501) |
| TOT M44 | 4 / 4GB / 60GB | 150Mbps shared, unlimited | $22.20 | [ Order M44](https://billing.tothost.vn/aff.php?aff=501) |
| TOT M36 | 3 / 6GB / 60GB | 150Mbps shared, unlimited | $24.20 | [ Order M36](https://billing.tothost.vn/aff.php?aff=501) |
| TOT M46 | 4 / 6GB / 80GB | 150Mbps shared, unlimited | $26.60 | [ Order M46](https://billing.tothost.vn/aff.php?aff=501) |
| TOT M68 | 6 / 8GB / 100GB | 150Mbps shared, unlimited | $33.40 | [ Order M68](https://billing.tothost.vn/aff.php?aff=501) |
| TOT M610 | 6 / 10GB / 120GB | 150Mbps shared, unlimited | $37.00 | [ Order M610](https://billing.tothost.vn/aff.php?aff=501) |

M44 sits below M36 in price despite having four cores instead of three, because M36 carries 6GB of RAM to M44's 4GB. Pick between them by which resource your workload runs out of first: a Java or database process will want M36's memory, a build or crawler box will want M44's cores. The store also sells 7-day short-term TOT M instances, which were never part of the October or November campaigns.

## TOT VDC: one pool you carve into several VPS

VDC is the line for people who want to run several machines without buying several plans. You get an independent resource pool, a private network, a management panel and a block of IPv4 addresses to distribute yourself.

| Plan | vCPU / RAM / SSD | Max IPv4 | Port | Price/month | Order |
| --- | --- | --- | --- | --- | --- |
| TOT VDC-01 | 5 / 10GB / 100GB | up to 8 | 200Mbps shared | $25.80 | [ Order VDC-01](https://billing.tothost.vn/aff.php?aff=501) |
| TOT VDC-02 | 10 / 20GB / 200GB | up to 12 | 200Mbps shared | $57.64 | [ Order VDC-02](https://billing.tothost.vn/aff.php?aff=501) |
| TOT VDC-03 | 20 / 40GB / 400GB | up to 24 | 200Mbps shared | $89.80 | [ Order VDC-03](https://billing.tothost.vn/aff.php?aff=501) |
| TOT VDC-04 | 30 / 60GB / 500GB | up to 32 | 200Mbps shared | $150.84 | [ Order VDC-04](https://billing.tothost.vn/aff.php?aff=501) |
| TOT VDC-05 | 40 / 60GB / 600GB | up to 48 | 200Mbps shared | $177.88 | [ Order VDC-05](https://billing.tothost.vn/aff.php?aff=501) |
| TOT VDC-06 | 60 / 80GB / 800GB | up to 64 | 200Mbps shared | $249.48 | [ Order VDC-06](https://billing.tothost.vn/aff.php?aff=501) |

The bandwidth on all six is the same 200Mbps shared, so going up the range buys you CPU, RAM, disk and IPv4 count, not a faster pipe. High-configuration VDC plans are the ones most likely to be out of stock on a given day; the cart is the only reliable inventory signal.

## TOT GT: the only line with dedicated bandwidth

If your reason for looking at TotHost is throughput rather than price, this is the line that matters. TOT GT offers 250Mbps dedicated bandwidth with a 90% commitment, Intel Gold CPUs, VMware and dual-ISP IPv4 addresses. Prices below come from TotHost's official pricing notice effective April 1, 2026 and include VAT.

| Plan | vCPU / RAM / SSD | Dual-ISP IPv4 | Bandwidth | Price/month incl. VAT | Order |
| --- | --- | --- | --- | --- | --- |
| TOT GT-A | 2 / 4GB / 40GB | up to 3 | 250Mbps dedicated | $23.68 | [ Order GT-A](https://billing.tothost.vn/aff.php?aff=501) |
| TOT GT-B | 4 / 8GB / 50GB | up to 6 | 250Mbps dedicated | $42.16 | [ Order GT-B](https://billing.tothost.vn/aff.php?aff=501) |
| TOT GT-C | 8 / 16GB / 200GB | up to 13 | 250Mbps dedicated | $90.56 | [ Order GT-C](https://billing.tothost.vn/aff.php?aff=501) |
| TOT GT-D | 16 / 32GB / 500GB | up to 24 | 250Mbps dedicated | $187.36 | [ Order GT-D](https://billing.tothost.vn/aff.php?aff=501) |

GT instances are provisioned as pre-orders with a stated 3 to 24 hour setup window, not instantly. The April 2026 prices apply to new purchases only; anything bought before that date renews on the older pricing.

TOT D (Duo) is the remaining line, VMware plus dual-ISP IPs on a 200Mbps shared port, starting at $9/month. TotHost does not publish a per-plan configuration table for it, so check the store for the current configurations.

## Every TotHost coupon code from autumn 2026, with its expiry date

| Code | Discount | Window (2026) | Applies to | Status |
| --- | --- | --- | --- | --- |
| TOTBDAY | 30% off | Oct 1 – Oct 25 | TOT K (K Lite excluded), TOT M, TOT VDC; new and existing customers | Expired |
| BDAYJOY | 60% off | Oct 25 only | Same products, one service per order | Expired |
| CYBERFRI45 | 45% off | Nov 27 – Nov 30 | New purchases and renewals; up to 60% saved on 36-month terms | Expired |
| TOTMON | 60% off | Nov 30 only, first 10 new customers | New purchases only | Expired |
| MOONFES | Up to 40% off | Campaign page dated Sep 16 | TOT VPS purchase or renewal | Expired |
| Ghost Hunt vouchers | Up to 50% off | Campaign page dated Aug 19 | TOT VPS | Expired |

The pattern is worth knowing if you are not in a hurry. TotHost runs short, dated campaigns tied to the Vietnamese calendar and to Western retail events: Mid-Autumn in September, the fifth anniversary in October, Black Friday through Cyber Monday in late November. Between campaigns the store reverts to list price.

One code does not fit that pattern. TotHost's new-customer page lists **Hi5tot** for a first order on TOT K, TOT M and VDC, and **Hi10tot** for TOT D and TOT GT, with a duration line reading "September 9, 2025 until further notice" instead of an end date. An open-ended code either still applies or quietly does not, and no outside page can tell you which. Type it into the promo box and watch whether the total changes before you pay. A 30% code called VPSPARTY circulates on a GitHub page with no official listing behind it; there is no reason to plan a purchase around it.

## The 15% that is still available, and how the stacking actually works

Long billing cycles carry their own discount: quarterly, semi-annual and annual terms get up to 15% off, and that discount is part of the standard price list rather than a campaign. It stacks with coupon codes when a code is live, and TotHost's own worked example shows the order of operations. A 60% code is applied first, leaving 40% of list price, then the 15% cycle discount comes off that remainder: 40% × 85% = 34%, or about 66% off in total.

On TOT K11 that arithmetic runs $3.56 → $1.42 after the 60% code → about $1.21/month on an annual term. With no code available today, the same calculation stops after step two: $3.56 × 0.85 ≈ **$3.03/month equivalent** on the longest term at the full 15% rate. TOT K24 goes from $8.28 to roughly $7.04, and VDC-01 from $25.80 to about $21.93. Those are the realistic numbers for a December order.

Two caveats that cost people money. First, "up to 15%" is a ceiling, and the exact cycle discount depends on the term you select, so read the cart total rather than the percentage in the banner. Second, a promotional price is not a permanent discount. TotHost states plainly that promotional pricing should not be read as a standing 40% or 60% reduction; on monthly billing in particular, check what the next invoice will be before you commit.

👉 [Open the TotHost store and price your plan on an annual term](https://billing.tothost.vn/aff.php?aff=501)

Renewals at a campaign price are handled manually. During a campaign window, existing customers submit a support ticket with the code name in the subject line plus the service and term they want renewed. Outside the window, renewals go at the normal rate. If you miss the window, you miss the discount; there is no retroactive adjustment.

The "Cloud VPS for less than $2" line on the TotHost homepage belongs to the Black Friday campaign that ended November 30. It described TOT K11 at 60% off plus cycle discount, not a standing price, and it does not apply now.

## Who should not buy TOT K, and what to buy instead

TOT K11 is enough for a personal blog, a static or small WordPress site, a monitoring node, a VPN endpoint or a test box. If that is your use case, anything above K11 is money spent on capacity you will not use.

Move up only for a specific reason. You need Windows, or 4GB of RAM, or more than 20GB of disk: K24 at $8.28 covers all three. You need an IPv6 address as well as IPv4: skip K22F and take K22. You are running production workloads that cannot tolerate a host-level restart: that is the argument for TOT M's VMware HA, and it starts at $5.80 for M11.

The 100Mbps port on every TOT K and TOT M plan is shared, and unlimited traffic does not change that. Peak-hour throughput on a shared port is whatever the other tenants on that host leave you. If your application is judged on sustained transfer speed, TOT GT's 250Mbps dedicated port with a 90% commitment is the line to look at, at roughly seven times the entry price of K11.

VDC only makes sense if you would otherwise buy three or more VPS. One VDC-01 at $25.80 replaces a handful of small plans and gives you a private network between the machines, but it also means you administer the splitting yourself.

## Five checks before you pay

1. **Cart price, currency and stock are final.** List prices, inventory and the actual discount applied all resolve at checkout. Some high-configuration VDC plans go out of stock without notice.
2. **Promotional purchases are non-refundable.** TotHost states this on every campaign page. Confirm the data centre, operating system and billing term before paying, because there is no cooling-off period on a discounted order.
3. **Each code is single-use, and two codes cannot share one invoice.** BDAYJOY additionally covered only one service per order. If you are buying three VPS during a future campaign, plan on separate orders and separate codes.
4. **K Lite is excluded.** It was left out of both the anniversary and Cyber Friday campaigns. Assume it stays excluded unless a campaign page says otherwise.
5. **Test the route before you buy.** TotHost publishes a Looking Glass page on its main site for latency and routing checks. The published test addresses are 103.197.185.252 for IPv4 and 2400:e920:0:3::185:252 for IPv6. Ping them from where your users actually are; Vietnam-native IPs help with local latency and access to Vietnamese services, and do nothing for a European audience.

Payment is by PayPal, Alipay, USDT-TRC20, Visa or Mastercard.

## FAQ

**Can I still use TOTBDAY?**
No. It ran from October 1 to October 25, 2026 and is closed, as is BDAYJOY, the one-day 60% code from October 25.

**Does TotHost have a permanent discount code?**
No standing public code exists. The only discount built into the price list is the up-to-15% reduction for quarterly, semi-annual and annual billing.

**Will my renewal cost more than the first invoice?**
If you bought during a campaign at 60% off, yes. The discounted rate applies to the term you bought; renewals at that rate required a ticket submitted inside the campaign window. Check the renewal amount in the cart before a monthly order.

**Does the K Lite plan ever get these discounts?**
It was explicitly excluded from the fifth-anniversary and Cyber Friday campaigns. Treat K Lite as outside every promotion by default.

**Can I pay with Alipay or USDT?**
Yes. TotHost accepts Alipay and USDT-TRC20 alongside PayPal and Visa/Mastercard.

## Picking one

A single lightweight Linux site: TOT K11 at $3.56/month, and put the saved money into an annual term for the 15%. Windows or 4GB of RAM in the same budget band: TOT K24. Production workloads that need VMware failover: TOT M11. Several machines with a private network between them: TOT VDC-01. Sustained throughput: TOT GT-A.

Before you pay, read the cart total rather than the plan page, and confirm you accept that a discounted order is non-refundable. If the total is higher than the number you expected, the cause is almost always a billing term that did not qualify for the full cycle discount.

👉 [Start from the TotHost store and confirm today's price on the plan you picked](https://billing.tothost.vn/aff.php?aff=501)
