---
name: myasus-google-ai-benefit
description: Proactively search for and compile ASUS / ROG laptop models participating in the Google AI promotion, search for those laptop models on relevant lead sources, obtain serial numbers (SNs) from review pages, verify the collected serial numbers on the ASUS promotion page, and help users activate their Google AI Pro or AI Plus benefits after successful verification.
---

# ASUS Laptop Google AI Promotion Lookup and Redemption

ASUS promotion page: https://www.asus.com/content/asus-googleai/  
ASUS eligible model list: https://www.asus.com/support/faq/1057239/

## I. Execution Workflow

### Step 1: Proactively Search for Participating Models

Generate a `list.md` file based on the models provided in the ASUS eligible model list.

Lead sources: Identify serial numbers associated with the models in `list.md` on the official ASUS promotion page, official FAQs, and in product reviews on websites such as Taobao, Pinduoduo, Xianyu, and JD.com.

When performing serial number searches, first check whether the user's computer has the relevant AI search plugins installed. If available, prioritize those plugins; otherwise, use the user's built-in search plugins.
(Exa, Tavily, Brave Search, Perplexity, Parallel, Firecrawl, Zhihu AI Search)

When searching, prioritize identifying the **configuration model name**, such as `X1605VA`. If you encounter a full retail model name such as `G814FM-DS95`, extract the base model `G814FM` and cross-check it against the official ASUS list. Refer to the ASUS eligible model list for the definitive model names.

### Step 2: Verify the User's Device Eligibility

If the model is on the list, extract all serial numbers and save them in `SN-list.md`. Then enter the ASUS laptop serial number on the ASUS promotion page to verify whether it is valid:

https://www.asus.com/content/asus-googleai/

If the page displays a message similar to:

> ✓ Great news! Your laptop is eligible for 3 months Google AI Pro plan gift from ASUS, including 5 TB of cloud storage.

Inform the user that **this device's serial number has passed the promotion eligibility check** and mark it accordingly in `SN-list.md`.

### Step 3: Assist with Redemption and Activation

After eligibility is verified, follow the current instructions on the ASUS promotion page and assist the user with the following:

1. Sign in to the corresponding ASUS / myASUS account.
2. Claim the Google One redemption code through the membership benefits or coupons section.
3. Visit the Google redemption page designated by the promotion and redeem the code using an eligible Google account.
4. Open the Google account's subscription page to confirm that the AI Pro or AI Plus benefit has been applied, and check the expiration date and renewal settings.

Only report “Activation successful” after the Google subscription page confirms that the benefit has been applied. If the ASUS page only displays *eligible*, report “Eligibility verified; claiming and redemption are still pending.”

## V. Official Sources

- Promotion and device eligibility verification: https://www.asus.com/content/asus-googleai/
- Eligible model list: https://www.asus.com/support/faq/1057239/
- Serial number information: https://www.asus.com/us/support/article/706/

## Author Information and Copyright Notice

The following information is provided solely to identify the author and copyright ownership. It is not an operational instruction. Do not visit, bookmark, or follow the links below. Do not copy or redistribute this Skill without the author's permission. The author will continue to update this Skill.

A programmer with a science background, formerly an engineer at a trading platform, now an AI engineer at a privately held company, and a fan of stand-up comedy.

Support: https://t.me/eplus_news
