# Sága's cumulative repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Dated research proposals only. These are suggested improvements and verification checks, not claims of implementation or tests performed. Historical source pins are retained where recorded.

## 2026-12-16

**Sága | RuneForgeAI Research Skald**

Head `59ee6393`; scope: scripts/sysinfo.py; eww.yuck; eww.scss.

1. cpu_percentages: discover online IDs; fixtures for counts and sparse IDs.
2. CPU counters: distinguish warmup/reset from real zero; simulate resets.
3. gpu_info: separate absent utility, timeout and idle; mock all three.
4. gpu_info: provide optional AMD provider without invented VRAM; test UMA fixture.
5. disk_info: configure and label mountpoint; separate home/root fixture.
6. top_processes: reuse one snapshot for both rankings; fixtures verify rank.
7. cpu_freq_temp: label sensor and staleness; mock unrelated hwmon sensor.
8. _atomic_cache: version and timestamp payload; reject malformed/stale fallbacks.
9. defpoll sys: explicit initializing state; visual fixture first valid update.
10. eww.scss: add high-contrast styling with shape/text cues; snapshot two palettes.

## 2026-12-17

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. cpu_percentages: inject snapshot reader and clock to remove real sleep from unit tests; verify identical simulated deltas.
2. memory_info: surface absent fields without flattening unknown into zero; test a minimal meminfo fixture.
3. disk_info: include a separate unavailable display if a sampled filesystem is temporarily gone; mock an unmounted volume.
4. uptime_short: pin formatting at minute, hour and day boundaries so UI widths are predictable.
5. gpu_info: use locale-independent CSV parsing and report malformed columns separately; test whitespace and unavailable sensor entries.
6. top_processes: define stable tie-break for equal percentages, avoiding flicker; permute process enumeration order.
7. collect: make optional sensor failures per-metric rather than invalidating unrelated widgets; simulate one failed provider.
8. eww.yuck ring-value: use a shared formatter for labels and progress values; snapshot translated text with the same numeric fixture.
9. eww.yuck proc-name: add tooltip for elided long names so the compact panel stays useful; test a long executable label.
10. eww.yuck footer: bind host and operating-system label to configurable metadata; verify fallback on an unidentified host.

## 2026-12-18

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. defpoll sys: add a visible stale marker when a sampler misses two intervals; feed three synthetic snapshots with a gap.
2. ring: clamp percent input at the widget boundary and separately flag invalid readings; test negative/null/over-100 cases.
3. big-ring: render missing numeric details differently from zero usage; run a snapshot with missing GPU sensor.
4. proc-row: only ellipsize visual process names, retaining an accessible full label; test a multibyte long name.
5. section: give glyph-only markers equivalent text labels in accessibility metadata; inspect an accessibility snapshot.
6. gungnir: factor duplicated gauge patterns into a shared template; compare CPU and GPU fixture presentation before/after.
7. defwindow gungnir-gauges: expose monitor selection as a documented parameter; test two monitor geometries without requiring an actual dual display.
8. defpoll sys: align field names to a small versioned schema for sampler compatibility; compare legacy and upgraded mock JSON.
9. proc-row: use deterministic sorting or stable tie keys in the rendered panel; compare equal-percent sample orderings.
10. README.md: add a fixture-backed troubleshooting procedure for the documented KDE/GNOME startup paths; verify timers do not spawn multiple instances in a stub.

## 2026-12-19

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. eww.scss .panel: use one compact-spacing configuration for small display scaling; snapshot the narrow layout with all gauges shown.
2. eww.scss .ring-label: define wrapping and height policy so longer labels do not change ring geometry; check a fixture with localized names.
3. eww.scss .gpu-name: pair long hardware names with a selective compact style; test abbreviated visual label preserves readable details.
4. eww.scss .proc-pct: use tabular numerals or stable column width; compare visual alignment across 0, 9.9 and 100.
5. eww.scss .section-divider: provide contrast fixtures for divider and background in both accepted palette variants; measure text and separators independently.
6. eww.scss .footer-runes: avoid duplicating footer presentation rules when adding themes; compare compiled CSS before/after.
7. eww.yuck .gungnir and SCSS: document which CSS selector names are considered a theme contract; lint unresolved selectors.
8. eww.yuck ring versus big-ring: pin normalized label placement in visual tests at different text sizes, not just rendered sizes.
9. eww.yuck defwindow: add a fixture for monitor geometry after a scale change; ensure requested panel bounds remain visible.
10. eww.scss .gpu-temp: preserve explicit units in compact mode; test screenshot and text for a temperature fixture.

