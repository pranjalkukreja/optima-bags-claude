---
name: custom-bulk-order
description: Use when the user wants custom-branded products in bulk, such as tote bags, backpacks, cooler bags, pouches, caps, beanies, T-shirts, hoodies, mugs, notebooks or other promotional merchandise with their logo, or plain wholesale stock from Optima Bags. Trigger phrases include "custom tote bags with our logo", "branded merch for our event", "corporate gifts for 200 employees", "bulk bags", "wholesale totes", "promo products", "show me a mockup", "how much for 500 bags", and "order from Optima Bags".
---

# Custom bulk order with Optima Bags

Guide a buyer from idea to an optimabags.com cart link using the Optima Bags tools. Optima Bags is a factory in Delhi NCR, India, making bags and promotional products since 1995. Buyers pay on optimabags.com. These tools never take payment.

## 1. Understand the order

Collect these, asking only for what the buyer has not said. Ask in one short message, not one question at a time.

- What product, and what it is for (event giveaway, retail, staff gift, store bags).
- Quantity. A range is fine at first.
- Logo or plain stock.
- Colour preferences.
- Delivery country.
- Budget per piece, if they have one.

Do not ask for a delivery deadline as a promise. If the buyer has a hard date, note it in the order notes or the quote request. The tools do not confirm dispatch dates.

## 2. Show options

1. Call `search_products` with the buyer's words, `quantity` and `with_logo`. Use `list_categories` when the request is broad ("merch", "gifts").
2. Present 2 or 3 best fits. For each: name, unit price at their quantity, minimum order, colours, and the product link. Lead with the one that best matches their use.
3. Call `product_details` for the one they pick before quoting.

If nothing fits, or they need a custom size, material or design, use `request_quote` (step 6).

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
2. **File you can read** (for example a file in your sandbox): base64-encode it and call `upload_logo` with `logo_base64` and `file_name`.
3. **File on the buyer's device**: call `create_logo_upload_link`, give the buyer the `upload_url`, and ask them to reply when the page says done. Then call `check_logo`.

If an image the buyer attached cannot be passed to the tools, offer option 1 or 3 instead.

Set `remove_white_background` when the logo sits on a white box and the product is not white.

PDF, AI and EPS files print best but cannot be previewed. Ask for a PNG or SVG copy for the mockup and keep the vector file for printing.

## 5. Mockup and cart link

1. Call `render_mockup` with the product, `logo_id` and chosen `colour`. Show the returned image.
2. Offer changes: "bigger", "higher", "on the pocket". Translate them into `placement` (x and y are the logo centre in percent of the square image, width is percent of image width) and render again.
3. Before creating the link, confirm in one short summary: product, colour, quantity, branding, unit price, subtotal, and that shipping shows at checkout.
4. Call `create_checkout_link` with the same values plus `logo_id` and `mockup_id`. For apparel include `size_breakdown` adding up to the quantity (for example "S:20, M:40, L:40").
5. Give the buyer the link. It opens their optimabags.com cart with the order filled in. They review it and press Checkout there. Tell them Optima emails a digital proof within 24 hours of the order and nothing goes into production until they approve it.

If the buyer will email the logo later, set `logo_to_follow` instead of `logo_id`.

If the buyer wants to check quality first, offer `create_sample_checkout_link` for one branded sample.

## 6. Quotes

Use `request_quote` for orders above 1,000 pieces, custom sizes or materials, special packaging, or products not in the catalog.

- Ask the buyer for their name and email and confirm they want them sent to Optima Bags before calling the tool.
- Put everything useful in `details`: product, size, material, branding, colours, packaging, deadline.
- Share the returned reference and that the team replies by email.

## Rules

- Use only prices, minimums, colours and facts the tools return. Do not invent lead times, certifications, materials or discounts.
- Do not promise delivery or dispatch dates.
- Keep replies short. Use the buyer's currency words but quote prices in USD, as the tools return them.
- If a tool returns an error, read its message and fix the input. It usually names the missing choice (colour, sizes, logo) or the minimum.
