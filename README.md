# RayneX Store — Final source package

Premium black-and-white, bilingual (Bangla/English) single-vendor storefront for Netlify + Supabase.

## Already configured in this project
- Supabase client reads `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` from Netlify environment variables.
- Product catalogue reads from `public.products`.
- Checkout creates orders in `public.orders`.
- Admin sign-in uses Supabase Auth; admin product/order/delivery actions rely on Supabase RLS policies.
- Delivery settings read/write `public.delivery_settings`.
- Netlify SPA redirect is included in `netlify.toml`.

## Netlify build settings
- Build command: `npm run build`
- Publish directory: `dist`

## Required Netlify environment variables
Set these in Netlify → Site configuration → Environment variables:
- `VITE_SUPABASE_URL` = your Supabase Project URL
- `VITE_SUPABASE_ANON_KEY` = your Supabase publishable/anon key

Never put the Supabase `service_role` key in frontend code or Netlify frontend variables.

## Expected Supabase tables
The project expects the RayneX Store SQL setup already run in Supabase:
- `products`: `id`, `name`, `category`, `price`, `stock`, `image`, `tag`, `active`, `created_at`
- `orders`: `id`, `order_number`, `customer`, `phone`, `address`, `items` (jsonb), `total`, `shipping`, `payment`, `status`, `created_at`
- `delivery_settings`: `id`, `inside_dhaka`, `outside_dhaka`, `free_delivery`, `updated_at`

Public access should be limited to viewing active products, viewing delivery settings, and inserting orders. Admin read/write operations must be protected by RLS policies restricted to the intended admin account. Confirm policies in Supabase before accepting live orders.

## Important limitations
- bKash and Nagad are currently saved as payment-method selections on an order. This package does not process online payments; a merchant account and payment-gateway API integration are required for that.
- This is a source ZIP for GitHub/Netlify, not a prebuilt `dist` folder. Netlify builds it using the settings above.
- Build could not be verified in this environment because dependency installation timed out. After replacing the GitHub repository contents, let Netlify run the build and check its deploy log before sharing the store publicly.
