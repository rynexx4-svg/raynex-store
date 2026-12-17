# RayneX Store — Supabase-connected source package

## Netlify deployment (GitHub import)
1. Upload this entire folder to a GitHub repository.
2. In Netlify choose **Add new project → Import an existing project → GitHub** and select that repository.
3. Build command: `npm run build`; publish directory: `dist`.
4. In Netlify Site configuration → Environment variables, add:
   - `VITE_SUPABASE_URL` = your Supabase Project URL
   - `VITE_SUPABASE_ANON_KEY` = your Supabase Publishable/anon key
5. Deploy, then use the Admin button and sign in with the Supabase Auth admin user.

## Supabase tables expected
- `products`: id, name, category, price, stock, image, tag, active, created_at
- `orders`: id, order_number, customer, phone, address, items (jsonb), total, shipping, payment, status, created_at
- `delivery_settings`: id, inside_dhaka, outside_dhaka, free_delivery, updated_at

Enable RLS and apply the admin-only policies already configured in your Supabase project. Public storefront needs SELECT on active products, INSERT on orders, and SELECT on delivery settings. Admin email policies should restrict product/order/settings management to `rynexx4@gmail.com`.

## Important limitations
- This is a source package; Netlify must build it from GitHub (do not use Netlify Drop on the source folder).
- bKash/Nagad are payment-method labels only; online payment gateway processing is not integrated.
- Product image URLs are supported; file upload/storage is not integrated.
- Before public launch, test checkout, RLS policies, admin CRUD and order status updates on the deployed site.
- Never expose a Supabase service-role key in the frontend. Use only the publishable/anon key.
