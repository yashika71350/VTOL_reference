# P3-1 param dump mapped into VTOL_reference template structure

Source: p31.param (1342 params, live dump off P3-1 / CubeOrangePlus / ArduPlane 4.6.3)
Template: yashika71350/VTOL_reference (VTOL branch, 65-file MethodicConfigurator sequence)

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
