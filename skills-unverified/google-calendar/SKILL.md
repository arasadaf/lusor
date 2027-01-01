---
name: google-calendar
description: Search and create events in Calendar on Android with phone-cli, tested on Samsung Galaxy A73 where Google Calendar package was not installed and Samsung Calendar handled the Google account.
keywords: [calendar, google calendar, samsung calendar, events, search, create event, android]
platform: android
app_package: com.samsung.android.calendar
---

# Calendar (Android) phone-cli skill

Device tested: Samsung Galaxy A73, 1080x2400, USB Direct ADB, Windows PowerShell.
Note: `open calendar` and `open com.google.android.calendar` failed with driver_error failed to launch package. The installed app was Samsung Calendar `com.samsung.android.calendar`, syncing Google accounts. Document this fallback; do not claim Google Calendar app was tested.

## Safety
Stop before Delete, Share, inviting people, or editing existing events unless user confirms. Create only clearly named test events, then ask before deleting. Redact email addresses and personal event titles in proof.

## Tasks evaluated 2027-01-01

### 1. Open Calendar
Commands: manual open from launcher search, snapshot.
Result: pass. Month view seq14, Search button, Today button, dates 2026-12-28 to 2027-01-31, Add detailed event button.
Steps: 3. Latency: snapshot returned immediately in same turn.

### 2. Search events
Commands: tap Search ref, type placement, press enter, snapshot, screenshot calendar-search.png (247481 bytes).
Result: pass. Agenda list showed placement study 7:00 pm to 9:00 pm across days.
Steps: 5.

### 3. Create event
Commands: press back twice, snapshot, tap Add detailed event, snapshot, type Lusor test event, snapshot, tap Save (stale ref first, fresh ref second), snapshot.
Result: pass. Returned to month view seq21.
Steps: 9 including one stale ref retry.

### 4. Verify created event by search
Commands: tap Search, type Lusor test, snapshot, screenshot calendar-event.png (41929 bytes).
Result: pass. Result: Friday 1 January, 1:00 pm to 2:00 pm, Lusor test event.
Steps: 4.

### 5. Event detail inspection
Earlier snapshot seq11 showed event detail with title input, start/end, calendar account, reminder 30 mins before, repeat Every day, Duplicate/Edit/Share/Delete/More.
Result: pass read only. Do not tap Delete or Share.

## Reliable flow
1. Unlock phone, screen timeout 10 minutes, USB connected, run adb kill-server before phone-cli snapshot on Windows if driver conflict.
2. Try open calendar. If launch fails, open Calendar manually from launcher and snapshot to confirm package.
3. Snapshot immediately before every tap. Refs go stale when screen changes; reselect from fresh snapshot.
4. Search: tap Search button ref, type query, press enter, snapshot, screenshot.
5. Create: tap Add detailed event, type title in focused input, snapshot, tap Save fresh ref, verify by searching title.

## Quirks
1. Google Calendar package missing on this Samsung device; Samsung Calendar is the working calendar.
2. Back from event detail went to launcher search, not month view. Reopen Calendar from suggested apps.
3. Save ref changed from e68 to e69 after snapshot seq incremented; stale_ref error.
4. Quick add input is disabled in month view; use Add detailed event button.
5. Search results include repeating events expanded by day, long agenda list.
6. Calendar account email is visible in snapshots; redact before sharing.

## Proof
Before: month view seq14 and search placement screenshot calendar-search.png 247481 bytes.
After: search Lusor test snapshot seq22 and screenshot calendar-event.png 41929 bytes showing created event.
