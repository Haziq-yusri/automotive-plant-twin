# Automotive Plant Digital Twin

Interactive 3D digital twin of a 7-stage automotive bumper production line, from raw resin import through
injection moulding, QC, robotic assembly and JIS export. All data is simulated in the browser.

**Live page:** https://haziq-yusri.github.io/automotive-plant-twin/

## Navigation by process flow

New to the dashboard? Click **Guide** in the header (or press **H**) for a built-in how-to: the screen layout, what each
stage is for, common tasks with buttons that take you there, shortcuts, and what is shared.

The dashboard follows the material and information flow from plan to customer and back to improvement. The header
shows the stages with a live status dot on each (and the number of open complaints on Customer); a stage bar above the
content names the stage, offers its sections and steps to the previous or next stage.

| Stage | What it holds |
| --- | --- |
| Plant | Live 3D twin and 2D layout, with the station inspector and MES event stream alongside |
| 1 Plan | Line of balance against the delivery plan, run-rate forecast and line balancing |
| 2 Source | Inventory turnover, resin silos, reorder point and EOQ |
| 3 Make | Process plan, SOP, PFMEA, work instructions, PLC setpoints and the live line charts |
| 4 Maintain | MTBF / MTTR, availability target, downtime Pareto and Monte Carlo risk |
| 5 Customer | Deliveries, customer feedback and complaints tracked through 8D |
| 6 Improve | Profit and loss (P&L), value stream and kaizen, engineering economy and break-even |

## Features

- **KPI ribbon**: OEE (Availability × Performance × Quality), measured JPH, FPY, silo cover with auto-reorder,
  thermal window and line status, each with a sparkline and 15 s trend. Cards tint amber/red when off target, link to
  the matching detail view, and collapse into a one-line compact view.
- **Pipeline stepper**: live andon state, WIP, output (✓) and reject (✗) counters, takt utilization and fault/blocked/
  starved timers per stage, with flow arrows that turn amber or red when the line is blocked or stopped.
- **3D digital twin** (Three.js): moulding machine, chiller, 10 t bridge crane, robots, QC inspectors, reject pushers,
  storage racks, curved bumper fascias on carrier jigs, AGVs, building envelope with LED high-bays, control room,
  walkway, floor station numbers, fire points and an OEM trailer at the shipping dock. Live station labels, floor overlays (andon, takt utilization, WIP), fault beacon, selection outlines,
  double-click zoom, follow-camera, mouse/touch orbit, pan and pinch, and WASD/QE keyboard movement.
  A View menu toggles labels, building shell, high quality, minimap and auto-orbit (with an FPS readout); a fault banner
  with "Fly there" / "Clear fault" appears over the scene; a clickable minimap shows the camera footprint; and up to
  four camera views can be saved and recalled.
- **Simulation**: pull release at the bottleneck pace, conveyor accumulation, recipe drift affecting cycle time and
  defects, andon faults with blocked/starved propagation, keyframed robot programs and AGV missions with charging.
- **2D layout**: a live status board, plus a to-scale CAD general arrangement (7 px/m) with column grid, equipment
  footprints, robot reach envelopes, safety fences, AGV routes and chargers, dock, dimensions and title block.
  AGV travel trails with distance travelled, a measure tool, SVG export, layer toggles, zoom (buttons or Ctrl + scroll)
  and drag-to-pan.
- **Process plan & SOP**: IATF 16949 style control plan with document control, live moulding Cpk, an uptime-aware
  customer-takt calculator, line-balance (yamazumi) chart and what-if cycle times; a PFMEA ranked by live RPN with
  action tracking (RPN before → after); timed standard-work instructions; a process flow diagram with standard
  symbols and reject loops; CSV export.
