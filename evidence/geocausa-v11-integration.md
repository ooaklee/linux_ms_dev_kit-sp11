# v11 suspend qualification candidate

Base: a0e26f83e4e1da7aa3f160c9690ecd9a634aa7a3 (v10).
Reference archive: geocausa/sp11-suspend-resume-public at
289d4a820760059494134a77af2be3308713d04e, patches/ultimate2-reference.
Requested by https://github.com/ooaklee/linux-surface-pro-11-oe/issues/86#issuecomment-7567521297.

## Included

- bf0818d89c3932af9a147edf340e05141e0dd29c: selective SSAM wake, adapted
  to Denali only with rollback tracking and wakeup-source cleanup.
- 593d9414f1396f8ea5b2ec777cbe360b784c6dc1 and
  f3974274bdea2fe31411d42eab71b23b2f66b5f2: touchscreen SET_POWER OFF
  and asynchronous cold recovery, adapted to our IPTSD lifecycle. No warm
  path is introduced. See geocausa-touchscreen-port.md and geocausa-ssam-port.md.
- 93a4575b0f6aa771e39660579d412f98ad17bd0c: independently applicable
  conditional scan-priority serialization only. This does not include the
  cached-country restoration or establish the reported reconnect improvement.

Original reference author: SP11 Linux Project (geocausa),
272055834+geocausa@users.noreply.github.com. These are adaptations, not
byte-identical cherry-picks or the complete Ultimate v2 composed kernel.

## Deferred portions

The country-cache restore patch accepts -EINVAL from channel-list update
as success, but our reg.c returns it when there are no usable channels.
Its default-country filter is broader than boot-time WORLD suppression.
These need correction and regulatory/reconnect qualification before porting.

2b5b246086cb70e9b866e6cda71e939b5cf415e4 removes GPIO lid wake. Retain
existing lid wake until the replacement SSAM cover-open path is demonstrated
and AC false-wake behavior is reproduced on this device.

## Evidence and remaining qualification

Static lifecycle review and diff/checkpatch checks are not hardware passes.
Build, boot, deep and s2idle cycles, cover/power/USB/RTC wakes, post-resume
touch/pen/WLAN/audio/RGB cameras, and aborted suspend must be recorded.
SAM event restoration should be checked with battery/thermal notifications.
Gauge-independent power measurement remains required by issue #86; this
candidate does not implement fuel-gauge or power-meter corrections.
Historical reference power figures must not be attributed to this build.
