# Denali selective SSAM input wake port

## Attribution and scope

Adapted from SP11 Linux Project / geocausa's patch
`bf0818d89c3932af9a147edf340e05141e0dd29c` (2026-11-25), supplied as
`downloads/geocausa-ultimate2/bf0818d89.patch`, subject
“platform/surface: aggregator: filter non-input EC events during sleep wake”.
The HID/KBD/KIP/POS category whitelist and filtering before display-off,
restoration after display-on, and Denali wake-default policy derive from that
patch. This is a reviewed adaptation, not a verbatim application.

Both selective filtering and default-enabled wake are restricted to the board
compatible `microsoft,denali`. Other boards retain their event policy and
default-disabled wake. Denali's `power/wakeup` override is respected when
preparing sleep. These categories are firmware event categories, not a guarantee
that every remaining event represents physical human input.

## Error handling and restoration

- Per-registration `wake_disabled` state tracks precisely the entries requiring
  restoration, without changing event reference counts or notifier ownership.
- Disable failure rolls back all marked entries, including the failing command
  (an unsuccessful response can leave firmware state uncertain). Restoration
  errors are logged and their marks retained for subsequent attempts.
- Display-off failure restores the filtered registrations immediately. Successful
  preparation is paired with restoration in complete, including suspend aborts;
  restoration does not depend on a second `device_may_wakeup()` evaluation and
  runs even if display-on fails. Existing D0/IRQ suspend rollback paths remain.
- Wake initialization errors are checked; failure removes wake capability,
  clears the published controller reference, and unwinds IRQ, sysfs, controller
  and transport setup. Platform-hub registration failure uses that same cleanup.
  Removal tears down the allocated wakeup source with `device_init_wakeup(false)`.
- As with existing hibernation event filtering, registration changes must be
  quiesced over the filtered interval. Mutex protection serializes each tree
  operation, but does not itself freeze future client registrations.

## Validation and limits

- `git diff -- drivers/platform/surface/aggregator/ | perl scripts/checkpatch.pl --no-tree -`:
  **0 errors, 0 warnings**, 194 patch lines checked.
- `git diff --check -- drivers/platform/surface/aggregator/ evidence/geocausa-ssam-port.md`:
  passed.
- Static review covered Denali gating, wake policy override, partial-disable
  rollback, display-off failure, completion after suspend abort, wake-init
  failure cleanup, and removal cleanup.
- No kernel compilation or hardware suspend/resume testing was performed in
  this macOS checkout. No runtime fault injection was performed. EC restoration
  can still fail if transport/firmware is unavailable; logged errors and retained
  marks do not guarantee immediate recovery.
- Hardware validation remains necessary: repeated s2idle with keyboard/touchpad/
  cover wake, battery/thermal event idle stability, wake disabled via sysfs,
  suspend abort/fault injection, hibernation interactions, and a non-Denali
  regression test. Non-input notifications should resume after every cycle.
