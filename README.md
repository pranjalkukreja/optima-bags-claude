# Optima Bags plugin for Claude

Order custom-branded bags, apparel and promotional products in bulk, straight from a conversation with Claude.

Optima Bags is a factory in Delhi NCR, India, making bags since 1995. This plugin connects Claude to the live wholesale catalog on [optimabags.com](https://optimabags.com).

## What you can do

- Find products: tote bags, cooler bags, backpacks, caps, beanies, T-shirts, hoodies, mugs and more.
- See your price per piece at your quantity, and where the next price break is.
- Upload your logo from a link or your device.
- See your logo on the product before you buy.
- Get an optimabags.com checkout link with your logo, colour, sizes and placement filled in.
- Order one branded sample first.
- Ask for a quotation on large or custom orders. The team replies by email.

You pay on optimabags.com. The plugin never takes payment.

## What's inside

| Part | Purpose |
| --- | --- |
| Connector `optima-wholesale` | Remote MCP server at `https://mcp.optimabags.com/api/mcp/wholesale`, run by Optima Bags. No login needed. |
| Skill `custom-bulk-order` | Guides Claude through the order: questions, options, pricing, logo, mockup, checkout, quotes. |

The plugin has no local code, hooks or scripts. Everything runs on the remote connector.

## What the connector receives

Claude sends the connector only what a tool needs:

- Your product choices: search words, quantities, colours, branding method, sizes and notes.
- Your logo file, when you upload it or share a link to it. The connector downloads linked logos itself.
- For quote requests: your name, email, and the details you add, such as phone, company and country.

The connector returns product data, prices, mockup images and optimabags.com checkout links. Quote requests go to the Optima Bags team. Full details are in the [privacy policy](https://optimabags.com/pages/claude-privacy).

## Try it

Ask Claude:

- "I need 200 canvas tote bags with our logo for a conference."
- "Show me cooler bags under $10 a piece for 500 units."
- "Put our logo from acme.com on a black hoodie and show me."
- "We need 3,000 custom jute bags with a 2-colour print. Can you get a quote?"

## Good to know

- Minimum order: 25 pieces plain, 50 pieces with your logo. Some products start higher.
- Orders above 1,000 pieces are quoted by the team.
- Shipping is calculated at checkout by weight and destination.
- After you order, Optima emails a digital proof within 24 hours. Nothing goes into production until you approve it.

## Help

Guide: [optimabags.com/pages/claude](https://optimabags.com/pages/claude)

Email info@optimabags.com · WhatsApp +91 9811161182

## License

MIT. See [LICENSE](LICENSE).