- **VSM & ROI**: value stream map with current/future state built from the kaizen you select, lean metrics (takt/pitch,
  EPEI, lead time, PCE, Little's-law WIP, CO₂ per module), capacity vs customer demand, a kaizen implementation
  roadmap, a current-vs-future process table and an editable investment case. Operating profit per shift and the
  investment's cash flow (operating profit plus depreciation) come from the same cost model as the P&L.
- **Customer feedback & complaints** (stage 5): customer PPM against a 75 PPM target, open and overdue complaints,
  on-time delivery, an OEM supplier scorecard (quality, delivery, responsiveness) with a grade, average 8D closure time
  and cost of complaints; a 12-week chart of complaints and on-time delivery, a Pareto by problem, and a complaint log
  where each complaint moves through D1–D8 (containment due in 24 h, closure in 30 days, overdue rows flagged) with the
  containment, root cause and corrective action per problem. Log a complaint or feedback, simulate one, or export the
  log as CSV. The twin raises complaints on its own: a late JIS delivery when shipments fall 10 units behind plan during
  a stop, and quality escapes when the moulding recipe drifts or FPY drops. Complaints also appear in the MES stream and
  in the inspector's Quality tab for the station they trace back to. On the claude.ai version of the page the complaint
  log, feedback and 8D progress are shared and kept between visits (who logged or last updated each complaint is shown,
  teammates' new complaints appear in the MES stream, and view-only visitors can read but not change them); on this
  GitHub Pages copy they stay in the browser session. Complaints raised by the twin or simulated stay on your screen.
- **Engineering analyses** (now placed in their process stages: Plan, Source, Maintain and Improve), fed live by the simulation:
  - **Line of balance (LOB)**: the seven station exits are control points. An objective chart (planned vs shipped
    deliveries) is projected onto a progress chart of completions at each control point, with the line-of-balance step,
    shortfalls, where the gap opens, a run-rate forecast to the end of the shift, a chart window (10 min, 30 min or the
    whole plan), and a control-point table (lead time to ship, LOB quantity, actual, variance, trend sparkline; rows
    open the station in the inspector). A line-balancing card adds balance efficiency, balance delay, smoothness index
    and the minimum number of stations.
  - **MTBF / MTTR**: a 90-day maintenance history plus this session's faults give MTBF, MTTR, failure rate λ,
    inherent availability and R(8 h) per station and for the whole line as a series system, with MTBF/MTTR and R(t)
    charts and a what-if (MTBF +x %, MTTR −y %) that turns saved downtime into dollars per year. An availability-target
    calculator gives the MTBF or MTTR needed to reach it, a Pareto shows which stations cause the downtime, and a
    Monte Carlo of 2,000 simulated years (Poisson failures, lognormal repairs) shows the P50/P90 downtime and the
    margin at risk in a bad year, today and with the what-if.
  - **Engineering economy**: appraise improvement projects (predictive maintenance, spares kit, servo IMM retrofit or
    the reliability what-if) with PW, AW, FW, IRR, MIRR, simple and discounted payback, B/C ratio and break-even
    benefit. Before or after tax (straight line or MACRS 5/7-year), benefit growth, a cash-flow diagram, a ±20 %
    sensitivity tornado, a present-worth profile (PW against the interest rate, marking MARR and IRR), the factor
    formulas with the numbers filled in plus a capital-recovery check of AW, a project comparison and a cash-flow table
    with book value. Benefits are linked to the twin (downtime saved × ideal JPH × margin, or IMM energy saved) until you
    overwrite them; Reset restores a project's defaults.
  - **Profit and loss (P&L)**: an operations P&L for this shift (actual against plan) or the year (run-rate forecast
    against budget): revenue, material, direct labour, energy, logistics, contribution margin, scrap, customer
    complaints, automation and maintenance, depreciation, plant overhead, SG&A and operating profit (EBIT), with
    variance and % of revenue. A profit bridge starts from an ideal shift (bottleneck pace, standard costs) and takes
    away downtime, speed loss, scrap, energy and complaints, always ending at the actual operating profit. A chart
    follows operating profit through the shift against plan with a shift-end forecast, and a bar shows where each
    module's $49 goes at budget. One cost model (bought-in parts, logistics, plant overhead, SG&A and the complaints
    budget can be changed) now feeds VSM & ROI, break-even, engineering economy, inventory and the P&L, so their
    figures agree. Fixed costs are charged per operating hour, so a shift and the year use the same basis.
  - **Break-even (BEP)**: cost-volume-profit analysis with price (shared with VSM & ROI), variable cost and fixed cost
    linked to the shared cost model (or typed over), break-even volume per year and per shift, break-even revenue,
    contribution margin, margin of safety, operating leverage, the month the line breaks even, a target-profit volume,
    a break-even chart (revenue, fixed, variable and total cost lines, profit and loss wedges, customer demand, capacity
    and the live run rate) with the working
    shown step by step, and a ±10 % sensitivity table.
  - **Inventory turnover**: raw material (resin silos live, warehouse stock), WIP (carriers on the line live, queues
    between processes) and finished goods (JIS racks at the dock live, safety stock) valued at cost, with turns per
    year, days of cover, days on hand, holding cost and the session average; a value mix chart; the resin silo
    sawtooth (history plus a projected cycle to the reorder point and refill); and resin EOQ against the silo limit,
    with the reorder point, safety stock, trucks per year and what a third silo would save.
  - Settings in all six sections are remembered in the browser, and **Export CSV** saves the LOB, reliability,
    economy, break-even, inventory and P&L tables in one file (copied to the clipboard inside the claude.ai artifact).
- **PLC setpoints**: six setpoints (line speed, barrel temperature, clamp force, mould coolant, dryer temperature,
  QC target) with recipe windows and live effects, recipe presets, live or staged editing with Apply/Discard, and
  change history with undo. Each setpoint shows its measured process value (PV) with a mini trend, off-window chips
  reset a setpoint to recipe in one click, the active recipe is highlighted, and staged edits show a predicted impact
  on ideal JPH, moulding cycle, energy and defect risk before Apply.
- **Live charts**: cycle times (including recipe drift), shift trends and output vs target (with fault and setpoint-change
  markers), andon timeline, SPC X̄ chart of moulding shot weight with Cpk, a downtime Pareto, and a Process chart of
  PV vs setpoint with the recipe window; freeze/resume and CSV export of any chart. The chart card stays in view while
  scrolling the setpoints.
- **MES event stream**: fills the inspector column; category, severity (click the counters) and station filters,
  search with highlighted matches, and an event-rate histogram whose bars filter the list to that 30 s slot. Alarms
  follow an ISA-18.2-style lifecycle: e-stops, SPC out-of-control points and low AGV batteries show ACTIVE with a live
  timer, then CLEARED with the duration once the condition returns to normal. Repeat collapsing, expandable events
  with inspect/show-in-3D/copy, acknowledgement with notes and time, auto-escalation of unacknowledged errors after
  2 plant-minutes, "show older" paging, full keyboard use (↑ ↓, Enter, A), and CSV export of the filtered view.
- **Station inspector**: an alarm callout with Ack / View for unacknowledged or active alarms at the station, tab
  badges (PM due, high-risk failure modes, unacknowledged alarms), arrow-key tabs, and an e-stop cause picker.
  Overview (live KPIs, cycle sparkline with hover readout, availability, cycle vs design, andon state split over the
  last 2 min), Equipment (specs and a preventive-maintenance tracker), Quality (control plan and PFMEA risks) and
  History (fault history, MTTR, events that open in the stream).

## Keyboard

| Key | Action |
| --- | --- |
| W A S D | Move the camera (Shift = faster) |
| Q / E | Rotate the camera |
| R | Reset to the full-plant view |
| ← / → or 1–7 | Select station |
| Space | Pause / resume the line |
| F | Trigger or clear a fault at the selected station |
| P | Presentation mode |
| C | Save a snapshot of the 3D view |
| / | Search the event stream |
| ↑ ↓ · Enter · A | In the event list: move, open details, acknowledge |
| H | Open the how-to guide |
| ? | Show keyboard shortcuts |
| Esc | Close panels and menus |

## Files

`index.html` is a single self-contained page (Three.js r128, Chart.js 4.4.1 and Lucide icons load from public CDNs).

## Licence

Copyright (c) 2026 Haziq-yusri. The dashboard's own code and content are licensed under the
[PolyForm Noncommercial License 1.0.0](LICENSE.md). You may use, change and share it for any noncommercial purpose,
for example personal study, research, hobby projects, or use by a school, charity, public research body or government
institution. Commercial use is not covered and needs a separate licence from the author (ask through GitHub). Anyone
you give a copy to must also get the licence terms (or their link) and this line:

Required Notice: Copyright (c) 2026 Haziq-yusri (https://github.com/Haziq-yusri)

This is a source-available licence, not an OSI-approved open-source licence. Third-party parts keep their own
licences: Three.js r128 (MIT), Chart.js 4.4.1 (MIT) and Lucide 0.460 (ISC) load from public CDNs, Tailwind CSS
v3.4.17 (MIT) is compiled into the page, and the Inter and JetBrains Mono fonts (SIL Open Font License 1.1) load from
Google Fonts.
