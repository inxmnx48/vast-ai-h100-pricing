# vast.ai H100 price: what one GPU-hour actually costs, why your quote won't match the last one you saw, and the real 8-GPU monthly bill

On 3 December, the cheapest H100 SXM listing on Vast.ai was **$1.73 per GPU-hour**; the median of the live offers was **$3.03**. The same day, H100 PCIe started at **$1.76** (median $2.00), and the H100 NVL configurations that get tracked by the hour sat at **$3.07**. Three variants of one GPU, one marketplace, a 70%+ spread between the floor and the middle.

This page covers what each H100 variant costs with the date attached, why two people comparing notes will see different numbers, what else shows up on the invoice besides the hourly rate, and the 8-card monthly arithmetic against RunPod, Lambda, Azure, Google Cloud, AWS and a few others.

> **Quick pick:** for one card or a handful, Vast.ai's H100 SXM is the cheapest H100 you can rent by the hour, $1.73 at the floor and $3.03 at the median as of 3 December. Rent interruptible only if the job checkpoints. 👉 [See the H100 SXM listings live right now](https://cloud.vast.ai/?ref_id=893641)

## H100 prices on Vast.ai, by variant

Vast.ai doesn't sell subscription plans. There's no Starter tier and no Pro tier; there are individual machines listed by hosts, priced per GPU-hour and billed per second. Everything below is a reading from a specific date, not a rate card.

| Variant | VRAM | Cheapest live offer, 3 Dec | Median of live offers, 3 Dec | Billing |
| --- | --- | --- | --- | --- |
| H100 SXM | 80 GB | $1.73/GPU-hr | $3.03/GPU-hr | per second |
| H100 PCIe | 80 GB | $1.76/GPU-hr | $2.00/GPU-hr | per second |
| H100 NVL | 94 GB | $2.88/GPU-hr | $3.20/GPU-hr | per second |

Those three rows come from a 3 December 16:20 UTC snapshot of live offers, with the "from" figure stripped of broken listings that come in under a quarter of the 25th percentile. The H100 NVL row deserves a second source: a tracker that normalises every Vast.ai NVL configuration to a per-GPU rate put the 1-, 2- and 4-card listings at **$3.07/GPU-hr** on the same day, ranking Vast.ai sixth of ten providers it follows for that card, behind Apidly at $2.38 and RunPod at $2.59.

Earlier readings, so you can see how far these numbers travel:

- **29 November:** lowest on-demand H100 SXM across 28 providers was $1.67/hr, with a cross-provider median of $3.64 and the lowest spot at $0.79. At $1.67, one card for a 730-hour month works out to **$1,219**.
- **25 November:** Vast.ai's own floor was $1.73 with a marketplace median of $2.27, against Azure at $12.29 and Google Cloud at $11.06.
- **3 November:** a query against Vast's public offers API for a single on-demand H100 SXM returned low/median/high of $2.15/$2.40/$3.00 across just seven offers.
- **1 and 3 December:** a 4×H100 SXM machine at $6.9333/hr, in Washington, normalises to $1.7333 per GPU-hour, which is where the $1.73 floor keeps coming from.

## Why your quote doesn't look like mine

Hosts set their own prices on Vast.ai, across what the company describes as 40-plus data centers, and those prices move through the day. Nobody publishes a fixed H100 rate to compare against.

Sample size does the rest. Seven H100 SXM offers on 3 November, ten on 3 December. A median over ten listings jumps when one host changes a price or goes offline, and the researcher who pulled those numbers said plainly that H100 medians can swing from one hour to the next. Treat any single median you read as a photograph, not a specification.

Three more things explain a mismatched quote:

**You may be looking at different silicon.** SXM, PCIe and NVL are different boards with different interconnect and memory. The spread between the cheapest SXM and the cheapest NVL listing was over 60% on 3 December.

**You may be looking at different GPU counts.** Per-GPU pricing improves as you take more cards from one host. The $1.73 SXM floor appears both as a single-card listing and as a quarter of a four-card machine; a one-card offer from the same host often costs more per card than the fourth card does.

**You may be looking at verified hosts only.** Vast.ai's console shows a reliability percentage on each listing and a "plus bandwidth" note next to the hourly price. Filter down to verified or datacenter hosts and the cheap end thins out fast: one November snapshot found the three verified H100 SXM offers carrying a median of $3.41/hr, which is close to what the fixed-price clouds charge.

The whole market moved too. The Ornn H100 index of executed trades settled at $3.38 on 2 November, up 25.2% in a month. A $1.73 screenshot from late November and a $2.40 screenshot from early November can both be accurate.

## What else lands on the invoice

The hourly rate is one line. Four others matter.

**Billing is per second.** Vast.ai bills per second on all three H100 variants, as do RunPod, TensorDock and Nebius; Lambda and Hyperstack bill per minute or per hour. For a 40-minute fine-tune, that difference is real money.

**Storage keeps billing while an instance is stopped.** Shutting the GPU down does not stop the meter on the disk. If you park a 500 GB checkpoint between runs for a week, you pay for the week.

**Bandwidth is billed per byte, at the host's rate.** Vast.ai hosts set their own bandwidth price and it's shown on the listing beside the hourly figure. Pulling a 70B model down once is cheap; re-uploading checkpoints every few hours is the pattern that turns a $2/hr card into a $4/hr card.

