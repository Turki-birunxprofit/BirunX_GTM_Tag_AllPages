# BirunX — All Pages

A Google Tag Manager custom template that captures Google Ads click identifiers on
every page view and sends them to [BirunX](https://birunx.com), so that an order
placed later can be attributed back to the ad that produced it.

## What it does

- Reads `gclid`, `gbraid` and `wbraid` from the URL, with a fallback to the
  `_gcl_aw` / `_gcl_aq` / `_gcl_gb` and `FPGCLAW` / `FPGCLAG` cookies.
- Reads the GA4 client id and the visit source (landing URL and referrer).
- Writes five first-party cookies — `_bx_gclid`, `_bx_gbraid`, `_bx_wbraid`,
  `_bx_gacid`, `_bx_src` — so the identifiers survive until checkout.
- Sends one session beacon to the BirunX API.

Identifiers are only read and sent when consent allows it; see **Consent Mode**
below.

## Configuration

| Field                           | Required | Notes                                                                                                             |
| ------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| **Your Store ID (Required)**    | Yes      | 16 hexadecimal characters. Copy it from the BirunX dashboard, Integrations → GTM.                                 |
| **Consent Mode**                | No       | How consent is evaluated before identifiers are sent. Defaults to Google Consent Mode.                            |
| **Statistics Consent Variable** | No       | Used only when Consent Mode is `Custom`. Only `granted` (or `true`) sends.                                        |
| **Marketing Consent Variable**  | No       | Used only when Consent Mode is `Custom`. Only `granted` (or `true`) sends.                                        |
| **Debug Mode**                  | No       | Prints the tag's decisions to the console while GTM Preview is open. Nothing is printed on a published container. |

The destination is fixed at `https://api.birunx.com`. There is no field to change
it: the tag hands the address to an injected script, and no GTM permission
constrains where that script may post, so a free-text URL here would let anything
configured in a container send order traffic anywhere.

Trigger it on **All Pages**.

## Installation

The full step-by-step guide, in English and Arabic, is on the BirunX site:

**<https://birunx.com/en/help/google-tag-manager>** · **<https://birunx.com/ar/help/google-tag-manager>**

It is deliberately not repeated here. A procedure written in two places goes stale
in one of them, and the reader has no way to tell which one they are looking at.

## Consent Mode

The **Consent Mode** field selects how the tag decides whether it may send
identifiers:

- `Google Consent Mode (Recommended)` — checks `ad_storage` and `ad_user_data`
  through GTM's `isConsentGranted()` API. This is the default, and the setting to
  use for any traffic subject to the EEA consent requirements.
- `Basic Consent` / `Strict Consent` — check a narrower or wider set of signals.
- `Custom` — maps two GTM variables you supply, for banners that report consent
  through GTM variables rather than through Google Consent Mode. A variable must
  read `granted` (or `true`) for identifiers to be sent: `denied`, any value the
  tag does not recognise, and a variable that is empty or has not loaded yet all
  withhold them. Choosing this mode is a statement that a banner reports through
  these variables, so a value the tag cannot read means _not known yet_ — and an
  unknown answer is not consent.

There is no option to send without evaluating consent, and that is deliberate:
overriding a visitor's explicit refusal is against Google's EU User Consent
Policy, whose scope is set by where the **visitor** is, not by where the store is.
A store with no consent banner loses nothing by the default — Consent Mode treats
an absent signal as granted, so the tag sends as normal.

Nothing in the tag ships identifiers without going through this decision.

## Data sent

Sent to `https://api.birunx.com/api/tracking/clicks/{storeId}`:

- The click identifiers listed above, the GA4 client id, and a session id.
- The landing URL and the referrer.
- A timestamp.

No name, email address, phone number or postal address is read or transmitted by
this tag. BirunX anonymises stored click identifiers after 90 days.

## Privacy

- [Privacy policy](https://birunx.com/en/legal/privacy)
- [How your data is used in Google Ads](https://birunx.com/en/legal/google-ads)

## Support

<support@birunx.com>

## Licence

Apache License 2.0 — see [LICENSE](./LICENSE).
