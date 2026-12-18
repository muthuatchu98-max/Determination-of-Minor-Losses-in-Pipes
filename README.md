Determination of Minor Losses in Pipes
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Minor Losses in Pipes Virtual Lab | Civil &amp; Hydraulics Engineering</title>
  <meta name="description" content="Interactive Civil and Hydraulics Engineering Virtual Laboratory for determining minor head losses and loss coefficients in pipe fittings." />
  <meta property="og:title" content="Minor Losses in Pipes Virtual Lab" />
  <meta property="og:description" content="Interactive Civil and Hydraulics Engineering Virtual Laboratory for determining minor head losses and loss coefficients in pipe fittings." />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
  <style>
    :root {
      --bg-canvas: #f3f6fa;
      --bg-surface: #ffffff;
      --bg-subtle: #f8fafc;
      --bg-muted: #e9eff6;
      --border-hairline: #d5e0ec;
      --border-strong: #b4c6da;
      --navy-950: #081c36;
      --navy-900: #0c2b52;
      --blue-800: #114b8a;
      --blue-700: #1660ad;
      --blue-600: #1d4ed8;
      --cyan-700: #0369a1;
      --cyan-600: #0284c7;
      --cyan-100: #e0f2fe;
      --text-primary: #0f172a;
      --text-secondary: #334155;
      --text-muted: #64748b;
      --success-text: #047857;
      --success-bg: #ecfdf5;
      --success-border: #a7f3d0;
      --warning-text: #b45309;
      --warning-bg: #fffbeb;
      --warning-border: #fde68a;
      --danger-text: #b91c1c;
      --danger-bg: #fef2f2;
      --danger-border: #fecaca;
      --radius-sm: 6px;
      --radius-md: 8px;
      --radius-lg: 10px;
      --font-sans: 'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif;
      --font-mono: 'Consolas', 'SFMono-Regular', 'Liberation Mono', Menlo, monospace;
      --transition: 160ms cubic-bezier(0.16, 1, 0.3, 1);
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--bg-canvas);
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-size: 15px;
      line-height: 1.55;
      -webkit-font-smoothing: antialiased;
    }

    .tabular {
      font-family: var(--font-mono);
      font-variant-numeric: tabular-nums;
    }

    /* Focus rings */
    button:focus-visible,
    input:focus-visible,
    select:focus-visible,
    [tabindex]:focus-visible {
      outline: 2px solid var(--blue-600);
      outline-offset: 2px;
    }

    /* Header */
    .lab-header {
      background: linear-gradient(135deg, var(--navy-950) 0%, var(--navy-900) 55%, var(--blue-800) 100%);
      color: #ffffff;
      border-bottom: 1px solid #08203e;
    }

    .header-inner {
      max-width: 1440px;
      margin: 0 auto;
      padding: 16px 24px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px 24px;
    }

    .header-title-block {
      min-width: 260px;
      flex: 1 1 420px;
    }

    .header-dept {
      font-size: 12px;
      letter-spacing: 0.06em;
      color: #bae6fd;
      font-weight: 600;
      margin: 0 0 2px 0;
    }

    .header-experiment {
      margin: 0;
      font-size: clamp(1.15rem, 2vw, 1.55rem);
      font-weight: 700;
      letter-spacing: -0.01em;
      color: #ffffff;
      text-wrap: balance;
    }

    .header-progress-block {
      flex: 0 1 320px;
      min-width: 240px;
    }

    .progress-meta {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      font-size: 12px;
      color: #dbeafe;
      margin-bottom: 6px;
      font-weight: 500;
    }

    .progress-track {
      height: 8px;
      background: rgba(255, 255, 255, 0.18);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 20%;
      background: #38bdf8;
      border-radius: 999px;
      transition: width 260ms cubic-bezier(0.16, 1, 0.3, 1);
    }

    /* Student Info Strip */
    .student-bar {
      background: var(--bg-surface);
      border-bottom: 1px solid var(--border-hairline);
    }

    .student-bar-inner {
      max-width: 1440px;
      margin: 0 auto;
      padding: 12px 24px;
      display: grid;
      grid-template-columns: repeat(4, minmax(170px, 1fr));
      gap: 12px 16px;
      align-items: end;
    }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .field-group label {
      font-size: 12px;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .field-input,
    .field-select {
      width: 100%;
      min-height: 38px;
      padding: 6px 10px;
      font-family: var(--font-sans);
      font-size: 14px;
      color: var(--text-primary);
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-sm);
      transition: border-color var(--transition), background-color var(--transition);
    }

    .field-input:hover,
    .field-select:hover {
      border-color: var(--border-strong);
    }

    .field-input:focus,
    .field-select:focus {
      background: #ffffff;
      border-color: var(--blue-600);
      outline: none;
    }

    /* App Shell Layout */
    .app-shell {
      max-width: 1440px;
      margin: 0 auto;
      padding: 20px 24px 36px;
      display: grid;
      grid-template-columns: 276px minmax(0, 1fr);
      gap: 20px;
      align-items: start;
    }

    /* Sidebar Navigation */
    .sidebar {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-lg);
      padding: 16px;
      position: sticky;
      top: 16px;
    }

    .sidebar-title {
      font-size: 13px;
      font-weight: 700;
      color: var(--text-secondary);
      margin: 0 0 12px 0;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-hairline);
    }

    .step-nav-list {
      list-style: none;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .step-nav-btn {
      width: 100%;
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 10px 12px;
      text-align: left;
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      cursor: pointer;
      color: var(--text-primary);
      transition: background-color var(--transition), border-color var(--transition), transform var(--transition);
    }

    .step-nav-btn:hover:not(.is-locked) {
      background: var(--bg-muted);
      border-color: var(--border-strong);
    }

    .step-nav-btn.is-active {
      background: #eff6ff;
      border-color: var(--blue-700);
      color: var(--navy-900);
    }

    .step-nav-btn.is-completed {
      background: var(--bg-surface);
      border-color: var(--success-border);
    }

    .step-nav-btn.is-locked {
      opacity: 0.65;
      cursor: not-allowed;
      background: var(--bg-subtle);
    }

    .step-num-box {
      width: 26px;
      height: 26px;
      flex-shrink: 0;
      border-radius: var(--radius-sm);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      font-weight: 700;
      font-family: var(--font-mono);
      background: var(--bg-muted);
      color: var(--text-secondary);
      margin-top: 1px;
    }

    .step-nav-btn.is-active .step-num-box {
      background: var(--blue-700);
      color: #ffffff;
    }

    .step-nav-btn.is-completed .step-num-box {
      background: var(--success-text);
      color: #ffffff;
    }

    .step-nav-meta {
      display: flex;
      flex-direction: column;
      gap: 2px;
      min-width: 0;
    }

    .step-nav-label {
      font-size: 13px;
      font-weight: 600;
      line-height: 1.3;
    }

    .step-nav-state {
      font-size: 11px;
      color: var(--text-muted);
      font-weight: 500;
    }

    .step-nav-btn.is-active .step-nav-state {
      color: var(--blue-700);
      font-weight: 600;
    }

    .step-nav-btn.is-completed .step-nav-state {
      color: var(--success-text);
      font-weight: 600;
    }

    .sidebar-summary {
      margin-top: 16px;
      padding-top: 14px;
      border-top: 1px solid var(--border-hairline);
      font-size: 12px;
      color: var(--text-secondary);
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .summary-row {
      display: flex;
      justify-content: space-between;
      gap: 8px;
    }

    .summary-row strong {
      color: var(--text-primary);
      font-weight: 600;
      text-align: right;
    }

    /* Notice Toast / Inline Banner */
    .lock-notice {
      display: none;
      margin-bottom: 16px;
      padding: 12px 16px;
      border-radius: var(--radius-md);
      background: var(--warning-bg);
      border: 1px solid var(--warning-border);
      color: var(--warning-text);
      font-size: 13px;
      font-weight: 600;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .lock-notice.visible {
      display: flex;
    }

    /* Workspace Main Cards */
    .workspace {
      min-width: 0;
    }

    .stage-panel {
      display: none;
      flex-direction: column;
      gap: 20px;
    }

    .stage-panel.active {
      display: flex;
    }

    .card {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-lg);
      padding: 20px 24px;
    }

    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border-hairline);
    }

    .card-title {
      margin: 0;
      font-size: 17px;
      font-weight: 700;
      color: var(--navy-900);
    }

    .card-subtitle {
      margin: 2px 0 0 0;
      font-size: 13px;
      color: var(--text-muted);
    }

    /* Buttons */
    .btn-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      min-height: 40px;
      padding: 8px 16px;
      font-family: var(--font-sans);
      font-size: 13px;
      font-weight: 600;
      border-radius: var(--radius-sm);
      border: 1px solid transparent;
      cursor: pointer;
      white-space: nowrap;
      transition: background-color var(--transition), border-color var(--transition), color var(--transition), opacity var(--transition);
    }

    .btn:disabled {
      opacity: 0.48;
      cursor: not-allowed;
    }

    .btn-primary {
      background: var(--blue-700);
      color: #ffffff;
      border-color: var(--blue-700);
    }

    .btn-primary:hover:not(:disabled) {
      background: var(--blue-800);
      border-color: var(--blue-800);
    }

    .btn-secondary {
      background: var(--bg-surface);
      color: var(--text-primary);
      border-color: var(--border-strong);
    }

    .btn-secondary:hover:not(:disabled) {
      background: var(--bg-muted);
    }

    .btn-success {
      background: var(--success-text);
      color: #ffffff;
      border-color: var(--success-text);
    }

    .btn-success:hover:not(:disabled) {
      background: #065f46;
    }

    .btn-danger {
      background: var(--danger-bg);
      color: var(--danger-text);
      border-color: var(--danger-border);
    }

    .btn-danger:hover:not(:disabled) {
      background: #fee2e2;
    }

    .btn-sm {
      min-height: 32px;
      padding: 4px 10px;
      font-size: 12px;
    }

    /* Segmented controls */
    .segmented-group {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      padding: 4px;
      background: var(--bg-muted);
      border-radius: var(--radius-md);
      border: 1px solid var(--border-hairline);
    }

    .seg-btn {
      padding: 7px 12px;
      min-height: 34px;
      font-size: 12.5px;
      font-weight: 600;
      border: 1px solid transparent;
      border-radius: var(--radius-sm);
      background: transparent;
      color: var(--text-secondary);
      cursor: pointer;
      white-space: nowrap;
      transition: background-color var(--transition), color var(--transition), border-color var(--transition);
    }

    .seg-btn:hover {
      color: var(--text-primary);
      background: rgba(255, 255, 255, 0.55);
    }

    .seg-btn.active {
      background: #ffffff;
      color: var(--blue-800);
      border-color: var(--border-hairline);
    }

    /* Aim statement box */
    .aim-statement {
      font-size: 16px;
      font-weight: 500;
      color: var(--navy-900);
      background: #f0f6fc;
      border: 1px solid #bfdbfe;
      border-radius: var(--radius-md);
      padding: 16px 20px;
      margin: 0;
    }

    /* Interactive Apparatus Grid */
    .apparatus-layout {
      display: grid;
      grid-template-columns: minmax(0, 1.55fr) minmax(290px, 1fr);
      gap: 18px;
      align-items: start;
    }

    .svg-stage-wrap {
      background: #f8fbff;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 10px;
      overflow: hidden;
    }

    .svg-stage-wrap svg {
      width: 100%;
      height: auto;
      display: block;
    }

    .svg-component {
      cursor: pointer;
      transition: opacity 150ms ease, filter 150ms ease;
    }

    .svg-component:hover {
      filter: drop-shadow(0 0 4px rgba(29, 78, 216, 0.35));
    }

    .svg-component.selected .comp-highlight {
      stroke: #1d4ed8;
      stroke-width: 2.5;
    }

    .component-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 12px;
    }

    .comp-btn {
      padding: 6px 10px;
      min-height: 32px;
      font-size: 12px;
      font-weight: 600;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-hairline);
      background: var(--bg-subtle);
      color: var(--text-secondary);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      transition: background-color var(--transition), border-color var(--transition);
    }

    .comp-btn.explored {
      border-color: var(--success-border);
      background: var(--success-bg);
      color: var(--success-text);
    }

    .comp-btn.selected {
      border-color: var(--blue-700);
      background: #eff6ff;
      color: var(--blue-800);
    }

    .inspector-box {
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .inspector-title {
      margin: 0;
      font-size: 16px;
      font-weight: 700;
      color: var(--navy-900);
    }

    .inspector-item h4 {
      margin: 0 0 3px 0;
      font-size: 12px;
      font-weight: 700;
      color: var(--blue-800);
    }

    .inspector-item p {
      margin: 0;
      font-size: 13.5px;
      color: var(--text-secondary);
    }

    /* Theory & Equations */
    .theory-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }

    .formula-block {
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 14px 16px;
    }

    .formula-math {
      font-family: var(--font-mono);
      font-size: 15px;
      font-weight: 700;
      color: var(--navy-900);
      background: #ffffff;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-sm);
      padding: 8px 12px;
      margin: 8px 0;
      overflow-x: auto;
    }

    /* Tooltips */
    .term-tip {
      position: relative;
      display: inline-block;
      border-bottom: 1px dashed var(--blue-700);
      color: var(--blue-800);
      font-weight: 600;
      cursor: help;
    }

    .term-tip .tip-popup {
      visibility: hidden;
      opacity: 0;
      position: absolute;
      bottom: calc(100% + 8px);
      left: 50%;
      transform: translateX(-50%);
      width: 240px;
      background: var(--navy-950);
      color: #ffffff;
      font-size: 12px;
      font-weight: 400;
      line-height: 1.45;
      padding: 9px 11px;
      border-radius: var(--radius-sm);
      z-index: 40;
      pointer-events: none;
      transition: opacity 140ms ease;
    }

    .term-tip:hover .tip-popup,
    .term-tip:focus .tip-popup {
      visibility: visible;
      opacity: 1;
    }

    /* Step 2 Calibration */
    .setup-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 18px;
    }

    .config-block {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .fluid-props-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 12px;
    }

    .prop-stat {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .prop-label {
      font-size: 12px;
      color: var(--text-muted);
      font-weight: 500;
    }

    .prop-val {
      font-size: 16px;
      font-weight: 700;
      color: var(--navy-900);
    }

    .checklist-ul {
      list-style: none;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .check-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 10px 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-hairline);
      background: var(--bg-subtle);
      font-size: 13px;
    }

    .check-row.pass {
      background: var(--success-bg);
      border-color: var(--success-border);
      color: var(--success-text);
    }

    .check-row.fail {
      background: var(--warning-bg);
      border-color: var(--warning-border);
      color: var(--warning-text);
    }

    .check-badge {
      font-size: 12px;
      font-weight: 700;
      white-space: nowrap;
    }

    .warnings-stack {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-top: 12px;
    }

    .alert-box {
      padding: 10px 14px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      font-weight: 600;
      display: flex;
      align-items: flex-start;
      gap: 8px;
    }

    .alert-warning {
      background: var(--warning-bg);
      border: 1px solid var(--warning-border);
      color: var(--warning-text);
    }

    .alert-danger {
      background: var(--danger-bg);
      border: 1px solid var(--danger-border);
      color: var(--danger-text);
    }

    .alert-success {
      background: var(--success-bg);
      border: 1px solid var(--success-border);
      color: var(--success-text);
    }

    .alert-info {
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      color: var(--blue-800);
    }

    /* Step 3 Simulation */
    .sim-layout {
      display: grid;
      grid-template-columns: minmax(0, 1.5fr) minmax(320px, 1fr);
      gap: 18px;
      align-items: start;
    }

    .telemetry-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
    }

    .telemetry-cell {
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-sm);
      padding: 9px 11px;
    }

    .telemetry-cell .t-label {
      font-size: 11.5px;
      color: var(--text-muted);
      font-weight: 600;
    }

    .telemetry-cell .t-value {
      font-size: 16px;
      font-weight: 700;
      color: var(--navy-900);
      margin-top: 2px;
    }

    .control-deck {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .slider-box {
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 12px;
    }

    .slider-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 8px;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--blue-700);
      cursor: pointer;
    }

    .procedure-list {
      list-style: none;
      margin: 0;
      padding: 0;
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 6px 12px;
      font-size: 12.5px;
    }

    .proc-item {
      padding: 5px 8px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-hairline);
      background: var(--bg-subtle);
      color: var(--text-secondary);
    }

    .proc-item.done {
      background: var(--success-bg);
      border-color: var(--success-border);
      color: var(--success-text);
      font-weight: 600;
    }

    .proc-item.current {
      background: #eff6ff;
      border-color: var(--blue-700);
      color: var(--blue-800);
      font-weight: 700;
    }

    /* Tables */
    .table-scroll {
      width: 100%;
      overflow-x: auto;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
    }

    table.data-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12.5px;
      background: #ffffff;
    }

    table.data-table th,
    table.data-table td {
      padding: 9px 10px;
      text-align: right;
      border-bottom: 1px solid var(--border-hairline);
      white-space: nowrap;
    }

    table.data-table th:first-child,
    table.data-table td:first-child,
    table.data-table th.text-left,
    table.data-table td.text-left {
      text-align: left;
    }

    table.data-table thead th {
      background: var(--bg-muted);
      color: var(--navy-900);
      font-weight: 700;
      border-bottom: 1px solid var(--border-strong);
    }

    table.data-table tbody tr:hover {
      background: var(--bg-subtle);
    }

    .val-measured {
      color: #0369a1;
      font-weight: 600;
    }

    .val-calculated {
      color: #0f172a;
      font-weight: 600;
    }

    .val-reference {
      color: #6d28d9;
      font-weight: 600;
    }

    /* Graphs Grid */
    .graphs-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 18px;
    }

    .graph-card {
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 14px;
      position: relative;
    }

    .graph-card.full-span {
      grid-column: 1 / -1;
    }

    .graph-title {
      margin: 0 0 8px 0;
      font-size: 14px;
      font-weight: 700;
      color: var(--navy-900);
    }

    .graph-canvas-wrap {
      position: relative;
      width: 100%;
    }

    .graph-canvas {
      width: 100%;
      height: 280px;
      display: block;
      background: #ffffff;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-sm);
      cursor: crosshair;
    }

    .graph-tooltip {
      position: absolute;
      display: none;
      pointer-events: none;
      background: var(--navy-950);
      color: #ffffff;
      font-family: var(--font-mono);
      font-size: 11.5px;
      padding: 6px 9px;
      border-radius: var(--radius-sm);
      z-index: 20;
      white-space: nowrap;
    }

    /* Step 5 KPI Summary & Quiz */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;
    }

    .kpi-box {
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 12px 14px;
    }

    .kpi-box .kpi-label {
      font-size: 12px;
      color: var(--text-muted);
      font-weight: 600;
    }

    .kpi-box .kpi-val {
      font-size: 18px;
      font-weight: 700;
      color: var(--navy-900);
      margin-top: 4px;
    }

    .quiz-question {
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 16px;
      margin-bottom: 14px;
    }

    .quiz-q-title {
      margin: 0 0 10px 0;
      font-size: 14.5px;
      font-weight: 700;
      color: var(--navy-900);
    }

    .quiz-options {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
    }

    .quiz-opt-btn {
      text-align: left;
      padding: 10px 12px;
      min-height: 42px;
      background: #ffffff;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-sm);
      font-size: 13.5px;
      color: var(--text-primary);
      cursor: pointer;
      transition: border-color var(--transition), background-color var(--transition);
    }

    .quiz-opt-btn:hover:not(:disabled) {
      border-color: var(--blue-700);
      background: #eff6ff;
    }

    .quiz-opt-btn.selected-correct {
      background: var(--success-bg);
      border-color: var(--success-text);
      color: var(--success-text);
      font-weight: 600;
    }

    .quiz-opt-btn.selected-wrong {
      background: var(--danger-bg);
      border-color: var(--danger-text);
      color: var(--danger-text);
      font-weight: 600;
    }

    .quiz-feedback {
      margin-top: 10px;
      padding: 9px 12px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      display: none;
    }

    .quiz-feedback.visible {
      display: block;
    }

    /* Modal for Editing Trial */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(8, 28, 54, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-dialog {
      background: #ffffff;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-lg);
      max-width: 460px;
      width: 100%;
      padding: 20px 24px;
    }

    /* SVG Flow Animation */
    @keyframes flowDash {
      to {
        stroke-dashoffset: -36;
      }
    }

    @keyframes spinImpeller {
      to {
        transform: rotate(360deg);
      }
    }

    .flow-stream {
      stroke-dasharray: 10 8;
      animation: flowDash 1.1s linear infinite;
    }

    .flow-stream.paused {
      animation-play-state: paused;
      opacity: 0.25;
    }

    .impeller-blades.spinning {
      transform-box: fill-box;
      transform-origin: center;
      animation: spinImpeller 0.65s linear infinite;
    }

    @media (prefers-reduced-motion: reduce) {
      .flow-stream,
      .impeller-blades.spinning {
        animation: none !important;
      }
    }

    /* Printable Report Section */
    .report-document {
      background: #ffffff;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-lg);
      padding: 24px;
    }

    .report-sec {
      margin-bottom: 18px;
      padding-bottom: 14px;
      border-bottom: 1px solid var(--border-hairline);
    }

    .report-sec:last-child {
      border-bottom: none;
      margin-bottom: 0;
    }

    .report-sec h3 {
      margin: 0 0 8px 0;
      font-size: 15px;
      color: var(--navy-900);
    }

    .report-graphs-print {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 12px;
    }

    .report-graphs-print img {
      width: 100%;
      height: auto;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-sm);
    }

    /* Responsive Breakpoints */
    @media (max-width: 1120px) {
      .app-shell {
        grid-template-columns: 1fr;
      }
      .sidebar {
        position: static;
      }
      .step-nav-list {
        display: grid;
        grid-template-columns: repeat(5, minmax(140px, 1fr));
        overflow-x: auto;
      }
      .sidebar-summary {
        display: none;
      }
      .apparatus-layout,
      .sim-layout {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 820px) {
      .student-bar-inner {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .theory-grid,
      .setup-grid,
      .graphs-grid,
      .quiz-options,
      .kpi-grid,
      .report-graphs-print {
        grid-template-columns: 1fr;
      }
      .procedure-list {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 560px) {
      .header-inner,
      .student-bar-inner,
      .app-shell {
        padding-left: 14px;
        padding-right: 14px;
      }
      .student-bar-inner {
        grid-template-columns: 1fr;
      }
      .card {
        padding: 16px;
      }
    }

    /* Print Stylesheet */
    @media print {
      body {
        background: #ffffff;
        color: #000000;
        font-size: 11pt;
      }
      .lab-header {
        background: #ffffff !important;
        color: #000000 !important;
        border-bottom: 2px solid #000000;
      }
      .header-dept,
      .header-experiment {
        color: #000000 !important;
      }
      .header-progress-block,
      .sidebar,
      .no-print,
      #stage-1,
      #stage-2,
      #stage-3,
      #stage-4,
      #viva-interactive-card,
      #result-actions-card,
      .lock-notice {
        display: none !important;
      }
      .app-shell {
        display: block;
        padding: 0;
        margin: 0;
      }
      .stage-panel {
        display: none !important;
      }
      #stage-5 {
        display: block !important;
      }
      .student-bar {
        border-bottom: 1px solid #999999;
        margin-bottom: 12px;
      }
      .field-input {
        border: none;
        padding: 0;
        background: transparent;
        font-weight: 600;
      }
      .report-document {
        border: none;
        padding: 0;
      }
      .report-sec {
        page-break-inside: avoid;
      }
    }
  </style>
</head>
<body>
  <header class="lab-header">
    <div class="header-inner">
      <div class="header-title-block">
        <p class="header-dept">CIVIL AND HYDRAULICS ENGINEERING VIRTUAL LABORATORY</p>
        <h1 class="header-experiment">DETERMINATION OF MINOR LOSSES IN PIPES</h1>
      </div>
      <div class="header-progress-block">
        <div class="progress-meta">
          <span id="progress-stage-label">Stage 1 of 5 · Aim &amp; Apparatus</span>
          <span id="progress-percent" class="tabular">20%</span>
        </div>
        <div class="progress-track" role="progressbar" aria-valuemin="0" aria-valuemax="100" aria-valuenow="20" id="progress-bar-aria">
          <div class="progress-fill" id="progress-fill"></div>
        </div>
      </div>
    </div>
  </header>

  <section class="student-bar" aria-label="Student Information">
    <div class="student-bar-inner">
      <div class="field-group">
        <label for="student-name">Student Name</label>
        <input id="student-name" class="field-input" type="text" value="Aarav Nair" placeholder="Enter full name" />
      </div>
      <div class="field-group">
        <label for="register-number">Register Number</label>
        <input id="register-number" class="field-input tabular" type="text" value="CE2026-042" placeholder="e.g. CE2026-042" />
      </div>
      <div class="field-group">
        <label for="student-dept">Department</label>
        <input id="student-dept" class="field-input" type="text" value="Civil Engineering" placeholder="Department name" />
      </div>
      <div class="field-group">
        <label for="experiment-date">Experiment Date</label>
        <input id="experiment-date" class="field-input tabular" type="date" />
      </div>
    </div>
  </section>

  <div class="app-shell">
    <aside class="sidebar no-print" aria-label="Experimental Workflow Navigation">
      <h2 class="sidebar-title">Experimental Stages</h2>
      <ul class="step-nav-list" id="step-nav-list">
        <li>
          <button type="button" class="step-nav-btn is-active" data-step="1" id="nav-step-1">
            <span class="step-num-box">1</span>
            <span class="step-nav-meta">
              <span class="step-nav-label">Aim &amp; Apparatus</span>
              <span class="step-nav-state" id="nav-state-1">In Progress</span>
            </span>
          </button>
        </li>
        <li>
          <button type="button" class="step-nav-btn is-locked" data-step="2" id="nav-step-2">
            <span class="step-num-box">2</span>
            <span class="step-nav-meta">
              <span class="step-nav-label">Setup &amp; Calibration</span>
              <span class="step-nav-state" id="nav-state-2">Locked</span>
            </span>
          </button>
        </li>
        <li>
          <button type="button" class="step-nav-btn is-locked" data-step="3" id="nav-step-3">
            <span class="step-num-box">3</span>
            <span class="step-nav-meta">
              <span class="step-nav-label">Experimental Trials</span>
              <span class="step-nav-state" id="nav-state-3">Locked</span>
            </span>
          </button>
        </li>
        <li>
          <button type="button" class="step-nav-btn is-locked" data-step="4" id="nav-step-4">
            <span class="step-num-box">4</span>
            <span class="step-nav-meta">
              <span class="step-nav-label">Calculations &amp; Graphs</span>
              <span class="step-nav-state" id="nav-state-4">Locked</span>
            </span>
          </button>
        </li>
        <li>
          <button type="button" class="step-nav-btn is-locked" data-step="5" id="nav-step-5">
            <span class="step-num-box">5</span>
            <span class="step-nav-meta">
              <span class="step-nav-label">Result &amp; Viva-Voce</span>
              <span class="step-nav-state" id="nav-state-5">Locked</span>
            </span>
          </button>
        </li>
      </ul>

      <div class="sidebar-summary">
        <div class="summary-row"><span>Selected Fitting</span><strong id="side-fitting">Sudden Enlargement</strong></div>
        <div class="summary-row"><span>Pipe Diameter</span><strong id="side-diameter" class="tabular">25 mm</strong></div>
        <div class="summary-row"><span>Water Temp</span><strong id="side-temp" class="tabular">20.0 °C</strong></div>
        <div class="summary-row"><span>Valid Trials</span><strong id="side-trials" class="tabular">0 / 5</strong></div>
      </div>
    </aside>

    <main class="workspace">
      <div class="lock-notice" id="lock-notice" role="alert">
        <span id="lock-notice-text">Complete the current stage before advancing.</span>
        <button type="button" class="btn btn-secondary btn-sm" id="dismiss-lock-notice">Dismiss</button>
      </div>

      <!-- ==================== STEP 1: AIM & APPARATUS ==================== -->
      <section id="stage-1" class="stage-panel active" aria-labelledby="s1-heading">
        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title" id="s1-heading">Step 1 · Aim &amp; Apparatus Familiarization</h2>
              <p class="card-subtitle">Explore every component of the hydraulic bench and review the governing minor-loss theory.</p>
            </div>
            <span class="tabular" style="font-size:13px;font-weight:700;color:var(--blue-800);" id="explored-counter">Components Explored: 0 / 11</span>
          </div>
          <p class="aim-statement">
            <strong>Aim:</strong> To determine the coefficient of minor loss for different pipe fittings and components by measuring the loss of hydraulic head experimentally.
          </p>
        </div>

        <div class="card">
          <div class="card-header">
            <div>
              <h3 class="card-title">Interactive Hydraulic Bench Schematic</h3>
              <p class="card-subtitle">Click on each component in the schematic (or component buttons below) to inspect its engineering role.</p>
            </div>
            <div class="segmented-group" id="s1-fitting-preview-group" role="group" aria-label="Preview Pipe Fitting">
              <button type="button" class="seg-btn active" data-preview-fitting="enlargement">Sudden Enlargement</button>
              <button type="button" class="seg-btn" data-preview-fitting="contraction">Sudden Contraction</button>
              <button type="button" class="seg-btn" data-preview-fitting="bend">90° Bend</button>
              <button type="button" class="seg-btn" data-preview-fitting="elbow">Elbow</button>
              <button type="button" class="seg-btn" data-preview-fitting="entrance">Entrance</button>
              <button type="button" class="seg-btn" data-preview-fitting="exit">Exit</button>
            </div>
          </div>

          <div class="apparatus-layout">
            <div>
              <div class="svg-stage-wrap">
                <svg id="s1-svg" viewBox="0 0 920 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Minor Losses Hydraulic Bench Apparatus Diagram">
                  <defs>
                    <linearGradient id="waterGrad" x1="0" y1="0" x2="0" y2="1">
                      <stop offset="0%" stop-color="#38bdf8" stop-opacity="0.75" />
                      <stop offset="100%" stop-color="#0284c7" stop-opacity="0.92" />
                    </linearGradient>
                    <linearGradient id="pipeMetal" x1="0" y1="0" x2="0" y2="1">
                      <stop offset="0%" stop-color="#cbd5e1" />
                      <stop offset="50%" stop-color="#e2e8f0" />
                      <stop offset="100%" stop-color="#94a3b8" />
                    </linearGradient>
                    <marker id="arrowBlue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                      <path d="M 0 1 L 10 5 L 0 9 z" fill="#0369a1" />
                    </marker>
                  </defs>

                  <!-- Bench Frame -->
                  <rect x="18" y="395" width="884" height="10" rx="2" fill="#64748b" />
                  <rect x="42" y="295" width="12" height="100" fill="#94a3b8" />
                  <rect x="866" y="295" width="12" height="100" fill="#94a3b8" />

                  <!-- 1. Water Sump / Reservoir -->
                  <g class="svg-component" data-comp="sump" tabindex="0">
                    <rect class="comp-highlight" x="34" y="302" width="190" height="92" rx="4" fill="#e2e8f0" stroke="#475569" stroke-width="1.5" />
                    <rect x="38" y="324" width="182" height="66" fill="url(#waterGrad)" />
                    <text x="129" y="362" text-anchor="middle" font-size="12" font-weight="700" fill="#082f49">1. Water Sump</text>
                    <text x="129" y="378" text-anchor="middle" font-size="10.5" fill="#0c4a6e">Reservoir Supply</text>
                  </g>

                  <!-- Suction Line -->
                  <path d="M 88 345 L 88 265 L 122 265" fill="none" stroke="#64748b" stroke-width="14" stroke-linejoin="round" />
                  <path d="M 88 345 L 88 265 L 122 265" fill="none" stroke="#38bdf8" stroke-width="8" stroke-linejoin="round" class="flow-stream" />

                  <!-- 2. Centrifugal Pump -->
                  <g class="svg-component" data-comp="pump" tabindex="0">
                    <circle class="comp-highlight" cx="152" cy="265" r="32" fill="#cbd5e1" stroke="#334155" stroke-width="2" />
                    <circle cx="152" cy="265" r="22" fill="#0ea5e9" opacity="0.22" />
                    <g class="impeller-blades spinning">
                      <line x1="152" y1="246" x2="152" y2="284" stroke="#0f172a" stroke-width="3" />
                      <line x1="133" y1="265" x2="171" y2="265" stroke="#0f172a" stroke-width="3" />
                      <circle cx="152" cy="265" r="5" fill="#1e293b" />
                    </g>
                    <text x="152" y="222" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">2. Centrifugal Pump</text>
                  </g>

                  <!-- 3. Delivery Pipe -->
                  <g class="svg-component" data-comp="delivery" tabindex="0">
                    <path class="comp-highlight" d="M 152 233 L 152 150 L 310 150" fill="none" stroke="#64748b" stroke-width="16" stroke-linejoin="round" />
                    <path d="M 152 233 L 152 150 L 310 150" fill="none" stroke="#bae6fd" stroke-width="10" stroke-linejoin="round" />
                    <path d="M 152 230 L 152 150 L 306 150" fill="none" stroke="#0284c7" stroke-width="4" stroke-linejoin="round" class="flow-stream" marker-end="url(#arrowBlue)" />
                    <text x="218" y="135" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">3. Delivery Pipe</text>
                  </g>

                  <!-- 4. Flow Control Valve -->
                  <g class="svg-component" data-comp="valve" tabindex="0">
                    <rect class="comp-highlight" x="266" y="134" width="32" height="32" rx="4" fill="#e2e8f0" stroke="#334155" stroke-width="1.5" />
                    <line x1="282" y1="134" x2="282" y2="112" stroke="#334155" stroke-width="4" />
                    <ellipse cx="282" cy="110" rx="18" ry="5" fill="#dc2626" stroke="#7f1d1d" stroke-width="1.5" />
                    <text x="282" y="97" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">4. Control Valve</text>
                  </g>

                  <!-- 5. Test Pipe Section -->
                  <g class="svg-component" data-comp="testpipe" tabindex="0">
                    <rect class="comp-highlight" x="310" y="140" width="356" height="20" fill="url(#pipeMetal)" stroke="#475569" stroke-width="1.5" />
                    <line x1="316" y1="150" x2="656" y2="150" stroke="#0284c7" stroke-width="4" class="flow-stream" />
                    <text x="368" y="176" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">5. Test Pipe Section</text>
                  </g>

                  <!-- 6. Selected Pipe Fitting (Dynamic Graphic) -->
                  <g class="svg-component" data-comp="fitting" tabindex="0" id="s1-fitting-graphic">
                    <!-- Populated dynamically by JS -->
                  </g>

                  <!-- 7. Pressure Tapping Points -->
                  <g class="svg-component" data-comp="tappings" tabindex="0">
                    <circle class="comp-highlight" cx="385" cy="140" r="5" fill="#0284c7" stroke="#0f172a" stroke-width="1.5" />
                    <circle class="comp-highlight" cx="585" cy="140" r="5" fill="#0284c7" stroke="#0f172a" stroke-width="1.5" />
                    <text x="385" y="128" text-anchor="middle" font-size="11" font-weight="700" fill="#0369a1">P₁ (7)</text>
                    <text x="585" y="128" text-anchor="middle" font-size="11" font-weight="700" fill="#0369a1">P₂ (7)</text>
                  </g>

                  <!-- 8. Piezometer Tubes / Differential Manometer -->
                  <g class="svg-component" data-comp="manometer" tabindex="0">
                    <!-- Connecting lines from P1 and P2 -->
                    <path d="M 385 135 L 385 26 L 440 26 L 440 105" fill="none" stroke="#64748b" stroke-width="2" />
                    <path d="M 585 135 L 585 26 L 530 26 L 530 105" fill="none" stroke="#64748b" stroke-width="2" />
                    <!-- Manometer Board -->
                    <rect class="comp-highlight" x="424" y="18" width="122" height="106" rx="4" fill="#ffffff" stroke="#475569" stroke-width="1.5" />
                    <!-- Piezometer / U-tube glass limbs -->
                    <rect x="444" y="28" width="12" height="82" fill="#f1f5f9" stroke="#94a3b8" stroke-width="1" />
                    <rect x="514" y="28" width="12" height="82" fill="#f1f5f9" stroke="#94a3b8" stroke-width="1" />
                    <rect x="445" y="46" width="10" height="63" fill="#38bdf8" />
                    <rect x="515" y="66" width="10" height="43" fill="#38bdf8" />
                    <!-- Mercury U-bend indicator -->
                    <path d="M 450 96 L 450 112 L 520 112 L 520 102" fill="none" stroke="#475569" stroke-width="6" stroke-linejoin="round" />
                    <text x="485" y="40" text-anchor="middle" font-size="10.5" font-weight="700" fill="#0f172a">8. Piezometer</text>
                    <text x="485" y="53" text-anchor="middle" font-size="10" fill="#475569">&amp; Manometer</text>
                    <text x="485" y="84" text-anchor="middle" font-size="10.5" font-weight="700" fill="#0369a1">Δh</text>
                  </g>

                  <!-- Discharge Elbow into Measuring Tank -->
                  <path d="M 666 150 L 748 150 L 748 214" fill="none" stroke="#64748b" stroke-width="14" stroke-linejoin="round" />
                  <path d="M 666 150 L 748 150 L 748 212" fill="none" stroke="#38bdf8" stroke-width="4" stroke-linejoin="round" class="flow-stream" marker-end="url(#arrowBlue)" />

                  <!-- 9. Measuring Tank -->
                  <g class="svg-component" data-comp="tank" tabindex="0">
                    <rect class="comp-highlight" x="690" y="216" width="160" height="128" rx="4" fill="#f1f5f9" stroke="#334155" stroke-width="1.8" />
                    <rect x="694" y="260" width="152" height="80" fill="url(#waterGrad)" />
                    <!-- Gauge scale -->
                    <line x1="832" y1="226" x2="832" y2="334" stroke="#0f172a" stroke-width="1.5" />
                    <line x1="826" y1="244" x2="836" y2="244" stroke="#0f172a" stroke-width="1" />
                    <line x1="826" y1="274" x2="836" y2="274" stroke="#0f172a" stroke-width="1" />
                    <line x1="826" y1="304" x2="836" y2="304" stroke="#0f172a" stroke-width="1" />
                    <text x="765" y="295" text-anchor="middle" font-size="12" font-weight="700" fill="#082f49">9. Measuring Tank</text>
                    <text x="765" y="311" text-anchor="middle" font-size="10.5" fill="#0c4a6e">Volumetric Scale</text>
                  </g>

                  <!-- 10. Stopwatch -->
                  <g class="svg-component" data-comp="stopwatch" tabindex="0">
                    <rect class="comp-highlight" x="780" y="88" width="110" height="62" rx="8" fill="#0f172a" stroke="#334155" stroke-width="2" />
                    <text x="835" y="108" text-anchor="middle" font-size="10" font-weight="600" fill="#94a3b8">10. STOPWATCH</text>
                    <text x="835" y="133" text-anchor="middle" font-size="17" font-weight="700" font-family="monospace" fill="#38bdf8">00.0 s</text>
                  </g>

                  <!-- 11. Return Pipe -->
                  <g class="svg-component" data-comp="returnpipe" tabindex="0">
                    <path class="comp-highlight" d="M 690 330 L 635 330 L 635 372 L 226 372" fill="none" stroke="#64748b" stroke-width="12" stroke-linejoin="round" />
                    <path d="M 690 330 L 635 330 L 635 372 L 228 372" fill="none" stroke="#38bdf8" stroke-width="4" stroke-linejoin="round" class="flow-stream" marker-end="url(#arrowBlue)" />
                    <text x="435" y="362" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">11. Return Pipe (to Sump)</text>
                  </g>
                </svg>
              </div>

              <div class="component-chips" id="component-chips" aria-label="Apparatus Component Selector">
                <!-- Populated by JS -->
              </div>
            </div>

            <div class="inspector-box" id="component-inspector" aria-live="polite">
              <div style="font-size:12px;font-weight:700;color:var(--blue-700);" id="inspector-badge">Component Inspector</div>
              <h3 class="inspector-title" id="inspector-name">Select any component on the apparatus</h3>
              <div class="inspector-item">
                <h4>Function</h4>
                <p id="inspector-function">Click any numbered component in the hydraulic schematic or component list to examine its engineering details.</p>
              </div>
              <div class="inspector-item">
                <h4>Working Principle</h4>
                <p id="inspector-principle">Every component contributes to steady-state hydraulic circulation, head measurement, or volumetric flow quantification.</p>
              </div>
              <div class="inspector-item">
                <h4>Engineering Application</h4>
                <p id="inspector-application">Used in civil water distribution networks, pumping stations, and industrial piping design.</p>
              </div>
              <div class="inspector-item">
                <h4>Relevant Physical Principle</h4>
                <p id="inspector-physics">Conservation of mass (continuity) and energy conservation (Bernoulli equation with head loss).</p>
              </div>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <div>
              <h3 class="card-title">Engineering Theory &amp; Governing Equations</h3>
              <p class="card-subtitle">Distinguishing friction losses from localized geometric energy dissipation.</p>
            </div>
          </div>

          <div class="theory-grid">
            <div class="formula-block">
              <h4 style="margin:0 0 6px 0;color:var(--navy-900);">Major Losses vs. Minor Losses</h4>
              <p style="margin:0 0 8px 0;font-size:13.5px;color:var(--text-secondary);">
                <strong>Major losses</strong> arise from viscous wall shear friction along straight uniform pipe runs (Darcy–Weisbach equation).
                <strong>Minor losses</strong> are localized energy losses caused by sudden changes in pipe geometry, flow direction, flow separation, and turbulent eddies across fittings. In short piping networks with many valves and bends, minor losses can exceed major friction losses.
              </p>
              <p style="margin:0;font-size:13px;color:var(--text-secondary);">
                Key terms:
                <span class="term-tip" tabindex="0">Vena Contracta
                  <span class="tip-popup">The point of minimum cross-sectional flow area and maximum velocity just downstream of a sharp contraction or entrance where streamlines converge.</span>
                </span>,
                <span class="term-tip" tabindex="0">Piezometric Head
                  <span class="tip-popup">The sum of pressure head (p/ρg) and elevation head (z) measured by an open vertical piezometer column.</span>
                </span>,
                <span class="term-tip" tabindex="0">Borda–Carnot Loss
                  <span class="tip-popup">Exact theoretical head loss at a sudden enlargement derived from conservation of momentum: h_m = (V₁ - V₂)² / 2g.</span>
                </span>.
              </p>
            </div>

            <div class="formula-block">
              <h4 style="margin:0 0 6px 0;color:var(--navy-900);">Fundamental Minor Loss Equation</h4>
              <div class="formula-math">h_m = K · (V² / 2g)</div>
              <p style="margin:0;font-size:13px;color:var(--text-secondary);">
                Where <strong>h_m</strong> = minor head loss (m), <strong>K</strong> = dimensionless coefficient of minor loss,
                <strong>V</strong> = reference mean velocity (m/s), and <strong>g</strong> = 9.81 m/s².
              </p>
            </div>

            <div class="formula-block">
              <h4 style="margin:0 0 6px 0;color:var(--navy-900);">Continuity &amp; Volumetric Discharge</h4>
              <div class="formula-math">A = πD² / 4 &nbsp;|&nbsp; V = Q / A &nbsp;|&nbsp; Q = A × V = Volume / Time</div>
              <p style="margin:0;font-size:13px;color:var(--text-secondary);">
                Discharge <strong>Q</strong> (m³/s) is measured experimentally by collecting a known water volume in the calibrated measuring tank over a stopwatch interval.
              </p>
            </div>

            <div class="formula-block">
              <h4 style="margin:0 0 6px 0;color:var(--navy-900);">Bernoulli Energy Balance (Sections 1 &amp; 2)</h4>
              <div class="formula-math">(p₁/ρg + V₁²/2g + z₁) − (p₂/ρg + V₂²/2g + z₂) = h_m</div>
              <p style="margin:0;font-size:13px;color:var(--text-secondary);">
                For horizontal sections (z₁ = z₂), minor loss equals the drop in total energy head across the fitting.
                Note: Minor losses depend on fitting geometry, flow conditions, Reynolds number, and the selected reference velocity.
              </p>
            </div>
          </div>

          <div class="btn-row" style="margin-top:18px;justify-content:space-between;">
            <span id="s1-unlock-hint" style="font-size:13px;color:var(--text-muted);">
              Explore all 11 apparatus components above to unlock Step 2.
            </span>
            <button type="button" class="btn btn-primary" id="btn-step1-next" disabled>
              Proceed to Step 2: Setup &amp; Calibration
            </button>
          </div>
        </div>
      </section>

      <!-- ==================== STEP 2: SETUP & CALIBRATION ==================== -->
      <section id="stage-2" class="stage-panel" aria-labelledby="s2-heading">
        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title" id="s2-heading">Step 2 · Experimental Setup &amp; Initial Calibration</h2>
              <p class="card-subtitle">Configure fitting geometry, pipe parameters, fluid temperature, and verify zero calibration before flow startup.</p>
            </div>
            <button type="button" class="btn btn-secondary" id="btn-reset-setup">RESET SETUP</button>
          </div>

          <div class="setup-grid">
            <div class="config-block">
              <div class="field-group">
                <label for="cfg-fitting">1. Select Pipe Fitting</label>
                <select id="cfg-fitting" class="field-select">
                  <option value="enlargement">Sudden Enlargement (D₁ = D, D₂ = 2D)</option>
                  <option value="contraction">Sudden Contraction (D₁ = 2D, D₂ = D)</option>
                  <option value="bend">90-Degree Smooth Bend (R/D = 2)</option>
                  <option value="elbow">90-Degree Standard Elbow</option>
                  <option value="entrance">Sharp-Edged Pipe Entrance</option>
                  <option value="exit">Submerged Pipe Exit</option>
                </select>
              </div>

              <div class="field-group">
                <label for="cfg-diameter-mm">2. Nominal Pipe Diameter D (mm) — Valid range: 15 mm to 60 mm</label>
                <div style="display:flex;gap:8px;align-items:center;">
                  <input id="cfg-diameter-mm" class="field-input tabular" type="number" min="1" max="200" step="1" value="25" style="max-width:110px;" />
                  <div class="segmented-group" id="diameter-presets" style="flex:1;">
                    <button type="button" class="seg-btn" data-dia="20">20 mm</button>
                    <button type="button" class="seg-btn active" data-dia="25">25 mm</button>
                    <button type="button" class="seg-btn" data-dia="32">32 mm</button>
                    <button type="button" class="seg-btn" data-dia="40">40 mm</button>
                    <button type="button" class="seg-btn" data-dia="50">50 mm</button>
                  </div>
                </div>
              </div>

              <div class="field-group">
                <label for="cfg-material">3. Select Pipe Material</label>
                <select id="cfg-material" class="field-select">
                  <option value="gi">Galvanized Iron (ε = 0.15 mm)</option>
                  <option value="ci">Cast Iron / Mild Steel (ε = 0.26 mm)</option>
                  <option value="copper">Drawn Copper (ε = 0.0015 mm)</option>
                  <option value="pvc">uPVC / Acrylic (ε = 0.0015 mm)</option>
                </select>
              </div>

              <div class="field-group">
                <label for="cfg-temp">4. Water Temperature (°C) — Valid lab range: 5 °C to 45 °C</label>
                <div style="display:flex;gap:12px;align-items:center;">
                  <input id="cfg-temp-slider" type="range" min="0" max="60" step="0.5" value="20" style="flex:1;" />
                  <input id="cfg-temp" class="field-input tabular" type="number" min="0" max="100" step="0.5" value="20" style="max-width:96px;" />
                </div>
              </div>

              <div class="fluid-props-grid" aria-live="polite">
                <div class="prop-stat">
                  <span class="prop-label">Water Density (ρ)</span>
                  <span class="prop-val tabular" id="prop-density">998.2 kg/m³</span>
                </div>
                <div class="prop-stat">
                  <span class="prop-label">Kinematic Viscosity (ν)</span>
                  <span class="prop-val tabular" id="prop-viscosity">1.004 × 10⁻⁶ m²/s</span>
                </div>
                <div class="prop-stat">
                  <span class="prop-label">Reference K (Theory)</span>
                  <span class="prop-val tabular" id="prop-kref">0.563</span>
                </div>
                <div class="prop-stat">
                  <span class="prop-label">Pipe Dimensions (D₁ / D₂)</span>
                  <span class="prop-val tabular" id="prop-dims">25 mm → 50 mm</span>
                </div>
              </div>
            </div>

            <div class="config-block">
              <h3 style="margin:0;font-size:15px;color:var(--navy-900);">5. Zeroing &amp; Pre-Run Apparatus State</h3>

              <div class="slider-box">
                <div class="slider-header">
                  <label for="cal-manometer-offset">Piezometer / Manometer Zero Offset (mm)</label>
                  <button type="button" class="btn btn-secondary btn-sm" id="btn-zero-manometer">Zero Manometer</button>
                </div>
                <input id="cal-manometer-offset" class="field-input tabular" type="number" step="0.5" value="3.5" />
                <p style="margin:6px 0 0 0;font-size:12px;color:var(--text-muted);">
                  Bleed trapped air bubbles so initial differential offset equals 0.0 mm. Negative static head test values trigger a warning.
                </p>
              </div>

              <div class="slider-box">
                <div class="slider-header">
                  <label for="cal-tank-initial">Measuring Tank Initial Water Level (L)</label>
                  <button type="button" class="btn btn-secondary btn-sm" id="btn-zero-tank">Drain &amp; Zero Tank</button>
                </div>
                <input id="cal-tank-initial" class="field-input tabular" type="number" step="0.5" min="0" max="50" value="1.5" />
              </div>

              <div class="slider-box" style="display:flex;justify-content:space-between;align-items:center;gap:12px;">
                <div>
                  <div style="font-size:13px;font-weight:600;">Flow Control Valve Initial Position</div>
                  <div style="font-size:12px;color:var(--text-muted);">Must be closed (0%) prior to starting pump.</div>
                </div>
                <div class="segmented-group">
                  <button type="button" class="seg-btn" id="btn-valve-init-closed">Closed (0%)</button>
                  <button type="button" class="seg-btn active" id="btn-valve-init-open">Open (25%)</button>
                </div>
              </div>

              <div class="slider-box" style="display:flex;justify-content:space-between;align-items:center;gap:12px;">
                <div>
                  <div style="font-size:13px;font-weight:600;">Pump Priming &amp; Seal Inspection</div>
                  <div style="font-size:12px;color:var(--text-muted);">Confirm pump casing is water-filled and pressure taps are clear.</div>
                </div>
                <button type="button" class="btn btn-secondary btn-sm" id="btn-verify-pump">Verify Ready</button>
              </div>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <div>
              <h3 class="card-title">Calibration Validation Checklist</h3>
              <p class="card-subtitle">All six conditions must pass before starting experimental flow.</p>
            </div>
          </div>

          <ul class="checklist-ul" id="calibration-checklist">
            <!-- Populated by JS -->
          </ul>

          <div class="warnings-stack" id="calibration-warnings" aria-live="polite">
            <!-- Populated by JS -->
          </div>

          <div class="btn-row" style="margin-top:18px;justify-content:space-between;">
            <button type="button" class="btn btn-secondary" id="btn-step2-back">Back to Step 1</button>
            <button type="button" class="btn btn-primary" id="btn-start-flow" disabled>START FLOW · Proceed to Trials</button>
          </div>
        </div>
      </section>

      <!-- ==================== STEP 3: EXPERIMENTAL TRIALS ==================== -->
      <section id="stage-3" class="stage-panel" aria-labelledby="s3-heading">
        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title" id="s3-heading">Step 3 · Guided Experimental Trials</h2>
              <p class="card-subtitle" id="s3-subtitle-config">Active Configuration: Sudden Enlargement · D = 25 mm · T = 20.0 °C</p>
            </div>
            <div class="tabular" style="font-size:13.5px;font-weight:700;color:var(--navy-900);" id="trial-count-badge">
              Recorded Trials: 0 (Min 3, Max 5)
            </div>
          </div>

          <div class="sim-layout">
            <div>
              <div class="svg-stage-wrap">
                <svg id="s3-svg" viewBox="0 0 920 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Live Hydraulic Bench Simulation">
                  <defs>
                    <linearGradient id="simWater" x1="0" y1="0" x2="0" y2="1">
                      <stop offset="0%" stop-color="#38bdf8" stop-opacity="0.82" />
                      <stop offset="100%" stop-color="#0284c7" stop-opacity="0.95" />
                    </linearGradient>
                    <linearGradient id="pressureDropGrad" x1="0" y1="0" x2="1" y2="0">
                      <stop offset="0%" stop-color="#0284c7" />
                      <stop offset="50%" stop-color="#0ea5e9" />
                      <stop offset="100%" stop-color="#7dd3fc" />
                    </linearGradient>
                    <marker id="simArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                      <path d="M 0 1 L 10 5 L 0 9 z" fill="#0c4a6e" />
                    </marker>
                  </defs>

                  <!-- Status Ribbon inside SVG -->
                  <rect x="20" y="12" width="320" height="28" rx="4" fill="#0c2b52" />
                  <text id="sim-svg-status" x="32" y="30" font-size="11.5" font-weight="700" fill="#bae6fd">SYSTEM STATE: PUMP OFF · VALVE 0%</text>

                  <!-- Bench Base -->
                  <rect x="18" y="396" width="884" height="10" rx="2" fill="#64748b" />
                  <rect x="34" y="304" width="186" height="90" rx="4" fill="#e2e8f0" stroke="#475569" stroke-width="1.5" />
                  <rect x="38" y="328" width="178" height="62" fill="url(#simWater)" />
                  <text x="127" y="365" text-anchor="middle" font-size="12" font-weight="700" fill="#082f49">Water Sump</text>

                  <!-- Suction -->
                  <path d="M 86 345 L 86 266 L 120 266" fill="none" stroke="#64748b" stroke-width="14" stroke-linejoin="round" />
                  <path id="sim-flow-suction" d="M 86 345 L 86 266 L 120 266" fill="none" stroke="#38bdf8" stroke-width="7" stroke-linejoin="round" class="flow-stream paused" />

                  <!-- Centrifugal Pump -->
                  <circle cx="150" cy="266" r="32" fill="#cbd5e1" stroke="#334155" stroke-width="2" />
                  <circle id="sim-pump-glow" cx="150" cy="266" r="24" fill="#94a3b8" opacity="0.25" />
                  <g id="sim-impeller" class="impeller-blades">
                    <line x1="150" y1="247" x2="150" y2="285" stroke="#0f172a" stroke-width="3" />
                    <line x1="131" y1="266" x2="169" y2="266" stroke="#0f172a" stroke-width="3" />
                    <circle cx="150" cy="266" r="5" fill="#1e293b" />
                  </g>
                  <text id="sim-pump-label" x="150" y="224" text-anchor="middle" font-size="11" font-weight="700" fill="#334155">Pump: OFF</text>

                  <!-- Delivery Pipe -->
                  <path d="M 150 234 L 150 162 L 306 162" fill="none" stroke="#64748b" stroke-width="16" stroke-linejoin="round" />
                  <path d="M 150 234 L 150 162 L 306 162" fill="none" stroke="#bae6fd" stroke-width="10" stroke-linejoin="round" />
                  <path id="sim-flow-delivery" d="M 150 232 L 150 162 L 302 162" fill="none" stroke="#0284c7" stroke-width="4" stroke-linejoin="round" class="flow-stream paused" marker-end="url(#simArrow)" />

                  <!-- Flow Control Valve -->
                  <rect x="256" y="146" width="32" height="32" rx="4" fill="#e2e8f0" stroke="#334155" stroke-width="1.5" />
                  <line x1="272" y1="146" x2="272" y2="122" stroke="#334155" stroke-width="4" />
                  <ellipse id="sim-valve-wheel" cx="272" cy="120" rx="18" ry="5" fill="#dc2626" stroke="#7f1d1d" stroke-width="1.5" />
                  <text id="sim-valve-label" x="272" y="106" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">Valve: 0%</text>

                  <!-- Dynamic Fitting & Test Pipe Region -->
                  <g id="sim-test-section">
                    <!-- Populated dynamically by JS for selected fitting + live velocity arrows + eddy vortices -->
                  </g>

                  <!-- Piezometer & Differential Manometer Board -->
                  <rect x="406" y="14" width="194" height="122" rx="5" fill="#ffffff" stroke="#475569" stroke-width="1.5" />
                  <text x="503" y="30" text-anchor="middle" font-size="10.5" font-weight="700" fill="#0f172a">Piezometers (h₁, h₂) &amp; Manometer</text>

                  <!-- Piezometer 1 (h1) -->
                  <rect x="424" y="38" width="16" height="84" fill="#f1f5f9" stroke="#94a3b8" stroke-width="1" />
                  <rect id="sim-piezo-h1" x="425" y="114" width="14" height="8" fill="#0284c7" />
                  <text x="432" y="132" text-anchor="middle" font-size="10" font-weight="700" fill="#0369a1">h₁</text>

                  <!-- Piezometer 2 (h2) -->
                  <rect x="466" y="38" width="16" height="84" fill="#f1f5f9" stroke="#94a3b8" stroke-width="1" />
                  <rect id="sim-piezo-h2" x="467" y="114" width="14" height="8" fill="#38bdf8" />
                  <text x="474" y="132" text-anchor="middle" font-size="10" font-weight="700" fill="#0369a1">h₂</text>

                  <!-- U-tube Differential Hg Manometer -->
                  <rect x="520" y="38" width="14" height="72" fill="#f1f5f9" stroke="#94a3b8" stroke-width="1" />
                  <rect x="558" y="38" width="14" height="72" fill="#f1f5f9" stroke="#94a3b8" stroke-width="1" />
                  <path d="M 527 110 L 527 122 L 565 122 L 565 110" fill="none" stroke="#475569" stroke-width="8" stroke-linejoin="round" />
                  <rect id="sim-hg-left" x="521" y="76" width="12" height="34" fill="#475569" />
                  <rect id="sim-hg-right" x="559" y="76" width="12" height="34" fill="#475569" />
                  <text id="sim-hg-label" x="546" y="133" text-anchor="middle" font-size="9.5" font-weight="700" fill="#334155">R: 0 mm</text>

                  <!-- Discharge Spout into Tank -->
                  <path d="M 672 162 L 748 162 L 748 214" fill="none" stroke="#64748b" stroke-width="14" stroke-linejoin="round" />
                  <path id="sim-flow-spout" d="M 672 162 L 748 162 L 748 212" fill="none" stroke="#38bdf8" stroke-width="5" stroke-linejoin="round" class="flow-stream paused" marker-end="url(#simArrow)" />
                  <rect id="sim-falling-stream" x="744" y="214" width="8" height="0" fill="#38bdf8" opacity="0.85" />

                  <!-- Measuring Tank (Max 50 L) -->
                  <rect x="688" y="218" width="166" height="128" rx="4" fill="#f8fafc" stroke="#334155" stroke-width="2" />
                  <rect id="sim-tank-water" x="690" y="344" width="162" height="0" fill="url(#simWater)" />
                  <!-- Tank capacity ticks -->
                  <line x1="840" y1="224" x2="852" y2="224" stroke="#b91c1c" stroke-width="1.5" />
                  <text x="836" y="228" text-anchor="end" font-size="9.5" font-weight="700" fill="#b91c1c">50 L</text>
                  <line x1="842" y1="284" x2="852" y2="284" stroke="#475569" stroke-width="1" />
                  <text x="836" y="288" text-anchor="end" font-size="9.5" fill="#475569">25 L</text>
                  <text id="sim-tank-label" x="768" y="268" text-anchor="middle" font-size="13" font-weight="700" fill="#082f49">0.00 L</text>
                  <text x="768" y="336" text-anchor="middle" font-size="10.5" fill="#0c4a6e">Measuring Tank</text>

                  <!-- Digital Stopwatch -->
                  <rect x="772" y="64" width="124" height="68" rx="8" fill="#0f172a" stroke="#334155" stroke-width="2" />
                  <text x="834" y="84" text-anchor="middle" font-size="10" font-weight="700" fill="#94a3b8">STOPWATCH</text>
                  <text id="sim-stopwatch-text" x="834" y="114" text-anchor="middle" font-size="21" font-weight="700" font-family="monospace" fill="#38bdf8">00.0 s</text>

                  <!-- Return Line -->
                  <path d="M 688 332 L 630 332 L 630 374 L 222 374" fill="none" stroke="#64748b" stroke-width="12" stroke-linejoin="round" />
                  <path id="sim-flow-return" d="M 688 332 L 630 332 L 630 374 L 226 374" fill="none" stroke="#38bdf8" stroke-width="4" stroke-linejoin="round" class="flow-stream paused" marker-end="url(#simArrow)" />
                </svg>
              </div>

              <!-- Live Procedure Guidance -->
              <div style="margin-top:14px;">
                <h4 style="margin:0 0 8px 0;font-size:13px;color:var(--navy-900);">Guided Trial Procedure</h4>
                <ol class="procedure-list" id="procedure-list">
                  <li class="proc-item current" data-proc="1">1. Start the centrifugal pump</li>
                  <li class="proc-item" data-proc="2">2. Gradually open control valve</li>
                  <li class="proc-item" data-proc="3">3. Wait for steady flow</li>
                  <li class="proc-item" data-proc="4">4. Start the digital stopwatch</li>
                  <li class="proc-item" data-proc="5">5. Collect water in tank (≥ 5 s)</li>
                  <li class="proc-item" data-proc="6">6. Stop the stopwatch</li>
                  <li class="proc-item" data-proc="7">7. Note collected volume</li>
                  <li class="proc-item" data-proc="8">8. Observe h₁ and h₂ heads</li>
                  <li class="proc-item" data-proc="9">9. Verify steady Q &amp; h_m</li>
                  <li class="proc-item" data-proc="10">10. Click RECORD TRIAL</li>
                </ol>
              </div>
            </div>

            <div class="control-deck">
              <div class="btn-row">
                <button type="button" class="btn btn-success" id="btn-start-pump" style="flex:1;">START PUMP</button>
                <button type="button" class="btn btn-danger" id="btn-stop-pump" style="flex:1;" disabled>STOP PUMP</button>
              </div>

              <div class="slider-box">
                <div class="slider-header">
                  <label for="flow-valve-slider">FLOW RATE CONTROL (Valve Opening)</label>
                  <span class="tabular" id="valve-pct-readout">0%</span>
                </div>
                <input id="flow-valve-slider" type="range" min="0" max="100" step="5" value="0" />
                <div class="btn-row" style="margin-top:8px;">
                  <button type="button" class="btn btn-secondary btn-sm" id="btn-open-valve" style="flex:1;">OPEN VALVE (+15%)</button>
                  <button type="button" class="btn btn-secondary btn-sm" id="btn-close-valve" style="flex:1;">CLOSE VALVE (0%)</button>
                </div>
              </div>

              <div class="btn-row">
                <button type="button" class="btn btn-primary" id="btn-start-watch" style="flex:1;" disabled>START STOPWATCH</button>
                <button type="button" class="btn btn-secondary" id="btn-stop-watch" style="flex:1;" disabled>STOP STOPWATCH</button>
              </div>

              <div class="telemetry-grid" aria-live="polite">
                <div class="telemetry-cell">
                  <div class="t-label">Discharge Q</div>
                  <div class="t-value tabular" id="tel-q">0.000 L/s</div>
                </div>
                <div class="telemetry-cell">
                  <div class="t-label">Mean Velocity (V₁ / V₂)</div>
                  <div class="t-value tabular" id="tel-v">0.00 / 0.00 m/s</div>
                </div>
                <div class="telemetry-cell">
                  <div class="t-label">Upstream / Downstream Head</div>
                  <div class="t-value tabular" id="tel-heads">0.000 / 0.000 m</div>
                </div>
                <div class="telemetry-cell">
                  <div class="t-label">Minor Head Loss (h_m)</div>
                  <div class="t-value tabular" id="tel-hm">0.000 m</div>
                </div>
                <div class="telemetry-cell">
                  <div class="t-label">Collected Volume</div>
                  <div class="t-value tabular" id="tel-vol">0.00 L</div>
                </div>
                <div class="telemetry-cell">
                  <div class="t-label">Reynolds Number (Re)</div>
                  <div class="t-value tabular" id="tel-re">0</div>
                </div>
              </div>

              <div id="sim-feedback-banner" class="alert-box alert-info">
                <span>Start the pump, open the valve to a steady discharge, then time water collection in the measuring tank.</span>
              </div>

              <div class="btn-row">
                <button type="button" class="btn btn-primary" id="btn-record-trial" style="flex:1;" disabled>RECORD TRIAL</button>
                <button type="button" class="btn btn-secondary" id="btn-reset-trial">RESET TRIAL</button>
              </div>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <div>
              <h3 class="card-title">Recorded Trial Readings</h3>
              <p class="card-subtitle">Complete at least 3 trials at distinct flow rates (maximum 5 trials) before advancing.</p>
            </div>
            <button type="button" class="btn btn-primary" id="btn-step3-next" disabled>
              Proceed to Step 4: Calculations &amp; Graphs
            </button>
          </div>
          <div class="table-scroll">
            <table class="data-table tabular" id="s3-trials-table">
              <thead>
                <tr>
                  <th>Trial</th>
                  <th class="text-left">Fitting</th>
                  <th>D (mm)</th>
                  <th>Volume (L)</th>
                  <th>Time (s)</th>
                  <th>Q (m³/s)</th>
                  <th>h₁ (m)</th>
                  <th>h₂ (m)</th>
                  <th>V_ref (m/s)</th>
                  <th>Re</th>
                  <th>h_m (m)</th>
                </tr>
              </thead>
              <tbody id="s3-trials-tbody">
                <tr>
                  <td colspan="11" style="text-align:center;color:var(--text-muted);padding:18px;">
                    No trials recorded yet. Complete Trial 1 above and click RECORD TRIAL.
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ==================== STEP 4: CALCULATIONS & GRAPHS ==================== -->
      <section id="stage-4" class="stage-panel" aria-labelledby="s4-heading">
        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title" id="s4-heading">Step 4 · Calculations, Observation Table &amp; Graph Plotting</h2>
              <p class="card-subtitle">Inspect automatic SI-unit calculations, edit or verify trial entries, and analyze hydraulic trends.</p>
            </div>
            <div class="btn-row">
              <button type="button" class="btn btn-secondary btn-sm" id="btn-recalculate">Recalculate</button>
              <button type="button" class="btn btn-secondary btn-sm" id="btn-back-add-trial">Back to Add Trial</button>
              <button type="button" class="btn btn-danger btn-sm" id="btn-reset-observations">Reset All Observations</button>
            </div>
          </div>

          <div class="alert-box alert-info" style="margin-bottom:14px;">
            <span>
              <strong>Value Classification:</strong>
              <span class="val-measured">Measured</span> (Volume, Time, h₁, h₂) ·
              <span class="val-calculated">Calculated</span> (Q, V, Re, h_m, K_exp) ·
              <span class="val-reference">Assumed / Reference</span> (g = 9.81 m/s², ρ, ν, K_ref).
              &nbsp;|&nbsp; Flow Regime Thresholds (approximate for circular pipes): Laminar Re &lt; 2000 · Transitional 2000–4000 · Turbulent Re &gt; 4000.
            </span>
          </div>

          <div class="table-scroll">
            <table class="data-table tabular" id="s4-obs-table">
              <thead>
                <tr>
                  <th>Trial</th>
                  <th>Vol (m³)</th>
                  <th>Time (s)</th>
                  <th>Q (m³/s)</th>
                  <th>V₁ (m/s)</th>
                  <th>V₂ (m/s)</th>
                  <th>Re &amp; Regime</th>
                  <th>h₁ (m)</th>
                  <th>h₂ (m)</th>
                  <th>h_m Exp (m)</th>
                  <th>h_m Theo (m)</th>
                  <th>K_exp</th>
                  <th>K_ref</th>
                  <th>% Dev</th>
                  <th>Actions</th>
                </tr>
              </thead>
              <tbody id="s4-obs-tbody"></tbody>
            </table>
          </div>

          <div id="s4-sample-calc" class="formula-block" style="margin-top:16px;">
            <!-- Populated dynamically for Trial 1 -->
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <div>
              <h3 class="card-title">Interactive Hydraulic Performance Graphs</h3>
              <p class="card-subtitle">Hover or tap any data point to inspect exact values and best-fit regression lines.</p>
            </div>
          </div>

          <div class="graphs-grid">
            <div class="graph-card">
              <h4 class="graph-title">1. Discharge Q (m³/s) vs. √h_m (m¹/²)</h4>
              <div class="graph-canvas-wrap">
                <canvas id="chart-q-sqrthm" class="graph-canvas"></canvas>
                <div class="graph-tooltip" id="tip-chart-1"></div>
              </div>
            </div>

            <div class="graph-card">
              <h4 class="graph-title">2. Minor Head Loss h_m (m) vs. V_ref² (m²/s²)</h4>
              <div class="graph-canvas-wrap">
                <canvas id="chart-hm-v2" class="graph-canvas"></canvas>
                <div class="graph-tooltip" id="tip-chart-2"></div>
              </div>
            </div>

            <div class="graph-card full-span">
              <h4 class="graph-title">3. Experimental Coefficient K_exp vs. Reynolds Number Re</h4>
              <div class="graph-canvas-wrap">
                <canvas id="chart-k-re" class="graph-canvas"></canvas>
                <div class="graph-tooltip" id="tip-chart-3"></div>
              </div>
            </div>
          </div>

          <div class="btn-row" style="margin-top:18px;justify-content:space-between;">
            <span style="font-size:13px;color:var(--text-muted);" id="s4-status-note">Minimum 3 valid trials verified.</span>
            <button type="button" class="btn btn-primary" id="btn-step4-next">Proceed to Step 5: Result &amp; Viva-Voce</button>
          </div>
        </div>
      </section>

      <!-- ==================== STEP 5: RESULT & VIVA-VOCE ==================== -->
      <section id="stage-5" class="stage-panel" aria-labelledby="s5-heading">
        <div class="card" id="result-actions-card">
          <div class="card-header">
            <div>
              <h2 class="card-title" id="s5-heading">Step 5 · Final Experimental Result &amp; Report</h2>
              <p class="card-subtitle">Review summary findings, complete the viva-voce check, and export your laboratory report.</p>
            </div>
            <div class="btn-row">
              <button type="button" class="btn btn-primary" id="btn-download-csv">DOWNLOAD CSV</button>
              <button type="button" class="btn btn-secondary" id="btn-download-obs">DOWNLOAD OBSERVATIONS</button>
              <button type="button" class="btn btn-success" id="btn-print-report">PRINT LAB REPORT</button>
              <button type="button" class="btn btn-danger" id="btn-restart-exp">RESTART EXPERIMENT</button>
            </div>
          </div>

          <div class="alert-box alert-success" style="margin-bottom:16px;font-size:14.5px;">
            <span><strong>Result:</strong> Thus, the minor head loss and coefficient of minor loss for the selected pipe fitting were determined experimentally.</span>
          </div>

          <div class="kpi-grid" id="s5-kpi-grid">
            <!-- Populated dynamically -->
          </div>
        </div>

        <div class="card" id="viva-interactive-card">
          <div class="card-header">
            <div>
              <h3 class="card-title">Viva-Voce Assessment</h3>
              <p class="card-subtitle">Answer all four multiple-choice questions for instant evaluation.</p>
            </div>
            <div class="btn-row">
              <span class="tabular" id="viva-score-label" style="font-size:14px;font-weight:700;color:var(--navy-900);">Score: 0 / 4</span>
              <button type="button" class="btn btn-secondary btn-sm" id="btn-retake-quiz">Retake Quiz</button>
            </div>
          </div>
          <div id="viva-quiz-container">
            <!-- Populated dynamically -->
          </div>
        </div>

        <!-- Complete 11-Section Printable Laboratory Report -->
        <article class="report-document" id="printable-report" aria-label="Formal Laboratory Report">
          <div class="report-sec">
            <h2 style="margin:0 0 6px 0;font-size:18px;color:var(--navy-900);">1. Experiment Title: DETERMINATION OF MINOR LOSSES IN PIPES</h2>
            <p style="margin:0;font-size:13px;color:var(--text-secondary);" id="rep-student-meta"></p>
          </div>

          <div class="report-sec">
            <h3>2. Aim</h3>
            <p style="margin:0;font-size:13.5px;">To determine the coefficient of minor loss for different pipe fittings and components by measuring the loss of hydraulic head experimentally.</p>
          </div>

          <div class="report-sec">
            <h3>3. Apparatus</h3>
            <p style="margin:0;font-size:13.5px;">Water sump/reservoir, centrifugal pump, delivery pipe, flow control valve, test pipe section, interchangeable pipe fittings (sudden enlargement, sudden contraction, 90° bend, elbow, pipe entrance, pipe exit), upstream &amp; downstream pressure tapping points, piezometer tubes and differential manometer, volumetric measuring tank, stopwatch, and return pipe.</p>
          </div>

          <div class="report-sec">
            <h3>4. Theory</h3>
            <p style="margin:0;font-size:13.5px;">Minor losses occur in pipe flow due to localized disturbances such as changes in cross-sectional area, flow direction, boundary separation, and turbulent eddies across fittings. Applying Bernoulli's equation between upstream section 1 and downstream section 2 in a horizontal pipe accounts for this irreversible energy dissipation as minor head loss h_m. Minor losses depend on fitting geometry, flow conditions, Reynolds number, and the selected reference velocity.</p>
          </div>

          <div class="report-sec">
            <h3>5. Formulae</h3>
            <div class="formula-math" style="font-size:13px;">
              Q = Volume / Time &nbsp;|&nbsp; A = πD² / 4 &nbsp;|&nbsp; V = Q / A &nbsp;|&nbsp; Re = VD / ν<br />
              h_m = (p₁/ρg + V₁²/2g) − (p₂/ρg + V₂²/2g) &nbsp;|&nbsp; K = h_m / (V_ref² / 2g) &nbsp;|&nbsp; Sudden Enlargement: h_m,theo = (V₁ − V₂)² / 2g
            </div>
          </div>

          <div class="report-sec">
            <h3>6. Experimental Procedure</h3>
            <ol style="margin:0;padding-left:18px;font-size:13px;color:var(--text-secondary);">
              <li>Select the required pipe fitting, pipe diameter, material, and record water temperature.</li>
              <li>Bleed air bubbles to zero the piezometer/differential manometer and drain the measuring tank to zero.</li>
              <li>With the flow control valve closed, start the centrifugal pump and gradually open the valve for steady flow.</li>
              <li>Measure volumetric discharge Q using the measuring tank and stopwatch, while recording upstream (h₁) and downstream (h₂) pressure heads.</li>
              <li>Repeat for multiple flow rates (3 to 5 trials) and compute h_m, Re, K_exp, and percentage deviation from theoretical reference values.</li>
            </ol>
          </div>

          <div class="report-sec">
            <h3>7. Observation &amp; Calculation Table</h3>
            <div class="table-scroll" id="rep-table-mount"></div>
          </div>

          <div class="report-sec">
            <h3>8. Sample Calculations (Trial 1)</h3>
            <div id="rep-sample-calc" style="font-size:13px;"></div>
          </div>

          <div class="report-sec">
            <h3>9. Graphs</h3>
            <div class="report-graphs-print" id="rep-graphs-mount"></div>
          </div>

          <div class="report-sec">
            <h3>10. Final Result</h3>
            <p style="margin:0 0 8px 0;font-size:13.5px;font-weight:600;">Thus, the minor head loss and coefficient of minor loss for the selected pipe fitting were determined experimentally.</p>
            <p style="margin:0;font-size:13px;" id="rep-result-summary"></p>
          </div>

          <div class="report-sec">
            <h3>11. Viva-Voce Questions &amp; Laboratory Notes</h3>
            <div id="rep-viva-summary" style="font-size:13px;margin-bottom:10px;"></div>
            <p style="margin:0;font-size:12.5px;color:var(--text-secondary);">
              <strong>Common Errors &amp; Precautions:</strong> Ensure manometer limbs are free of air bubbles; avoid parallax error while reading piezometer menisci; ensure steady flow prior to stopwatch timing; never operate the pump dry or exceed the 50 L measuring tank capacity.
            </p>
          </div>
        </article>
      </section>
    </main>
  </div>

  <!-- Edit Trial Modal -->
  <div class="modal-backdrop" id="edit-modal" role="dialog" aria-modal="true" aria-labelledby="edit-modal-title">
    <div class="modal-dialog">
      <div class="card-header" style="margin-bottom:12px;">
        <h3 class="card-title" id="edit-modal-title">Edit Trial Observation</h3>
        <button type="button" class="btn btn-secondary btn-sm" id="btn-close-edit">Close</button>
      </div>
      <form id="edit-trial-form" style="display:flex;flex-direction:column;gap:12px;">
        <input type="hidden" id="edit-trial-index" />
        <div class="field-group">
          <label for="edit-vol-liters">Collected Volume (Liters, 0.5 – 50.0 L)</label>
          <input id="edit-vol-liters" class="field-input tabular" type="number" step="0.01" min="0.5" max="50" required />
        </div>
        <div class="field-group">
          <label for="edit-time-sec">Collection Time (seconds, ≥ 4.0 s)</label>
          <input id="edit-time-sec" class="field-input tabular" type="number" step="0.1" min="4" max="300" required />
        </div>
        <div class="field-group">
          <label for="edit-h1">Upstream Pressure Head h₁ (m of water, &gt; 0.1 m)</label>
          <input id="edit-h1" class="field-input tabular" type="number" step="0.001" min="0.1" max="6" required />
        </div>
        <div class="field-group">
          <label for="edit-h2">Downstream Pressure Head h₂ (m of water, &gt; 0.05 m)</label>
          <input id="edit-h2" class="field-input tabular" type="number" step="0.001" min="0.05" max="6" required />
        </div>
        <div id="edit-error-msg" class="alert-box alert-danger" style="display:none;"></div>
        <div class="btn-row" style="justify-content:flex-end;">
          <button type="button" class="btn btn-secondary" id="btn-cancel-edit">Cancel</button>
          <button type="submit" class="btn btn-primary">Save &amp; Recalculate</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      const G = 9.81;
      const TANK_MAX_LITERS = 50.0;
      const SG_HG = 13.6;

      /* ---------- ENGINEERING DATA TABLES ---------- */
      const WATER_PROPS_TABLE = [
        { t: 5, rho: 1000.0, nu: 1.519e-6 },
        { t: 10, rho: 999.7, nu: 1.307e-6 },
        { t: 15, rho: 999.1, nu: 1.139e-6 },
        { t: 20, rho: 998.2, nu: 1.004e-6 },
        { t: 25, rho: 997.0, nu: 0.893e-6 },
        { t: 30, rho: 995.7, nu: 0.801e-6 },
        { t: 35, rho: 994.1, nu: 0.724e-6 },
        { t: 40, rho: 992.2, nu: 0.658e-6 },
        { t: 45, rho: 990.2, nu: 0.602e-6 }
      ];

      const FITTINGS = {
        enlargement: {
          name: 'Sudden Enlargement',
          kRef: 0.5625,
          refVelLabel: 'V₁ (upstream)',
          refSide: 1,
          getDiameters: (D) => ({ d1: D, d2: 2 * D, dRef: D }),
          theoHm: (v1, v2) => Math.pow(v1 - v2, 2) / (2 * G)
        },
        contraction: {
          name: 'Sudden Contraction',
          kRef: 0.38,
          refVelLabel: 'V₂ (downstream)',
          refSide: 2,
          getDiameters: (D) => ({ d1: 2 * D, d2: D, dRef: D }),
          theoHm: (v1, v2) => 0.38 * (v2 * v2) / (2 * G)
        },
        bend: {
          name: '90-Degree Smooth Bend',
          kRef: 0.40,
          refVelLabel: 'V (pipe)',
          refSide: 1,
          getDiameters: (D) => ({ d1: D, d2: D, dRef: D }),
          theoHm: (v1) => 0.40 * (v1 * v1) / (2 * G)
        },
        elbow: {
          name: '90-Degree Standard Elbow',
          kRef: 0.90,
          refVelLabel: 'V (pipe)',
          refSide: 1,
          getDiameters: (D) => ({ d1: D, d2: D, dRef: D }),
          theoHm: (v1) => 0.90 * (v1 * v1) / (2 * G)
        },
        entrance: {
          name: 'Sharp-Edged Pipe Entrance',
          kRef: 0.50,
          refVelLabel: 'V₂ (pipe)',
          refSide: 2,
          getDiameters: (D) => ({ d1: 4 * D, d2: D, dRef: D }),
          theoHm: (v1, v2) => 0.50 * (v2 * v2) / (2 * G)
        },
        exit: {
          name: 'Submerged Pipe Exit',
          kRef: 1.00,
          refVelLabel: 'V₁ (pipe)',
          refSide: 1,
          getDiameters: (D) => ({ d1: D, d2: 4 * D, dRef: D }),
          theoHm: (v1) => 1.00 * (v1 * v1) / (2 * G)
        }
      };

      const MATERIALS = {
        gi: { name: 'Galvanized Iron', roughnessMm: 0.15, factor: 1.02 },
        ci: { name: 'Cast Iron / Mild Steel', roughnessMm: 0.26, factor: 1.04 },
        copper: { name: 'Drawn Copper', roughnessMm: 0.0015, factor: 0.985 },
        pvc: { name: 'uPVC / Acrylic', roughnessMm: 0.0015, factor: 0.98 }
      };

      const APPARATUS_COMPONENTS = [
        {
          id: 'sump',
          label: '1. Water Sump',
          name: '1. Water Sump / Reservoir',
          fn: 'Stores the recirculating water volume and supplies steady suction head to the centrifugal pump.',
          principle: 'Maintains flooded suction and acts as a thermal/hydraulic buffer for continuous closed-loop operation.',
          application: 'Pump sumps, municipal clear-water reservoirs, and closed-loop hydraulic test rigs.',
          physics: 'Hydrostatic pressure distribution (p = ρgh) ensures cavitation-free pump suction.'
        },
        {
          id: 'pump',
          label: '2. Centrifugal Pump',
          name: '2. Centrifugal Pump',
          fn: 'Converts mechanical shaft energy into hydraulic pressure and kinetic energy to circulate water through the test pipe.',
          principle: 'Rotating impeller imparts angular momentum to water, creating centrifugal pressure rise in the volute casing.',
          application: 'Water supply boosting, irrigation pumping, HVAC circulation, and industrial process lines.',
          physics: 'Euler turbomachinery equation and pump head-discharge (H–Q) characteristic curve.'
        },
        {
          id: 'delivery',
          label: '3. Delivery Pipe',
          name: '3. Delivery Pipe',
          fn: 'Conveys pressurized water from the pump discharge flange to the test section inlet.',
          principle: 'Provides an upstream straight development length so velocity profiles stabilize prior to the test fitting.',
          application: 'Pump rising mains and transmission headers.',
          physics: 'Steady incompressible pipe flow governed by continuity Q = A·V.'
        },
        {
          id: 'valve',
          label: '4. Flow Control Valve',
          name: '4. Flow Control Valve',
          fn: 'Regulates volumetric discharge Q across trials by varying throttling resistance.',
          principle: 'Changing the valve aperture modifies local head loss, shifting the system operating point on the pump curve.',
          application: 'Flow throttling, isolation, and system balancing in water networks.',
          physics: 'System curve intersection with pump head curve controls steady-state flow rate.'
        },
        {
          id: 'testpipe',
          label: '5. Test Pipe Section',
          name: '5. Test Pipe Section',
          fn: 'Horizontal precision bore conduit housing the interchangeable fitting under study.',
          principle: 'Maintains horizontal alignment (z₁ = z₂) so elevation terms cancel in Bernoulli energy comparisons.',
          application: 'Hydraulic calibration benches and pipe-network loss testing.',
          physics: 'Bernoulli energy equation between upstream and downstream sections.'
        },
        {
          id: 'fitting',
          label: '6. Pipe Fittings',
          name: '6. Interchangeable Pipe Fittings',
          fn: 'Creates controlled geometric transitions (enlargement, contraction, bend, elbow, entrance, or exit) to measure minor loss.',
          principle: 'Flow separation, vena contracta formation, and secondary vortices convert mechanical energy into heat.',
          application: 'All bends, tees, reducers, inlets, and outlets in civil and mechanical piping.',
          physics: 'Minor loss relation h_m = K(V² / 2g).'
        },
        {
          id: 'tappings',
          label: '7. Pressure Tappings',
          name: '7. Pressure Tapping Points (P₁ & P₂)',
          fn: 'Flush wall orifices upstream and downstream of the fitting that sense static hydraulic pressure.',
          principle: 'Normal wall ports transmit static pressure without dynamic velocity impact into manometer tubing.',
          application: 'Orifice meters, Venturi meters, and pipeline hydraulic monitoring.',
          physics: 'Static piezometric pressure p/ρg perpendicular to mean streamlines.'
        },
        {
          id: 'manometer',
          label: '8. Piezometer & Manometer',
          name: '8. Piezometer Tubes & Differential Manometer',
          fn: 'Measures upstream pressure head (h₁), downstream pressure head (h₂), and differential head (Δh).',
          principle: 'Balances fluid column weight against local static pressure; U-tube mercury amplifies high pressure differences.',
          application: 'Laboratory hydraulic head measurement and differential flow metering.',
          physics: 'Manometric hydrostatic balance: Δh_water = R_Hg · (S_Hg − 1).'
        },
        {
          id: 'tank',
          label: '9. Measuring Tank',
          name: '9. Volumetric Measuring Tank',
          fn: 'Collects discharging water over a timed interval to determine actual discharge Q accurately.',
          principle: 'Known tank cross-sectional area converts water-level rise directly into collected volume.',
          application: 'Primary gravimetric/volumetric calibration of flow meters.',
          physics: 'Volumetric discharge Q = Volume / Time.'
        },
        {
          id: 'stopwatch',
          label: '10. Stopwatch',
          name: '10. Digital Stopwatch',
          fn: 'Records the exact time duration t during which water accumulates in the measuring tank.',
          principle: 'High-resolution time interval measurement minimizes timing uncertainty in discharge computation.',
          application: 'Time-volume flow calibration and hydraulic transient timing.',
          physics: 'Used with volume to obtain mean flow rate Q = ∀ / t.'
        },
        {
          id: 'returnpipe',
          label: '11. Return Pipe',
          name: '11. Return Pipe',
          fn: 'Drains water from the measuring tank back into the main sump after each trial.',
          principle: 'Gravity drain line closes the recirculation loop without wasting laboratory water.',
          application: 'Closed-circuit hydraulic bench drainage.',
          physics: 'Open-channel / gravity pipe return to atmospheric sump.'
        }
      ];

      const VIVA_QUESTIONS = [
        {
          q: '1. What is a minor loss in pipe flow?',
          options: [
            'A. Loss due to pipe length only.',
            'B. Loss caused by fittings and changes in pipe geometry.',
            'C. Loss due to water temperature only.',
            'D. Loss due to atmospheric pressure.'
          ],
          correct: 1,
          explanation: 'Minor losses are localized energy losses caused by flow separation, eddies, and turbulence at fittings, valves, bends, and cross-section changes.'
        },
        {
          q: '2. What is the expression for minor head loss?',
          options: [
            'A. K(V²/2g)',
            'B. VL/g',
            'C. Q/A',
            'D. Re/VD'
          ],
          correct: 0,
          explanation: 'Minor head loss is proportional to velocity head V²/2g multiplied by the dimensionless loss coefficient K: h_m = K(V²/2g).'
        },
        {
          q: '3. What happens to minor head loss when velocity increases, assuming K remains constant?',
          options: [
            'A. It decreases.',
            'B. It remains constant.',
            'C. It increases with the square of velocity.',
            'D. It becomes zero.'
          ],
          correct: 2,
          explanation: 'Because h_m = K(V²/2g), doubling the mean flow velocity increases minor head loss by a factor of four.'
        },
        {
          q: '4. Which instrument can be used to measure pressure head difference in a hydraulic experiment?',
          options: [
            'A. Thermometer.',
            'B. Stopwatch.',
            'C. Differential manometer.',
            'D. Measuring tape.'
          ],
          correct: 2,
          explanation: 'A differential manometer (or paired piezometer tubes) directly measures the static pressure head difference between upstream and downstream tappings.'
        }
      ];

      /* ---------- APPLICATION STATE ---------- */
      const state = {
        currentStep: 1,
        maxUnlockedStep: 1,
        step4Visited: false,
        previewFitting: 'enlargement',
        exploredComponents: new Set(),
        selectedComponent: null,

        config: {
          fitting: 'enlargement',
          diameterMm: 25,
          material: 'gi',
          tempC: 20,
          manometerOffsetMm: 3.5,
          tankInitialLiters: 1.5,
          valveInitiallyClosed: false,
          pumpVerified: false
        },

        sim: {
          pumpOn: false,
          valvePct: 0,
          stabilizingUntil: 0,
          watchRunning: false,
          watchElapsed: 0,
          tankLiters: 0,
          lastTickMs: 0,
          overflowed: false
        },

        trials: [], // Array of raw + computed trial objects
        vivaAnswers: [null, null, null, null],
        chartPointsCache: [[], [], []]
      };

      /* ---------- UTILITY & FLUID PROPERTY FUNCTIONS ---------- */
      function getWaterProperties(tempC) {
        const t = Math.max(5, Math.min(45, tempC));
        for (let i = 0; i < WATER_PROPS_TABLE.length - 1; i++) {
          const a = WATER_PROPS_TABLE[i];
          const b = WATER_PROPS_TABLE[i + 1];
          if (t >= a.t && t <= b.t) {
            const frac = (t - a.t) / (b.t - a.t);
            return {
              rho: a.rho + frac * (b.rho - a.rho),
              nu: a.nu + frac * (b.nu - a.nu)
            };
          }
        }
        return { rho: 998.2, nu: 1.004e-6 };
      }

      function computeSimInstant(valvePct, config) {
        const fitting = FITTINGS[config.fitting];
        const mat = MATERIALS[config.material];
        const props = getWaterProperties(config.tempC);
        const D = config.diameterMm / 1000;
        const { d1, d2, dRef } = fitting.getDiameters(D);
        const a1 = Math.PI * d1 * d1 / 4;
        const a2 = Math.PI * d2 * d2 / 4;
        const aRef = Math.PI * dRef * dRef / 4;

        if (!state.sim.pumpOn || valvePct <= 0) {
          return {
            qM3s: 0, qLs: 0, v1: 0, v2: 0, vRef: 0,
            re: 0, h1: 0, h2: 0, hm: 0, rHgMm: 0, kSim: fitting.kRef
          };
        }

        // Realistic lab velocity range 0.35 - 2.95 m/s at reference section
        const vMax = 2.95 * Math.pow(0.025 / D, 0.22);
        const frac = valvePct / 100;
        const vRef = Math.max(0.28, vMax * Math.pow(frac, 0.92));
        const qM3s = aRef * vRef;
        const qLs = qM3s * 1000;
        const v1 = qM3s / a1;
        const v2 = qM3s / a2;
        const re = (vRef * dRef) / props.nu;

        // Deterministic realistic variation based on Re, roughness, and flow state
        const reAdj = 1 + (300 / Math.max(re, 1500)) - 0.012;
        const detWave = 0.016 * Math.sin(0.14 * valvePct + 0.07 * config.diameterMm);
        const kSim = fitting.kRef * mat.factor * reAdj * (1 + detWave);
        const hm = kSim * (vRef * vRef) / (2 * G);

        // Upstream static head from realistic centrifugal pump delivery curve
        const h1 = 2.35 - 0.18 * (vRef * vRef) / (2 * G);
        // Exact Bernoulli energy conservation: h1 + v1^2/2g - hm = h2 + v2^2/2g
        const h2 = h1 + (v1 * v1 - v2 * v2) / (2 * G) - hm;
        const deltaH = Math.abs(h1 - h2);
        const rHgMm = (deltaH / (SG_HG - 1)) * 1000;

        return { qM3s, qLs, v1, v2, vRef, re, h1, h2, hm, rHgMm, kSim };
      }

      function calculateTrialMetrics(raw) {
        const fitting = FITTINGS[raw.fittingId];
        const props = getWaterProperties(raw.tempC);
        const D = raw.diameterMm / 1000;
        const { d1, d2, dRef } = fitting.getDiameters(D);
        const a1 = Math.PI * d1 * d1 / 4;
        const a2 = Math.PI * d2 * d2 / 4;
        const aRef = Math.PI * dRef * dRef / 4;

        const volM3 = raw.volumeL / 1000;
        const qM3s = volM3 / raw.timeS;
        const v1 = qM3s / a1;
        const v2 = qM3s / a2;
        const vRef = qM3s / aRef;
        const re = (vRef * dRef) / props.nu;

        let regime = 'Turbulent';
        if (re < 2000) regime = 'Laminar';
        else if (re <= 4000) regime = 'Transitional';

        // Experimental minor head loss via Bernoulli energy difference
        const totalH1 = raw.h1 + (v1 * v1) / (2 * G);
        const totalH2 = raw.h2 + (v2 * v2) / (2 * G);
        const hmExp = Math.max(0.0001, totalH1 - totalH2);
        const hmTheo = fitting.theoHm(v1, v2);
        const velHeadRef = (vRef * vRef) / (2 * G);
        const kExp = velHeadRef > 0 ? hmExp / velHeadRef : 0;
        const kRef = fitting.kRef;
        const pctDev = kRef > 0 ? (Math.abs(kExp - kRef) / kRef) * 100 : 0;

        return {
          ...raw,
          d1Mm: d1 * 1000,
          d2Mm: d2 * 1000,
          dRefMm: dRef * 1000,
          a1, a2, aRef,
          volM3,
          qM3s,
          v1, v2, vRef,
          re,
          regime,
          hmExp,
          hmTheo,
          kExp,
          kRef,
          pctDev,
          rho: props.rho,
          nu: props.nu
        };
      }

      /* ---------- FITTING SVG GRAPHIC RENDERER ---------- */
      function renderFittingSvgMarkup(fittingId, xCenter, yCenter, isLive, flowIntensity) {
        const eddyOpacity = isLive ? Math.min(0.85, 0.25 + flowIntensity * 0.6) : 0;
        const flowClass = isLive ? 'flow-stream' : 'flow-stream paused';
        const swirl = isLive
          ? `<g opacity="${eddyOpacity.toFixed(2)}">
               <path d="M ${xCenter + 12} ${yCenter - 11} C ${xCenter + 22} ${yCenter - 17}, ${xCenter + 28} ${yCenter - 6}, ${xCenter + 16} ${yCenter - 4}" fill="none" stroke="#dc2626" stroke-width="1.6" />
               <path d="M ${xCenter + 12} ${yCenter + 11} C ${xCenter + 22} ${yCenter + 17}, ${xCenter + 28} ${yCenter + 6}, ${xCenter + 16} ${yCenter + 4}" fill="none" stroke="#dc2626" stroke-width="1.6" />
             </g>`
          : '';

        if (fittingId === 'enlargement') {
          return `
            <rect class="comp-highlight" x="${xCenter - 40}" y="${yCenter - 10}" width="40" height="20" fill="#cbd5e1" stroke="#334155" stroke-width="1.5" />
            <rect class="comp-highlight" x="${xCenter}" y="${yCenter - 22}" width="65" height="44" fill="#cbd5e1" stroke="#334155" stroke-width="1.5" />
            <line x1="${xCenter - 36}" y1="${yCenter}" x2="${xCenter + 60}" y2="${yCenter}" stroke="#0284c7" stroke-width="4" class="${flowClass}" />
            ${swirl}
            <text x="${xCenter + 12}" y="${yCenter + 37}" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">6. Sudden Enlargement</text>
          `;
        }
        if (fittingId === 'contraction') {
          return `
            <rect class="comp-highlight" x="${xCenter - 45}" y="${yCenter - 22}" width="45" height="44" fill="#cbd5e1" stroke="#334155" stroke-width="1.5" />
            <rect class="comp-highlight" x="${xCenter}" y="${yCenter - 10}" width="65" height="20" fill="#cbd5e1" stroke="#334155" stroke-width="1.5" />
            <line x1="${xCenter - 40}" y1="${yCenter}" x2="${xCenter + 60}" y2="${yCenter}" stroke="#0284c7" stroke-width="4" class="${flowClass}" />
            ${swirl}
            <text x="${xCenter + 10}" y="${yCenter + 37}" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">6. Sudden Contraction</text>
          `;
        }
        if (fittingId === 'bend') {
          return `
            <path class="comp-highlight" d="M ${xCenter - 36} ${yCenter} Q ${xCenter} ${yCenter} ${xCenter} ${yCenter + 32} L ${xCenter} ${yCenter + 44} Q ${xCenter} ${yCenter + 4} ${xCenter + 40} ${yCenter}" fill="none" stroke="#94a3b8" stroke-width="22" stroke-linecap="round" />
            <path d="M ${xCenter - 36} ${yCenter} Q ${xCenter} ${yCenter + 14} ${xCenter + 40} ${yCenter}" fill="none" stroke="#e2e8f0" stroke-width="14" />
            <path d="M ${xCenter - 34} ${yCenter} Q ${xCenter} ${yCenter + 14} ${xCenter + 38} ${yCenter}" fill="none" stroke="#0284c7" stroke-width="4" class="${flowClass}" />
            ${swirl}
            <text x="${xCenter + 2}" y="${yCenter + 37}" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">6. 90° Smooth Bend</text>
          `;
        }
        if (fittingId === 'elbow') {
          return `
            <polygon class="comp-highlight" points="${xCenter - 32},${yCenter - 11} ${xCenter + 8},${yCenter - 11} ${xCenter + 14},${yCenter + 20} ${xCenter - 14},${yCenter + 20} ${xCenter - 8},${yCenter - 2}" fill="#cbd5e1" stroke="#334155" stroke-width="1.5" />
            <rect class="comp-highlight" x="${xCenter - 32}" y="${yCenter - 11}" width="64" height="22" rx="2" fill="#cbd5e1" stroke="#334155" stroke-width="1.5" />
            <polyline points="${xCenter - 28},${yCenter} ${xCenter},${yCenter + 6} ${xCenter + 28},${yCenter}" fill="none" stroke="#0284c7" stroke-width="4" class="${flowClass}" />
            ${swirl}
            <text x="${xCenter}" y="${yCenter + 37}" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">6. 90° Sharp Elbow</text>
          `;
        }
        if (fittingId === 'entrance') {
          return `
            <rect class="comp-highlight" x="${xCenter - 46}" y="${yCenter - 28}" width="46" height="56" rx="2" fill="#bae6fd" stroke="#334155" stroke-width="1.5" />
            <rect class="comp-highlight" x="${xCenter}" y="${yCenter - 10}" width="64" height="20" fill="#cbd5e1" stroke="#334155" stroke-width="1.5" />
            <line x1="${xCenter - 38}" y1="${yCenter}" x2="${xCenter + 60}" y2="${yCenter}" stroke="#0284c7" stroke-width="4" class="${flowClass}" />
            ${swirl}
            <text x="${xCenter + 6}" y="${yCenter + 41}" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">6. Pipe Entrance</text>
          `;
        }
        // exit
        return `
          <rect class="comp-highlight" x="${xCenter - 44}" y="${yCenter - 10}" width="44" height="20" fill="#cbd5e1" stroke="#334155" stroke-width="1.5" />
          <rect class="comp-highlight" x="${xCenter}" y="${yCenter - 28}" width="64" height="56" rx="2" fill="#bae6fd" stroke="#334155" stroke-width="1.5" />
          <line x1="${xCenter - 40}" y1="${yCenter}" x2="${xCenter + 54}" y2="${yCenter}" stroke="#0284c7" stroke-width="4" class="${flowClass}" />
          ${swirl}
          <text x="${xCenter + 10}" y="${yCenter + 41}" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">6. Pipe Exit</text>
        `;
      }

      /* ---------- STEP NAVIGATION & LOCK ENGINE ---------- */
      function showLockNotice(msg) {
        const el = document.getElementById('lock-notice');
        document.getElementById('lock-notice-text').textContent = msg;
        el.classList.add('visible');
      }

      function hideLockNotice() {
        document.getElementById('lock-notice').classList.remove('visible');
      }

      function updateNavUI() {
        const stageNames = [
          'Aim & Apparatus',
          'Setup & Calibration',
          'Experimental Trials',
          'Calculations & Graphs',
          'Result & Viva-Voce'
        ];
        document.getElementById('progress-stage-label').textContent =
          `Stage ${state.currentStep} of 5 · ${stageNames[state.currentStep - 1]}`;
        const pct = Math.round((state.currentStep / 5) * 100);
        document.getElementById('progress-percent').textContent = `${pct}%`;
        document.getElementById('progress-fill').style.width = `${pct}%`;
        document.getElementById('progress-bar-aria').setAttribute('aria-valuenow', String(pct));

        for (let s = 1; s <= 5; s++) {
          const btn = document.getElementById(`nav-step-${s}`);
          const lbl = document.getElementById(`nav-state-${s}`);
          btn.classList.remove('is-active', 'is-completed', 'is-locked');

          if (s === state.currentStep) {
            btn.classList.add('is-active');
            lbl.textContent = 'In Progress';
          } else if (s < state.maxUnlockedStep || (s === 5 && state.maxUnlockedStep === 5 && state.currentStep === 5)) {
            btn.classList.add('is-completed');
            lbl.textContent = 'Completed';
          } else if (s <= state.maxUnlockedStep) {
            lbl.textContent = 'Unlocked';
          } else {
            btn.classList.add('is-locked');
            lbl.textContent = 'Locked';
          }

          const panel = document.getElementById(`stage-${s}`);
          panel.classList.toggle('active', s === state.currentStep);
        }

        // Sidebar summary
        document.getElementById('side-fitting').textContent = FITTINGS[state.config.fitting].name;
        document.getElementById('side-diameter').textContent = `${state.config.diameterMm} mm`;
        document.getElementById('side-temp').textContent = `${Number(state.config.tempC).toFixed(1)} °C`;
        document.getElementById('side-trials').textContent = `${state.trials.length} / 5`;
      }

      function navigateToStep(targetStep) {
        if (targetStep > state.maxUnlockedStep) {
          const reasons = {
            2: 'Please inspect all 11 apparatus components in Step 1 before advancing to Setup & Calibration.',
            3: 'Please resolve all calibration checklist warnings in Step 2 before starting experimental trials.',
            4: 'Please record at least 3 valid experimental trials in Step 3 before opening Calculations & Graphs.',
            5: 'Please review your calculations and graphs in Step 4 and click Proceed to Step 5.'
          };
          showLockNotice(reasons[targetStep] || 'Complete the current stage first.');
          return;
        }
        hideLockNotice();
        state.currentStep = targetStep;
        updateNavUI();

        if (targetStep === 3) {
          renderStep3Static();
          renderSimVisuals();
        } else if (targetStep === 4) {
          renderStep4();
        } else if (targetStep === 5) {
          renderStep5();
        }
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      /* ---------- STEP 1 LOGIC ---------- */
      function renderStep1Chips() {
        const container = document.getElementById('component-chips');
        container.innerHTML = '';
        APPARATUS_COMPONENTS.forEach((comp) => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'comp-btn';
          if (state.exploredComponents.has(comp.id)) btn.classList.add('explored');
          if (state.selectedComponent === comp.id) btn.classList.add('selected');
          btn.textContent = (state.exploredComponents.has(comp.id) ? '✓ ' : '') + comp.label;
          btn.addEventListener('click', () => selectApparatusComponent(comp.id));
          container.appendChild(btn);
        });
      }

      function selectApparatusComponent(compId) {
        const comp = APPARATUS_COMPONENTS.find((c) => c.id === compId);
        if (!comp) return;
        state.selectedComponent = compId;
        state.exploredComponents.add(compId);

        document.querySelectorAll('#s1-svg .svg-component').forEach((el) => {
          el.classList.toggle('selected', el.getAttribute('data-comp') === compId);
        });

        document.getElementById('inspector-badge').textContent = `Inspected Component (${state.exploredComponents.size}/11)`;
        document.getElementById('inspector-name').textContent = comp.name;
        document.getElementById('inspector-function').textContent = comp.fn;
        document.getElementById('inspector-principle').textContent = comp.principle;
        document.getElementById('inspector-application').textContent = comp.application;
        document.getElementById('inspector-physics').textContent = comp.physics;

        const count = state.exploredComponents.size;
        document.getElementById('explored-counter').textContent = `Components Explored: ${count} / 11`;
        const nextBtn = document.getElementById('btn-step1-next');
        const hint = document.getElementById('s1-unlock-hint');
        if (count >= APPARATUS_COMPONENTS.length) {
          nextBtn.disabled = false;
          state.maxUnlockedStep = Math.max(state.maxUnlockedStep, 2);
          hint.textContent = 'All 11 apparatus components explored. Step 2 is unlocked.';
          hint.style.color = 'var(--success-text)';
          hint.style.fontWeight = '600';
        } else {
          nextBtn.disabled = true;
          hint.textContent = `Explore ${APPARATUS_COMPONENTS.length - count} more component(s) to unlock Step 2.`;
        }

        renderStep1Chips();
        updateNavUI();
      }

      function renderStep1Fitting() {
        const mount = document.getElementById('s1-fitting-graphic');
        mount.innerHTML = renderFittingSvgMarkup(state.previewFitting, 485, 150, true, 0.7);
      }

      /* ---------- STEP 2 CALIBRATION LOGIC ---------- */
      function evaluateCalibration() {
        const c = state.config;
        const warnings = [];
        const checks = [];

        // 1. Pipe Fitting & Diameter
        const diaValid = !Number.isNaN(c.diameterMm) && c.diameterMm >= 15 && c.diameterMm <= 60;
        checks.push({
          label: 'Valid pipe fitting & diameter (15 mm – 60 mm)',
          pass: Boolean(FITTINGS[c.fitting]) && diaValid
        });
        if (!diaValid) {
          warnings.push('Invalid pipe diameter: Enter a laboratory pipe diameter between 15 mm and 60 mm.');
        }

        // 2. Water Temperature
        const tempValid = !Number.isNaN(c.tempC) && c.tempC >= 5 && c.tempC <= 45;
        checks.push({
          label: 'Water temperature within realistic lab range (5 °C – 45 °C)',
          pass: tempValid
        });
        if (!tempValid) {
          warnings.push('Unreasonable water temperature: Laboratory water temperature must be between 5 °C and 45 °C.');
        }

        // 3. Manometer Zero & No Negative Head
        const manoValid = !Number.isNaN(c.manometerOffsetMm) && Math.abs(c.manometerOffsetMm) <= 0.05;
        const negHead = !Number.isNaN(c.manometerOffsetMm) && c.manometerOffsetMm < -0.05;
        checks.push({
          label: 'Piezometer / differential manometer zeroed (0.0 mm)',
          pass: manoValid
        });
        if (negHead) {
          warnings.push('Negative pressure head / trapped air detected: Zero the manometer and bleed lines.');
        } else if (!manoValid) {
          warnings.push('Incorrect manometer zero: Click "Zero Manometer" so initial offset is 0.0 mm.');
        }

        // 4. Measuring Tank Zeroed
        const tankValid = !Number.isNaN(c.tankInitialLiters) && Math.abs(c.tankInitialLiters) <= 0.05;
        checks.push({
          label: 'Measuring tank drained to zero (0.0 L)',
          pass: tankValid
        });
        if (!tankValid) {
          warnings.push('Incorrect apparatus configuration: Drain the measuring tank to 0.0 L before starting.');
        }

        // 5. Flow Control Valve Initially Closed
        checks.push({
          label: 'Flow control valve initially closed (0%)',
          pass: c.valveInitiallyClosed === true
        });
        if (!c.valveInitiallyClosed) {
          warnings.push('Valve initially open: Close the flow control valve before starting the centrifugal pump.');
        }

        // 6. Pump Primed & Verified
        checks.push({
          label: 'Centrifugal pump primed & apparatus seals verified',
          pass: c.pumpVerified === true
        });
        if (!c.pumpVerified) {
          warnings.push('Apparatus readiness unverified: Confirm pump priming and seal inspection.');
        }

        const allPass = checks.every((ch) => ch.pass);
        return { checks, warnings, allPass };
      }

      function renderStep2() {
        const c = state.config;
        const props = getWaterProperties(c.tempC);
        const fitting = FITTINGS[c.fitting];
        const dims = fitting.getDiameters(Math.max(1, c.diameterMm || 25));

        document.getElementById('prop-density').textContent = `${props.rho.toFixed(1)} kg/m³`;
        document.getElementById('prop-viscosity').textContent = `${(props.nu * 1e6).toFixed(3)} × 10⁻⁶ m²/s`;
        document.getElementById('prop-kref').textContent = fitting.kRef.toFixed(3);
        document.getElementById('prop-dims').textContent = `${dims.d1.toFixed(0)} mm → ${dims.d2.toFixed(0)} mm`;

        document.querySelectorAll('#diameter-presets .seg-btn').forEach((btn) => {
          btn.classList.toggle('active', Number(btn.getAttribute('data-dia')) === Number(c.diameterMm));
        });

        document.getElementById('btn-valve-init-closed').classList.toggle('active', c.valveInitiallyClosed);
        document.getElementById('btn-valve-init-open').classList.toggle('active', !c.valveInitiallyClosed);

        const verifyBtn = document.getElementById('btn-verify-pump');
        verifyBtn.textContent = c.pumpVerified ? '✓ Pump Verified Ready' : 'Verify Ready';
        verifyBtn.className = c.pumpVerified ? 'btn btn-success btn-sm' : 'btn btn-secondary btn-sm';

        const { checks, warnings, allPass } = evaluateCalibration();

        const listEl = document.getElementById('calibration-checklist');
        listEl.innerHTML = '';
        checks.forEach((ch) => {
          const li = document.createElement('li');
          li.className = `check-row ${ch.pass ? 'pass' : 'fail'}`;
          li.innerHTML = `<span>${ch.label}</span><span class="check-badge">${ch.pass ? '✓ PASS' : '▲ PENDING'}</span>`;
          listEl.appendChild(li);
        });

        const warnEl = document.getElementById('calibration-warnings');
        warnEl.innerHTML = '';
        if (warnings.length > 0) {
          warnings.forEach((w) => {
            const div = document.createElement('div');
            div.className = 'alert-box alert-warning';
            div.textContent = `▲ ${w}`;
            warnEl.appendChild(div);
          });
        } else {
          const div = document.createElement('div');
          div.className = 'alert-box alert-success';
          div.textContent = '✓ All calibration checks passed. Apparatus is ready for hydraulic flow.';
          warnEl.appendChild(div);
        }

        const startBtn = document.getElementById('btn-start-flow');
        startBtn.disabled = !allPass;
        if (allPass) {
          state.maxUnlockedStep = Math.max(state.maxUnlockedStep, 3);
        }
        updateNavUI();
      }

      /* ---------- STEP 3 REAL-TIME HYDRAULIC SIMULATION ---------- */
      function renderStep3Static() {
        const fitting = FITTINGS[state.config.fitting];
        const mat = MATERIALS[state.config.material];
        document.getElementById('s3-subtitle-config').textContent =
          `Active Configuration: ${fitting.name} · D = ${state.config.diameterMm} mm · ${mat.name} · T = ${Number(state.config.tempC).toFixed(1)} °C`;
        document.getElementById('trial-count-badge').textContent =
          `Recorded Trials: ${state.trials.length} (Min 3, Max 5)`;
      }

      function updateProcedureGuidance(inst, isSteady) {
        let activeProc = 1;
        if (!state.sim.pumpOn) activeProc = 1;
        else if (state.sim.valvePct === 0) activeProc = 2;
        else if (!isSteady) activeProc = 3;
        else if (!state.sim.watchRunning && state.sim.watchElapsed === 0) activeProc = 4;
        else if (state.sim.watchRunning && state.sim.watchElapsed < 5) activeProc = 5;
        else if (state.sim.watchRunning && state.sim.watchElapsed >= 5) activeProc = 6;
        else if (!state.sim.watchRunning && state.sim.watchElapsed >= 5) activeProc = 10;

        document.querySelectorAll('#procedure-list .proc-item').forEach((item) => {
          const stepNum = Number(item.getAttribute('data-proc'));
          item.classList.remove('done', 'current');
          if (stepNum < activeProc) item.classList.add('done');
          else if (stepNum === activeProc) item.classList.add('current');
        });
      }

      function renderSimVisuals() {
        const sim = state.sim;
        const now = performance.now();
        const isFlowing = sim.pumpOn && sim.valvePct > 0;
        const isSteady = isFlowing && now >= sim.stabilizingUntil;
        const inst = computeSimInstant(sim.valvePct, state.config);
        const flowNorm = Math.min(1, sim.valvePct / 100);

        // SVG stream states
        ['sim-flow-suction', 'sim-flow-delivery', 'sim-flow-spout', 'sim-flow-return'].forEach((id) => {
          const el = document.getElementById(id);
          el.classList.toggle('paused', !isFlowing);
          el.style.animationDuration = `${Math.max(0.32, 1.35 - flowNorm * 0.95)}s`;
        });

        // Impeller
        const imp = document.getElementById('sim-impeller');
        imp.classList.toggle('spinning', sim.pumpOn);
        document.getElementById('sim-pump-label').textContent = sim.pumpOn ? 'Pump: ON' : 'Pump: OFF';
        document.getElementById('sim-pump-glow').setAttribute('fill', sim.pumpOn ? '#0ea5e9' : '#94a3b8');

        // Valve label
        document.getElementById('sim-valve-label').textContent = `Valve: ${sim.valvePct}%`;
        document.getElementById('valve-pct-readout').textContent = `${sim.valvePct}%`;
        document.getElementById('flow-valve-slider').value = String(sim.valvePct);

        // Status ribbon
        let statusText = 'SYSTEM STATE: PUMP OFF · VALVE 0%';
        if (sim.overflowed) statusText = 'WARNING: TANK CAPACITY (50 L) REACHED';
        else if (sim.pumpOn && sim.valvePct === 0) statusText = 'PUMP ON · OPEN CONTROL VALVE TO START FLOW';
        else if (isFlowing && !isSteady) statusText = 'STABILIZING FLOW... PLEASE WAIT';
        else if (isSteady) statusText = `STEADY FLOW · Q = ${inst.qLs.toFixed(3)} L/s`;
        document.getElementById('sim-svg-status').textContent = statusText;

        // Test pipe + fitting graphic
        const testSec = document.getElementById('sim-test-section');
        const speedLine = isFlowing
          ? `<line x1="308" y1="162" x2="668" y2="162" stroke="#0284c7" stroke-width="4" class="flow-stream" style="animation-duration:${Math.max(0.3, 1.3 - flowNorm * 0.9)}s" />`
          : '';
        testSec.innerHTML = `
          <rect x="306" y="152" width="366" height="20" fill="#cbd5e1" stroke="#475569" stroke-width="1.5" />
          ${speedLine}
          ${renderFittingSvgMarkup(state.config.fitting, 495, 162, isFlowing, flowNorm)}
          <circle cx="385" cy="152" r="4.5" fill="#0284c7" stroke="#0f172a" stroke-width="1.5" />
          <circle cx="605" cy="152" r="4.5" fill="#0284c7" stroke="#0f172a" stroke-width="1.5" />
          <text x="385" y="143" text-anchor="middle" font-size="10" font-weight="700" fill="#0369a1">P₁</text>
          <text x="605" y="143" text-anchor="middle" font-size="10" font-weight="700" fill="#0369a1">P₂</text>
        `;

        // Piezometer columns (scale: 0..3.0 m -> 0..76 px)
        const maxScaleM = 3.0;
        const px1 = isFlowing ? Math.min(76, Math.max(6, (inst.h1 / maxScaleM) * 76)) : 8;
        const px2 = isFlowing ? Math.min(76, Math.max(6, (inst.h2 / maxScaleM) * 76)) : 8;
        const p1El = document.getElementById('sim-piezo-h1');
        const p2El = document.getElementById('sim-piezo-h2');
        p1El.setAttribute('y', String(122 - px1));
        p1El.setAttribute('height', String(px1));
        p2El.setAttribute('y', String(122 - px2));
        p2El.setAttribute('height', String(px2));

        // Differential Manometer Mercury deflection
        const hgDefl = isFlowing ? Math.min(26, inst.rHgMm * 0.42) : 0;
        const leftTop = 76 + (inst.h1 >= inst.h2 ? hgDefl : -hgDefl);
        const rightTop = 76 + (inst.h1 >= inst.h2 ? -hgDefl : hgDefl);
        document.getElementById('sim-hg-left').setAttribute('y', String(leftTop));
        document.getElementById('sim-hg-left').setAttribute('height', String(110 - leftTop));
        document.getElementById('sim-hg-right').setAttribute('y', String(rightTop));
        document.getElementById('sim-hg-right').setAttribute('height', String(110 - rightTop));
        document.getElementById('sim-hg-label').textContent = `R: ${inst.rHgMm.toFixed(1)} mm`;

        // Falling stream & Measuring Tank water height (max 50 L -> 120 px)
        const streamEl = document.getElementById('sim-falling-stream');
        const tankH = Math.min(120, (sim.tankLiters / TANK_MAX_LITERS) * 120);
        const tankTop = 344 - tankH;
        const tankWater = document.getElementById('sim-tank-water');
        tankWater.setAttribute('y', String(tankTop));
        tankWater.setAttribute('height', String(tankH));
        document.getElementById('sim-tank-label').textContent = `${sim.tankLiters.toFixed(2)} L`;

        if (isFlowing) {
          streamEl.setAttribute('height', String(Math.max(0, tankTop - 214)));
        } else {
          streamEl.setAttribute('height', '0');
        }

        // Stopwatch readout
        document.getElementById('sim-stopwatch-text').textContent = `${sim.watchElapsed.toFixed(1).padStart(4, '0')} s`;

        // Telemetry panel
        document.getElementById('tel-q').textContent = `${inst.qLs.toFixed(3)} L/s`;
        document.getElementById('tel-v').textContent = `${inst.v1.toFixed(2)} / ${inst.v2.toFixed(2)} m/s`;
        document.getElementById('tel-heads').textContent = `${inst.h1.toFixed(3)} / ${inst.h2.toFixed(3)} m`;
        document.getElementById('tel-hm').textContent = `${inst.hm.toFixed(4)} m`;
        document.getElementById('tel-vol').textContent = `${sim.tankLiters.toFixed(2)} L`;
        document.getElementById('tel-re').textContent = Math.round(inst.re).toLocaleString();

        // Button enable states
        document.getElementById('btn-start-pump').disabled = sim.pumpOn;
        document.getElementById('btn-stop-pump').disabled = !sim.pumpOn;
        document.getElementById('btn-start-watch').disabled = !isSteady || sim.watchRunning || sim.overflowed || state.trials.length >= 5;
        document.getElementById('btn-stop-watch').disabled = !sim.watchRunning;

        const canRecord =
          isSteady &&
          !sim.watchRunning &&
          sim.watchElapsed >= 4.0 &&
          sim.tankLiters > 0 &&
          !sim.overflowed &&
          state.trials.length < 5;
        document.getElementById('btn-record-trial').disabled = !canRecord;

        // Feedback Banner
        const fb = document.getElementById('sim-feedback-banner');
        if (state.trials.length >= 5) {
          fb.className = 'alert-box alert-success';
          fb.textContent = 'Maximum 5 trials recorded. Proceed to Step 4 for Calculations & Graphs.';
        } else if (sim.overflowed) {
          fb.className = 'alert-box alert-danger';
          fb.textContent = 'Measuring tank reached 50.0 L capacity! Click RESET TRIAL to drain before continuing.';
        } else if (!sim.pumpOn) {
          fb.className = 'alert-box alert-info';
          fb.textContent = 'Click START PUMP to begin water circulation.';
        } else if (sim.valvePct === 0) {
          fb.className = 'alert-box alert-info';
          fb.textContent = 'Pump is running. Open the flow control valve (e.g., 25%–85%) to establish flow.';
        } else if (!isSteady) {
          fb.className = 'alert-box alert-warning';
          fb.textContent = 'Flow is stabilizing after valve adjustment. Recording disabled until steady state.';
        } else if (sim.watchRunning) {
          fb.className = 'alert-box alert-info';
          fb.textContent = sim.watchElapsed < 4.0
            ? 'Collecting water... continue timing for at least 4.0 seconds before stopping.'
            : 'Collection sufficient. Click STOP STOPWATCH when ready to record.';
        } else if (sim.watchElapsed >= 4.0 && sim.tankLiters > 0) {
          fb.className = 'alert-box alert-success';
          fb.textContent = 'Steady readings captured! Click RECORD TRIAL to save this observation.';
        } else {
          fb.className = 'alert-box alert-info';
          fb.textContent = 'Steady flow established. Click START STOPWATCH to collect water in the measuring tank.';
        }

        updateProcedureGuidance(inst, isSteady);
      }

      function simAnimationLoop(timestamp) {
        if (state.currentStep === 3) {
          if (state.sim.lastTickMs === 0) state.sim.lastTickMs = timestamp;
          const dt = Math.min(0.1, (timestamp - state.sim.lastTickMs) / 1000);
          state.sim.lastTickMs = timestamp;

          if (state.sim.watchRunning && state.sim.pumpOn && state.sim.valvePct > 0) {
            const inst = computeSimInstant(state.sim.valvePct, state.config);
            state.sim.watchElapsed += dt;
            state.sim.tankLiters += inst.qLs * dt;

            if (state.sim.tankLiters >= TANK_MAX_LITERS) {
              state.sim.tankLiters = TANK_MAX_LITERS;
              state.sim.watchRunning = false;
              state.sim.overflowed = true;
            }
          }
          renderSimVisuals();
        } else {
          state.sim.lastTickMs = 0;
        }
        requestAnimationFrame(simAnimationLoop);
      }

      function renderStep3Table() {
        const tbody = document.getElementById('s3-trials-tbody');
        document.getElementById('trial-count-badge').textContent =
          `Recorded Trials: ${state.trials.length} (Min 3, Max 5)`;

        if (state.trials.length === 0) {
          tbody.innerHTML = `
            <tr>
              <td colspan="11" style="text-align:center;color:var(--text-muted);padding:18px;">
                No trials recorded yet. Complete Trial 1 above and click RECORD TRIAL.
              </td>
            </tr>`;
        } else {
          tbody.innerHTML = state.trials.map((t, idx) => `
            <tr>
              <td>#${idx + 1}</td>
              <td class="text-left">${FITTINGS[t.fittingId].name}</td>
              <td>${t.diameterMm}</td>
              <td>${t.volumeL.toFixed(2)}</td>
              <td>${t.timeS.toFixed(1)}</td>
              <td>${t.qM3s.toFixed(6)}</td>
              <td>${t.h1.toFixed(3)}</td>
              <td>${t.h2.toFixed(3)}</td>
              <td>${t.vRef.toFixed(3)}</td>
              <td>${Math.round(t.re).toLocaleString()}</td>
              <td>${t.hmExp.toFixed(4)}</td>
            </tr>
          `).join('');
        }

        const nextBtn = document.getElementById('btn-step3-next');
        nextBtn.disabled = state.trials.length < 3;
        if (state.trials.length >= 3) {
          state.maxUnlockedStep = Math.max(state.maxUnlockedStep, 4);
        }
        updateNavUI();
      }

      /* ---------- STEP 4: CALCULATIONS & CANVAS GRAPHS ---------- */
      function buildObsTableHtml(includeActions) {
        const rows = state.trials.map((t, idx) => {
          const actionsTd = includeActions
            ? `<td>
                 <button type="button" class="btn btn-secondary btn-sm btn-edit-trial" data-idx="${idx}">Edit</button>
                 <button type="button" class="btn btn-danger btn-sm btn-del-trial" data-idx="${idx}">Delete</button>
               </td>`
            : '';
          return `
            <tr>
              <td>#${idx + 1}</td>
              <td class="val-measured">${t.volM3.toFixed(5)}</td>
              <td class="val-measured">${t.timeS.toFixed(1)}</td>
              <td class="val-calculated">${t.qM3s.toFixed(6)}</td>
              <td class="val-calculated">${t.v1.toFixed(3)}</td>
              <td class="val-calculated">${t.v2.toFixed(3)}</td>
              <td class="val-calculated">${Math.round(t.re).toLocaleString()} (${t.regime})</td>
              <td class="val-measured">${t.h1.toFixed(3)}</td>
              <td class="val-measured">${t.h2.toFixed(3)}</td>
              <td class="val-calculated">${t.hmExp.toFixed(4)}</td>
              <td class="val-reference">${t.hmTheo.toFixed(4)}</td>
              <td class="val-calculated">${t.kExp.toFixed(3)}</td>
              <td class="val-reference">${t.kRef.toFixed(3)}</td>
              <td class="val-calculated">${t.pctDev.toFixed(2)}%</td>
              ${actionsTd}
            </tr>
          `;
        }).join('');

        return `
          <table class="data-table tabular">
            <thead>
              <tr>
                <th>Trial</th>
                <th>Vol (m³)</th>
                <th>Time (s)</th>
                <th>Q (m³/s)</th>
                <th>V₁ (m/s)</th>
                <th>V₂ (m/s)</th>
                <th>Re &amp; Regime</th>
                <th>h₁ (m)</th>
                <th>h₂ (m)</th>
                <th>h_m Exp (m)</th>
                <th>h_m Theo (m)</th>
                <th>K_exp</th>
                <th>K_ref</th>
                <th>% Dev</th>
                ${includeActions ? '<th>Actions</th>' : ''}
              </tr>
            </thead>
            <tbody>${rows}</tbody>
          </table>
        `;
      }

      function buildSampleCalcHtml() {
        if (state.trials.length === 0) return '<p>No trial data available.</p>';
        const t = state.trials[0];
        const f = FITTINGS[t.fittingId];
        return `
          <h4 style="margin:0 0 8px 0;color:var(--navy-900);">Sample Calculation (Using Trial #1 — ${f.name})</h4>
          <div class="formula-math" style="font-size:12.5px;line-height:1.6;">
            1. Actual Discharge: Q = Volume / Time = ${t.volM3.toFixed(5)} / ${t.timeS.toFixed(1)} = ${t.qM3s.toFixed(6)} m³/s<br />
            2. Cross-sectional Areas: A₁ = π(${(t.d1Mm / 1000).toFixed(3)})²/4 = ${t.a1.toExponential(3)} m² ; A₂ = π(${(t.d2Mm / 1000).toFixed(3)})²/4 = ${t.a2.toExponential(3)} m²<br />
            3. Mean Velocities: V₁ = Q/A₁ = ${t.v1.toFixed(3)} m/s ; V₂ = Q/A₂ = ${t.v2.toFixed(3)} m/s (Reference: ${f.refVelLabel} = ${t.vRef.toFixed(3)} m/s)<br />
            4. Reynolds Number: Re = (V_ref · D_ref) / ν = (${t.vRef.toFixed(3)} × ${(t.dRefMm / 1000).toFixed(3)}) / ${t.nu.toExponential(3)} = ${Math.round(t.re).toLocaleString()} (${t.regime})<br />
            5. Experimental Head Loss: h_m = (h₁ + V₁²/2g) − (h₂ + V₂²/2g) = (${t.h1.toFixed(3)} + ${((t.v1 * t.v1) / (2 * G)).toFixed(4)}) − (${t.h2.toFixed(3)} + ${((t.v2 * t.v2) / (2 * G)).toFixed(4)}) = ${t.hmExp.toFixed(4)} m<br />
            6. Minor Loss Coefficient: K_exp = h_m / (V_ref²/2g) = ${t.hmExp.toFixed(4)} / ${((t.vRef * t.vRef) / (2 * G)).toFixed(4)} = ${t.kExp.toFixed(3)} (Reference K_ref = ${t.kRef.toFixed(3)}, Dev = ${t.pctDev.toFixed(2)}%)
          </div>
        `;
      }

      function linearRegression(points) {
        const n = points.length;
        if (n < 2) return null;
        let sx = 0, sy = 0, sxx = 0, sxy = 0;
        for (const p of points) {
          sx += p.x; sy += p.y; sxx += p.x * p.x; sxy += p.x * p.y;
        }
        const denom = n * sxx - sx * sx;
        if (Math.abs(denom) < 1e-18) return null;
        const slope = (n * sxy - sx * sy) / denom;
        const intercept = (sy - slope * sx) / n;
        return { slope, intercept };
      }

      function drawScatterPlot(canvasId, tooltipId, cacheIdx, opts) {
        const canvas = document.getElementById(canvasId);
        const dpr = window.devicePixelRatio || 1;
        const rect = canvas.getBoundingClientRect();
        const w = Math.max(300, rect.width || 460);
        const h = 280;
        canvas.width = w * dpr;
        canvas.height = h * dpr;
        const ctx = canvas.getContext('2d');
        ctx.scale(dpr, dpr);

        ctx.clearRect(0, 0, w, h);
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, w, h);

        const pad = { top: 22, right: 24, bottom: 48, left: 66 };
        const plotW = w - pad.left - pad.right;
        const plotH = h - pad.top - pad.bottom;

        const pts = opts.points;
        if (pts.length === 0) {
          ctx.fillStyle = '#64748b';
          ctx.font = '13px sans-serif';
          ctx.textAlign = 'center';
          ctx.fillText('No trial data available to plot.', w / 2, h / 2);
          state.chartPointsCache[cacheIdx] = [];
          return;
        }

        let xMin = Math.min(...pts.map((p) => p.x));
        let xMax = Math.max(...pts.map((p) => p.x));
        let yMin = Math.min(...pts.map((p) => p.y));
        let yMax = Math.max(...pts.map((p) => p.y));
        if (opts.refLineY !== undefined) {
          yMin = Math.min(yMin, opts.refLineY);
          yMax = Math.max(yMax, opts.refLineY);
        }

        const xSpan = Math.max(1e-9, xMax - xMin);
        const ySpan = Math.max(1e-9, yMax - yMin);
        xMin = Math.max(0, xMin - xSpan * 0.14);
        xMax = xMax + xSpan * 0.14;
        yMin = Math.max(0, yMin - ySpan * 0.18);
        yMax = yMax + ySpan * 0.18;

        const toPxX = (x) => pad.left + ((x - xMin) / (xMax - xMin)) * plotW;
        const toPxY = (y) => pad.top + plotH - ((y - yMin) / (yMax - yMin)) * plotH;

        // Gridlines & Ticks
        ctx.strokeStyle = '#e2e8f0';
        ctx.lineWidth = 1;
        ctx.fillStyle = '#475569';
        ctx.font = '11px Consolas, monospace';

        const ticks = 5;
        for (let i = 0; i <= ticks; i++) {
          const frac = i / ticks;
          const gy = pad.top + plotH * (1 - frac);
          const yVal = yMin + (yMax - yMin) * frac;
          ctx.beginPath();
          ctx.moveTo(pad.left, gy);
          ctx.lineTo(w - pad.right, gy);
          ctx.stroke();
          ctx.textAlign = 'right';
          ctx.textBaseline = 'middle';
          ctx.fillText(opts.formatY(yVal), pad.left - 8, gy);

          const gx = pad.left + plotW * frac;
          const xVal = xMin + (xMax - xMin) * frac;
          ctx.beginPath();
          ctx.moveTo(gx, pad.top);
          ctx.lineTo(gx, h - pad.bottom);
          ctx.stroke();
          ctx.textAlign = 'center';
          ctx.textBaseline = 'top';
          ctx.fillText(opts.formatX(xVal), gx, h - pad.bottom + 7);
        }

        // Axes borders
        ctx.strokeStyle = '#334155';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(pad.left, pad.top);
        ctx.lineTo(pad.left, h - pad.bottom);
        ctx.lineTo(w - pad.right, h - pad.bottom);
        ctx.stroke();

        // Axis labels
        ctx.fillStyle = '#0f172a';
        ctx.font = 'bold 11.5px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'bottom';
        ctx.fillText(opts.xLabel, pad.left + plotW / 2, h - 6);

        ctx.save();
        ctx.translate(15, pad.top + plotH / 2);
        ctx.rotate(-Math.PI / 2);
        ctx.textAlign = 'center';
        ctx.textBaseline = 'top';
        ctx.fillText(opts.yLabel, 0, -4);
        ctx.restore();

        // Reference Horizontal Line (e.g., K_ref)
        if (opts.refLineY !== undefined) {
          const ry = toPxY(opts.refLineY);
          ctx.save();
          ctx.strokeStyle = '#6d28d9';
          ctx.setLineDash([6, 4]);
          ctx.lineWidth = 1.5;
          ctx.beginPath();
          ctx.moveTo(pad.left, ry);
          ctx.lineTo(w - pad.right, ry);
          ctx.stroke();
          ctx.fillStyle = '#6d28d9';
          ctx.font = 'bold 11px sans-serif';
          ctx.textAlign = 'right';
          ctx.fillText(`K_ref = ${opts.refLineY.toFixed(3)}`, w - pad.right - 4, ry - 6);
          ctx.restore();
        }

        // Linear Regression Best-Fit Line
        if (opts.trendline) {
          const reg = linearRegression(pts);
          if (reg) {
            ctx.save();
            ctx.strokeStyle = '#0284c7';
            ctx.setLineDash([5, 4]);
            ctx.lineWidth = 1.8;
            const yAtMin = reg.slope * xMin + reg.intercept;
            const yAtMax = reg.slope * xMax + reg.intercept;
            ctx.beginPath();
            ctx.moveTo(toPxX(xMin), toPxY(yAtMin));
            ctx.lineTo(toPxX(xMax), toPxY(yAtMax));
            ctx.stroke();
            ctx.restore();
          }
        }

        // Connect sorted points lightly if requested
        const sorted = [...pts].sort((a, b) => a.x - b.x);
        ctx.strokeStyle = '#1d4ed8';
        ctx.lineWidth = 2;
        ctx.beginPath();
        sorted.forEach((p, idx) => {
          const px = toPxX(p.x);
          const py = toPxY(p.y);
          if (idx === 0) ctx.moveTo(px, py);
          else ctx.lineTo(px, py);
        });
        ctx.stroke();

        // Data markers & hover cache
        const cached = [];
        pts.forEach((p) => {
          const px = toPxX(p.x);
          const py = toPxY(p.y);
          ctx.fillStyle = '#1d4ed8';
          ctx.beginPath();
          ctx.arc(px, py, 5, 0, Math.PI * 2);
          ctx.fill();
          ctx.strokeStyle = '#ffffff';
          ctx.lineWidth = 1.5;
          ctx.stroke();

          ctx.fillStyle = '#0f172a';
          ctx.font = 'bold 10.5px Consolas, monospace';
          ctx.textAlign = 'left';
          ctx.textBaseline = 'bottom';
          ctx.fillText(`T${p.trial}`, px + 7, py - 4);

          cached.push({ px, py, p });
        });
        state.chartPointsCache[cacheIdx] = cached;

        // Wire hover tooltip once
        if (!canvas.dataset.wired) {
          canvas.dataset.wired = '1';
          const tip = document.getElementById(tooltipId);
          canvas.addEventListener('mousemove', (ev) => {
            const cRect = canvas.getBoundingClientRect();
            const mx = ev.clientX - cRect.left;
            const my = ev.clientY - cRect.top;
            const list = state.chartPointsCache[cacheIdx] || [];
            let hit = null;
            let bestDist = 18;
            for (const item of list) {
              const d = Math.hypot(mx - item.px, my - item.py);
              if (d < bestDist) {
                bestDist = d;
                hit = item;
              }
            }
            if (hit) {
              tip.style.display = 'block';
              tip.style.left = `${Math.min(cRect.width - 170, Math.max(8, hit.px + 10))}px`;
              tip.style.top = `${Math.max(8, hit.py - 34)}px`;
              tip.textContent = `Trial ${hit.p.trial}: (${opts.formatX(hit.p.x)}, ${opts.formatY(hit.p.y)})`;
            } else {
              tip.style.display = 'none';
            }
          });
          canvas.addEventListener('mouseleave', () => {
            tip.style.display = 'none';
          });
        }
      }

      function renderAllCharts() {
        const trials = state.trials;
        const kRef = trials.length > 0 ? trials[0].kRef : FITTINGS[state.config.fitting].kRef;

        drawScatterPlot('chart-q-sqrthm', 'tip-chart-1', 0, {
          points: trials.map((t, i) => ({ trial: i + 1, x: Math.sqrt(t.hmExp), y: t.qM3s })),
          xLabel: 'Square Root of Minor Head Loss, √h_m (m¹/²)',
          yLabel: 'Discharge Q (m³/s)',
          formatX: (v) => v.toFixed(3),
          formatY: (v) => v.toFixed(5),
          trendline: true
        });

        drawScatterPlot('chart-hm-v2', 'tip-chart-2', 1, {
          points: trials.map((t, i) => ({ trial: i + 1, x: t.vRef * t.vRef, y: t.hmExp })),
          xLabel: 'Velocity Squared, V_ref² (m²/s²)',
          yLabel: 'Minor Head Loss h_m (m)',
          formatX: (v) => v.toFixed(2),
          formatY: (v) => v.toFixed(4),
          trendline: true
        });

        drawScatterPlot('chart-k-re', 'tip-chart-3', 2, {
          points: trials.map((t, i) => ({ trial: i + 1, x: t.re, y: t.kExp })),
          xLabel: 'Reynolds Number Re (dimensionless)',
          yLabel: 'Minor Loss Coefficient K_exp',
          formatX: (v) => Math.round(v).toString(),
          formatY: (v) => v.toFixed(3),
          trendline: false,
          refLineY: kRef
        });
      }

      function renderStep4() {
        const tbody = document.getElementById('s4-obs-tbody');
        const tempDiv = document.createElement('div');
        tempDiv.innerHTML = buildObsTableHtml(true);
        tbody.innerHTML = tempDiv.querySelector('tbody').innerHTML;

        document.querySelectorAll('.btn-edit-trial').forEach((btn) => {
          btn.addEventListener('click', () => openEditModal(Number(btn.getAttribute('data-idx'))));
        });
        document.querySelectorAll('.btn-del-trial').forEach((btn) => {
          btn.addEventListener('click', () => deleteTrial(Number(btn.getAttribute('data-idx'))));
        });

        document.getElementById('s4-sample-calc').innerHTML = buildSampleCalcHtml();
        renderAllCharts();

        const valid = state.trials.length >= 3;
        document.getElementById('btn-step4-next').disabled = !valid;
        document.getElementById('s4-status-note').textContent = valid
          ? `${state.trials.length} valid trials verified. Ready for final report.`
          : 'At least 3 valid trials are required. Return to Step 3 to record more trials.';
        document.getElementById('btn-back-add-trial').disabled = state.trials.length >= 5;
      }

      function openEditModal(idx) {
        const t = state.trials[idx];
        if (!t) return;
        document.getElementById('edit-trial-index').value = String(idx);
        document.getElementById('edit-vol-liters').value = t.volumeL.toFixed(2);
        document.getElementById('edit-time-sec').value = t.timeS.toFixed(1);
        document.getElementById('edit-h1').value = t.h1.toFixed(3);
        document.getElementById('edit-h2').value = t.h2.toFixed(3);
        document.getElementById('edit-error-msg').style.display = 'none';
        document.getElementById('edit-modal').classList.add('open');
      }

      function closeEditModal() {
        document.getElementById('edit-modal').classList.remove('open');
      }

      function deleteTrial(idx) {
        if (state.trials.length <= 3) {
          showLockNotice('Minimum 3 trials are required for analysis. Add another trial or edit existing values instead.');
          return;
        }
        state.trials.splice(idx, 1);
        renderStep3Table();
        renderStep4();
      }

      /* ---------- STEP 5: RESULT, VIVA-VOCE & EXPORT ---------- */
      function computeSummaryAverages() {
        const n = state.trials.length;
        if (n === 0) return null;
        const avg = (fn) => state.trials.reduce((acc, t) => acc + fn(t), 0) / n;
        const avgQ = avg((t) => t.qM3s);
        const avgV = avg((t) => t.vRef);
        const avgRe = avg((t) => t.re);
        const avgHmExp = avg((t) => t.hmExp);
        const avgHmTheo = avg((t) => t.hmTheo);
        const avgKExp = avg((t) => t.kExp);
        const kRef = state.trials[0].kRef;
        const pctDev = kRef > 0 ? (Math.abs(avgKExp - kRef) / kRef) * 100 : 0;
        return {
          fittingName: FITTINGS[state.trials[0].fittingId].name,
          n,
          avgQ,
          avgV,
          avgRe,
          avgHmExp,
          avgHmTheo,
          avgKExp,
          kRef,
          pctDev
        };
      }

      function renderVivaQuiz() {
        const mount = document.getElementById('viva-quiz-container');
        mount.innerHTML = '';
        let score = 0;

        VIVA_QUESTIONS.forEach((item, qIdx) => {
          const chosen = state.vivaAnswers[qIdx];
          const isAnswered = chosen !== null;
          const isCorrect = isAnswered && chosen === item.correct;
          if (isCorrect) score++;

          const qBox = document.createElement('div');
          qBox.className = 'quiz-question';
          const optsHtml = item.options.map((opt, oIdx) => {
            let cls = 'quiz-opt-btn';
            if (isAnswered) {
              if (oIdx === item.correct) cls += ' selected-correct';
              else if (oIdx === chosen) cls += ' selected-wrong';
            }
            return `<button type="button" class="${cls}" data-q="${qIdx}" data-o="${oIdx}">${opt}</button>`;
          }).join('');

          const fbClass = isAnswered ? (isCorrect ? 'alert-success visible' : 'alert-danger visible') : '';
          const fbText = isAnswered
            ? `${isCorrect ? '✓ Correct:' : '✖ Incorrect:'} ${item.explanation}`
            : '';

          qBox.innerHTML = `
            <p class="quiz-q-title">${item.q}</p>
            <div class="quiz-options">${optsHtml}</div>
            <div class="quiz-feedback alert-box ${fbClass}">${fbText}</div>
          `;
          mount.appendChild(qBox);
        });

        document.getElementById('viva-score-label').textContent = `Score: ${score} / ${VIVA_QUESTIONS.length}`;

        mount.querySelectorAll('.quiz-opt-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const q = Number(btn.getAttribute('data-q'));
            const o = Number(btn.getAttribute('data-o'));
            state.vivaAnswers[q] = o;
            renderVivaQuiz();
            updateReportVivaSummary();
          });
        });
      }

      function updateReportVivaSummary() {
        const answeredCount = state.vivaAnswers.filter((a) => a !== null).length;
        const score = VIVA_QUESTIONS.reduce((acc, q, i) => acc + (state.vivaAnswers[i] === q.correct ? 1 : 0), 0);
        const list = VIVA_QUESTIONS.map((q, i) => {
          const ans = state.vivaAnswers[i];
          const status = ans === null ? 'Not answered' : (ans === q.correct ? 'Correct' : 'Incorrect');
          return `<li><strong>${q.q}</strong> — Answer: ${q.options[q.correct]} (${status})</li>`;
        }).join('');
        document.getElementById('rep-viva-summary').innerHTML = `
          <p style="margin:0 0 6px 0;"><strong>Quiz Score:</strong> ${score} / ${VIVA_QUESTIONS.length} (${answeredCount} answered)</p>
          <ul style="margin:0;padding-left:18px;">${list}</ul>
        `;
      }

      function renderStep5() {
        const sum = computeSummaryAverages();
        if (!sum) return;

        const kpiMount = document.getElementById('s5-kpi-grid');
        kpiMount.innerHTML = `
          <div class="kpi-box"><div class="kpi-label">Selected Fitting</div><div class="kpi-val" style="font-size:15px;">${sum.fittingName}</div></div>
          <div class="kpi-box"><div class="kpi-label">Valid Trials</div><div class="kpi-val tabular">${sum.n}</div></div>
          <div class="kpi-box"><div class="kpi-label">Average Discharge (Q)</div><div class="kpi-val tabular">${sum.avgQ.toFixed(6)} m³/s</div></div>
          <div class="kpi-box"><div class="kpi-label">Average Velocity (V_ref)</div><div class="kpi-val tabular">${sum.avgV.toFixed(3)} m/s</div></div>
          <div class="kpi-box"><div class="kpi-label">Average Reynolds No.</div><div class="kpi-val tabular">${Math.round(sum.avgRe).toLocaleString()}</div></div>
          <div class="kpi-box"><div class="kpi-label">Avg Exp. Head Loss (h_m)</div><div class="kpi-val tabular">${sum.avgHmExp.toFixed(4)} m</div></div>
          <div class="kpi-box"><div class="kpi-label">Avg Loss Coefficient (K_exp)</div><div class="kpi-val tabular">${sum.avgKExp.toFixed(3)}</div></div>
          <div class="kpi-box"><div class="kpi-label">Theoretical K_ref / % Dev</div><div class="kpi-val tabular">${sum.kRef.toFixed(3)} · ${sum.pctDev.toFixed(2)}%</div></div>
        `;

        // Populate Formal Report
        const sName = document.getElementById('student-name').value.trim() || 'Student';
        const sReg = document.getElementById('register-number').value.trim() || 'N/A';
        const sDept = document.getElementById('student-dept').value.trim() || 'Civil Engineering';
        const sDate = document.getElementById('experiment-date').value || new Date().toISOString().slice(0, 10);

        document.getElementById('rep-student-meta').textContent =
          `Student: ${sName} · Reg No: ${sReg} · Department: ${sDept} · Date: ${sDate} · Fitting: ${sum.fittingName} · Diameter: ${state.config.diameterMm} mm · Water Temp: ${Number(state.config.tempC).toFixed(1)} °C`;

        document.getElementById('rep-table-mount').innerHTML = buildObsTableHtml(false);
        document.getElementById('rep-sample-calc').innerHTML = buildSampleCalcHtml();

        // Snapshot graphs from canvases (redraw first if needed)
        const graphIds = ['chart-q-sqrthm', 'chart-hm-v2', 'chart-k-re'];
        const graphTitles = ['Q vs √h_m', 'h_m vs V²', 'K vs Re'];
        const repGraphs = document.getElementById('rep-graphs-mount');
        repGraphs.innerHTML = '';
        graphIds.forEach((gid, idx) => {
          const cvs = document.getElementById(gid);
          const dataUrl = cvs.toDataURL('image/png');
          const fig = document.createElement('div');
          fig.innerHTML = `<img src="${dataUrl}" alt="${graphTitles[idx]}" /><div style="text-align:center;font-size:11.5px;margin-top:4px;font-weight:600;">${graphTitles[idx]}</div>`;
          repGraphs.appendChild(fig);
        });

        document.getElementById('rep-result-summary').textContent =
          `Fitting: ${sum.fittingName} | Trials: ${sum.n} | Avg Q = ${sum.avgQ.toFixed(6)} m³/s | Avg V = ${sum.avgV.toFixed(3)} m/s | Avg Re = ${Math.round(sum.avgRe).toLocaleString()} | Avg h_m (Exp) = ${sum.avgHmExp.toFixed(4)} m (Theo = ${sum.avgHmTheo.toFixed(4)} m) | Avg K_exp = ${sum.avgKExp.toFixed(3)} (Reference K_ref = ${sum.kRef.toFixed(3)}, Deviation = ${sum.pctDev.toFixed(2)}%).`;

        renderVivaQuiz();
        updateReportVivaSummary();
      }

      /* ---------- FILE EXPORT FUNCTIONS ---------- */
      function triggerFileDownload(filename, content, mime) {
        const blob = new Blob([content], { type: mime });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      }

      function exportCsv() {
        const sName = document.getElementById('student-name').value.trim() || 'Student';
        const sReg = document.getElementById('register-number').value.trim() || 'N/A';
        const sDept = document.getElementById('student-dept').value.trim() || 'Civil Engineering';
        const sDate = document.getElementById('experiment-date').value || '';
        const sum = computeSummaryAverages();
        if (!sum) return;

        const lines = [
          `"CIVIL AND HYDRAULICS ENGINEERING VIRTUAL LABORATORY"`,
          `"Experiment: DETERMINATION OF MINOR LOSSES IN PIPES"`,
          `"Student Name","${sName}","Register Number","${sReg}","Department","${sDept}","Date","${sDate}"`,
          `"Fitting","${sum.fittingName}","Nominal Diameter (mm)",${state.config.diameterMm},"Material","${MATERIALS[state.config.material].name}","Water Temp (C)",${state.config.tempC}`,
          '',
          'Trial,Fitting,D1_mm,D2_mm,Volume_L,Volume_m3,Time_s,Discharge_m3s,V1_ms,V2_ms,V_ref_ms,Reynolds_No,Flow_Regime,h1_m,h2_m,hm_Exp_m,hm_Theo_m,K_exp,K_ref,Pct_Deviation'
        ];

        state.trials.forEach((t, idx) => {
          lines.push([
            idx + 1,
            `"${FITTINGS[t.fittingId].name}"`,
            t.d1Mm.toFixed(1),
            t.d2Mm.toFixed(1),
            t.volumeL.toFixed(2),
            t.volM3.toFixed(6),
            t.timeS.toFixed(1),
            t.qM3s.toFixed(6),
            t.v1.toFixed(4),
            t.v2.toFixed(4),
            t.vRef.toFixed(4),
            Math.round(t.re),
            t.regime,
            t.h1.toFixed(4),
            t.h2.toFixed(4),
            t.hmExp.toFixed(5),
            t.hmTheo.toFixed(5),
            t.kExp.toFixed(4),
            t.kRef.toFixed(4),
            t.pctDev.toFixed(2)
          ].join(','));
        });

        lines.push('');
        lines.push(`"AVERAGE",,,,,,,${sum.avgQ.toFixed(6)},,,${sum.avgV.toFixed(4)},${Math.round(sum.avgRe)},,,,${sum.avgHmExp.toFixed(5)},${sum.avgHmTheo.toFixed(5)},${sum.avgKExp.toFixed(4)},${sum.kRef.toFixed(4)},${sum.pctDev.toFixed(2)}`);

        triggerFileDownload('minor_losses_in_pipes_report.csv', lines.join('\n'), 'text/csv;charset=utf-8;');
      }

      function exportObservationsText() {
        const sName = document.getElementById('student-name').value.trim() || 'Student';
        const sReg = document.getElementById('register-number').value.trim() || 'N/A';
        const sum = computeSummaryAverages();
        if (!sum) return;

        const out = [
          'CIVIL AND HYDRAULICS ENGINEERING VIRTUAL LABORATORY',
          'EXPERIMENT: DETERMINATION OF MINOR LOSSES IN PIPES',
          `Student: ${sName} (${sReg})`,
          `Fitting: ${sum.fittingName} | Diameter: ${state.config.diameterMm} mm | Material: ${MATERIALS[state.config.material].name}`,
          '------------------------------------------------------------------------',
          'Trial | Vol(L) | Time(s) | Q(m3/s)  | V_ref(m/s) | Re      | h1(m) | h2(m) | hm(m)  | K_exp | %Dev',
          ...state.trials.map((t, i) =>
            `  ${i + 1}   | ${t.volumeL.toFixed(2).padStart(6)} | ${t.timeS.toFixed(1).padStart(7)} | ${t.qM3s.toFixed(6)} | ${t.vRef.toFixed(3).padStart(10)} | ${String(Math.round(t.re)).padStart(7)} | ${t.h1.toFixed(3)} | ${t.h2.toFixed(3)} | ${t.hmExp.toFixed(4)} | ${t.kExp.toFixed(3)} | ${t.pctDev.toFixed(2)}%`
          ),
          '------------------------------------------------------------------------',
          `FINAL RESULT: Avg K_exp = ${sum.avgKExp.toFixed(3)} (Reference K_ref = ${sum.kRef.toFixed(3)}, Avg Deviation = ${sum.pctDev.toFixed(2)}%)`
        ].join('\n');

        triggerFileDownload('minor_losses_observations.txt', out, 'text/plain;charset=utf-8;');
      }

      /* ---------- EVENT BINDINGS ---------- */
      function bindEvents() {
        // Default today's date
        const dateInput = document.getElementById('experiment-date');
        if (!dateInput.value) {
          dateInput.value = new Date().toISOString().slice(0, 10);
        }

        document.getElementById('dismiss-lock-notice').addEventListener('click', hideLockNotice);

        // Sidebar step buttons
        document.querySelectorAll('.step-nav-btn').forEach((btn) => {
          btn.addEventListener('click', () => navigateToStep(Number(btn.getAttribute('data-step'))));
        });

        // Step 1 SVG clicks & keyboard
        document.querySelectorAll('#s1-svg .svg-component').forEach((el) => {
          const cid = el.getAttribute('data-comp');
          el.addEventListener('click', () => selectApparatusComponent(cid));
          el.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
              e.preventDefault();
              selectApparatusComponent(cid);
            }
          });
        });

        // Step 1 fitting preview
        document.querySelectorAll('#s1-fitting-preview-group .seg-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            document.querySelectorAll('#s1-fitting-preview-group .seg-btn').forEach((b) => b.classList.remove('active'));
            btn.classList.add('active');
            state.previewFitting = btn.getAttribute('data-preview-fitting');
            renderStep1Fitting();
          });
        });

        document.getElementById('btn-step1-next').addEventListener('click', () => navigateToStep(2));

        // Step 2 Configuration & Calibration
        document.getElementById('cfg-fitting').addEventListener('change', (e) => {
          state.config.fitting = e.target.value;
          renderStep2();
        });

        document.getElementById('cfg-diameter-mm').addEventListener('input', (e) => {
          state.config.diameterMm = parseFloat(e.target.value);
          renderStep2();
        });

        document.querySelectorAll('#diameter-presets .seg-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const d = Number(btn.getAttribute('data-dia'));
            state.config.diameterMm = d;
            document.getElementById('cfg-diameter-mm').value = String(d);
            renderStep2();
          });
        });

        document.getElementById('cfg-material').addEventListener('change', (e) => {
          state.config.material = e.target.value;
          renderStep2();
        });

        const tempSlider = document.getElementById('cfg-temp-slider');
        const tempInput = document.getElementById('cfg-temp');
        tempSlider.addEventListener('input', (e) => {
          state.config.tempC = parseFloat(e.target.value);
          tempInput.value = e.target.value;
          renderStep2();
        });
        tempInput.addEventListener('input', (e) => {
          const val = parseFloat(e.target.value);
          state.config.tempC = val;
          if (!Number.isNaN(val)) tempSlider.value = String(Math.max(0, Math.min(60, val)));
          renderStep2();
        });

        document.getElementById('cal-manometer-offset').addEventListener('input', (e) => {
          state.config.manometerOffsetMm = parseFloat(e.target.value);
          renderStep2();
        });
        document.getElementById('btn-zero-manometer').addEventListener('click', () => {
          state.config.manometerOffsetMm = 0;
          document.getElementById('cal-manometer-offset').value = '0.0';
          renderStep2();
        });

        document.getElementById('cal-tank-initial').addEventListener('input', (e) => {
          state.config.tankInitialLiters = parseFloat(e.target.value);
          renderStep2();
        });
        document.getElementById('btn-zero-tank').addEventListener('click', () => {
          state.config.tankInitialLiters = 0;
          document.getElementById('cal-tank-initial').value = '0.0';
          renderStep2();
        });

        document.getElementById('btn-valve-init-closed').addEventListener('click', () => {
          state.config.valveInitiallyClosed = true;
          renderStep2();
        });
        document.getElementById('btn-valve-init-open').addEventListener('click', () => {
          state.config.valveInitiallyClosed = false;
          renderStep2();
        });

        document.getElementById('btn-verify-pump').addEventListener('click', () => {
          state.config.pumpVerified = !state.config.pumpVerified;
          renderStep2();
        });

        document.getElementById('btn-reset-setup').addEventListener('click', () => {
          state.config = {
            fitting: 'enlargement',
            diameterMm: 25,
            material: 'gi',
            tempC: 20,
            manometerOffsetMm: 3.5,
            tankInitialLiters: 1.5,
            valveInitiallyClosed: false,
            pumpVerified: false
          };
          document.getElementById('cfg-fitting').value = 'enlargement';
          document.getElementById('cfg-diameter-mm').value = '25';
          document.getElementById('cfg-material').value = 'gi';
          document.getElementById('cfg-temp').value = '20';
          document.getElementById('cfg-temp-slider').value = '20';
          document.getElementById('cal-manometer-offset').value = '3.5';
          document.getElementById('cal-tank-initial').value = '1.5';
          state.maxUnlockedStep = Math.min(state.maxUnlockedStep, 2);
          renderStep2();
        });

        document.getElementById('btn-step2-back').addEventListener('click', () => navigateToStep(1));
        document.getElementById('btn-start-flow').addEventListener('click', () => {
          state.sim.pumpOn = false;
          state.sim.valvePct = 0;
          state.sim.watchRunning = false;
          state.sim.watchElapsed = 0;
          state.sim.tankLiters = 0;
          state.sim.overflowed = false;
          navigateToStep(3);
        });

        // Step 3 Simulation Controls
        document.getElementById('btn-start-pump').addEventListener('click', () => {
          state.sim.pumpOn = true;
          state.sim.stabilizingUntil = performance.now() + 1400;
          renderSimVisuals();
        });

        document.getElementById('btn-stop-pump').addEventListener('click', () => {
          state.sim.pumpOn = false;
          state.sim.watchRunning = false;
          renderSimVisuals();
        });

        const setValvePct = (pct) => {
          const clamped = Math.max(0, Math.min(100, pct));
          if (clamped !== state.sim.valvePct) {
            state.sim.valvePct = clamped;
            if (state.sim.pumpOn && clamped > 0) {
              state.sim.stabilizingUntil = performance.now() + 1500;
            }
            if (state.sim.watchRunning) {
              // Adjusting flow mid-collection resets collection to preserve steady Q accuracy
              state.sim.watchRunning = false;
              state.sim.watchElapsed = 0;
              state.sim.tankLiters = 0;
              state.sim.overflowed = false;
            }
          }
          renderSimVisuals();
        };

        document.getElementById('flow-valve-slider').addEventListener('input', (e) => {
          setValvePct(parseInt(e.target.value, 10));
        });
        document.getElementById('btn-open-valve').addEventListener('click', () => {
          setValvePct(state.sim.valvePct + 15);
        });
        document.getElementById('btn-close-valve').addEventListener('click', () => {
          setValvePct(0);
        });

        document.getElementById('btn-start-watch').addEventListener('click', () => {
          state.sim.watchElapsed = 0;
          state.sim.tankLiters = 0;
          state.sim.overflowed = false;
          state.sim.watchRunning = true;
          state.sim.lastTickMs = performance.now();
          renderSimVisuals();
        });

        document.getElementById('btn-stop-watch').addEventListener('click', () => {
          state.sim.watchRunning = false;
          renderSimVisuals();
        });

        document.getElementById('btn-reset-trial').addEventListener('click', () => {
          state.sim.watchRunning = false;
          state.sim.watchElapsed = 0;
          state.sim.tankLiters = 0;
          state.sim.overflowed = false;
          renderSimVisuals();
        });

        document.getElementById('btn-record-trial').addEventListener('click', () => {
          if (state.trials.length >= 5) {
            showLockNotice('Maximum 5 trials reached.');
            return;
          }
          const dup = state.trials.some((t) =>
            t.fittingId === state.config.fitting &&
            t.diameterMm === state.config.diameterMm &&
            Math.abs(t.valvePct - state.sim.valvePct) < 1
          );
          if (dup) {
            showLockNotice('Duplicate trial detected: Adjust the flow control valve to a new discharge setting before recording.');
            return;
          }
          const inst = computeSimInstant(state.sim.valvePct, state.config);
          const computed = calculateTrialMetrics({
            fittingId: state.config.fitting,
            diameterMm: state.config.diameterMm,
            materialId: state.config.material,
            tempC: state.config.tempC,
            valvePct: state.sim.valvePct,
            volumeL: Number(state.sim.tankLiters.toFixed(2)),
            timeS: Number(state.sim.watchElapsed.toFixed(1)),
            h1: Number(inst.h1.toFixed(3)),
            h2: Number(inst.h2.toFixed(3))
          });

          state.trials.push(computed);
          state.sim.watchElapsed = 0;
          state.sim.tankLiters = 0;
          state.sim.overflowed = false;
          hideLockNotice();
          renderStep3Table();
          renderSimVisuals();
        });

        document.getElementById('btn-step3-next').addEventListener('click', () => navigateToStep(4));

        // Step 4 Controls
        document.getElementById('btn-recalculate').addEventListener('click', () => {
          state.trials = state.trials.map((t) => calculateTrialMetrics(t));
          renderStep3Table();
          renderStep4();
        });

        document.getElementById('btn-back-add-trial').addEventListener('click', () => navigateToStep(3));

        document.getElementById('btn-reset-observations').addEventListener('click', () => {
          state.trials = [];
          state.maxUnlockedStep = 3;
          renderStep3Table();
          navigateToStep(3);
        });

        document.getElementById('btn-step4-next').addEventListener('click', () => {
          if (state.trials.length < 3) {
            showLockNotice('Minimum 3 valid trials required.');
            return;
          }
          state.step4Visited = true;
          state.maxUnlockedStep = 5;
          navigateToStep(5);
        });

        // Edit Modal Events
        document.getElementById('btn-close-edit').addEventListener('click', closeEditModal);
        document.getElementById('btn-cancel-edit').addEventListener('click', closeEditModal);
        document.getElementById('edit-trial-form').addEventListener('submit', (e) => {
          e.preventDefault();
          const idx = Number(document.getElementById('edit-trial-index').value);
          const vol = parseFloat(document.getElementById('edit-vol-liters').value);
          const time = parseFloat(document.getElementById('edit-time-sec').value);
          const h1 = parseFloat(document.getElementById('edit-h1').value);
          const h2 = parseFloat(document.getElementById('edit-h2').value);
          const errBox = document.getElementById('edit-error-msg');

          if (Number.isNaN(vol) || vol <= 0 || vol > TANK_MAX_LITERS) {
            errBox.style.display = 'flex';
            errBox.textContent = 'Collected volume must be between 0.1 L and 50.0 L.';
            return;
          }
          if (Number.isNaN(time) || time < 4) {
            errBox.style.display = 'flex';
            errBox.textContent = 'Collection time must be at least 4.0 seconds (no division by zero).';
            return;
          }
          if (Number.isNaN(h1) || h1 <= 0 || Number.isNaN(h2) || h2 <= 0) {
            errBox.style.display = 'flex';
            errBox.textContent = 'Pressure heads h₁ and h₂ must be positive.';
            return;
          }

          const updatedRaw = { ...state.trials[idx], volumeL: vol, timeS: time, h1, h2 };
          const checkCalc = calculateTrialMetrics(updatedRaw);
          if ((checkCalc.h1 + (checkCalc.v1 * checkCalc.v1) / (2 * G)) - (checkCalc.h2 + (checkCalc.v2 * checkCalc.v2) / (2 * G)) <= 0) {
            errBox.style.display = 'flex';
            errBox.textContent = 'Physical violation: Total downstream head cannot exceed upstream total head (negative minor loss).';
            return;
          }

          state.trials[idx] = checkCalc;
          closeEditModal();
          renderStep3Table();
          renderStep4();
        });

        // Step 5 Actions
        document.getElementById('btn-download-csv').addEventListener('click', exportCsv);
        document.getElementById('btn-download-obs').addEventListener('click', exportObservationsText);
        document.getElementById('btn-print-report').addEventListener('click', () => {
          renderStep5();
          window.print();
        });

        document.getElementById('btn-retake-quiz').addEventListener('click', () => {
          state.vivaAnswers = [null, null, null, null];
          renderVivaQuiz();
          updateReportVivaSummary();
        });

        document.getElementById('btn-restart-exp').addEventListener('click', () => {
          state.currentStep = 1;
          state.maxUnlockedStep = 1;
          state.step4Visited = false;
          state.exploredComponents.clear();
          state.selectedComponent = null;
          state.trials = [];
          state.vivaAnswers = [null, null, null, null];
          state.sim = {
            pumpOn: false,
            valvePct: 0,
            stabilizingUntil: 0,
            watchRunning: false,
            watchElapsed: 0,
            tankLiters: 0,
            lastTickMs: 0,
            overflowed: false
          };
          document.getElementById('btn-reset-setup').click();
          document.getElementById('explored-counter').textContent = 'Components Explored: 0 / 11';
          document.getElementById('btn-step1-next').disabled = true;
          document.getElementById('s1-unlock-hint').textContent = 'Explore all 11 apparatus components above to unlock Step 2.';
          document.getElementById('s1-unlock-hint').style.color = 'var(--text-muted)';
          document.querySelectorAll('#s1-svg .svg-component').forEach((el) => el.classList.remove('selected'));
          renderStep1Chips();
          renderStep3Table();
          navigateToStep(1);
        });

        // Re-render charts on window resize if in Step 4
        window.addEventListener('resize', () => {
          if (state.currentStep === 4) renderAllCharts();
        });
      }

      /* ---------- INITIALIZE ---------- */
      bindEvents();
      renderStep1Fitting();
      renderStep1Chips();
      renderStep2();
      updateNavUI();
      requestAnimationFrame(simAnimationLoop);
    })();
  </script>
</body>
</html>
