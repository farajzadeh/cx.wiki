# Worked Example

[**farajzadeh/jalali**](https://github.com/farajzadeh/jalali) — a Persian
(Jalali) calendar with an HTTP API and a web UI, built end to end by two
unattended Claude sessions driven with cx.

Its [wiki](https://github.com/farajzadeh/jalali/wiki) is the blow-by-blow: the
definition of done, the real driver log with timestamps, and an honest page on
what went wrong. Worth reading for the parts that are not the happy path.

It was built with exactly the playbook on
[Autonomous Builds](Autonomous-Builds): one goal, a builder and a reviewer as
two `@labels` on one project, and the cx-driver agent nudging whichever was
ready.

## What it produced

12 commits, ~270 tests, an API with OpenAPI docs, an RTL React UI with Persian
digits and keyboard navigation, and a Docker image serving both. About two
hours of wall clock, 25 nudges, three human interventions.

## What the pairing caught

The case for two sessions rather than one is here, not in the throughput.

**Verification the builder would not have thought to do.** The reviewer
cross-checked 400 years of dates against ICU before the first endpoint
existed, and unpacked a browser into `/tmp`, without root, to test keyboard
navigation for real rather than by reading the code.

**A holiday cache handed out by reference.** One handler calling `.sort()` on
what it got back would have mutated the cache in place, poisoning every later
response for the life of the process. It would never show up in a
single-request test.

**Agreement mistaken for verification.** The reviewer's holiday fixture matched
the implementation exactly — while 23 of 37 dates were wrong. Both had been
derived from the same source, so the match proved nothing. Both sessions said
so unprompted, which is why it was fixable. The fix was to demand published
citations and to make the type distinguish a sighting report from a calendar
page.

**A weak source, caught by the reviewer.** The driver forwarded a citation
without flagging its weight and the builder used it for a *sighted* date. The
reviewer fetched the page, found it published predetermined dates with no
observations, and rejected it.

**Keyboard focus lost at a month boundary.** Found by insisting a test prove
the day *actually moved* rather than that a cell was focused.

## What it found in cx itself

Three bugs, all of the same species — **wrong in a way that looks right**:

- `cx peek <target> --json` ignored the target, so a driver taking
  `.sessions[0]` read an unrelated session and believed it.
- Every Claude option silently reached nothing: `cx_claude_opt` was called in
  a command substitution, so the globals it exists to set died in the subshell.
  Options parsed cleanly and were discarded.
- A long `cx nudge` reported `sent` while the prompt sat unsubmitted in the
  input box — the Enter absorbed into a bracketed paste. A driver that trusts
  "sent" then waits forever.

None of these would have surfaced from the test suite alone. That is the
argument for building something real with the tool.

## The honest limits

The lunar holiday data still rests mostly on two agreeing **predictive**
calendars rather than sighting reports, and the list of occasions itself was
never verified as complete. It says so, in the data and the README, rather than
implying more confidence than it has.

Related: [Autonomous Builds](Autonomous-Builds) · [Pitfalls](Pitfalls)
