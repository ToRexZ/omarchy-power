# capra_vhr.power

This is a derived copy of Omarchy's built-in `omarchy.power` shell plugin
(`/usr/share/omarchy/shell/plugins/panels/power` in an Omarchy install),
made with `omarchy plugin clone` and kept as a real git checkout so the local
changes have reviewable history.

Omarchy (https://github.com/basecamp/omarchy) is MIT-licensed; see `LICENSE`
for the upstream license text. Copyright remains with Omarchy's authors. This
repository only carries local behavioral fixes on top of their code — it does
not claim authorship of the original plugin.

## Local changes

Both changes trace back to the same root cause described in the sibling
`capra_vhr.battery` plugin: on this machine two `ucsi-source-psy-USBC000`
USB-C port supplies report `online=1` permanently, so `UPower.onBattery` is
pinned `false` at all times, even while genuinely running on battery.

- **`Panel.qml`** — the bar's `discharging` (and, through it, `charging`)
  properties were keyed on `UPower.onBattery`, so the panel showed a charging
  bolt icon while the laptop was actually running on battery. They now derive
  from the battery device's own reported state
  (`UPowerDeviceState.Discharging`) instead.

- **`Model.js`** — separately, stock Omarchy's icon picker drops the charging
  bolt whenever a charge threshold is active or the battery reports
  `FullyCharged`. On a laptop that sits at ~98% with a charge threshold
  enabled, that is nearly always true, so the bolt disappeared and made it
  look like AC power was not detected even when it plainly was. That
  early-return was removed; `modeLabel()` still reports "Threshold" /
  "Fully charged" in the popup text, so the information isn't lost, it's just
  no longer hidden behind the icon.

See the second commit for the exact diffs.
