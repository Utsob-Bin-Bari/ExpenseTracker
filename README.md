# ExpenseTracker

A personal expense tracker for iOS and Android, built with Expo. Everything stays on the device: no backend, no account.

## Features

- **Expenses:** add, edit and delete, each with an amount, description, category and date.
- **Categories:** custom name, colour and icon, with a monthly budget for each.
- **Budget tracking:** a progress bar per category showing how much of the budget is spent.
- **Dashboard:** total spending, a pie chart of spending by category, and recent expenses.
- **Yearly view:** a bar chart of spending month by month.
- Light and dark themes.

## Stack

- **Expo** with **expo-router** (tabs and modal routes) and **TypeScript**
- **Zustand** with persist middleware on AsyncStorage for local storage
- **react-hook-form** + **zod** for form validation
- **react-native-svg** for hand-built pie and bar charts, **Reanimated** for motion
- **react-native-keyboard-controller** for keyboard-aware forms, **HugeIcons** for icons

## Architecture

Layered, with screens kept out of the route files:

```
app/                       routes only: (tabs) and (modals)
lib/
  application/             stores (Zustand), validators (zod), providers and contexts
  infrastructure/utils/    budget, category and date helpers
  presentation/            screens, components (charts, cards), form hooks, styles
```

## Run it

```bash
bun install          # or npm install
npx expo run:ios     # or: npx expo run:android
```
