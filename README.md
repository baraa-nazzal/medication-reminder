# Medication Diary

A phone-friendly web app that helps care-home staff keep track of medicines, record blood sugar and blood pressure, and hand over between shifts. It works offline in the browser. The interface is in Arabic and English: use the 🌐 button at the top to switch (the choice is saved in the browser).

> **Status: prototype.** I showed it to the staff of an elderly care home in Jenin on 5 December 2026, and they welcomed the idea. It has **not** been used with real residents. Every name, medicine and reading in this repository and in the screenshots is **demo data**. Please do not enter real resident information.

## Why I built it

I volunteered 120 hours at an elderly care home in Jenin (May to October 2026) and saw that staff tracked medicines on paper. The internet in the home is unreliable, so an app that needs a connection would not work there.

## Screenshots (demo data)

![Today's doses, with doses waiting to be recorded](screenshots/01-today-doses.png)
*Today's doses: one tap records a dose as given or not given.*

![List of demo residents](screenshots/02-residents.png)
*Residents list with search and a file for each resident.*

![Readings screen asking to choose a resident first](screenshots/03-readings-choose-resident.png)
*Readings: the resident must be chosen first, so a value cannot be saved for the wrong person.*

![Blood sugar chart with upper and lower limits](screenshots/04-readings-chart.png)
*Blood sugar chart with the limits set for the resident (demo values).*

## What it does

- Dose schedules per resident, with in-app alerts for due and late doses
- One-tap "given" or "not given", with a reason
- Blood sugar and blood pressure log with a chart and warning limits
- Appointments, tasks and shift handover notes
- Printable report and a backup file
- Several users with a personal PIN, and an activity log
- A "Load demo data" button, so it can be tried without any real information

## What I built myself, and what AI helped with

After watching how the staff worked, I decided what the app should do, tested it, and kept changing it. I used AI tools to help write the code. I can explain the main decisions below, but I cannot yet write every part from scratch.

## One technical decision: offline first

The app saves everything in the phone's browser first, so it keeps working without internet. The trade-off is that the data lives only on that one phone and browser.

## Local data, and alerts that are not guaranteed

- **This public demo is local-only.** Cloud sync is switched off and the page makes no network requests. Data is kept in your browser's local storage on your device. Clearing the browser's site data deletes it, so use the Backup button if you want to keep anything.
- **Alerts are not guaranteed in the background.** In-app alerts work while the page is open and the screen is on. A web page cannot be relied on to ring when it is closed or the phone is locked, and iPhone and Android behave differently.

## About sync

I added an optional sync feature to a separate prototype so staff could eventually share records across devices. The public demo stores sample data locally in the browser. In this public copy the cloud code is switched off inside the app itself, so it makes no network requests, even if the browser holds old cloud settings. The care home welcomed the idea when I presented it on 5 December 2026. They did not ask for sync, and the app has not been used with real residents.

## Testing I did

**Phone-sized screen (Chrome, touch emulation, network blocked):** dose given and not given with a reason, resident choice before any reading can be saved, clearing typed values when the resident changes, a new sugar reading on the chart, and data still there after reloading the saved file.

**Real iPhone, 8 December 2026 (live GitHub Pages link, opened from inside the Telegram app):** I created a test manager, saved a blood pressure reading and a sugar reading, and added a task, all with demo values. I then turned on airplane mode with Wi-Fi off, closed the page and opened the link again. It opened, still showed the test manager, and kept the saved data.

**Not yet checked:** the Safari app itself on an iPhone, other phones and browsers, and a long trial. Note that the first visit needs an internet connection to load the page.

## Try it

1. Download `index.html` and open it in Chrome or Safari. On an iPhone it is easier to open it from the free Documents app.
2. The first time, choose any test manager name and a 4 to 8 digit test PIN, and save the recovery code it shows.
3. On the home screen press **Load demo data**.
4. Open **Doses** and record a dose. Open **More > Readings**, choose a resident, and save a blood sugar value.

## Known limits

- Not tested with real residents or in a long trial
- Arabic interface only
- Data stays in one browser on one device
- Alerts are not guaranteed when the page is closed or the phone is locked

## Next steps

- Improve the app with the care-home staff's guidance
- Simplify the screen for giving doses
- Try it with a small group of staff, on paper first, before any real use
