# Vehicle Shutdown Proof — Design

Date: 2026-12-10
Status: draft, waiting for approval

## Intent

New vehicles are shutting off while being driven. Owners take them to the
dealer, the dealer finds no trouble codes, can't make it happen on a test
drive, and writes "could not duplicate." The owner has no proof.

This tool turns a driving log into proof. It finds each shutdown in the log
and builds a dated, plain-English report the owner can hand to a service
manager, and later to the manufacturer if needed. The goal is to push the
dealer to a fix, not to diagnose the car.

## Who uses it

- **Owner:** not technical. Records drives with a phone, then drops the log
  file into the tool and prints or saves the report.
- **Reader of the report:** a dealer service manager or a manufacturer case
  worker. Skeptical and busy. The report must be fast to read and hard to
  dismiss.

## Goals

1. Read a CSV (spreadsheet text file) log exported from the Car Scanner app
   (iPhone and Android).
2. Find every shutdown in the log automatically.
3. For each shutdown, show the date, time, speed, and readings from about
   60 seconds before to 30 seconds after, as a chart and in plain words
   ("At 4:12:07 PM, at 38 mph, engine speed fell from 1,850 RPM to 0 in
   2 seconds. Battery voltage was 14.1 V just before.").
4. Combine several logs (several drives, several days) into one report, so
   the report shows the problem repeating.
5. Add public evidence: the number of NHTSA (the federal vehicle safety
   agency) complaints about stalling or shutting off for the same year,
   make, and model, plus open recalls.
6. Make the report printable and saveable as a PDF from the browser.
7. Include a setup guide for owners: which adapter to buy, how to set up
   Car Scanner, which readings to record, and how to export the log.

## Non-goals

- Recording data from the car. Car Scanner does the recording.
- Finding the cause of the shutdown.
- Manufacturer-only data (transmission, body, or battery-monitor modules).
- Legal advice, lemon law guidance, or letters to the dealer.
- Accounts, servers, or storing anyone's data.

## Anti-goals (would make this a failure even if it works)

- **Overstating.** The report must never claim a cause or say more than the
  data shows. One overstated line lets the dealer dismiss the whole report.
- **False alarms.** Calling a normal stop (parking, auto start-stop at a
  light) a "shutdown." This also destroys credibility.
- **Sending owner data anywhere.** Logs contain times and, if recorded,
  locations. They stay on the owner's device.
- **Needing technical skill.** If an owner has to edit a file or pick
  column names by hand in the normal case, it has failed.

## Constraints

- Car Scanner only records while the app is open. Owners must start
  logging before each drive. The setup guide must say this plainly.
- iPhones only work with Bluetooth Low Energy (BLE) or Wi-Fi adapters, not
  classic Bluetooth ones. The guide must name adapter types that work on
  both phone types.
- Car Scanner names each CSV column after the reading the owner chose
  ([Car Scanner docs](https://www.carscanner.info/?p=188)). The exact
  header and time format are **not confirmed**. The tool must match columns
  by name (for example any column containing "RPM" or "Engine speed") and
  show a clear error when it can't find the ones it needs.
- NHTSA's complaints and recalls lookups are free and need no key. It is
  **not confirmed** that a browser page can call them directly (this
  depends on CORS, a browser rule about which sites a page may fetch from).
  My build environment can't reach NHTSA either. If the live call fails,
  the report shows a link to the NHTSA search page for that vehicle instead.
- Dealers sometimes blame plug-in devices. The guide tells owners to
  unplug the adapter when parking for long periods and before service
  visits.

## Approaches considered

1. **Report builder on top of an existing scanner app (picked).** The owner
   records with Car Scanner and a cheap adapter. This tool reads the
   exported file and makes the report. Fastest to build, works on phones
   owners already have, fully testable with sample logs. Trade-off: the
   owner must remember to start logging before each drive.
2. **Custom phone app that records on its own.** No need to remember to
   log, but much bigger to build and publish, and limited on iPhone.
3. **Always-on device left in the car.** Catches every drive with no
   effort, best for rare shutdowns, but needs hardware per car and stays
   plugged in, which dealers may blame. Possible later add-on for cases
   option 1 can't catch.

Picked by the user: **option 1**.

## How it works

### Form

A single web page (one HTML file, no install). The owner opens it in any
browser, drops in one or more CSV logs, types the vehicle details, and
gets the report on screen. All processing happens in the browser. *(My
call: one self-contained page is the easiest thing to hand an owner and
keeps data on their device.)*

### Reading the log

- Find the time column and the readings by matching names (case
  ignored): engine speed/RPM, vehicle speed, control module voltage or
  battery voltage, throttle position, engine load, coolant temperature,
  and any trouble-code column if present.
- Accept mph or km/h (from the column name), and show mph in the report.
- If the log has GPS location columns, leave locations out of the report
  unless the owner ticks a box to include them. *(My call: privacy.)*
- If the time or RPM column is missing, stop and explain in plain words
  what the owner needs to turn on in Car Scanner.

### Finding shutdowns *(my call on the rules; open to change)*

- **Shutdown while moving (strong evidence):** RPM goes from running
  (above 400) to 0 while the vehicle speed is above 5 mph.
- **Data cut out while moving (possible evidence):** the log stops or has
  a gap of more than 5 seconds while the last speed was above 5 mph. This
  can mean the car's power dropped, but it can also be a phone or
  Bluetooth problem, and the report says so.
- **Engine stopped while standing still:** listed separately as "may be
  normal auto start-stop," never counted as a shutdown.
- Ignore the normal end of a drive (speed 0, then the log ends).

### The report

1. **Header:** vehicle (year, make, model, VIN, mileage), owner-entered
   dealer visits (date and repair order number), report date.
2. **Summary:** "3 shutdowns while moving across 5 drives between Nov 2
   and Dec 8." Plain counts, no conclusions.
3. **One section per event:** date and time, speed, a chart of RPM,
   speed, and voltage from 60 s before to 30 s after, and 2–3 factual
   sentences about what changed.
4. **Public record:** NHTSA complaint count for that year, make, and model
   whose text mentions stalling, shutting off, or loss of power, with a few
   example complaint dates and a link; open recalls.
5. **File fingerprint:** a SHA-256 hash (a unique code computed from the
   file's contents) of each log file and its name, size, and first and
   last timestamps. If anyone questions the file, the same file gives the
   same code. *(My call.)*
6. **What this report does not show:** one short paragraph. Standard OBD-II
   data only, no manufacturer module data, no claim about the cause.

### Owner setup guide

A second short page (or section) with: adapter types that work on iPhone
and Android, Car Scanner settings, which readings to add, how to start
logging before each drive, how to export the CSV, and when to unplug.

## Testing

- Make realistic sample CSV logs: a normal drive, a moving shutdown, a
  start-stop event at a light, a log that cuts out while moving, a log in
  km/h, a log missing the RPM column.
- Automated tests for column matching and event detection against those
  samples.
- Check the page in a headless browser (an automated, invisible browser)
  and take screenshots of the report.
- Before owners use it: test with at least one real Car Scanner export to
  confirm the column names and time format.

## Where it lives

A new folder, `vehicle-shutdown-proof/`, on this branch. This repository is
an engineering-management reading list, so the tool may belong in its own
repository later. *(My call for now.)*

## Left to the builder

- Charting approach (small built-in chart library or hand-drawn SVG).
- Exact wording of the plain-English event sentences, within the
  "facts only" rule.
- Page styling, as long as it prints cleanly on letter paper.
