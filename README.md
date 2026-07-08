# vtol_plane — ArduPilot Methodic Configurator template (QuadPlane VTOL, ArduPlane 4.6.3)

Built from `ArduPilot/MethodicConfigurator`'s `vehicle_templates/ArduPlane/normal_plane`
(pulled from the repo directly), same 65-step numbered `.param` sequence + `vehicle_components.json`,
with QuadPlane VTOL support layered in. Frame is generic/frame-agnostic — set `Q_FRAME_CLASS` /
`Q_FRAME_TYPE` in `19_vtol_frame_and_motors.param` for your actual airframe (Y6, Quad-X, Hexa, etc.).

Upstream `normal_plane` is fixed-wing only (`Q_ENABLE,0`) and its own FAQ/README state ArduPlane
templates are "still very incomplete" — confirmed while building this, see **Bugs found in upstream**
below.

## What's new / changed vs. normal_plane

**New files** (VTOL-specific, all Q_ defaults sourced from ArduPilot's own `Plane-4.6.3` tag —
`quadplane.cpp`, `AC_AttitudeControl(_Multi)`, `AC_PosControl`, `AC_WPNav`, `AC_Loiter`,
`AP_MotorsMulticopter` — not guessed):
- `19_vtol_frame_and_motors.param` — `Q_ENABLE`, `Q_FRAME_CLASS`/`Q_FRAME_TYPE` placeholders
- `20_vtol_esc.param` — `Q_M_*` lift-motor ESC calibration (spin arm/min/max, PWM range, thrust expo)
- `63_vtol_transition_and_failsafe.param` — transition timing, `Q_TRANS_FAIL`/`Q_TRANS_FAIL_ACT`,
  `Q_RTL_MODE`/`Q_RTL_ALT`, `Q_ASSIST_*`, `Q_OPTIONS` — informed by the Skyhunter RTL/VTOL findings
  (spiral approach needs `Q_OPTIONS` bit 4 + sufficient altitude delta; battery/GCS failsafe must be
  enabled, not left disabled like in FT02)

**00_default.param**: `Q_ENABLE,1` plus the full QuadPlane default parameter set (`Q_A_*` attitude
rate/angle PIDs, `Q_P_*` position controller, `Q_M_*` motors, `Q_WP_*` waypoint nav, `Q_LOIT_*` loiter,
plus top-level `Q_*` transition/RTL/assist params) — sorted alphabetically to match the file's existing
convention. Also corrected three parameters that were renamed between ArduPlane 4.5.x (what
`normal_plane`'s `vehicle_components.json` declares) and 4.6.3:

| old (4.5.x, in normal_plane) | new (4.6.3, in this template) |
|---|---|
| `LIM_ROLL_CD` (centidegrees) | `ROLL_LIMIT_DEG` (degrees) |
| `LIM_PITCH_MAX`/`LIM_PITCH_MIN` | `PTCH_LIM_MAX_DEG`/`PTCH_LIM_MIN_DEG` |
| `ARSPD_FBW_MIN`/`ARSPD_FBW_MAX`, `TRIM_ARSPD_CM` | `AIRSPEED_MIN`/`AIRSPEED_MAX`, `AIRSPEED_CRUISE` |

**vehicle_components.json**: Firmware version bumped to 4.6.3, Frame marked generic/QuadPlane, added
a `VTOL ESC` entry and notes distinguishing forward/pusher hardware from VTOL lift hardware. If
MethodicConfigurator's component editor schema rejects the extra `VTOL ESC` top-level key, fold its
notes into `ESC`/`Motors`/`Propellers` instead — flagging this so you don't lose time on it if it errors.

## Bugs found in upstream normal_plane (independent of VTOL — flagging, not silently fixing)

While pulling reference parameter names I found **`normal_plane`'s own autotune/system-ID sequence
(files 24, 28, 33, 34, 36, 38–46, 50–57) uses ArduCopter parameter names that don't exist in ArduPlane**
(`ATC_RAT_*`, `ATC_ANG_*`, `ATC_ACCEL_*`, `ATC_RATE_FF_ENAB`, `PSC_ACCZ_*` — these are Copter's
unprefixed attitude/position-controller names; ArduPlane's fixed-wing equivalents are
`RLL_RATE_*`/`PTCH_RATE_*`/`YAW_RATE_*` and TECS, with no `PSC_ACCZ` equivalent at all). These look
like leftover copy-paste from an ArduCopter template that was never adapted. I fixed the two instances
that were directly in the VTOL-relevant files I touched (`30_quick_tune_results.param`'s
`ATC_RAT_*`→`Q_A_RAT_*`, and the Copter-only names in `60_position_controller.param` /
`62_precision_land.param` / `66_everyday_use.param`), but **left the fixed-wing autotune files
(24/28/33/34/36/38–46/50–57) as copied from upstream**, since fixing those is a separate, non-VTOL
task — say the word if you want that pass done too.

## Known gaps / things to verify before first flight

- `Q_FRAME_CLASS`/`Q_FRAME_TYPE` are placeholders (0) — must be set for your airframe before arming.
- `Q_M_BAT_VOLT_MAX`/`MIN` are 0 (disabled) until you fill in your pack's actual max/min voltage.
- `Q_A_RAT_*`/`Q_A_ANG_*` gains are firmware *compiled* defaults, not tuned values — run
  VTOL-Quicktune (`APM/scripts/VTOL-quicktune.lua`, same `QUIK_` params as fixed-wing Quicktune) after
  first hover, same as your Y6B/Y6F workflow.
- `Q_TRANS_FAIL` is left at 0 (disabled) in `00_default.param` but flagged for review in
  `63_vtol_transition_and_failsafe.param` — you've hit this gap before on the Skyhunter campaign
  (`Q_TRANS_FAIL=0`), worth setting deliberately this time.
- Harmonic notch (21/22/25) and forward-motor ESC (20) files are untouched from `normal_plane` —
  your existing INS_HNTCH / arm-imbalance tuning approach still applies once the VTOL lift motors are
  spinning; you'll likely want a second notch reference for the VTOL hover regime.
