# Runpod free credits: is there a free trial, a promo code, or a real bonus? What you can claim, how the $5–$500 referral works, and what $5 buys on an RTX 4090

Runpod has no free trial and no promo code. As of December 2026, its help center has no free-trial article and the Billing page has no field where a coupon code could even go. The only free credit an individual can get is the referral sign-up bonus: a one-time credit of $5 to $500 for a brand-new account that signs up with Google through a referral link and loads at least $10. Startups have a separate route worth $1,000 to $5,000 in credits by application.

If you came here hoping for a code to paste at checkout, that doesn't exist. If you're willing to load $10 and want to know whether the bonus is worth the 90-day countdown, the rest of this page does the math.

> **Short version:** open a referral link, sign up with Google, load $10, and Runpod adds a one-time bonus credit. Most people get $5 and about 96% get $10 or less, per Runpod's own docs. It expires 90 days after it lands. On Secure Cloud pricing, $5 runs an RTX 4090 for about 5.6 hours.
>
> 👉 [Claim your referral bonus and open a Runpod account](https://runpod.io?ref=9vs4cwnv) — the bonus screen appears the moment the link opens, before you create anything.

## Every official route to Runpod credits

| Route | What you get | Who qualifies | Expires | How to claim |
| --- | --- | --- | --- | --- |
| Referral bonus | One-time $5–$500 credit (fixed $5 for European customers) | Brand-new account, Google sign-up, first load of $10+ | 90 days | [Open a referral link and claim the bonus at sign-up](https://runpod.io?ref=9vs4cwnv) |
| Startup: Starter | $1,000 | Startups that raised under $1M, with a real GPU workload | 1 year after issue | [Apply to the startup program with your company email](https://runpod.io/startup-program?ref=9vs4cwnv) |
| Startup: Venture | $5,000 | Portfolio company of a verified VC (a16z, Neo, South Park Commons), raised under $5M | 1 year after issue | [Apply and name your VC firm in the form](https://runpod.io/startup-program?ref=9vs4cwnv) |
| Startup: Growth Track | +$10,000 on a $25,000 commit; +$25,000 on $50,000 | Startups that raised over $5M (exceptions reviewed) | 1 year after issue | [Apply through the same startup form, Growth track](https://runpod.io/startup-program?ref=9vs4cwnv) |
| Academic | "Educational pricing," no figure published | Universities and labs prioritized; individual students and educators case-by-case | Not stated | [Request educational pricing on the academic research page](https://www.runpod.io/academic-research?ref=9vs4cwnv) |
| Promo code | Nothing — no code exists | Nobody | — | Not applicable |

For context on what the credits buy, here is Runpod's Secure Cloud on-demand pricing for single GPUs, from its pricing page marked updated November 26, 2026 (GPU rates do move, so treat the checkout page as the final number):

| GPU | Price per hour | What a $5 bonus buys |
| --- | --- | --- |
| RTX A5000 | $0.27 | ~18.5 hours |
| RTX 3090 | $0.50 | 10 hours |
| RTX 4090 | $0.89 | ~5.6 hours |
| RTX 5090 | $1.39 | ~3 hours 36 minutes |
| H100 SXM | $4.39 | ~1.2 hours |

The 5090 figure moved recently: Runpod raised it from $1.19 to $1.39 on November 13, 2026, which trimmed the $5 bonus from about 4 hours 12 minutes on that card down to 3 hours 36 minutes. A Serverless H100 worker runs $5.89 per hour on the official rate card, against $1.99–$4.39 for an H100 pod.

## How to actually claim the referral bonus

The rules look simple, but each one has a failure mode behind it. Runpod's docs list four conditions, and all four must hold.

1. **Open the referral link in one browser, with your Google account already signed in.** Runpod pops up a window that says "You've unlocked a referral bonus!"
2. **Click "Sign up & Claim reward."** The alternative button, "Sign up without the bonus," is exactly what it sounds like. Signing up with email and password instead of Google SSO gets no bonus at all; Runpod's docs state referrals who sign up any other way are not eligible.
3. **Load at least $10 on the Billing page in that first payment.** The bonus is added to your balance only after the minimum $10 load clears.
4. **Spend the bonus within 90 days.** Credits are non-transferable, non-refundable, and can't be withdrawn as cash.

You can see the current terms on Runpod's referral program page before committing: 👉 [check the referral bonus rules on Runpod's program page](https://www.runpod.io/referral-and-affiliate-program?ref=9vs4cwnv).

## What the bonus is actually worth

Runpod describes the non-European bonus as a random weighted draw between $5 and $500, and its docs state the odds plainly: most will receive $5, with about 96% receiving $10 or less. European customers get a fixed $5 either way. Plan around $5 and treat anything larger as a lucky draw, not a reason to build a project on free compute.

One third-party account's ComfyUI logs from December 3, 2026 put real numbers on a $5 bonus, run on a Secure Cloud RTX 4090 at $0.89 per hour:

- **Images:** a FLUX fast render took about 28.5 seconds and $0.007 per image, so $5 covers roughly 710 images.
- **Video:** a 5-second Wan 2.2 5B clip at 1280×704 took 216.8 seconds with the model already loaded, about $0.054 per clip, so $5 covers roughly 93 clips.

That's a genuine afternoon of experimentation with Stable Diffusion, Flux, ComfyUI, Wan 2.2, Whisper, or a vLLM/Ollama stack — the bonus works on both Pods and Serverless, with GPUs from the RTX 4090 up to B200/B300 depending on region. It's just not $500.

## Five ways people lose the bonus

Runpod's own help article on missing bonuses reads like a list of avoidable mistakes, and almost none of the top-ranking posts spell them all out:

1. **An older referral link was still open in the browser.** If another referral link was clicked earlier in the same session, that earlier code attaches instead of the current one.
2. **Finishing in a different browser or device.** The referral lives in the browser session where the link was opened. Sign up in that same session or the bonus is gone.
3. **Blocked cookies.** Browser extensions or antivirus software that strip referral cookies can silently kill the attribution.
4. **The code can't be fixed afterward.** Runpod's help center says the referral code tied to a registration cannot be changed manually. There is no "apply bonus retroactively" button.
5. **Same-person suspicion.** If Runpod judges that two accounts belong to the same user, it can withhold the bonus, and self-referrals are prohibited.

If your bonus didn't arrive, the most likely cause is one of the first four. A fresh account through the correct link is the only fix.

## Read this before you load the $10

These limits live in the billing docs and help center rather than the marketing pages, and they change how you should use the account:

- **A $0 balance stops your Pods, and Pods without a network volume get deleted along with their data.** Attach a network volume (Secure Cloud only) if you want disk contents to survive running out of credit.
- **Stopped Pods still cost $0.20 per GB per month in disk fees.** Destroy the pod, not just stop it, if you want the charge to end.
- **Deploying a Pod requires at least one hour of that GPU's rate in credit.** With a $5 bonus and nothing else, an H100 pod won't start.
- **Default spend limit is $80 per hour**, and Runpod sends low-balance notifications. Stopping resources doesn't stop charges you've already accrued; the help center (updated November 17, 2026) states Runpod doesn't reimburse fees from resources left running.
- **Payments:** credit cards through Stripe, prepaid cards at $100 minimum per transaction, crypto after KYC, invoicing for spends over $5,000. No PayPal. Top-ups start at $10, and credits are non-refundable once deposited.

## Who should skip the Runpod bonus

Some readers searching for free GPU credits will be better served elsewhere, so here's the honest version:

- **If you only need LLM API calls, not GPUs,** Runpod's bonus is GPU credit you'd have to convert into effort. Novita runs an invite program where both sides get $10 in LLM API credits; that's a closer fit for API-only users.
- **If you refuse to put in any money,** Runpod starts at a $10 load. Lium occasionally runs a $5 sign-up credit (once per IP, expiring after 90 days) when enabled, which is the closest thing to a no-deposit trial among these providers.
- **If hourly price is your only criterion,** marketplace listings run cheaper. At a December 13, 2026 snapshot, the lowest H100 listing sat at $1.83 on Vast.ai against Runpod's $2.89 list price for an H100 PCIe, the cheapest RTX 4090 listings started at $0.34 on Lium (with single Vast.ai listings at $0.27), and the cheapest RTX 5090 listings started at $0.56 on Vast.ai. Runpod's trade-off is managed templates, per-second billing, and tiered reliability instead of raw listing price.
- **If you already have a Runpod account,** no bonus and no retroactive code. Vast.ai also has no promo code for new users and caps its free credits at $2,500 through a startup program application; Massed Compute publishes no code at all. Runpod's referral bonus is, among these, the only automatic new-user credit.

## Startup credits: $1K to $5K, no account required to apply

The startup program is the route with real money attached, and it doesn't require an existing Runpod account. Applications are reviewed by a person, and Runpod may verify the funding amount you declare. Use your company email.

- **Starter ($1,000):** for startups that raised under $1M, with a working product and near-term GPU needs. Approved companies get a credit code by email, redeemed on the billing page.
- **Venture ($5,000):** for portfolio companies of Runpod's currently verified VCs — a16z, Neo, and South Park Commons — that raised under $5M. Name the firm in the form. You can later move to Growth Track and keep the Venture credits.
- **Growth Track:** a deposit-matching arrangement for startups that raised over $5M. A $25,000 commit earns $10,000 in bonus credits; $50,000 earns $25,000; larger commits go through sales. Existing Runpod customers are only eligible for this track, not the free Starter or Venture credits.

Three constraints worth knowing: one free offer per company, credits expire one year after issue, and the program is selective enough that Runpod says it can't accept every applicant. Credits work across Pods, Serverless, Clusters, and Storage.

👉 [Apply to Runpod's startup program with your company email](https://runpod.io/startup-program?ref=9vs4cwnv) — the form asks for funding stage, amount raised, and any VC or accelerator, and a person reviews each application.

Students and researchers have a quieter route: Runpod's academic page mentions educational pricing without publishing numbers, prioritizes universities and labs, and reviews individual students and educators case by case. The official turnaround is 7–10 business days. 👉 [Submit a request through Runpod's academic research page](https://www.runpod.io/academic-research?ref=9vs4cwnv).

## FAQ

**Is there a Runpod free trial?**
No. There's no trial tier and no time-limited free compute. The closest thing is the referral bonus, which requires a $10 first load.

**Is there a Runpod promo code?**
No. Runpod publishes no promo code, and its Billing page has no field where one would go. Codes circulating on coupon sites are referral links, and they don't add anything beyond the standard bonus rules above.

**Why didn't I get my referral bonus?**
The usual causes: the sign-up wasn't done with Google SSO, the account email had a prior Runpod account (deleted ones count), the $10 minimum wasn't the first load, the sign-up happened in a different browser than the one that opened the referral link, or an older referral code was still attached in the session. The code can't be changed after registration.

**Do Runpod credits expire?**
Referral bonus credits expire 90 days after they're issued. Startup program credits expire one year after issue. Neither can be transferred, refunded, or withdrawn.

**Can I get Runpod credits without paying $10?**
Not through self-serve sign-up. The two no-deposit routes are the startup program (application-based, $1K–$5K) and the academic program (case-by-case review for students and educators).

## The decision, in one place

- **Individual who wants to test Runpod:** open a referral link, sign up with Google, load $10, plan around a $5 bonus, and use it within 90 days. 👉 [Open a Runpod account and claim the referral bonus](https://runpod.io?ref=9vs4cwnv)
- **Funded startup with a real GPU workload:** skip the referral route and apply to the startup program instead; $1K–$5K beats $5, and you don't need an account first.
- **Student or academic lab:** go through the academic page and expect a reply in 7–10 business days.

Before you click, confirm three things: the email has never had a Runpod account (deleted accounts don't count as fresh), you'll finish sign-up in the same browser where the referral link is open, and your Billing page gets the $10 load in that first session. Then spend the bonus inside the 90-day window, and attach a network volume if anything you build is worth keeping.
