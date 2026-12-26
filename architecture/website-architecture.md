# Website architecture

[Back to project overview](../README.md)

The following **conceptual diagram** illustrates typical relationships between Shopify and the detected integrations. It is not a verified production topology or data-flow specification.

```mermaid
flowchart TD
    A[Store visitor] --> B[Shopify storefront]
    B --> C[Dawn theme and storefront components]
    B --> D[Shopify commerce services]
    D --> E[Catalog and cart]
    D --> F[Checkout and payment services]
    B -.-> G[Seal Subscriptions]
    B -.-> H[Smile loyalty]
    B -.-> I[Judge.me reviews]
    B -.-> J[Klaviyo marketing]
    B -.-> K[Analytics and tag management]
```

Solid arrows represent typical platform relationships; dotted arrows represent conceptual integration touchpoints, not confirmed API calls.

## Architectural layers

- **Presentation:** Shopify Dawn theme, with standard theme technologies supporting storefront presentation.
- **Commerce:** Shopify-managed catalog, cart and checkout capabilities.
- **Extensions:** Detected subscription, loyalty, review and marketing applications.
- **Measurement:** Detected GA4, Facebook Pixel and Google Tag Manager.
- **Infrastructure signals:** Cloudflare, AWS and HTTP/3 were detected; hosting ownership and service topology are not established.

See the [technology inventory](../docs/technology-overview.md) for evidence distinctions.

Live reference: https://www.twenty2nutrition.com/
