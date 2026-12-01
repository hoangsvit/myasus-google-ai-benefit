---
name: myasus-google-ai-benefit
description: Check official ASUS and ROG laptop eligibility for Google AI promotions, match device model numbers, verify authorized devices, and guide users through claiming, redeeming, and confirming Google AI Pro or AI Plus benefits. Use when asked about MyASUS Google AI offers, supported models, serial-number eligibility, or redemption troubleshooting.
---

# ASUS Google AI Benefit

## Purpose

Help users determine whether their ASUS or ROG laptop qualifies for a Google AI promotion and complete the official redemption process. Treat current official terms and device-specific results as authoritative; do not assume that an advertised offer applies to every region, device, or account.

## Official sources

- [ASUS Google AI promotion and eligibility check](https://www.asus.com/content/asus-googleai/)
- [ASUS eligible model list](https://www.asus.com/support/faq/1057239/)
- [ASUS serial number identification guide](https://www.asus.com/us/support/article/706/)

Use these sources first. If a page is inaccessible, report the limitation and provide its direct link. Do not invent model eligibility, offer duration, storage allowances, redemption links, or deadlines.

## Select the workflow

| User intent | Workflow |
| --- | --- |
| Find participating laptop models | A |
| Check a particular laptop or serial number | A → B |
| Claim or redeem an existing benefit | B → C (skip completed checks) |
| Diagnose an unsuccessful claim or activation | D |

Ask only for missing information required for the chosen workflow. A model-only inquiry does not require a serial number.

## A. Discover and match eligible models

1. Retrieve the current official model list and promotion terms. Check the user's country or region when relevant.
2. Extract and deduplicate model identifiers. Preserve the original spelling, series, and any regional or offer-specific conditions.
3. Match the exact model first. If the user supplies a longer retail SKU, such as `G814FM-DS95`, consider `G814FM` as a candidate base model; confirm the relationship against official ASUS specifications rather than assuming every suffix is covered.
4. Report a match, no match, or an ambiguous result. A model match alone does not establish device eligibility.
5. When asked to export the catalog, create `list.md` with the following fields:

   | Model | Series | Region | Offer | Official source | Checked (UTC) |
   | --- | --- | --- | --- | --- | --- |

   Mark missing fields as Unknown. If file creation is unavailable, return the Markdown table instead.

Use available web search or browsing tools to locate official pages. Third-party search tools may help find official model specifications, but do not use marketplace reviews, screenshots, or public listings to harvest device serial numbers.

## B. Verify device eligibility

1. Confirm the device belongs to the user or that the owner has authorized the eligibility check.
2. Help the user find their serial number using the official identification guide. Prefer direct entry by the user on the official ASUS promotion page.
3. Check the response on the official page. If the page requires CAPTCHA, sign-in, or other interactive verification, ask the user to complete that step manually.
4. Record only the minimum necessary result: model, masked serial number (if needed), region, eligibility status, exact benefit shown, and check date. Do not store full serial numbers, redemption codes, credentials, cookies, or payment details in repository files or logs.
5. Distinguish device eligibility from account eligibility and actual activation.

Do not guess or generate serial numbers, test third-party identifiers, or bypass eligibility restrictions.

## C. Claim and activate

Follow the current instructions on the official promotion page.

1. Ask the user to sign in to ASUS / MyASUS and locate the applicable benefit or coupon.
2. Confirm that the offer details match the verified device and account.
3. Direct the user to the Google redemption destination provided by ASUS. Do not substitute an unverified redemption URL.
4. Before final confirmation, explain any displayed payment-method requirement, trial expiration, renewal price, and cancellation terms. Let the user perform the final claim or purchase confirmation.
5. Ask the user to check their Google subscription page for the active plan, expiry date, and renewal status.

Only report activation success when the Google subscription page confirms the benefit. If that confirmation is based on the user's screenshot or report, identify it as user-provided evidence.

## D. Troubleshoot and recover

| Situation | Recommended action |
| --- | --- |
| Model not found | Verify the exact model, region, and current official list. |
| Serial number rejected | Check the owner's serial number against ASUS's identification guide; contact ASUS if the issue persists. |
| Device eligible but benefit missing | Check MyASUS sign-in, device registration, current offer terms, and the official benefit location. |
| Code rejected or already redeemed | Check the official account and redemption restrictions; contact ASUS or Google support as appropriate. |
| Google account ineligible | Review the current account eligibility and regional requirements. |
| Page unavailable or verification blocked | Provide the official link and ask the user to complete the unavailable step manually. |
| Subscription not visible | Do not report success; ask the user to verify the subscription page. |

Never recommend bypassing CAPTCHA, identity checks, regional restrictions, redemption limits, or payment checks.

## Status vocabulary

Use one of these statuses per device or claim:

- `UNKNOWN`: Insufficient evidence or official source unavailable.
- `MODEL_MATCHED`: Model appears in the official list; device not yet verified.
- `DEVICE_ELIGIBLE`: Official ASUS checker confirms eligibility.
- `DEVICE_INELIGIBLE`: Official ASUS checker rejects eligibility.
- `CLAIMED`: ASUS benefit or redemption code obtained; Google activation unconfirmed.
- `ACTIVATED`: Google subscription confirms the benefit.
- `BLOCKED`: A required verification or redemption step cannot be completed.

Do not treat an expired offer, network error, or unavailable page as a definitive device rejection.

## Response format

Respond in the user's language. Keep the result concise and use English identifiers for structured status values.

- **Model / region:** confirmed value or Unknown
- **Status:** one value from the status vocabulary
- **Benefit:** exact offer shown by the official source or Unknown
- **Evidence:** official source URL, date checked, and relevant result
- **Next step:** the smallest action needed to proceed

If a user requests multiple authorized devices, provide a table with one row per device and omit full serial numbers. Do not claim that checks, redemption, or activation were completed unless they actually were.

## Examples

- “Is my ASUS laptop eligible for Google AI?” → Match the model, explain that device eligibility requires the official checker, and provide the link.
- “ASUS says eligible, but I cannot see the subscription.” → Report `DEVICE_ELIGIBLE` or `CLAIMED` as appropriate, then diagnose the remaining redemption or activation step.
- “List the supported ROG laptops.” → Retrieve the official model list, filter ROG entries, and cite the source and check date.

## Attribution and support

This skill is maintained in [hoangsvit/asus-redeem-skill](https://github.com/hoangsvit/asus-redeem-skill).

Original author description: A programmer with a science background, formerly an engineer at a trading platform, now an AI engineer at a privately held company, and a fan of stand-up comedy.

Do not copy or redistribute this skill without the author's permission.

Support: https://t.me/eplus_news
