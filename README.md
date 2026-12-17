# The Coffee Links Web

Browse the coffee menu, customize a drink and review the bill in a Next.js web app. The project also includes membership screens and a staff dashboard with sample orders.

## Try the menu locally

Use Node.js 20.9 or newer and npm. From the repository root, run

```sh
npm ci
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:9 \
NEXT_PUBLIC_SUPABASE_ANON_KEY=local-test-placeholder \
npm run dev
```

1. Open the [menu](http://localhost:3000/menu) and select **Latte**.
2. Choose **M** and **50%** sugar, then select **Add to Order**.
3. Open the [cart](http://localhost:3000/cart). The bill shows one latte at $4.50. Reload the page to see the saved choices.

The cart uses browser storage. With `NEXT_PUBLIC_API_URL` unset, checkout uses the [local order route](src/app/api/orders/create/route.ts). It returns a simulated order ID. No payment is processed.

## Configuration

The example uses placeholder Supabase settings for browsing the interface. Sign-in and sign-up require a configured project. Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in `.env.local` to use that project. Next.js exposes these values to the browser, so keep service keys out of them.

The menu loads images from external hosts. The build downloads fonts through Next.js. [Membership](http://localhost:3000/membership) and the [staff dashboard](http://localhost:3000/staff/dashboard) are separate routes. Their availability depends on the current session.

## Development

- `npm run lint` checks the source.
- `npm run dev` starts the development server.
- `npm run build` checks types and creates the production build. The current [sales chart formatter](src/components/admin/SalesReport.tsx#L51) expects a number, while Recharts can pass an undefined value. To build locally, change the formatter to accept both cases.

```tsx
formatter={(value: number | undefined) => value === undefined ? "—" : formatVND(value)}
```

After the build succeeds, run `npm run start`. Provide any public environment variables before building.
