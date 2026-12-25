# Demo tracking audit report

> **Demo only.** Example Home Store is not a real business. Every finding and number on this page is made up to show the format of the report. It is not client work.

- **Business:** Example Home Store (fictional online store)
- **Scope:** GA4, GTM and Google Ads

## 1. Summary for the owner

The store records its orders, but the numbers are not yet safe for budget decisions. Revenue is overstated because shipping is included, and some sales are credited to the payment provider instead of the channel that brought the buyer. The enquiry count includes forms that were never sent. Fix these before changing the advertising budget.

## 2. Results

| Result | Checks |
| --- | ---: |
| Pass | 7 |
| Partial | 6 |
| Fail | 7 |
| Not tested | 3 |
| Not applicable | 1 |
| **Total** | **24** |

The full list is in [demo-completed-checklist.csv](demo-completed-checklist.csv).

## 3. Priority fixes

| Order | Check | Problem | Effect on decisions | Fix |
| ---: | --- | --- | --- | --- |
| 1 | T12 | Purchase value includes shipping | Return on ad spend looks higher than it is | Send the item total only, and send shipping as its own parameter |
| 2 | T08 | Payment provider is credited with sales | Working channels look weak and may be cut | Add the provider to the unwanted referrals list, then place a test order |
| 3 | T13 | Enquiries are counted on click | Failed forms are reported as leads | Fire the event only after the success message |
| 4 | T21 | Two purchase actions are primary in Google Ads | Bidding may learn from double counted sales | Keep one as primary and set the other as secondary |
| 5 | T01 | Product pages record two page views | Page views are inflated and rates per view are too low | Remove the tag from the theme and keep the one in GTM |
| 6 | T16 | Minor actions are key events | Weak campaigns look successful | Keep purchase and generate_lead as key events |

T03, T06, T07, T10, T20 and T23 follow after these six. T22 is covered in section 4.

## 4. Store and GA4 comparison

| Period | Store orders | GA4 purchases | Difference |
| --- | ---: | ---: | ---: |
| Demo week | 50 | 44 | 12% |

(50 - 44) / 50 = 12%. A gap can come from declined consent, blocked scripts or buyers who close the page before the confirmation loads. The aim is a gap that is stable and explained, not a perfect match.

## 5. Not tested

- **T15:** needs the event plan.
- **T17 and T18:** need the live consent banner. Which consent rules apply is a question for a legal adviser.

## 6. Retest

Repeat every failed and partial check after the fixes. Compare the store and GA4 again over at least 7 complete days.