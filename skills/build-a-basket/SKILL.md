---
name: build-a-basket
description: Build a Boutique basket and get a checkout link. Use when someone is ready to buy, or wants a monthly delivery.
---

# Build a basket

1. Agree the products and quantities. Use search_products for the exact id or slug of each.
2. Call create_basket. Pass subscribe true on a line only when the person asked for it every month.
3. Read the summary back: each line, the total, the delivery choices and anything that could not be added.
4. Give them checkout_url. They pay there.

## Always

- Take the price and the stock from the tool's answer, never from memory.
- Say what a product is and what its page says about it. Do not promise that it treats a condition.
- Someone who is pregnant, takes regular medicine or has a health condition should check with a doctor first. Offer a phone GP through find_care.
- The person pays at The Wellness checkout. Never ask for a card or an address.
