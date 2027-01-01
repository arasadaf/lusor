# YouTube (Android) — phone-cli skill

App: `com.google.android.youtube`
Device tested: Samsung Galaxy A73, 1080x2400, Android, USB Direct ADB
Tool: `npx -y phone-cli` (Windows PowerShell, Node/npm)

## Safety
- Read-only tasks only: open, search, scroll, screenshot, navigate tabs.
- Stop before Like, Subscribe, Comment, Share, purchase, or account-changing action unless user confirms.
- Redact notifications/profile before sharing proof.

## Reliable flow: search
1. Unlock phone, screen timeout 10 minutes.
2. `npx -y phone-cli open youtube` — observed ok opened com.google.android.youtube; may reopen to focused search box.
3. `npx -y phone-cli snapshot` — look for search_edit_text.
4. `npx -y phone-cli type "react tutorial"` then `npx -y phone-cli press enter`.
5. Wait, `snapshot` + `screenshot youtube.png`. Screenshot essential: snapshot may show loading while results visible.
6. `scroll down`, `snapshot`.

## Navigation
Bottom bar: Home, Shorts, Create, You. Shorts uses reel_watch_fragment_root, Pause video, Next Video, slider. Search icon in Shorts is view labelled Search.

## Quirks
1. tap --text Search not_found despite snapshot view "Search".
2. Stale refs frequent as playback increments seq; snapshot immediately before tap.
3. Snapshot loading lag seq7-9 loading_layout while screenshot showed full results.
4. Windows USB driver conflict until Platform Tools, adb devices, adb kill-server.
5. Wireless pairing succeeded but no device after unplugging USB.
6. Lock screen snapshots com.android.systemui if timeout short.

## Evaluation log 2027-01-01
Connect pass after driver fix; Open YouTube pass; Search react tutorial pass screenshot proof; Scroll pass; Shorts partial stale ref.
Proof youtube.png 946516 bytes.
