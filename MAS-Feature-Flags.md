# Feature Flags / Request Params

Helpful Milo & M@S feature flags. 

## How to Use Feature Flags

Feature flags can be set via a meta tag or toggled using request parameter.

Some work only as request parameters (e.g. mas.cache).
MAS Feature flags can be set using HTML meta tags in the `<head>` section of your page:

```html
<meta name="mas-ff-[flag-name]" content="on">
```

or on the `mas-commerce-service` element directly as `data-[flag-name]="on"`, e.g,
```html
<mas-commerce-service data-mas-ff-defaults="on"></mas-commerce-service>
```

## Available Feature Flags

| Flag Name | Description | Default Value | Valid Values |
|-----------|-------------|---------------|--------------|
| `mas-ff-defaults` | Enables good defaults for each locale and segment so that authors don't have to set them manually. This includes automatic tax display settings based on country and customer segment. | `off` | `on`, `off`, `true`, `false` |
| `mas-ff-3in1` | Controls the 3-in-1 modal checkout experience. When enabled, TWP (Trial With Purchase), D2P (Direct to Purchase), and CRM (Content Rich Modals) modals will use the unified 3-in-1 checkout flow. | `on` | `on`, `off` |
| `mas-ff-annual-price` | Enables the display of annual pricing alongside monthly prices. When enabled and `annual` parameter is not set to `false`, prices will show the calculated annual cost. | `off` | `on`, `off`, `true`, `false` |
| `mas-ff-copy-cta` | Adds a copy-to-clipboard button next to checkout CTAs. Useful for authors who need to copy CTA links for use in other contexts. | `off` | `on`, `off` |
| `mas-ff-mas-deps` | Controls whether MAS components are loaded from an external URL (when masLibs is present) or from local dependencies. When enabled, components load from external sources. | `off` | `on`, `off`, `true`, `false` |
| `mas-geo-detection` | Enables geographic locale detection using Akamai geolocation. When enabled, the user's actual geographic location is used to determine locale settings instead of the URL prefix. Use ?akamaiLocale=DE on milo page to see impact. | `off` | `on`, `off`, `true`, `false` |
| ?mas.preview=on              |show published/unpublished M@S cards content | off/false for published content, on/true for unpublished    | aem.page/www.stage.adobe.com - on (only if there is no mas-io-url present!), rest - off        |
| ?checkout-link-sandbox=on              | for 3in1 testing: use Sandbox checkout links json file https://www.adobe.com/libs/commerce/checkout-link-sandbox.json | off   | off / on        |

## Additional Request Parameters

| Parameter | Description |
| --- | --- |
| `maslibs` | Selects the M@S library source for testing, such as a branch build or localhost. |
| `milolibs` | Selects the Milo library source for testing, such as a branch build or localhost. |
| `mas-io-url` | Overrides the M@S delivery API endpoint with an allowed Adobe host or I/O Runtime workspace. |
| `io.studio.env` | Selects the I/O Runtime environment used by M@S Studio backend services. |
| `mas.orion` | Selects latest WCS offers with `on` or `true`, or legacy offers with `off` or `false`. |
| `lanadebug` | Enables LANA diagnostics, including console output and bypassing sampling, when present in the query string. |
| `commerce.debug` | Enables M@S console logging, including debug-level messages, with `true`. |
| `commerce.env` | Selects stage or production commerce, when overrides are allowed. |
| `commerce.landscape` | Selects the WCS offer landscape, when overrides are allowed. |
| `instant` | Evaluates promotions at a specified date/time. |
| `mas.disableWcsCache` | Prevents prefilling the browser WCS cache from fragment responses. |
| `aup-select` | Enables AUP SDK checkout routing. |
| `mas.cache` | Clears preview pipeline caches when set to `off` as the fragment client loads. |
| `marketsSource=acomprod` | Lingo ROL removes support for some countries like /pr or /pt. On stage it leads to issues on old /pt site. with this param you can still preview old setup |
