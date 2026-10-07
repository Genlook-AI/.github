# Genlook

**AI virtual try-on for fashion e-commerce.** A shopper uploads one photo and sees the product on themselves, generated from the product images a store already has.

Genlook ships as a store app for Shopify, WooCommerce, WordPress, PrestaShop and Shopline, and as a Try-On API for developers building try-on into their own product.

[Website](https://genlook.app) · [Get started](https://genlook.app/get-started) · [API docs](https://genlook.app/docs/tryon-api/introduction) · [Shopify App Store](https://apps.shopify.com/genlook-virtual-try-on?utm_source=github)

## Try-On API

One endpoint for any product type: clothing, shoes, glasses, jewelry, hats and wigs. No prompts, masks or models to host.

```bash
pnpm add @genlook/api
```

```ts
import { Genlook } from "@genlook/api";
import { readFile } from "node:fs/promises";

const client = new Genlook({ apiKey: process.env.GENLOOK_API_KEY! });

const photo = await readFile("./customer.jpg");
const { imageId } = await client.images.upload(photo, { mimeType: "image/jpeg" });

const result = await client.tryOn.createSync({
  products: [{
    externalId: "hoodie-42",
    title: "Oversized cotton hoodie",
    images: [{ source: { url: "https://cdn.example.com/hoodie.jpg" } }],
  }],
  person: { image: { source: { id: imageId } } },
});
```

- **$0.02 per try-on** on plans, down to $0.015 at volume. Pay as you go also available.
- **10 free credits** on signup. Self-serve keys at [platform.genlook.app](https://platform.genlook.app).
- **8.2 s median** generation time, async with webhooks or polling.
- **End-user records** with a deletion endpoint for privacy requests.
- **MCP server** so try-on works from AI assistants. [Setup](https://genlook.app/docs/tryon-api/mcp)

## Store app

- Try-on button on the product page, installed without theme code.
- Renders in the shopper's language, 50+ covered, under the store's own branding.
- Funnel analytics from impression to add-to-cart, email capture and Klaviyo sync.
- Shopper photos deleted after 7 days and never used to train models.
- Installed on 1,200+ Shopify stores, rated 5.0 on the App Store with the Built for Shopify badge.

## Open source

| Repository | What it is |
| --- | --- |
| [virtual-try-on-api-example](https://github.com/GenlookLabs/virtual-try-on-api-example) | Next.js store demo using the Try-On API through `@genlook/api` |
| [claude-plugins](https://github.com/GenlookLabs/claude-plugins) | Claude Code plugins for virtual try-on from a conversation |
| [scribe-cms](https://github.com/GenlookLabs/scribe-cms) | Typed MDX content for multilingual sites, the CMS behind genlook.app |

## Contact

[hello@genlook.app](mailto:hello@genlook.app) · [Press](https://genlook.app/press) · [LinkedIn](https://www.linkedin.com/company/genlook-virtual-try-on/) · [X](https://x.com/Genlook_app)

Genlook is built by Parakeet Labs SASU, Grenoble, France.
