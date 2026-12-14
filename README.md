---
license: cc-by-4.0
language:
- en
pretty_name: "2027 When Online Hair-Loss Clinics Charge: First Order and Refill Billing, in Each Clinic's Words (HairLossCompare)"
size_categories:
- n<1K
task_categories:
- table-question-answering
tags:
- hims-billing
- when-will-i-be-charged
- hair-loss-subscription-billing
- refill-charge
- keeps-billing-every-3-months
- cancel-hair-loss-subscription
configs:
- config_name: default
  data_files:
  - split: train
    path: hair-loss-clinic-charge-timing-2027.csv
---

# 2027 When Online Hair-Loss Clinics Charge: First Order and Refill Billing, in Each Clinic's Words (HairLossCompare)

22 quotes from ten online hair-loss clinics' own help and pricing pages (Hims, Ro, Keeps, Happy Head, HealthRX, Reboost, Vital Step, Nu Image Medical, Surna Health, Locklab) on when they charge: at the first order or only after a clinician approves it, and when each refill bills, with source page and the day read. Pairs with the clinics' billing and cancellation pages.

Snapshot verified **2026-12-14** directly from provider pages by [HairLossCompare.com](https://hairlosscompare.com) (**22 verified rows**, CC BY 4.0).

## Sample Rows

| provider | charge | provider_quote | checked_on |
| --- | --- | --- | --- |
| Hims | refills | Your billing cycle will depend on the subscription plan you choose. | 2026-11-30 |
| Hims | refills | the date on which your next order will be charged and begin processing | 2026-11-30 |
| Hims | refills | For your first refill, we will send it a few days earlier. | 2026-11-30 |
| Keeps | first_order | You'll be charged at the time of your first order of Keeps treatment, and then e | 2026-11-30 |
| Keeps | refills | We bill and ship quarterly, so you receive a 3-month supply of each treatment in | 2026-11-30 |
| Keeps | refills | To make sure you don't run out of your treatment, we process your second refill  | 2026-11-30 |
| Keeps | refills | All subsequent refills are processed 90 days after the previous refill. | 2026-11-30 |
| Ro | first_order | You’re only charged for the medication after a doctor or nurse practitioner has  | 2026-12-08 |
| Locklab | refills | Refills are billed and shipped a little before you run out. | 2026-11-30 |
| Locklab | refills | Your first refill will be billed and shipped sooner after your initial purchase  | 2026-11-30 |
| Happy Head | refills | Billing and shipping intervals are set at 25 days by default, ensuring timely re | 2026-11-30 |
| Reboost | first_order | Only after a doctor approves your treatment. At checkout, we place a hold on you | 2026-12-13 |

## Live Interactive Tables & Buyer Guides

- [Every clinic's billing, first charge, refill and a year side by side](https://hairlosscompare.com/providers/billing)
- [How to cancel every hair-loss subscription](https://hairlosscompare.com/cancel-hair-loss-subscription)
- [Hims billing and refills](https://hairlosscompare.com/hims-billing-and-refills)
- [Ro billing and refills](https://hairlosscompare.com/ro-billing-and-refills)
- Full live CSV/JSON open data & MCP server: [hairlosscompare.com/data](https://hairlosscompare.com/data)
- Permanent Zenodo DOI: [10.5281/zenodo.25199599](https://doi.org/10.5281/zenodo.25199599)

## Citation & Licence

CC BY 4.0: HairLossCompare (2026-12-14). *2027 When Online Hair-Loss Clinics Charge: First Order and Refill Billing, in Each Clinic's Words (HairLossCompare)*. https://hairlosscompare.com/data. Not medical advice.