**Interruptible instances are bids.** A higher bid or an on-demand renter can stop yours mid-run. On 3 December the interruptible H100 SXM floor was $1.00 with a $1.73 median, meaning the interruptible median was the same as the on-demand floor. If your training script can't resume from a checkpoint, that saving is a trap.

And the headline number excludes taxes, data transfer and software licences. Oracle charges $2.50 per GPU-hour on top for NVIDIA AI Enterprise on H100 and H200 hardware, which is a useful reminder that the sticker rate on any provider is rarely the final rate.

👉 [Compare H100 SXM hosts by price, reliability and bandwidth charge](https://cloud.vast.ai/?ref_id=893641)

## The monthly bill: one card, then eight

At the 29 November floor of $1.67, one H100 SXM runs **$1,219** for 730 hours. At the 3 December floor of $1.73 it's about **$1,263** on the same 730-hour basis. Eight cards at $1.67 come to **$9,753**; at $1.73, roughly **$10,103**.

At the cross-provider median of $3.64, eight H100 SXM cards for a month run about **$21,258**. That figure is worth sitting with, because it's the number a team actually pays if it can't spend its life hunting the floor.

Now the fixed-price side, same 730-hour arithmetic:

| Provider | H100 SXM on-demand | Committed / reserved | Spot |
| --- | --- | --- | --- |
| RunPod | $4.39 Secure, from $2.69 Community | none listed | none listed |
| Lambda | $4.59 (8-GPU) to $4.89 (1-GPU) | none listed | none listed |
| Together AI | $3.99 | down to $3.45 long term | $1.99 |
| Nebius | $4.50 | discounts, no published rate | from $0.79 dynamic |
| CoreWeave | $6.16 | up to 60% off, no published rate | $2.46 |
| AWS | $6.88 | $5.97 Capacity Blocks | not compared |
| Google Cloud | $11.06 | $7.67 (1 yr), $4.86 (3 yr) | $6.59 |
| Microsoft Azure | $12.29 | ~$7.87 (1 yr), $5.40 (3 yr) | $2.27 |

RunPod Community at $2.69 is below Vast.ai's $3.03 median on 3 December. Together AI's long-term rate of $3.45 works out to roughly $20,148 a month for eight cards, under Vast's $21,258 median and without any of the host-shopping. The place Vast.ai genuinely wins is the floor: $9,753 to $10,103 a month for eight cards is 60% below the cheapest fixed-price option in this table, and nothing on the committed side gets close to it.

That floor requires on-demand access to a specific cheap host at the moment you need it. Long training runs don't work that way.

## When Vast.ai is the wrong call

If you need a contractual SLA, a named data-center region, or a purchase order that clears procurement, the fixed-price clouds exist for that and Vast.ai doesn't compete there. The same goes for multi-node training that depends on NVLink or InfiniBand fabrics across dozens of GPUs, and for anything where the data can't sit on a stranger's machine.

Production inference that must stay up is another bad fit. A host can go offline, and the listing's reliability percentage is a description of the past, not a guarantee about tonight.

Heavy data movement also eats the discount. A job that downloads models and uploads checkpoints constantly can spend more on bandwidth than it saves on the GPU. Compare the host's bandwidth line before you commit to a cheap card.

## FAQ

**What's the cheapest H100 on Vast.ai right now?**
On 3 December the lowest live H100 SXM offer was $1.73/GPU-hr, and an interruptible SXM slot could be had from $1.00. Prices change through the day, so check the live listing rather than trusting a number in an article, including this one.

**Why does everyone quote a $3 median when I see $1.73?**
Because the median describes the middle of the live offers, and most hosts charge more than the cheapest one. The floor is usually a single host, often a newer or less proven one, and there may only be one slot at that price.

**Can I run real work on interruptible instances?**
Yes, if the job writes checkpoints and can resume. Preemption happens when someone bids higher or an on-demand renter takes the machine. For a 20-minute inference batch, interruptible is fine. For a 30-hour pretraining run without checkpointing, it isn't.

**How much does an 8-GPU H100 node cost per month on Vast.ai?**
About $9,753 at the $1.67 November floor, roughly $10,103 at the $1.73 December floor, or about $21,258 at the $3.64 cross-provider median, all on 730 hours. Whole 4-card machines were quoting $6.9333/hr on 3 December.

**How often do prices change?**
Continuously. The marketplace reprices as hosts adjust and supply shifts. One published comparison noted rates that can change within minutes, and the three medians circulating for November and December ($2.27, $2.40, $3.03) come from three different sampling dates with different sample sizes.

## How to decide

Running one to eight H100s for a batch job, a fine-tune, or an experiment that finishes in hours or days: take Vast.ai's SXM floor, filter to hosts with a reliability figure you're comfortable with, watch the bandwidth line, and use interruptible only with checkpointing in place. 👉 [Start from the live H100 SXM price list](https://cloud.vast.ai/?ref_id=893641)

Running something for a month or more, or anything that has to answer to a customer: price out Together AI's long-term rate and RunPod's Secure Cloud before you default to the marketplace median, and get a committed quote from Azure or Google if you can sign for a year or three.

Two things to confirm on the listing page before you pay: the bandwidth rate per byte, and whether the host's reliability number is high enough that losing the machine mid-run is an inconvenience rather than a rewrite.