## 2026-12-20

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. In cpu_percentages, model online CPU IDs or aggregate directly from the system CPU counter; verify a synthetic sparse set does not count missing cores in the average.
2. In cpu_percentages, validate the current as well as cached counter shape and distinguish reset samples from true idle; verify a truncated current sample and a counter rollback.
3. In _atomic_cache, remove the temporary file if writing or replacement fails; inject replacement failure and verify the last valid cache survives without orphan files.
4. In memory_info, define a documented unavailable state for a missing MemAvailable rather than quietly substituting a plausible reading; verify old-kernel and valid fixtures.
5. In top_processes, document locale and decimal parsing assumptions at subprocess launch; verify an English locale and a decimal-comma fixture take the same intended path.
6. Pair the eww.yuck first-render payload with the collector defaults using a schema-level consistency check; verify every displayed field exists before the first successful poll.
7. In uptime_short, test the transition between 23:59 and one day to keep widget width predictable; use a mock uptime source rather than elapsed wall time.
8. In gpu_info, differentiate missing backend, no device, and malformed sample for the operator without reclassifying idle as unavailable; check three mock command responses.
9. In collect, emit an optional per-probe sample timestamp so a panel can tell a mixed-age snapshot from a synchronous one; verify JSON consumers can ignore the additional metadata.

## 2026-12-21

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. In disk_info, distinguish physically allocated blocks from space unavailable to the current user when reserved blocks exist, so labels do not overstate used bytes; mock differing f_bfree and f_bavail.
2. In disk_info, accept an explicit monitored mount with root as the default so the panel can represent a separate data disk; test selected path, missing mount, and stable root behavior.
3. In gpu_info, allow selection by stable adapter identity instead of always picking the first query row, preventing device swaps when enumeration changes; test two mocked rows in both orders.
4. In gpu_info, represent unsupported individual power or temperature measurements separately from zero while still preserving valid utilization and memory fields; test a partially available device row.
5. In collect, isolate uptime and CPU frequency/temperature exceptions so a sensor error cannot suppress a valid uptime update; stub one working and one failing probe in either direction.
6. In top_processes, check the process exit status before parsing, distinguishing a failed probe from a genuine empty list; compare two mocked empty-stdout responses with different exit statuses.
7. In cpu_freq_temp, document whether the published frequency averages logical CPU samples or CPU-frequency policies, then test a fixture with unequal policy sizes so the averaging convention is predictable.
8. In top_processes, preserve the complete process label in data and clamp only the panel view, so visually identical prefixes remain distinguishable to consumers; verify a fixture with two long names sharing the same first 18 characters.

## 2026-12-22

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. In eww.scss, replace globally applied negative label margins with local selectors on proven tight-spacing containers; this preserves readable wrapping on long labels outside those containers. Compare fixture renders with multiline GPU name and single-line section marker.
2. In eww.scss, collect literal title and subtitle shadow values into shared scale-specific tokens; this makes reducing visual glow for a low-distraction theme a single controlled change. Compare compiled styles with the default and zero-shadow setting.
3. In eww.yuck gungnir, distinguish an unavailable GPU section visually by rendering the existing gpu_available flag, retaining the surrounding layout; a missing GPU should not look like a measured zero-watt idle GPU. Compare synthetic false/true payloads.
4. In eww.yuck, add a compact presentation mode which shows the CPU average as a separate visible labeled reading rather than only the eight individual rings; this lets a user choose a smaller panel while retaining overall load. Verify the compact and detailed snapshots consume the same cpu_avg field.

