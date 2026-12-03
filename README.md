# Mess Tokens

A mobile-first app for tracking mess tokens and meals. It works fully offline and stores all data on your device.

## Features

- **Token balance:** Each month has a token limit (December and May: 5,000; January to April: 7,000). The remaining balance is always shown in a bar at the bottom.
- **Meal bar:** Breakfast, Lunch, Snacks and Dinner are shown at the top. By default the bar follows the device time, including the weekend timings. Tap a meal to view it manually, or tap Auto to return to device time.
- **Menu:**
  - Single click an item to see its price.
  - Double click (or double tap) an item to deduct its price from the token balance.
  - Use the search bar to find items in the current meal.
- **Estimate:** Search the whole menu, add items, adjust quantities and see the estimated total. Estimates do not deduct tokens.
- **Manage menu:** Add items, change prices or delete items.
- **History:** A day-by-day list of what was eaten and what was spent, with daily and monthly totals.
- **Gallery:** Upload food photos and tag the menu items in each one.
- **Account:** Create an account at any time without losing existing data. Accounts are stored on the device only.

## Meal timings

| Meal      | Weekdays         | Weekends          |
|-----------|------------------|-------------------|
| Breakfast | 7:00 to 9:00 AM  | 7:30 to 9:15 AM   |
| Lunch     | 12:00 to 2:00 PM | 12:30 to 2:15 PM  |
| Snacks    | 5:00 to 6:00 PM  | 5:00 to 6:00 PM   |
| Dinner    | 7:00 to 9:00 PM  | 7:00 to 9:00 PM   |

## Usage

1. Open `index.html` in a browser.
2. Use the three-line menu (top left) to switch months or open other sections.
3. On a phone, use the browser's "Add to Home Screen" option to run it like an app.

## Notes

- One token is equal to one rupee. A deduction removes the item's price from the month's balance.
- Lunch and dinner prices were read from the menu photo and should be checked. Breakfast and snack items start at 0 and need their prices set in Manage menu.
- All data is stored in the browser's local storage. Clearing the site data for the page will erase it.
- Accounts are local only and do not sync between devices.

## Running on GitHub Pages

1. Go to **Settings > Pages** in the repository.
2. Choose the `main` branch and save.
3. Open the link GitHub shows, for example `https://yourname.github.io/mess-tokens/`.
