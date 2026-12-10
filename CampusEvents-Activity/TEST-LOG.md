# TODO 12 · Test Log and Reflection

Name: Clarenze Angelo G. Valderrama  Section: COM242  Date: December 7, 2026

Device or emulator used (name and API level): emulator-5554 (API 34)
Does it have a map app? (yes / no / tested both): yes

## Self-check result

LabSelfCheckTest: 8 / 8 passed. All tests passed successfully.

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila | Details: Campus Tech Expo · Seats: 40 · National University Manila | Yes |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | Seats: 0 | Yes |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | Error on title, stays on form | Yes |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | Error on seats, stays on form | Yes |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | Error on seats, stays on form | Yes |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled | Seats unavailable · Venue unavailable · map button disabled | Yes |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | Map app opens | Yes |

Screenshots attached (file names): event_details_screenshot.png

## Reflection (3–5 sentences)

Name: Clarenze Angelo G. Valderrama
Section: COM242

Explain:
1. Why does opening Event Details use an **explicit** Intent?
   answer: Opening `EventDetailsActivity` requires an explicit Intent because we are navigating between specific screens within our own application where the target component is precisely known. By directly passing `EventDetailsActivity.class` to the Intent constructor, we guarantee that the Android system delivers the payload directly to our receiver activity. This eliminates any ambiguity or external interception, ensuring secure and predictable intra-app navigation.

2. Why does opening the venue use an **implicit** Intent?
   answer: Opening the venue location uses an implicit Intent because we do not want to hardcode a specific map application or navigation component. Instead, we declare an action (`Intent.ACTION_VIEW`) alongside a standardized data URI (`geo:0,0?q=...`), allowing the Android system to query package manager for any installed app capable of handling geographic queries. This empowers the user to choose their preferred map application dynamically while keeping our app decoupled from external mapping implementations.

3. How does the receiver tell **0 seats** apart from **missing** seat data?
   answer: The receiver differentiates between an actual `0` seat count and completely missing seat data by utilizing `-1` as the default fallback sentinel in `getIntExtra(IntentKeys.SEATS, -1)`. Since `0` is a valid, intentional input for an event with no available seats, returning `0` by default would falsely treat missing data as zero seats. Providing `-1` allows the receiver to check if the extra is absent and show `"Seats unavailable"`, while a valid `0` correctly results in `"Seats: 0"`.



