<<<<<<< HEAD
# P3-1 param dump mapped into VTOL_reference template structure
=======
# P3-1 param dump mapped into VTOL_reference template structure (v2 — full fold-in)
>>>>>>> bf9460d (updated params)

Source: p31.param (1342 params, live dump off P3-1 / CubeOrangePlus / ArduPlane 4.6.3)
Template: yashika71350/VTOL_reference (VTOL branch, 65-file MethodicConfigurator sequence)

<<<<<<< HEAD
## What happened
- Every param name in each of the 65 numbered template files was looked up in p31.param.
- Where p31.param had a value, it replaced the template default (comments in the template preserved).
- Where p31.param did NOT have that param, the template default was kept as-is (see _MISSING_template_only_defaults.txt).

## Numbers
- 1029 / 1342 p31.param params matched a slot in the 65-file template.
- 313 p31.param params have no home in the curated template (mostly ADSB/BRD_HEAT/CAN/RSSI/SR*-stream-rate/RC-channel type params that the curated sequence doesn't track) — dumped as-is into _EXTRAS_not_in_template.param.
- 443 unique template param names had no match in p31.param.

## Important: confirms a bug the README already flagged
A big chunk of the "missing" list is ATC_RAT_*, ATC_ANG_*, ATC_ACCEL_*, ATC_RATE_FF_ENAB, PSC_ACCZ_* —
these are ArduCopter-only names that don't exist on ArduPlane firmware at all, which is exactly the
copy-paste bug from normal_plane your README already calls out (files 24/28/33/34/36/38-46/50-57).
p31.param (a real ArduPlane dump) has no such params, which is independent confirmation the upstream
autotune/system-ID files are still wrong for a Plane build.

Files still needing the real fix (fixed-wing equivalents RLL_RATE_*/PTCH_RATE_*/YAW_RATE_* + TECS):
35-45 (autotune), 50-57 (system ID / analytical PID).
=======
## What changed from v1
Every value from p31.param is now reflected in this folder — nothing is left in a separate
"extras" file:
- 1029 params matched an existing slot in the 65 template files → value replaced in place.
- 313 params that p31.param has but the curated template never tracked were folded into the
  most relevant existing file (e.g. RSSI_* → 07_remote_controller_controller.param, EK3_*/AHRS_* →
  26_ekf_config.param, SERVO*_FUNCTION/MIN/MAX/TRIM → 19_vtol_frame_and_motors.param, BRD_*/CAN_*/SCR_*
  → 14_mp_setup_mandatory_hardware.param, etc.), each tagged with a trailing comment
  `# from p31.param full dump, not in original template` so you can tell them apart from the
  curated template's own params at a glance.
- 127 params didn't fit any existing category cleanly (ADSB collision-avoidance stuff already went to
  17_remote_id.param, but things like DSPOILER_*, EFI_*, FOLL_*, GRIP_*, ICE_*, SOAR_*, VISO_*, VTX_*,
  STAT_*, GEN_TYPE) — these went into a new **99_extra_full_dump.param**.
- 443 template param names had no value in p31.param at all, so the template's compiled-default value
  was left untouched (unchanged from v1).

## Still flagged: the ArduCopter-name bug in upstream normal_plane
Files 24/28/33/34/36/38-46/50-57 (autotune + system-ID sequence) still use ArduCopter-only names
(ATC_RAT_*, ATC_ANG_*, ATC_ACCEL_*, PSC_ACCZ_*) that don't exist on your ArduPlane 4.6.3 firmware —
p31.param has none of them, which is real-aircraft confirmation the README's flagged bug is still
unfixed in those files. Say the word if you want that rewritten to RLL_RATE_*/PTCH_RATE_*/YAW_RATE_*
+ TECS.
>>>>>>> bf9460d (updated params)
