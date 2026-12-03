# Annaveda Organics — Assignment Demo Website

This version is intended only for a college assignment / presentation. It is **not a live store** and cannot collect money or create real deliveries.

## Demo features

- Responsive Annaveda Organics storefront with sample grains, millets and pulses.
- Product search, category filters, cart and quantity controls.
- Checkout form with two simulated choices: Online Payment (Demo) and Cash on Delivery (Demo).
- Online payment can be set to simulate success or failure. No UPI, card, bank, Razorpay or payment gateway is contacted.
- Demo orders are saved in the browser's local storage and displayed on the Your Orders page.
- No real order fulfilment, shipping, payment collection or refund is performed.

## Run the assignment locally

1. Install Node.js (LTS).
2. Open this project folder in Terminal / VS Code.
3. Run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Publish a public demo link

1. Upload this folder to a GitHub repository.
2. Import that repository into Vercel: https://vercel.com.
3. Use build command `npm run build` and output directory `dist`.
4. Deploy and share the generated public URL with your classmates/teacher.

No Supabase or Razorpay account is needed for the demo checkout. Demo orders are stored in the visitor's browser only; they are not shared between different devices or users.

## Important

All product names, images, prices, stock and checkout results are sample/demo data. Do not accept real payments or claim that orders will be delivered. The Supabase and Razorpay integration from the production starter is not used by this demo checkout.
