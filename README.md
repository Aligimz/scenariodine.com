# SCENARIO | سيناريو

An Arabic-first bilingual menu and reservation site for the SCENARIO restaurant and café. Guests can browse the published menu, view product details, and request a table. The owner manages menu content, restaurant settings, reservations, and a printable QR code from a protected dashboard.

## Run

The project uses the existing Replit workflows:

- Web app: `pnpm --filter @workspace/scenario-menu run dev`
- API server: `pnpm --filter @workspace/api-server run dev`
- Typecheck: `pnpm run typecheck`
- Build: `pnpm run build`

The app uses the project's PostgreSQL database. Its schema is defined in `lib/db/src/schema/scenario.ts`. Development schema changes are applied with:

```sh
pnpm --filter @workspace/db run push
```

Replit applies managed production database schema changes when the app is published.

## Admin access

1. Add the secret `SCENARIO_ADMIN_PASSWORD` in Replit Secrets (never commit it).
2. Open the "دخول الإشراف" link in the site footer, or go to `/admin`, and enter the password.

Sessions last 12 hours and end when the browser tab closes. Five wrong attempts lock that address out for 15 minutes. Change the password by updating the secret and restarting the API server.

## Guest reviews and photos

Guests can send a star rating with a comment and upload a photo (JPG/PNG/WebP, max 10 MB) from the homepage. Everything starts as "pending" and only appears publicly after the admin approves it under "الآراء والصور". Published photos have a Share button (native share sheet on phones, otherwise download + copied hashtags) so guests can post to Instagram. Set the restaurant's Instagram link in settings.

## Menu content

The nine requested categories are preloaded. No sample products or prices are included; add real menu items from `/admin`. Product descriptions, prices in IQD, images, ingredients, add-ons, availability, and feature badges are persisted in PostgreSQL.

Image uploads use App Storage. Product and restaurant images are stored there; the database stores only their public image paths.

## Reservations and WhatsApp

Reservation requests are validated and saved in PostgreSQL. Configure the restaurant's WhatsApp number and contact details in the admin settings to enable the customer-facing WhatsApp action.

## QR code

The dashboard generates a QR code for the public `/menu` page on the current site origin. Download the image as PNG or a print-ready PDF. Keep the site's public menu URL stable after printing table QR codes.
