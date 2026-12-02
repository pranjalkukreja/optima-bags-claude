# Optima Bags plugin for Claude

Order custom-branded bags, apparel and promotional products in bulk, straight from a conversation with Claude.

Optima Bags is a factory in Delhi NCR, India, making bags since 1995. This plugin connects Claude to the live wholesale catalog on [optimabags.com](https://optimabags.com).

## What you can do

- Find products: tote bags, cooler bags, backpacks, caps, beanies, T-shirts, hoodies, mugs and more.
- See your price per piece at your quantity, and where the next price break is.
- Upload your logo from a link or your device.
- See your logo on the product before you buy.
- Get an optimabags.com checkout link with your logo, color, sizes and placement filled in.
- Get gift ideas for an occasion, such as a wedding, team gifts, the holidays or an event, priced at your quantity.
- Get print designs with your names, hashtag or date, then see one on the product.
- Design a custom bag: describe it and get a spec sheet, a price range and a concept image, then send it to the team.
- Order one branded sample first.
- Ask for a quotation on large or custom orders. The team replies by email.

You pay on optimabags.com. The plugin never takes payment.

## What's inside

| Part | Purpose |
| --- | --- |
| Connector `optima-wholesale` | Remote MCP server at `https://mcp.optimabags.com/api/mcp/wholesale`, run by Optima Bags. No login needed. |
| Skill `custom-bulk-order` | Guides Claude through the order: questions, options, pricing, logo, mockup, checkout, quotes, gift ideas, print designs and custom product design. |

The plugin has no local code, hooks or scripts. Everything runs on the remote connector.

## What the connector receives

Claude sends the connector only what a tool needs:

- Your product choices: search words, quantities, colors, branding method, sizes and notes.
- For gift ideas, print designs and custom designs: the occasion, the names, hashtag or date to print, and the design details you give.
- Your logo file, when you upload it or share a link to it. The connector downloads linked logos itself.
- For quote requests and designs you send to the team: your name, email, and the details you add, such as phone, company and country.

The connector returns product data, prices, mockup images, print designs, concept images, spec sheets and optimabags.com checkout links. Quote requests go to the Optima Bags team. Full details are in the [privacy policy](https://optimabags.com/pages/claude-privacy).

## Try it

Ask Claude:

- "I need 200 canvas tote bags with our logo for a conference."
- "Show me cooler bags under $10 a piece for 500 units."
- "Put our logo from acme.com on a black hoodie and show me."
- "We need 3,000 custom jute bags with a 2-color print. Can you get a quote?"
- "Gift ideas for our wedding, 100 guests. Our hashtag is #PriyaAndRahul2027."
- "Design a canvas tote with a zip top and an inner pocket for my bookshop, 200 pieces."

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