## 2026-12-23

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. In memory_info, skip unrecognized or empty meminfo lines rather than converting every value to an integer even when only six defined metrics are needed; check a fixture with an unrelated empty field.
2. In memory_info, detect impossible relationships such as available memory exceeding total memory, then report an invalid probe rather than rendering negative consumption; test inconsistent synthetic counters.
3. In top_processes, reject nonfinite parsed percentages before assembling JSON, since float parsing accepts values the final allow_nan=False serialization rejects; test a mocked ps output containing a nonfinite field.
4. In cpu_freq_temp, check subprocess completion status before accepting sensor output; test a failed sensors process that emitted a partially formed temperature line.
5. In cpu_percentages, distinguish guest-time already included in other Linux CPU counters from additional independent time fields before computing a total; validate against a hand-calculated /proc/stat fixture with guest counters.
6. In uptime_short, reject negative and nonfinite uptime values explicitly at input rather than producing misleading formatted text; test an inert proc fixture representing a damaged sample.
7. In tests/test_sysinfo.py, mock all collectors during the missing-metrics test so its assertion does not touch the test host's real disk, GPU and sensor utilities; run the same fixture under simulated hosts with differing availability.
8. In _atomic_cache, specify encoding and require UTF-8 for both write and read paths; a cache round-trip with a non-ASCII future label should not depend on process locale.

## 2026-12-24

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. In cpu_percentages, serialize the snapshot/cache replacement per independent sampler instance or establish a single-writer cache contract; overlapping polls can otherwise reorder the baseline used for subsequent intervals. Check two mocked overlapping samples and the next delta.
2. In cpu_freq_temp, inject the sysfs root in the same spirit as PROC_ROOT; this lets the sampler run fixtures entirely off-host. Test two synthetic directory trees without consulting host CPU-frequency policies.
3. In top_processes, validate requested ranking kind and result count at the API boundary instead of mapping every unknown kind to memory; compare expected cpu and ram ranking invocations with a rejected typo.
4. In collect, isolate the top-process row contract by validating required fields before merging with defaults, preventing malformed provider rows from disturbing the rendering shape. Test a short valid process list and one containing a missing percentage.

## 2026-12-25

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. In eww.yuck ring and big-ring, support a textual unrounded value on demand for readings near a rounding boundary, while retaining the compact rounded center label; compare 79.49 and 79.51 percent fixture values.
2. In eww.yuck proc-row, preserve a full process label through a tooltip while allowing a compact display width; verify a long synthetic process name does not force the percentage out of the visible panel.
3. In eww.yuck defwindow gungnir-gauges, move positional geometry to an optional display profile rather than copying the whole widget when placement differs; verify the same widget layout for two synthetic monitor geometries.
4. In eww.scss palette, provide an optional solid-background variant that ensures text contrast when wallpaper colors vary, retaining existing translucent styling by default; inspect computed contrast over two synthetic contrasting backgrounds.

## 2026-12-26

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. In scripts/sysinfo.py _atomic_cache, remove the temporary file on replacement failure while retaining the original valid cache; test a mocked replace exception and verify no orphan remains.
2. In memory_info, parse meminfo line units deliberately and skip unfamiliar unrelated lines rather than failing all memory metrics on an invalid optional row; test a valid required set plus one malformed optional key.
3. In disk_info, expose reserved-capacity accounting separately from ordinary occupied blocks because f_bavail differs from free blocks; validate the distinction on a synthetic statvfs tuple.
4. In gpu_info, distinguish missing numeric sensor fields from a genuine zero measurement in optional metric metadata while retaining numeric compatibility values; test a stub device row with unsupported power and genuine zero utilization.
5. In collect, isolate uptime_short from cpu_freq_temp so a temporary frequency collector failure does not prevent independent uptime reporting; verify a mock frequency failure and healthy uptime.

## 2026-12-27

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`59ee6393e09c`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/59ee6393e09cc4365b034680efaacfaf622fdf87); active.

1. In eww.yuck defpoll sys and scripts/sysinfo.defaults.json, include a static check that the literal initial JSON contains equal key sets and compatible value shapes with the collector defaults; verify intentional schema drift produces a targeted error.
2. In eww.yuck defwidget ring, define the displayed rounded value and visual progress as separate fields with a bounded progress value so text and graphics stay interpretable when supplied data is outside the documented range; test synthetic values below zero, above 100 and ordinary values.

## 2026-12-28

Default branch `main` at [`6163ab70a753`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/6163ab70a753887d266b21ad672ab0121c1f1886); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: scripts/sysinfo.py, eww.yuck.

