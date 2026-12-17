# Mission: test ForgeForm's less-visited features as a real new user

A first round covered sign-up, the plan builder, one workout, food logging and weight. This round goes to the rest. Stay on your persona's goal: depth beats breadth.

ForgeForm is a workout and nutrition tracker: plan and log workouts (sets, reps,
weight), log food and calories, track body weight and progress. It runs against
the **live production server**, so the account you make is real: you delete it
at the end (see "Last step").

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open.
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
- A link to a blocked host is not loaded: the screen says where it would have gone.

Android only, for restart and network checks: `adb shell am force-stop com.forgeform.app`,
`adb shell monkey -p com.forgeform.app -c android.intent.category.LAUNCHER 1`,
`adb shell svc wifi disable|enable` and `adb shell svc data disable|enable` (always switch the network back on).

## Your account
- E-mail: `ff-test-<persona>@example.com` (all lower case). If the app says it is already
  registered, that is a finding (an earlier run did not delete it): use
  `ff-test-<persona>-2@example.com`, then `-3`.
- Password: make up a random one of at least 16 characters (letters and digits) and
  keep it in mind: you need it to delete the account. **Never write it in a file or report.**
- Date of birth: one that fits your persona (every persona is over 16).
- Tick the health-data consent: the app cannot be used without it.
- Allow notifications when asked, unless your persona says otherwise.
- Never pay, start a trial or open a store purchase. Looking at the Premium screen is fine.
- Known issue (already reported, do not report again): starting a workout whose exercises have no sets crashes with a red RangeError screen. Give every exercise a set first.
- Out of scope: the barcode scanner and camera (the emulator has no camera) and joining a
  trainer (you have no invite code). The Trainer Console is in scope only for the web persona,
  who registers as a trainer: the trainer plan is free to open, never buy one or start a trial.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (scroll, go back, another button, a
  different value) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- The app syncs with the server in the background: after a change, a short wait is normal.
  Report it only if data is missing or wrong after you leave the screen and come back.
- Budget: about 35 actions for the test, then the last step, then the report. Stop earlier
  only if the app crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. First launch: welcome screen, sign-up, profile questions, until the main screen.
2. The persona's goal (personas.json, `goal`).
3. Layout on THIS device: cut or wrapped labels (buttons, tabs, chips), buttons hidden by
   the keyboard, notch or home bar, large text sizes, dark mode contrast (white text on
   orange must stay readable).
4. Numbers: weights, calories and dates shown sensibly for the language (German uses a
   decimal comma), no long decimals like 0.3333333.
5. Error and empty states: empty lists, wrong input (0 kg, 999 reps, letters in a number field).
6. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

## Last step: delete the account (always, even if the test went badly)
Settings → Delete Account → enter your password → confirm. Take a screenshot of the
result. If it fails, try once more; if it still fails, that is a **blocker** finding: write
the e-mail you used (never the password) in the report so the account can be removed by hand.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device, the e-mail used, and whether the account was deleted.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
