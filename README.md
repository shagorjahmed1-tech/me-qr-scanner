# Me QR Scanner — v1.0

A dedicated QR/barcode scanner: its ONLY job is scanning codes, done
properly. Live camera scanning with a safety-first result screen —
the app shows you exactly what a code contains before anything is
opened, and never opens a link on its own.

Package: `com.shagor.meqrscanner` · minSdk 26 · targetSdk 34 ·
signed with this project's own keystore (`debug.keystore`,
CN=Me QR Scanner, SHA-256
`266164050588d74dc1835775e0f0854ec91e8a5aeff6c421bba683d59516b6b3`).

Build: `./build-apk.sh` (no Gradle — the owner's manual
aapt2 → javac → d8 → zipalign → apksigner pipeline, same as
Me Scanner / PDF Scanner Pro).

## Features

- **Live camera scanning** — legacy Camera API + ZXing
  `PlanarYUVLuminanceSource` (the battle-tested combo), continuous
  decode on a background thread, throttled, with a designed
  viewfinder (violet corner brackets + sweeping gold scan line).
  Torch toggle, tap-to-refocus, front/back camera flip (front
  frames are un-mirrored before decoding). Beep + vibrate on a hit
  (both in Settings).
- **Gallery decode** — pick any photo; the same decoder reads it
  (TRY_HARDER). Formats: QR, Data Matrix, Aztec, PDF417, EAN-13/8,
  UPC-A/E, Code 39/93/128, ITF, Codabar.
- **Safety result screen** — payload type in words (link / Wi-Fi /
  phone / SMS / email / payment link incl. bKash/Nagad / text), the
  FULL contents big and selectable, the destination **domain on
  its own line**, Copy always available. Links open ONLY through a
  caution dialog that names the exact domain first. Extra red
  warning for non-https links, punycode (`xn--`) domains and known
  URL shorteners — the same bilingual wording as Me Scanner v1.11.
  The app **never** labels a code genuine or fake; no app can know
  that from the code alone. Wi-Fi payloads show SSID + password
  with a "Copy password" button (no auto-connect). Phone numbers
  offer the dialer (no CALL permission).
- **History** — every scan saved locally (type, contents, time),
  searchable, favourite stars, per-item delete, clear-all.
- **Create QR** — text / link / phone / email → QR image, save to
  Pictures/MeQRScanner or share.
- **Settings** — beep, vibrate, language (বাংলা/English, default
  English), and Auto-open links shown **locked to "Always ask"** —
  it cannot be switched on, by design.
- **Updater** — the owner's standard: Refresh button, checks on
  launch and on foreground return after 5 min, dialog with both
  Update now (in-app) and GitHub options. Feed:
  `https://raw.githubusercontent.com/shagorjahmed1-tech/me-qr-scanner/main/update.json`
  (prepared in `hosting/update.json`).

## Freemium

- **Free:** ad slots (see "Ads" below), history keeps the latest
  **20** scans (favourites are trimmed last), Create-QR **3/day**.
- **Premium (one payment, forever on that install):** no ad slots,
  unlimited history, unlimited Create-QR.

### Buying Premium — the in-app flow

The buyer never leaves the app:

1. Premium screen → **Buy Premium** opens the checkout sheet.
2. **Step 1:** choose **বিকাশ** or **নগদ**. A **Card** row is
   visible but disabled ("coming soon") — see Gateway below.
3. **Step 2:** the chosen method's own panel: the merchant number
   (tap to copy), the exact amount, send-money instructions in
   বাংলা + English. The buyer pays in their bKash/Nagad app, comes
   back, and enters the **TrxID** + the **sender number**.
4. **Step 3:** a confirmation summary — Device code + method +
   amount + TrxID + sender number — with **Copy details** (the
   buyer sends it to the seller) and the note "যাচাই হলে তুমি
   আনলক কোড পাবে / After verification you will receive your
   unlock code."
5. The seller verifies the payment, runs
   `tools/gen_unlock_code.py <DEVICE CODE>`, and sends back the
   unlock code; the buyer enters it on the Premium screen and
   Premium activates — **fully offline**, no server, no account.

**Before selling, edit `PremiumConfig.java`** — it is the single
place for the price display (placeholders ৳300 / $5) and the
bKash/Nagad numbers (placeholders `01XXXXXXXXX`).

The unlock system is the proven HMAC-SHA256/base32 scheme from
PDF Scanner Pro with this app's own secret and `MQR-` prefixes.
Proof: `tools/test_license.sh` — the app's Java verifier and the
Python generator produce identical codes (sample: device code
`ABCDEFGHIJ` → `M3D4I-U6J5G-I6CIU`), formatted/lowercase input
verifies, a wrong code is rejected. **Keep
`tools/gen_unlock_code.py` private** — anyone holding it can mint
codes.

### Gateway (future)

`GatewayConfig.java` ships with empty store-id/password fields
and `GATEWAY_ENABLED = false`. When the owner signs up with a
payment gateway, a future build flips the flag: Buy Premium will
open the gateway checkout in an in-app WebView and auto-unlock on
the verified success callback. v1.0 contains **no** gateway code
and no UI pretending one exists (the disabled Card row is the only
trace). Note in that file: a gateway secret must not ship inside a
public APK — verification belongs on a small owner-run server.

## Ads

Same honest state as PDF Scanner Pro v1.0: the AdMob SDK
(play-services-ads) **could not be vendored** through this
no-Gradle AAR pipeline, so v1.0 ships the designed **ad-slot
layer** instead — a banner slot (scan + history screens) and an
interstitial point every 4th scan result — both carrying the app's
own Premium promo, exactly where the real ads will sit.
`AdsConfig.java` holds Google's TEST ad unit IDs in one file; when
the owner creates his AdMob account he swaps in the real IDs and
vendors the SDK (only `Ads.java` changes). Premium disables every
slot completely. No fake network ads are shown or claimed.

## Privacy

Scan contents and history never leave the phone — no Firebase, no
server, no analytics. INTERNET is used only by the update check /
APK download (and, later, AdMob). CAMERA is used only for live
scanning while the Scan tab is open.

## Honesty notes — what is NOT verified

- **The live camera path is compiled and code-reviewed but has
  NOT been run on a device.** Preview sizing/orientation, torch,
  refocus, front-camera un-mirroring and the decode loop need the
  owner's on-device pass before selling. The decode math itself is
  proven on the JVM (below).
- JVM proofs that DO pass (`tools/test_qr.sh`, 12/12): QR
  encode→decode round trip (the exact Create path), EAN-13 round
  trip, the live YUV path including a 90°-rotated frame recovered
  via `decodeYuv(..., 270)`, and QrInfo classification (shortener
  warning, bKash payment type, Wi-Fi SSID/password, http flag).
- Gallery decode, history, Create-QR save/share, the checkout
  sheet and the updater are code-complete but likewise await a
  device pass.
- QR generation uses ZXing's writer; very long payloads (>~2,000
  chars) may fail to encode — the app reports that plainly instead
  of producing a broken code.

## Next-stage plan

1. Device test pass (camera first), fix what it finds.
2. Vendor the AdMob SDK; swap TEST IDs for the owner's real ones.
3. Gateway integration behind `GatewayConfig.GATEWAY_ENABLED`
   (WebView checkout + server-side verification + auto-unlock),
   which also enables the Card row.
4. Optional: batch/continuous mode (scan many codes without the
   result dialog), flashlight-on-low-light auto prompt.
