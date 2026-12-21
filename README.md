# Traditional Touch Android Shopping App — Starter v1.1

Flutter starter app for Traditional Touch.

## Included
- Six initial catalogue products
- Shop, search, product details and local cart
- Admin tab to add, edit, hide/show and delete products
- Product photo upload from the device gallery
- Local persistence of catalogue edits on the device

## Run
1. Install Flutter SDK and Android Studio.
2. From this directory run `flutter pub get`.
3. Run on an Android device/emulator with `flutter run`.

## Important production work still required
The admin panel in this starter is a local prototype, not a secure multi-user backend. Before public release, add authenticated admin access, cloud image storage and a database/API so product changes sync to all customers. Also configure checkout/payment gateway, shipping, privacy policy, customer support and Play Store compliance. Do not use this prototype to accept real payments or customer orders.
