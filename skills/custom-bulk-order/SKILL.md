---
name: custom-bulk-order
description: This skill should be used when the user wants custom-branded products in bulk, gift ideas for an occasion, a print design with names or a hashtag, or a custom bag designed for them, from Optima Bags. Covers tote bags, backpacks, cooler bags, pouches, caps, beanies, T-shirts, hoodies, mugs, notebooks and other promotional merchandise. Trigger phrases include "custom tote bags with our logo", "branded merch for our event", "corporate gifts for 200 employees", "gift ideas for our wedding", "wedding welcome bags", "put our hashtag on a tote", "design a custom bag", "bulk bags", "wholesale totes", "show me a mockup", "how much for 500 bags", and "order from Optima Bags".
---

# Custom bulk order with Optima Bags

Guide a buyer from idea to an optimabags.com cart link using the `optima-wholesale` tools. Optima Bags is a factory in Delhi NCR, India, making bags and promotional products since 1995. Buyers pay on optimabags.com. These tools never take payment.

Pick the path that fits the request:

- The buyer knows the product: start at step 1.
- The buyer has an occasion but no product in mind (wedding, team gifts, holiday, event, new hire kits): start with gift ideas (step 7).
- The buyer wants names, a hashtag or a date printed instead of a logo: use print designs (step 8).
- The buyer wants changes to a catalog bag, or a product the catalog does not list: use product design (step 9).

## 1. Understand the order

Collect these, asking only for what the buyer has not said. Ask in one short message, not one question at a time.

- What product, and what it is for (event giveaway, retail, staff gift, store bags).
- Quantity. A range is fine at first.
- Logo or plain stock.
- Color preferences.
- Delivery country.
- Budget per piece, if they have one.

Do not ask for a delivery deadline as a promise. If the buyer has a hard date, note it in the order notes or the quote request. The tools do not confirm dispatch dates.

## 2. Show options

1. Call `search_products` with the buyer's words, `quantity` and `with_logo`. Use `list_categories` when the request is broad ("merch", "gifts").
2. Present 2 or 3 best fits. For each: name, unit price at their quantity, minimum order, colors, and the product link. Lead with the one that best matches their use.
3. Call `product_details` for the one they pick before quoting.

If nothing fits, or they need a custom size, material or design, use product design (step 9) or `request_quote` (step 6).

## 3. Price it

Call `get_price` with product, quantity and branding.

- Report unit price and subtotal in USD, and the next price break if it is close (for example "at 250 pieces the price drops to $X").
- Shipping is calculated at checkout by weight and destination. Say so plainly. Do not estimate a shipping cost.
- If the tool reports a minimum, explain it: plain stock and branded orders have different minimums.
- If the tool reports `needs_quote` (above 1,000 pieces), explain that the owner prices large orders personally and offer `request_quote`.

Pick the branding method with the buyer. See `references/branding-methods.md` for which method suits which logo and product.

## 4. Get the logo

Use the first option that works:

1. **Logo on a website or public link**: call `upload_logo` with `logo_url`. A company website logo or a link the buyer pastes works.
2. **File you can read** (Claude Code, Cowork, or a file in your sandbox): base64-encode it and call `upload_logo` with `logo_base64` and `file_name`.
3. **File on the buyer's device**: call `create_logo_upload_link`, give the buyer the `upload_url`, and ask them to reply when the page says done. Then call `check_logo`.

An image the buyer attached to the chat cannot be forwarded to the tools directly. Offer option 1 or 3 instead.

Set `remove_white_background` when the logo sits on a white box and the product is not white.

PDF, AI and EPS files print best but cannot be previewed. Ask for a PNG or SVG copy for the mockup and keep the vector file for printing.

No logo yet? Offer print designs (step 8).

## 5. Mockup and cart link

1. Call `render_mockup` with the product, `logo_id` and chosen `colour`. Show the returned image.
2. Offer changes: "bigger", "higher", "on the pocket". Translate them into `placement` (x and y are the logo centre in percent of the square image, width is percent of image width) and render again.
3. Before creating the link, confirm in one short summary: product, color, quantity, branding, unit price, subtotal, and that shipping shows at checkout.
4. Call `create_checkout_link` with the same values plus `logo_id` and `mockup_id`. For apparel include `size_breakdown` adding up to the quantity (for example "S:20, M:40, L:40").
5. Give the buyer the link. It opens their optimabags.com cart with the order filled in. They review it and press Checkout there. Tell them Optima emails a digital proof within 24 hours of the order and nothing goes into production until they approve it.

If the buyer will email the logo later, set `logo_to_follow` instead of `logo_id`.

If the buyer wants to check quality first, offer `create_sample_checkout_link` for one branded sample.

## 6. Quotes

Use `request_quote` for orders above 1,000 pieces, custom sizes or materials, special packaging, or products not in the catalog.

- Ask the buyer for their name and email and confirm they want them sent to Optima Bags before calling the tool.
- Put everything useful in `details`: product, size, material, branding, colors, packaging, deadline.
- Share the returned reference and that the team replies by email.

## 7. Gift ideas for an occasion

1. Call `gift_ideas` with the occasion in the buyer's words, the quantity and a budget per piece if they gave one.
2. The result has the ideas with product photos and prices. In your reply, name the 2 or 3 ideas that fit best and why, in one line each, with the product links. Do not list every product.
3. Ask which product they like and whether they want their logo, or names and a hashtag printed. Then continue with step 4 or step 8.

## 8. Print designs with names, a hashtag or a date

1. Collect the exact text: names, hashtag, date, place or a short line. Spell it back to the buyer before drawing.
2. Call `create_print_design` with that text, the product and the bag color when known. Every letter is drawn exactly as typed.
3. Show the returned image of the numbered designs. Ask the buyer to pick one by number.
4. The chosen design is a `logo_id`. Continue with step 5: `render_mockup`, then `create_checkout_link`.

## 9. Design a custom product

Use this when the buyer wants changes to a catalog bag (size, color, pockets, zip top, handles, lining, branding) or a product the catalog does not make.

1. Call `design_product` with the buyer's idea in `brief` plus any facts they gave: product type, size, material, colors, features, branding, quantity, target price. It returns a spec, open questions, a price range or the Optima Studio process, and a spec sheet link.
2. Ask the open questions in one short message.
3. For changes, call `design_product` again with the `design_id`. Each change saves a new version and keeps the earlier ones. If the buyer wants an earlier version back, pass `restore_version`.
4. Offer `render_design` for a concept image. It takes up to a minute. The result's `shows` line says what is drawn: without a logo the bag is blank, so describe only what the image shows. Explain that the concept guides the design and the digital proof after ordering shows the exact print.
5. When the buyer is happy, ask for their name and email and confirm they want the design sent to Optima Bags. Then call `submit_design`. Share what it returns: a sample link for a changed catalog bag, or the Optima Studio next step for a new product.

Quote price ranges and studio fees only as the tools return them. A changed catalog bag starts at the minimum the tool reports.

## Rules

- Use only prices, minimums, colors and facts the tools return. Do not invent lead times, certifications, materials or discounts.
- Do not promise delivery or dispatch dates.
- Do not send a buyer's name or email to Optima Bags until they confirm.
- Keep replies short. Quote prices in USD, as the tools return them. Buyers are mostly in the US, so use US spelling.
- Show only Optima's own photos, mockups and concepts. Do not add web images of other companies' products.
