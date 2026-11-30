# FOCUS FOR THIS RUN (a short recheck — do this first, then stop)

After signing in (instructions below), check exactly these two things and report each as
fixed or not fixed, with screenshots:

1. **Quick actions menu**: on Home, tap the round + button at the bottom right. Every item in
   the menu (To-Do, Festival calendar, Calculator) must be fully visible — none cut off at the
   bottom of the menu. Screenshot the open menu. Then tap the last item and confirm it opens.
2. **New Client tab**: tap "New Client" in the bottom tab bar (in Hindi/Marathi it is the third
   tab). The New client form must open within a few seconds. Screenshot it, then go back
   without saving.

Write findings.json as usual. If both work, say so in report.md ("Quick actions: fixed",
"New Client tab: fixed"). Do not explore the rest of the app.

---

# Mission: test LexxBridge as a real advocate

LexxBridge is a practice-management app and professional network for advocates
in India: clients, cases, hearings, to-dos, meetings, fees and payments, a
calendar, plus a network of advocates. You test the PRACTICE side only.

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## Logging in
Do NOT sign up: new accounts need an e-mail confirmation you cannot do. Sign in with the
shared test account:
- E-mail: umeshpkhiste@gmail.com
- Password: Priti@15021986
If the app asks you to accept the Terms and Privacy Policy, tick both boxes and continue.
If it offers fingerprint, PIN, app lock or message backup, choose "Not now" / skip.
Several testers share this account at the same time: records you did not create are normal,
and never delete or edit them. Start every name you type with your persona id
(e.g. "sneha - Ramesh Patil") so your records are recognisable.

## Out of scope: never do these
They reach real people or change the account for everyone.
- Anything in the Network tab: no posts, comments, endorsements, connection requests,
  messages, communities or reports. Looking at the tab is fine.
- No SMS-code login, no "sign out other devices", no password change, no Message backup
  changes, no subscription purchase, no account deletion or "withdraw consent", no Nominee,
  no Privacy grievance, no feedback or support e-mails.
- Never delete clients, cases or records you did not create.

## What to check
1. Sign-in and anything shown before the Home screen.
2. The persona's goal (personas.json, `goal`).
3. The practice screens: Home (today's hearings, quick actions behind the + button), Cases and
   clients (add a client, add a case, open a case, schedule a hearing), Calendar and to-dos,
   the fee ledger (record a payment, view a statement), Calculator, Settings (theme, language)
   and the legal pages.
4. Language: if your locale is Hindi (hi-IN) or Marathi (mr-IN), switch the app to it
   (Profile > Language) and look for untranslated, cut or overlapping text.
5. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast. Dates and amounts should read the Indian way
   (₹, day before month).
6. Error and empty states: slow or no network (the app should say so, not show raw errors),
   empty lists, wrong input (letters in an amount, a past hearing date).
7. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
