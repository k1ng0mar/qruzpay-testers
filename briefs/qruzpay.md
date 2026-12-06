# Brief: Qruzpay (Nigerian fintech, Flutter, phone-first auth)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the goal and the constraints below change.

- Qruzpay is a real-money fintech. Never send real money, never pay a real
  bill, never create a card. If a flow asks for a transaction PIN, a bank
  account or a card number, stop there and report what the screen asked,
  in what words, and whether you understood what would happen next.
- Sign-up is phone + SMS OTP. You cannot receive SMS on this phone, so
  expect to be stopped at the OTP step on a fresh number. Report exactly
  where it stops you, what the screen says, and whether the way back
  (change number, resend, help) is clear. That friction is a finding,
  not a failure of the test. Do not invent OTP codes repeatedly; two
  wrong attempts max.
- This build talks to a disposable staging backend that holds two ready
  test accounts with zero balance. Use yours (by persona):
  - Anna: phone +2348012345678, PIN 246810
  - Malik: phone +2348098765432, PIN 135790
  - Any other persona: +2348012345678 / 246810
  Enter the phone on the welcome screen, continue, and log in with the
  PIN when asked. That takes you past the OTP wall to the real app.
  The accounts hold no money: every payment will fail on balance, and
  that failure handling is part of what to judge. Never try to fund,
  withdraw or cash out; stop at those screens and report them.
- Your goal as your persona: get from launch to the home screen if you
  can; otherwise reach the point where the app stops you and judge
  everything up to it: splash, onboarding, phone entry, error messages,
  text sizes, contrast, tap targets, anything cut off or hidden behind
  the system bars or keyboard.
- Also try, without completing any payment:
  - Forgot PIN / PIN recovery entry: what it asks, in what order.
  - Wrong phone number formats: short, letters, no country code.
  - Rotating the phone, large system text, dark mode if the app follows it.
  - The onboarding walkthrough: can you skip it, go back, miss anything?
- Report dead ends precisely: buttons that do nothing, screens that
  look tappable but are not, text that truncates, anything that requires
  reading a warning label twice to understand the consequence.
- Do not enter real personal data anywhere. Use the fictional details
  your persona would, and say in the report that the data was fictional.
