# Public DMCA & Abuse Contact Directory

> Verified against publicly published portals and policies as of December 2026. Entries marked *No reliable public endpoint* mean no active, publicly documented DMCA form/email could be verified; use search delisting and upstream infrastructure reporting instead.

## 1. Search Engines (De-Indexing Only — Does Not Delete Source Files)

| Engine | Official Portal | Key Submission Notes |
|---|---|---|
| **Google Search (DMCA)** | https://reportcontent.google.com/forms/dmca_search | Separate web, image, and video checks (SafeSearch off). Never submit duplicate forms for already-filed URLs. |
| **Google Search (NCII)** | https://support.google.com/websearch/workflow/13051574 | Dedicated workflow for non-consensual explicit imagery. Pair with [StopNCII.org](https://stopncii.org/) hash protection where eligible. |
| **Microsoft Bing (DMCA)** | https://www.microsoft.com/en-us/concern/dmca | Also see [Bing Webmaster Content Removal](https://www.bing.com/webmaster/tools/contentremovalform/) for outdated or removed URLs. |

## 2. Reverse Proxies, CDNs & Infrastructure

| Provider | Official Portal / Email | Key Submission Notes |
|---|---|---|
| **Cloudflare** | https://abuse.cloudflare.com/dmca | Submit **per hostname** (separate `www.` and CDN subdomains). Cloudflare is a pass-through proxy and routes valid notices to the origin host. Uncheck public contact sharing where not required; save a screenshot of the confirmation screen (no ticket ID issued). Notice may be published to Lumen. |
| **DDoS-Guard** | https://ddos-guard.net/abuse | If no dedicated copyright dropdown appears, select `Other` and include a full `17 U.S.C. § 512(c)(3)` statement with exact per-page URLs. |
| **Bunny.net** | https://bunny.net/abuse (`abuse@bunny.net`) | Prefer the **web form** with complete statutory statements over plain email. |
| **Backblaze B2** | https://www.backblaze.com/company/policies/acceptable-use.html | Identify exact `*.backblazeb2.com` object URLs behind any CDN wrapper. |
| **NameSilo (Registrar)** | `abuse@namesilo.com` | Include exact infringing URLs, evidence of rights ownership, and prior unaddressed host notice dates. |
| **EU Hosting Providers** | Provider's EU DSA Art. 16 notice portal | For hosts in the EU (e.g., OVH, Scaleway, netcup), submit structured illegal-content notices referencing **EU DSA Article 16** with exact URLs and clear rights statement. |

## 3. High-Volume Platforms, File Hosts & Adult Tube Networks

| # | Platform | Official Copyright / DMCA Channel | Critical Submission Requirements & Pitfalls |
|---|---|---|---|
| 1 | **Gofile** (`gofile.io`) | In-page **Report abuse** button; https://gofile.io/contact (subject: `Report abuse`) | EU-based (DSA Art. 16 applies). Also delist dead referrer threads on search engines and forums. |
| 2 | **Pixeldrain** (`pixeldrain.com`) | `abuse@pixeldrain.com` | **Subject line must contain `copyright infringement notice`** (avoid vague wording like "stolen"). Include exact download URL and proof of ownership. |
| 3 | **MEGA** (`mega.nz` / `mega.io`) | https://mega.io/copyrightnotice · `copyright@mega.io` | **Include the full URL including the `#KEY` decryption fragment after `#`.** Notices missing `#KEY` cannot be reviewed or actioned. |
| 4 | **Erome** (`erome.com`) | `contact@erome.com` | Submit exact individual **album URLs** (profile URLs are typically rejected). |
| 5 | **Reddit** (`reddit.com`) | https://support.reddithelp.com/hc/en-us/requests/new?ticket_form_id=16510899084308 · `copyright@reddit.com` | Also file against embedded third-party hosts (RedGifs, Imgur, Gofile, Bunkr). Use an authorized corporate agent contact when privacy matters (counter-notice risk). |
| 6 | **X / Twitter** (`x.com`) | https://help.x.com/en/forms/ipi/dmca · `copyright@x.com` | Agent filings may require replying to the `RTP-` verification email before review begins. Describe each image/video specifically and check `pbs.twimg.com` quotes/caches. |
| 7 | **Telegram** (`t.me`) | `dmca@telegram.org` · EU DSA: https://telegram.org/dsa-report | Public channels/bots only (private invite links `t.me/+...` are generally not processed). Verify removal outside iOS App Store (iOS blocks do not always remove web/desktop/Android access). Include exact `t.me/channel/message_id` links. |
| 8 | **Pornhub** (`pornhub.com` · Aylo) | https://www.pornhub.com/content-removal · `copyright@aylo.com` | **Click the email verification link** after submission. Check sister sites (YouPorn, RedTube, Tube8) for mirrors. |
| 9 | **XVideos** (`xvideos.com`) | https://support.xvideos.com/takedown/ · Non-consensual: https://info.xvideos.com/content/ | EU DSA applies. Always check **`xnxx.com`** simultaneously (shared catalog/mirrors). |
| 10 | **XHamster** (`xhamster.com`) | https://xhamster.com/info/dmca | EU DSA applies. Watch for cropped re-uploads and include links to original paid profiles. |
| 11 | **SpankBang** (`spankbang.com`) | `dmca@spankbang.com` (and site footer DMCA form) | Monitor mirrors and embedded external hosts for repeat uploads. |
| 12 | **Motherless** (`motherless.com`) | https://motherless.com/dmca · `dmca@motherless.com` | Submit exact media/group URLs; follow up promptly if CDN caches persist. |
| 13 | **Bunkr** (`bunkr.cr` / rotating TLDs) | https://abuse.bunkr.ru | Separate album URLs, individual file URLs, and CDN node hostnames when escalating through Cloudflare. |
| 14 | **Thothub** (`thothub.to` / mirrors) | On-site DMCA web form (one URL per line) | Submit alongside Cloudflare origin lookup and search delisting. |
| 15 | **SocialMediaGirls** (`socialmediagirls.com`) | `request-takedown@socialmediagirls.com` | Extract and report embedded external file hosts first; pair forum threads with search delisting. |
| 16 | **NudoStar** (`nudostar.tv`) | On-site contact / `abuse@namesilo.com` | Submit exact individual page URLs (profile URLs are commonly rejected). |

## 4. High-Friction / Offshore Ecosystems (Search Delisting + Upstream First)

These sites rotate TLDs frequently and typically do not maintain a responsive public DMCA channel:

- **Coomer** (`coomer.st` / mirrors) — DDoS-Guard + offshore hosting. Do not confuse HTTP 403 JS challenges with deletion.
- **Kemono** (`kemono.cr` / `kemono.st` / mirrors) — Same upstream pattern; prioritize search delisting and upstream tracking.
- **SimpCity** (`simpcity.su` / `simpcity.cr`) — **Primary lever:** extract embedded Gofile, Pixeldrain, MEGA, and Bunkr file links and file there first; delist forum threads from Google/Bing.
- **Fapello** (`fapello.com` / clones) — Returns fake 404s when requested without a browser Referer. Enumerate individual media URLs rather than profile pages.
- **Cyberdrop** (`cyberdrop.me` / `cyberdrop.cr`) — Separate album pages from API/CDN hosts; escalate through CDN/upstream host.
- **LeakedZone** (`leakedzone.com`) — No verified responsive form; prioritize Cloudflare origin lookup and search delisting.

---

Maintained by **AboutUsAgency, Inc.** · Free lookup tools: https://aboutusagency.com/tools/host-lookup