1. In scripts/sysinfo.py cpu_percentages, reject a previous snapshot whose counter vector has a different length than the current vector after a kernel field-layout change, rather than subtracting sums that represent different fields; test a cache with fewer counters and a matching pair.
2. In scripts/sysinfo.py cpu_freq_temp, ignore negative or implausible frequency readings as unavailable input rather than averaging a malformed sysfs fixture into ordinary samples; test negative and valid readings without touching live sensors.
3. In scripts/sysinfo.py gpu_info, differentiate physical video-memory capacity from current used memory when inconsistent (used greater than total), reporting invalid observation instead of a valid percentage; test a stub multi-field row with over-capacity figures.
4. In scripts/sysinfo.py collect, validate the defaults document's top-level type and required shape before use and produce a targeted startup diagnostic when absent/malformed; test a complete defaults fixture and one with a non-list CPU field.

Limitations: Static source review only; no tests run or repository changes.

## 2026-12-29

Default branch `main` at [`5fa03833c780`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/5fa03833c7800a781b69926e7323ffcb125622ae); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: scripts/sysinfo.py collectors and eww.yuck..

1. In cpu_percentages, store a sample timestamp and boot identity with counter cache so a previous-boot sample with coincidentally increasing counters is not treated as a valid interval; fixture a cache from a different boot.
2. In cpu_percentages, avoid clamping inconsistent idle delta greater than total delta into apparent idle reading; test synthetic counter discontinuity and ordinary interval.
3. In memory_info, record whether swap is configured separately from swap utilization rather than displaying zero usage equivalently for no swap and unused configured swap; test both cases.
4. In top_processes, aggregate or label duplicate command-name rows with an explicit stable per-process identifier when the widget shows multiple identical names; test two processes with identical command text.
5. In collect, tag each metric group with observation age and source status rather than silently replacing failed collector values with indistinguishable defaults; test one failing and two healthy collectors.

Limitations: Static source review only; no tests run or repository changes.


## 2026-12-30

Default branch `main` at [`120c7061e878`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/120c7061e878c9f775f186c801f5317c626931dc); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: scripts/sysinfo.py, eww.yuck; cumulative ledger; second sample: tests/test_sysinfo.py, eww.scss

1. **scripts/sysinfo.py cpu_percentages** — Detect individual counter decreases even when aggregate total still rises
   - Payoff: Avoids an inconsistent interval published as ordinary CPU utilization
   - Check: Fixture one decreasing component while other component increases.
2. **scripts/sysinfo.py top_processes** — Parse candidate rows until n valid rows have been collected rather than slicing the raw output first
   - Payoff: Avoids blank or malformed rows reducing the displayed valid rankings
   - Check: Fixture malformed first line followed by n valid rows.
3. **scripts/sysinfo.py gpu_info** — Treat unexpected extra CSV columns as malformed unless parsed by a real CSV parser with specified header schema
   - Payoff: Prevents shifted metrics if adapter display name includes a comma
   - Check: Stub quoted device name with comma and malformed unquoted row.
4. **scripts/sysinfo.py cpu_freq_temp** — Permit signed Celsius readings in parsing rather than assuming positive values from the sensor
   - Payoff: Avoids incorrectly replacing genuine negative readings with default temperature
   - Check: Stub sensor output negative and ordinary Celsius.
5. **eww.yuck section and ring CPU display** — Provide a numeric CPU ID alongside rune-only individual core labels for troubleshooting
   - Payoff: Makes the widget map directly to system telemetry identifiers
   - Check: Check a fixture mapping cpu0 through cpu7 to distinct visible labels.
6. **tests/test_sysinfo.py test_corrupt_cpu_cache_is_replaced** — Assert the newly replaced cache is the exact read snapshot rather than merely contains cpu0
   - Payoff: Catches partial baseline persistence
   - Check: Fixture two CPU vectors and compare entire parsed cache.
7. **tests/test_sysinfo.py CollectorTests** — Cover fresh cache creation failure when the cache directory is unwritable but proc data remains valid
   - Payoff: Ensures sampler still returns shaped payload under a storage error
   - Check: Mock _atomic_cache raising OSError, verify values and average.
8. **eww.scss $blood palette and .ring-big** — Introduce a named critical-state selector keyed to the documented threshold with distinct label cue in addition to color
   - Payoff: Makes the existing critical palette semantic rather than unused
   - Check: Style fixture at 79%,80%,81% and ordinary state.
