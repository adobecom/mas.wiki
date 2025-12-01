# MAS Feature Flags Documentation

This document provides a comprehensive reference for all available MAS (Merch at Scale) feature flags. Feature flags allow you to enable or disable specific functionality without code changes.

## How to Use Feature Flags

Feature flags can be set using HTML meta tags in the `<head>` section of your page:

```html
<meta name="mas-ff-[flag-name]" content="on">
```

Or as data attributes on the `<mas-commerce-service>` element:

```html
<mas-commerce-service data-mas-ff-[flag-name]="on"></mas-commerce-service>
```

## Available Feature Flags

| Flag Name | Description | Default Value | Valid Values |
|-----------|-------------|---------------|--------------|
| `mas-ff-defaults` | Enables good defaults for each locale and segment so that authors don't have to set them manually. This includes automatic tax display settings based on country and customer segment. | `off` | `on`, `off` |
| `mas-ff-3in1` | Controls the 3-in-1 modal checkout experience. When enabled, TWP (Try With Purchase), D2P (Direct to Purchase), and CRM modals will use the unified 3-in-1 checkout flow. | `on` | `on`, `off` |
| `mas-ff-annual-price` | Enables the display of annual pricing alongside monthly prices. When enabled and `annual` parameter is not set to `false`, prices will show the calculated annual cost. | `off` | `on`, `off`, `true`, `false` |
| `mas-ff-copy-cta` | Adds a copy-to-clipboard button next to checkout CTAs. Useful for authors who need to copy CTA links for use in other contexts. | `off` | `on`, `off` |
| `mas-ff-mas-deps` | Controls whether MAS components are loaded from an external URL (when masLibs is present) or from local dependencies. When enabled, components load from external sources. | `off` | `on`, `off`, `true`, `false` |
| `mas-geo-detection` | Enables geographic locale detection using Akamai geolocation. When enabled, the user's actual geographic location is used to determine locale settings instead of the URL prefix. | `off` | `on`, `off`, `true`, `false` |

## Detailed Flag Descriptions

### mas-ff-defaults

**Purpose:** Eliminates the need for authors to manually configure tax display and pricing settings for each locale. This flag automatically applies region-appropriate defaults based on country, language, and customer segment.

**What it controls:**
- **Tax display settings:** Automatically shows or hides tax labels based on country regulations. For example, tax is displayed by default in countries like GB, AU, FR, DE, JP, and 40+ other locales.
- **Tax inclusive/exclusive formatting:** Determines whether prices show "incl. tax" or "excl. tax" based on the customer segment:
  - Individual and Student segments typically see tax-inclusive prices
  - Business and University segments typically see tax-exclusive prices
- **Segment-specific pricing:** Applies different tax display rules for different customer segments (INDIVIDUAL_COM, TEAM_COM, INDIVIDUAL_EDU, TEAM_EDU)

**Supported countries with automatic tax display:**
- Europe: GB, FR, DE, AT, BE, BG, CH, CZ, DK, EE, ES, FI, GR, HU, IE, IT, LU, NL, NO, PL, PT, RO, SE, SI, SK, TR, UA
- Asia-Pacific: AU, NZ, JP, IN, ID, MY, TH, SG, KR
- Middle East/Africa: EG, SA, NG, MU

**Usage:**

```html
<meta name="mas-ff-defaults" content="on">
```

Or on the commerce service element:

```html
<mas-commerce-service data-mas-ff-defaults="on"></mas-commerce-service>
```

---

### mas-ff-3in1

**Purpose:** Controls the unified 3-in-1 modal checkout experience that streamlines the purchase flow by combining multiple checkout steps into a single modal interface.

**What it controls:**
- **TWP (Try With Purchase):** Modal for trial-to-paid conversion flows
- **D2P (Direct to Purchase):** Modal for direct purchase without trial
- **CRM (Creative):** Modal specifically designed for Creative Cloud products

**Behavior:**
- When enabled (default): Checkout links with modal types `twp`, `d2p`, or `crm` open in the unified 3-in-1 modal interface
- When disabled: The system uses fallback workflow steps based on product-specific configurations (segmentation, commitment, recommendation, or email steps)
- The checkout URL includes `cli=mini_plans` for TWP/D2P or `cli=creative` for CRM modals

**When to disable:** Use `off` when you need to bypass the 3-in-1 modal and use traditional multi-step checkout flows, or when testing specific workflow step configurations.

**Usage:**

