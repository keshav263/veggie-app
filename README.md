# veggie-app

A grocery shopping app for iOS and Android, built with React Native and Expo. Shoppers can browse categories, search products, build a cart, pick a delivery address, and look up recipes. The back end is veggie-backend.

Demo: https://www.keshavchhaparia.in/projects

## Status

A personal project. The app is not published to any app store. The back end address in the code was a temporary tunnel and needs to be replaced before the app can reach a server.

## Features

- **Sign-in:** a start screen, sign in and sign up, one-time codes by phone number or by email, and sign-in with Google or Facebook.
- **Browse and search:** a home screen with a carousel, categories and all products, plus a search screen.
- **Product pages:** product detail sheets with quantity and weight choices.
- **Cart and checkout:** view the cart, choose a payment method, check out, and see a confirmation screen.
- **Addresses and location:** save delivery addresses, use the live location or search for a location, and add extra details to an address.
- **Profile:** change the username and phone number, and manage saved addresses.
- **Recipes:** browse recipe categories and open individual recipes.

## Stack

- React Native with Expo SDK 40
- Redux for state (auth, cart, products, orders, payments and profile)
- React Navigation for the auth, home, search, cart, recipe and profile flows
- Custom fonts (Oswald and Yellowtail)

## Project layout

- App.js: entry point
- src/navigator: the auth and main flow navigators
- src/screens: one folder per area (Auth, Flow with Home, Search, Cart, Profile and Recipe)
- src/components: shared UI, such as product items, the cart bill and address pickers
- src/store: Redux actions and reducers
- src/hooks: location and search hooks
- src/constants/url.js: the back end address

## Running it

You need Node.js and the Expo tools. Expo SDK 40 is old, so an older Node version may be needed.

~~~
npm install
npx expo start
~~~

Before running, set the back end address in src/constants/url.js to the URL of your veggie-backend server.

## Notes

- Keep sign-in keys (for example the Google and Facebook client IDs) out of the code. Use environment settings or Expo configuration.