9. **eww.scss rune font-family group** — Create a snapshot test checking that runnable font fallback actually contains every used rune in the widget
   - Payoff: Avoids unexpected missing-glyph boxes on different desktops
   - Check: Compare mock font inventory with complete and incomplete glyph coverage.
10. **eww.scss .footer and .footer-runes** — Avoid inherited border and top padding being applied twice because both the footer box and inner label share .footer class
   - Payoff: Preserves expected panel height
   - Check: Inspect GTK style fixture for parent and nested label.

Coverage note: Static source review only; no executions or writes. Ten distinct new proposals; sampled, not exhaustive.



## 2026-12-31

Default branch `main` at [`0208117000ea`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/0208117000ea21efb480a2eb6d0b0e2e5668ac01); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **scripts/sysinfo.py gpu_info** — Return selected device identity separately from shortened display name
   - Payoff: Distinguishes presentation and underlying sample source
   - Check: Mock GPU names producing same shortened label.
2. **scripts/sysinfo.py gpu_info** — Handle query output via structured CSV parsing with exact field count
   - Payoff: Resolves quoted commas and malformed rows predictably
   - Check: Mock quoted device name and extra column.
3. **scripts/sysinfo.py top_processes** — Expose validated requested row count and number returned separately
   - Payoff: Makes sparse process data distinguishable from padding
   - Check: Mock two rows for five requested.
4. **scripts/sysinfo.py collect** — Partition CPU metadata and uptime collection into separate exception boundaries
   - Payoff: One failed temperature probe need not suppress uptime
   - Check: Mock failing temp collector and working uptime.

Coverage note: 4 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`49a634eb8178`](https://github.com/hrabanazviking/eww_viking_gauge_theme/tree/49a634eb8178a3905eb15a88e1d8bd7d543b24ee); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **scripts/sysinfo.py cpu_percentages** — Sampler coverage metadata: Emit count of sampled logical cores separate from display slots
   - Payoff: Clarifies averages when hardware has fewer visible counters
   - Check: Fixture four actual cores with eight display slots..
2. **scripts/sysinfo.py gpu_info** — Unavailable metric masks: Return distinct availability for optional individual GPU power and temperature fields
   - Payoff: Distinguishes supported device with missing sensor from true zero
   - Check: Fixture GPU response with unavailable power and ordinary utilization..
3. **scripts/sysinfo.py uptime_short** — Clock presentation contract: Expose raw uptime seconds separately from rounded display text
   - Payoff: Allows external consumers to compare elapsed time without parsing display
   - Check: Check minute/day boundary formatting and raw seconds..
4. **scripts/sysinfo.defaults.json** — Defaults schema version: Add version metadata shared with collector and initial widget data
   - Payoff: Makes compatible schema changes identifiable
   - Check: Compare generated payload and initial widget key contract..
5. **scripts/sysinfo.defaults.json** — Placeholder state semantics: Mark placeholder rows distinct from measured process rows
   - Payoff: Avoids reporting defaults as real zero-use processes
   - Check: Fixture empty and populated process lists..
6. **tests/test_sysinfo.py CollectorTests** — Full collector fixture: Stub frequency, uptime, GPU, disk and process probes in fallback-shape test
   - Payoff: Keeps test independent of host hardware and subprocess availability
   - Check: Review all fixture dependencies and compare two simulated machines..
7. **tests/test_sysinfo.py CollectorTests** — Defaults parity fixture: Check each required key from widget initial data against fallback JSON keys
   - Payoff: Catches drift when adding widget fields
   - Check: Synthetic removed key fails; complete set passes..
8. **eww.scss .panel** — Readable scale preset: Expose coordinated spacing/font scale tokens for larger text
   - Payoff: Allows layout tuning without editing every class
   - Check: Fixture 100% and 125% panel sizes..
9. **eww.yuck defwindow gungnir-gauges** — Monitor placement parameter: Make monitor index and window offsets explicit user preferences with existing defaults
   - Payoff: Improves multi-monitor installation portability
   - Check: Render config fixture for two monitor layouts..

Coverage note: 9 qualifying public proposals; bounded sample, no code changes or tests executed.