```html
<!-- Disable 3-in-1 modal (enabled by default) -->
<meta name="mas-ff-3in1" content="off">
```

---

### mas-ff-annual-price

**Purpose:** Enables the display of annual pricing information alongside monthly prices, helping customers understand the total yearly cost of subscription products.

**What it controls:**
- **Annual price calculation:** For yearly commitment products billed monthly, calculates and displays the total annual cost (monthly price × 12)
- **Promotional pricing:** When promotions are active, calculates the blended annual price considering:
  - Discounted months during the promotion period
  - Regular price months after promotion ends
  - Example: 3 months at $9.99/mo + 9 months at $22.99/mo = $236.88/year
- **Price template rendering:** Adds annual price display in parentheses after the monthly price, e.g., "$22.99/mo ($275.88/yr)"
- **Mini compare chart styling:** Adds `annual-price-new-line` class to price headings for proper layout

**Usage:**

```html
<meta name="mas-ff-annual-price" content="on">
```

When enabled, individual price elements can opt out using the `annual=false` parameter in the merch link.

---

### mas-ff-copy-cta

**Purpose:** Adds a copy-to-clipboard utility button next to checkout CTA buttons, enabling content authors to easily copy CTA links for documentation or reuse in other contexts.

**What it controls:**
- **Copy button placement:** Adds a small clipboard icon button adjacent to each checkout CTA
- **Copy format:** Copies the CTA as an HTML anchor tag with the full checkout URL and text placeholder, e.g.:
  ```html
  <a href="https://commerce.adobe.com/..." title="Special Link">CTA {{Buy now}}</a>
  ```
- **Wrapper styling:** Creates a flex container with 14px gap between the copy button and CTA

**When to use:** Enable this flag during content authoring and review phases. This is primarily a development/authoring tool and should typically be disabled in production.

**Usage:**

```html
<meta name="mas-ff-copy-cta" content="on">
```

---

### mas-ff-mas-deps

**Purpose:** Controls the source location for loading MAS (Merch at Scale) component dependencies, allowing teams to use either the centralized MAS repository or local Milo dependencies.

**What it controls:**
- **Component loading source:** Determines where MAS components (commerce service, merch cards, inline prices, checkout links) are loaded from
- **Loading priority:**
  1. If `masLibs` config is set: Load from the specified external URL
  2. If this flag is enabled: Load from `https://www.adobe.com/mas/libs/`
  3. Fallback: Load from local Milo deps (`../../deps/mas/`)
- **Error handling:** If external load fails, automatically falls back to local Milo dependencies with a console warning

**Components affected:**
- `mas-commerce-service`
- `merch-card`
- `inline-price`
- `checkout-link`

**When to use:** Enable when you want to use the latest MAS components from the centralized Adobe MAS repository instead of the bundled Milo versions.

**Usage:**

```html
<meta name="mas-ff-mas-deps" content="on">
```

---

### mas-geo-detection

**Purpose:** Enables automatic geographic locale detection using Akamai EdgeScape geolocation data, ensuring users see prices and checkout flows appropriate for their actual location rather than the URL-inferred locale.

**What it controls:**
- **Locale resolution:** Uses Akamai's geolocation (stored in `sessionStorage` as `akamai`) to determine the user's country
- **Language-first site handling:** Particularly useful for sites with URL structures like `/ar`, `/africa`, or `/langstore/[lang]` where the URL indicates language but not country
- **Price localization:** Ensures WCS (Web Commerce Service) calls use the correct country code for accurate pricing
- **Checkout flow:** Routes users to the appropriate regional checkout experience

**Behavior by URL pattern:**
- `/ar` (Argentina) + Akamai ES (Spain) → Uses `es_AR` locale with ES country for pricing
- `/africa` + Akamai ES → Uses `en_MU` locale with ES country
- `/langstore/en` + Akamai ES → Uses `en_US` locale with ES country
- Standard country-prefixed URLs (e.g., `/ae_ar`) → Uses URL locale regardless of Akamai

**When to use:** Enable for language-first sites or multi-region sites where users may access content from different geographic locations than the URL suggests.

**Usage:**

```html
<meta name="mas-geo-detection" content="on">
```

## Notes

- Feature flags default to `off` unless otherwise specified (except `mas-ff-3in1` which defaults to `on`)
- Values `on` and `true` are equivalent for enabling a flag
- Values `off` and `false` are equivalent for disabling a flag
- Feature flags can be overridden via URL parameters for testing purposes
- Changes to feature flags take effect on page load

