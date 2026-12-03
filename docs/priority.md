# Priority

[Magyar](hu/priority.md)

Three writers can call `setOperatingMode`. They do not share one queue object, but the rules in `presenceEngine.js` and `scheduleEngine.js` produce this order.

## Manual

A person, on the phone or on a keypad that PAI reports back, sets the observed mode. The timer will not start unless that mode is `off`. The timer will not end unless the panel is still in the mode that timer bound. A keypad change makes the end skip with `panel_mode_changed`.

`mode_transition_ok` is written as soon as `observeMode` matches the command, including away-family `ARMING_AWAY`. That event is the fast confirmation used by the mode buttons. It is not the presence speech event.

## Presence

Presence acts only on `decisionEligible` transitions. See [Presence](presence.md). Heartbeats, `initial_sync`, permission changes, and monitoring switches do not arm.

Leaving means the aggregate went from `someoneHome` to `allAway`.

- The reporting phone must have `autoArmEnabled === true`, or the skip is `auto_arm_disabled`.
- `already_armed` is returned only when the observed mode is already `full`.
- `off`, and every mode in `PRESENCE_UPGRADE_MODES` (`house_only`, `yard_only`, `home`, `night`), is raised to engine mode `full` and public mode `armed_away`.
- If a timer binding is held, `releaseTimer` is true and the binding is released with reason `presence_upgrade` before the arm. The timer's later end does not disarm that full arm.
- `alarm`, `unknown`, `mixed`, and `legacy_sleep` are `panel_not_disarmed`. They are not upgraded.

If everyone is already away and someone then turns the panel off, or sets another mode, later heartbeats do not put full back. Only a new `someoneHome` to `allAway` transition does.

Arriving means `allAway` became `someoneHome`.

- The phone must have `autoDisarmEnabled === true`.
- Observed `off` is `already_disarmed`.
- `full`, `house_only`, `yard_only`, `home`, and `night` (`ARMED_MODES`) disarm to `off`.
- Anything else is `panel_not_armed`.

Stale or no monitored phone skips with `stale_presence`, `permission_denied` (when a monitored phone has `permissionState === "denied"`), or `no_devices`.

## The presence settle wait

`mode_transition_ok` can fire while the house is still arming. Presence speech waits in `waitForAutomationSettle`. The timeout is `AUTOMATION_SETTLE_TIMEOUT_MS`, 120000 ms, polled every `AUTOMATION_SETTLE_POLL_MS`, 200 ms.

For an arm, both `partitionTransitionMark` values must be `armed_away`. `arming` is not enough. A disarmed side aborts with `disarmed_during_exit`. An alarm aborts with `alarm`. Any other non-arming, non-away mark aborts with `settle_lost`. Timeout is `exit_settle_timeout`.

For a disarm, both marks must be `disarmed`. Timeout is `disarm_settle_timeout`.

Failure writes `automation.command_failed` and does not write `automation.panel_confirmed`. Success writes `automation.panel_confirmed` with `source: "presence"`. The Flutter speaker uses that event. The schedule engine does not wait for this stricter settle. Its `panel_confirmed` is the normal `setOperatingMode` confirm.

## Timer

The timer is last. It starts only from `off`, only with someone home, and never overwrites a manual or presence mode. Its end disarms only its own binding. Details are in [Timer](schedules.md).

## Full from home

Raising `home` to `full` disarms the stay house first, because the SP6000 will not take stay straight to away. `yard_only` and `night` do not get a disarm-both step. The step lists are in [Partitions and modes](modes.md).
