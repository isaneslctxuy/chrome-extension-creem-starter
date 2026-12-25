# Chrome & Edge MV3 Extension Starter + Creem One-Time Payments

![ExtShip Kit Cover](./cover.jpg)

Ship and monetize **Chrome Web Store** & **Microsoft Edge Add-ons** Manifest V3 extensions in **1 day** — with **$0/month server costs**, **minimal permissions** (fast 24h review), and **one-time payments via Creem** (no Stripe/subscription headaches, global VAT/GST handled automatically).

> 🚀 **Want the complete production-ready kit?**  
> **[Get ExtShip Kit Pro ($19 One-Time) →](https://www.creem.io/product/prod_2NtroEVRGIhGToWJtYpy6Y)**  
> Includes the full MV3 starter with daily free quota paywall, `$0/mo` Cloudflare Worker Creem license verifier + `/privacy` host, automated `1280×800` & `440×280` store screenshot renderer, manifest validator + ZIP packager CLI, and the full Chrome + Edge dual-store submission playbook.

---

## Why This Stack?

1. **Zero Subscriptions = Higher Conversion**: Browser extension users suffer from subscription fatigue. A simple **$9–$19 one-time lifetime license** converts 3–5× better than a monthly SaaS plan.
2. **Global MoR Payouts via Creem**: Automatically handles global VAT/GST/Sales Tax and issues native license keys on checkout — no US LLC or Stripe required.
3. **$0/Month Infrastructure**: License verification runs on Cloudflare Workers Free Tier (100,000 requests/day) with zero database required.
4. **Dual-Store Organic Traffic**: One clean MV3 `.zip` publishes to both **Chrome Web Store** and **Microsoft Edge Add-ons** (Edge developer registration is **$0**).

---

## Live Extensions Built With This Architecture

All three shipped to Chrome Web Store & Microsoft Edge Add-ons using this exact minimal-permission MV3 + Creem stack:

- **[ChatClean](https://chromewebstore.google.com/detail/aodacjoaphikdmnlgicfbmkojgpjbkmg)** — Export ChatGPT, Claude & Gemini chats to clean Markdown, Print-Ready PDF & Word (.doc) 100% locally.
- **[TubeScript](https://chromewebstore.google.com/detail/ebbccgecgmpmknjiliimhjaoehaghefo)** — Export YouTube transcripts & subtitles to TXT, SRT, VTT, timestamped Markdown & AI summary prompts.
- **TableSnap (Microsoft Edge Add-ons)** — 1-click export any HTML table or ARIA data grid to CSV, Markdown, Excel & JSON (`activeTab` only).

---

## Free Minimal-Permission MV3 Pattern

See [`manifest-minimal.json`](./manifest-minimal.json) for the minimal-permission Manifest V3 template (`activeTab` + `storage` + `scripting`) that avoids broad `<all_urls>` host permission review delays.

### Quick Store Approval Checklist (Free Highlights)
- Keep `manifest.name` **≤ 75 chars** and `manifest.description` **≤ 132 chars**.
- Store screenshots (`1280×800`) and small promo tiles (`440×280`) must be **JPEG or 24-bit PNG with NO alpha channel**.
- On **Chrome Web Store**, if your popup links to a Pro upgrade or license key box, select **"Contains in-app purchases"** under Distribution → Payments.
- On **Microsoft Edge Add-ons**, never mention the word `"Chrome"` in your store description (Edge's validator flags competitor browser names).

---

## Free Repo vs. ExtShip Kit Pro ($19 One-Time)

| Feature | This Free Repo | [ExtShip Kit Pro ($19)](https://www.creem.io/product/prod_2NtroEVRGIhGToWJtYpy6Y) |
| :--- | :---: | :---: |
| Minimal-Permission `manifest.json` example | ✅ | ✅ |
| Daily Free Quota Paywall + Creem License UI (`/extension`) | ❌ | ✅ |
| `$0/mo` Cloudflare Worker Creem License Verifier + `/privacy` (`/backend`) | ❌ | ✅ |
| Automated `1280×800` & `440×280` Headless Store Screenshot CLI (`/scripts`) | ❌ | ✅ |
| Manifest Validator & Clean Store `.zip` Packager (`npm run package`) | ❌ | ✅ |
| Complete Chrome + Edge Dual-Store Approval Playbook (`STORE_SUBMISSION_GUIDE.md`) | ❌ | ✅ |
| Commercial Rights for Unlimited Extensions | ❌ | ✅ |

👉 **[Download ExtShip Kit Pro ($19 One-Time) on Creem](https://www.creem.io/product/prod_2NtroEVRGIhGToWJtYpy6Y)**

---

## License
The example files in this public starter repository are released under the MIT License.
