# Browser acceptance checklist

Run on desktop Chromium and iPhone Safari at the deployed Pages URL. Use a separate browser profile or export progress before testing. Never clear existing user storage.

- [ ] Confirm RC10 header and no uncaught console errors.
- [ ] Open Academy diagnostics: 60 lessons, 448 bank questions, unique IDs and answer structure PASS.
- [ ] Complete a lesson, reload, verify progress and resume.
- [ ] Answer an adaptive question incorrectly, advance, verify no immediate repetition.
- [ ] Open each lab, operate controls, reload and confirm route.
- [ ] Start timed exam, answer, reload, submit, verify history.
- [ ] Export backup, restore in separate profile, compare notes and scores.
- [ ] At mobile width verify navigation, readable diagrams and no page overflow.
- [ ] Verify regulatory and PT values independently against primary sources before technical signoff.

Record browser/version, URL, date, result and screenshots for failures. Mock DOM tests are not browser acceptance.

Automated status: RC68 runs 50248149780 and 50248427943 passed all thirteen suites in Chromium and WebKit. RC69 adds mobile WebKit checks for the fixed course drawer, 44-pixel minimum tap targets, viewport containment and horizontal-overflow prevention; regression run pending.
