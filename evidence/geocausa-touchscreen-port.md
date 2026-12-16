# Focused geocausa touchscreen PM port

## Attribution and scope

Adapted the off/cold-resume policy from SP11 Linux Project
<272055834+geocausa@users.noreply.github.com>, commits
`593d9414f1396f8ea5b2ec777cbe360b784c6dc1` and
`f3974274bdea2fe31411d42eab71b23b2f66b5f2`, supplied under
`downloads/geocausa-ultimate2/`. This is a focused adaptation rather than a
cherry-pick: only write-only SET_POWER(OFF) and asynchronous hardware recovery
are enabled. The references' hardware timing claims are not local results.

## Lifecycle behavior

- Suspend retains quiescing, IRQ synchronization, recovery/rebind cancellation,
  heat generation boundary, HID detach/destruction and input release ordering.
  Once transport users are drained, it writes command type 7, command ID 1,
  one-byte OFF state 3 through the existing DMA output helper under `io_lock`.
  There is no response wait. A failed command is logged; GPIO rail shutdown
  still proceeds. The GPIO power-off return value determines suspend success.
- Resume clears recovery failure state and schedules existing hardware recovery
  immediately. The worker performs power sequencing, descriptor/configuration
  initialization and generation-aware IPTSD rebind. No synchronous power-on
  delay remains in the resume callback; recovery retries retain existing limits.
- A separate PM mutex spans suspend/resume/remove and work cancellation. Workers
  never acquire it. A suspended flag makes repeated suspend/resume idempotent
  and prevents remove from adding a second legacy IRQ-disable depth. Stopping
  prevents subsequent resume from scheduling work. IPTSD's existing IRQ-depth
  helper and interrupt-edge counting remain intact.
- Suspend/remove racing an active recovery still wait for its completion before
  teardown and rail shutdown. This does not make cancellation interrupt the
  worker's existing sleeps or SPI transfers.

## Prerequisites and checks

Requires the existing MSHW0485 driver/DT binding, HID-over-SPI command constants,
SP11 QSPI DMA transport and GPIO power/reset implementation. IPTSD additionally
requires its existing config/DT opt-in and generation-aware HID implementation.
No new external dependency or module parameter is introduced.

Executed locally on macOS:

- `git diff --check`: passed.
- Driver diff through `scripts/checkpatch.pl --no-tree -`: zero errors/warnings.
- Clang GNU11 `-Wall -Wextra -Werror -fsyntax-only` on the actual extracted
  remove/suspend/resume bodies with minimal declaration stubs, IPTSD both off
  and on: passed. This is a focused syntax check, not a kernel compilation.
- Static assertions verified resume has no power-on call and suspend cancels
  recovery before SET_POWER, followed by GPIO power-off.

No configured generated kernel headers were found under `build`; no full kernel
build or SP11 hardware execution was performed. Qualification still requires
both kernel configurations to compile and device suspend/resume loops, immediate
re-suspend during cold recovery, unbind during recovery, command/SPI failure
injection, and IPTSD stale-handle/rebind/IRQ-depth checks on hardware. Resume
callback latency and time to usable touch are distinct and unmeasured here.
