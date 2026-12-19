[Uploading index.html…]()
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>外贸与日常英语精修工作台 — Personal English Studio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:ital,wght@0,400..700;1,400..600&family=IBM+Plex+Mono:wght@400;500;600&family=Noto+Sans+SC:wght@400;500;600;700&family=Outfit:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <style>
    :root {
      color-scheme: light;
      --background: #f5f6f5;
      --surface-container-low: #ffffff;
      --surface-container: #e3ebe2;
      --surface-container-high: #dbe2dd;
      --on-surface: #23272a;
      --on-surface-variant: #5c6468;
      --outline: #c9d0cc;
      --outline-variant: #dde2df;
      --primary: #3c5a6e;
      --on-primary: #ffffff;
      --primary-container: #e2e9ee;
      --on-primary-container: #2a4152;
      --secondary: #4f6b53;
      --tertiary: #5f7c63;
      --error: #a63d32;
      --error-container: #fae8e6;
      --on-error: #ffffff;
      --positive: #3d6b47;
      --positive-container: #e4f0e6;
      --warning: #945637;
      --warning-container: #f4ebe6;
      --highlight-bg: #fff4cc;
      --highlight-text: #4a3a00;
      --focus: #3c5a6e;

      --data-1: #3c5a6e;
      --data-2: #5f7c63;
      --data-3: #a8694a;
      --data-4: #8a7a68;

      --font-headline: 'Noto Sans SC', 'Outfit', sans-serif;
      --font-body: 'Noto Sans SC', 'Hanken Grotesk', sans-serif;
      --font-label: 'Noto Sans SC', 'Outfit', sans-serif;
      --font-mono: 'IBM Plex Mono', monospace;

      --display-size: clamp(1.5rem, 1.25rem + 1vw, 2rem);
      --headline-size: clamp(1.18rem, 1.05rem + 0.45vw, 1.45rem);
      --subhead-size: clamp(1rem, 0.96rem + 0.2vw, 1.12rem);
      --body-size: clamp(0.9375rem, 0.9rem + 0.12vw, 0.98rem);
      --label-size: 0.78rem;

      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.4rem;
      --space-xl: 2rem;

      --rounded: 0.375rem;
      --rounded-lg: 0.5rem;
      --rounded-full: 9999px;

      --hairline: 1px solid var(--outline-variant);
      --hairline-control: 1px solid var(--outline);

      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --dur-micro: 120ms;
      --dur-short: 220ms;
      --dur-long: 400ms;
    }

    [data-theme="dark"] {
      color-scheme: dark;
      --background: #1a1e21;
      --surface-container-low: #23282c;
      --surface-container: #2a332f;
      --surface-container-high: #30373c;
      --on-surface: #e6e9e7;
      --on-surface-variant: #a9b2b6;
      --outline: #485258;
      --outline-variant: #343b40;
      --primary: #9db8cc;
      --on-primary: #1a1e21;
      --primary-container: #2b3b47;
      --on-primary-container: #d8e6f0;
      --secondary: #a6c2aa;
      --tertiary: #84a589;
      --error: #e07b70;
      --error-container: #422522;
      --on-error: #1a1e21;
      --positive: #88bf93;
      --positive-container: #223827;
      --warning: #d89b7c;
      --warning-container: #3d2c23;
      --highlight-bg: #453a14;
      --highlight-text: #f5df8d;
      --focus: #9db8cc;
    }

    *, *::before, *::after { box-sizing: border-box; }
    html, body {
      overflow-x: clip;
      margin: 0;
      padding: 0;
      background-color: var(--background);
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }
    button, input, select, textarea { font-family: inherit; font-size: inherit; color: inherit; }
    :focus-visible { outline: 2px solid var(--focus); outline-offset: 2px; }

    .app-shell {
      max-width: 1260px;
      margin: 0 auto;
      padding: var(--space-md) var(--space-lg) 3.5rem;
      display: grid;
      gap: var(--space-lg);
    }
    .app-shell * { min-width: 0; }

    .topbar {
      background: var(--surface-container-low);
      border: var(--hairline);
      border-radius: var(--rounded-lg);
      padding: var(--space-md) var(--space-lg);
      display: grid;
      gap: var(--space-md);
    }
    .topbar-main {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-md);
    }
    .brand-title {
      margin: 0;
      font-family: var(--font-headline);
      font-size: var(--display-size);
      font-weight: 400;
      letter-spacing: -0.02em;
      line-height: 1.18;
    }
    .brand-title strong { font-weight: 700; }
    .brand-sub {
      margin: 4px 0 0;
      font-size: var(--label-size);
      color: var(--secondary);
      font-weight: 500;
    }

    .topbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: var(--space-xs);
    }

    .global-search-wrap {
      position: relative;
      flex: 1 1 240px;
      max-width: 340px;
    }
    .search-input-box {
      position: relative;
      display: flex;
      align-items: center;
    }
    .search-input-box input {
      width: 100%;
      min-height: 40px;
      padding: 0 var(--space-md) 0 2.3rem;
      background: var(--background);
      border: var(--hairline-control);
      border-radius: var(--rounded);
      font-size: 0.9rem;
    }
    .search-icon {
      position: absolute;
      left: 0.7rem;
      color: var(--on-surface-variant);
      pointer-events: none;
      width: 16px;
      height: 16px;
    }
    .search-results-popover {
      position: absolute;
      top: calc(100% + 4px);
      left: 0;
      right: 0;
      z-index: 60;
      background: var(--surface-container-low);
      border: var(--hairline-control);
      border-radius: var(--rounded-lg);
      max-height: 360px;
      overflow-y: auto;
      padding: var(--space-xs);
      display: none;
      box-shadow: 0 8px 24px rgba(0,0,0,0.08);
    }
    .search-results-popover.open { display: block; }
    .search-hit {
      width: 100%;
      text-align: left;
      background: transparent;
      border: 0;
      border-radius: var(--rounded);
      padding: var(--space-sm) var(--space-md);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      gap: 2px;
    }
    .search-hit:hover { background: var(--surface-container-high); }
    .search-hit-top { display: flex; justify-content: space-between; align-items: center; gap: var(--space-sm); font-weight: 600; font-size: 0.9rem; }
    .search-hit-meta { font-size: 0.78rem; color: var(--on-surface-variant); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

    .nav-bar {
      display: flex;
      flex-wrap: nowrap;
      overflow-x: auto;
      gap: 4px;
      border-top: var(--hairline);
      padding-top: var(--space-sm);
      scrollbar-width: thin;
    }
    .nav-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      white-space: nowrap;
      flex-shrink: 0;
      min-height: 40px;
      padding: 0 0.85rem;
      background: transparent;
      border: 0;
      border-bottom: 2px solid transparent;
      border-radius: var(--rounded) var(--rounded) 0 0;
      font-family: var(--font-label);
      font-size: 0.88rem;
      font-weight: 500;
      color: var(--on-surface-variant);
      cursor: pointer;
      transition: color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .nav-btn:hover { background: var(--surface-container-high); color: var(--on-surface); }
    .nav-btn.active { color: var(--primary); border-bottom-color: var(--primary); font-weight: 600; }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      min-height: 40px;
      padding: 0 0.9rem;
      border-radius: var(--rounded);
      border: var(--hairline-control);
      background: var(--surface-container-low);
      color: var(--on-surface);
      font-family: var(--font-label);
      font-size: 0.86rem;
      font-weight: 500;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out);
      white-space: nowrap;
    }
    .btn:hover:not(:disabled) { background: var(--surface-container-high); }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-primary { background: var(--primary); color: var(--on-primary); border-color: var(--primary); }
    .btn-primary:hover:not(:disabled) { background: color-mix(in srgb, var(--primary) 86%, var(--on-surface)); }
    .btn-positive { background: var(--positive-container); color: var(--positive); border-color: var(--positive); }
    .btn-warning { background: var(--warning-container); color: var(--warning); border-color: var(--warning); }
    .btn-danger { border-color: var(--error); color: var(--error); }
    .btn-danger.armed { background: var(--error); color: var(--on-error); }
    .btn-sm { min-height: 34px; padding: 0 0.65rem; font-size: 0.82rem; }
    .btn-row { display: flex; flex-wrap: wrap; gap: var(--space-xs); align-items: center; }

    .tag {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 9px;
      border-radius: var(--rounded-full);
      background: var(--surface-container);
      color: var(--secondary);
      font-size: 0.75rem;
      font-weight: 500;
      white-space: nowrap;
    }
    .tag-primary { background: var(--primary-container); color: var(--on-primary-container); }
    .tag-positive { background: var(--positive-container); color: var(--positive); }
    .tag-warning { background: var(--warning-container); color: var(--warning); }
    .tag-error { background: var(--error-container); color: var(--error); }

    .segmented {
      display: inline-flex;
      flex-wrap: wrap;
      gap: 4px;
      padding: 3px;
      background: var(--background);
      border: var(--hairline);
      border-radius: var(--rounded);
    }
    .seg-btn {
      min-height: 34px;
      padding: 0 0.85rem;
      border: 0;
      border-radius: calc(var(--rounded) - 2px);
      background: transparent;
      color: var(--on-surface-variant);
      font-size: 0.85rem;
      font-weight: 500;
      cursor: pointer;
    }
    .seg-btn.active { background: var(--primary); color: var(--on-primary); }

    .pill-btn {
      min-height: 36px;
      padding: 0 0.85rem;
      border-radius: var(--rounded);
      border: var(--hairline-control);
      background: var(--surface-container-low);
      color: var(--on-surface);
      font-size: 0.85rem;
      font-weight: 500;
      cursor: pointer;
    }
    .pill-btn:hover { background: var(--surface-container-high); }
    .pill-btn.active { background: var(--primary); color: var(--on-primary); border-color: var(--primary); }

    .inline-toast {
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded);
      background: var(--primary-container);
      color: var(--on-primary-container);
      font-size: 0.88rem;
      font-weight: 500;
      display: none;
    }
    .inline-toast.show { display: block; }
    .inline-toast.error { background: var(--error-container); color: var(--error); }
    .inline-toast.success { background: var(--positive-container); color: var(--positive); }

    .module-view { display: none; }
    .module-view.active { display: grid; gap: var(--space-lg); animation: fadeSlide var(--dur-short) var(--ease-out); }
    @keyframes fadeSlide { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }

    .panel {
      background: var(--surface-container-low);
      border: var(--hairline);
      border-radius: var(--rounded-lg);
      padding: var(--space-lg);
    }
    .panel-sage {
      background: var(--surface-container);
      border: var(--hairline);
      border-radius: var(--rounded-lg);
      padding: var(--space-md) var(--space-lg);
    }
    .section-head {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-end;
      justify-content: space-between;
      gap: var(--space-md);
      margin-bottom: var(--space-md);
      border-bottom: var(--hairline);
      padding-bottom: var(--space-sm);
    }
    .section-title { margin: 0; font-family: var(--font-headline); font-size: var(--headline-size); font-weight: 400; letter-spacing: -0.015em; }
    .section-title strong { font-weight: 700; }
    .section-desc { margin: 4px 0 0; color: var(--on-surface-variant); font-size: 0.88rem; }
    .subhead { margin: 0; font-family: var(--font-headline); font-size: var(--subhead-size); font-weight: 600; }
    .label { font-size: var(--label-size); color: var(--on-surface-variant); font-weight: 500; }
    .mono { font-family: var(--font-mono); }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(200px, 100%), 1fr));
      gap: var(--space-md);
    }
    .kpi-card {
      background: var(--surface-container-low);
      border: var(--hairline);
      border-radius: var(--rounded-lg);
      padding: var(--space-md) var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .kpi-value { font-family: var(--font-mono); font-size: 1.7rem; font-weight: 600; letter-spacing: -0.02em; font-variant-numeric: tabular-nums; }
    .kpi-caption { font-size: 0.8rem; color: var(--secondary); font-weight: 500; }

    .split-2 { display: grid; grid-template-columns: minmax(0, 1.2fr) minmax(0, 0.8fr); gap: var(--space-lg); align-items: start; }
    .split-eq { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: var(--space-lg); align-items: start; }

    .progress-track { width: 100%; height: 9px; background: var(--surface-container-high); border-radius: var(--rounded-full); overflow: hidden; display: flex; }
    .progress-fill-mastered { height: 100%; background: var(--data-2); transition: width var(--dur-long) var(--ease-out); }
    .progress-fill-review { height: 100%; background: var(--data-3); transition: width var(--dur-long) var(--ease-out); }
    .progress-list { display: grid; gap: var(--space-md); }
    .progress-item { display: grid; gap: 5px; }
    .progress-head { display: flex; justify-content: space-between; align-items: center; font-size: 0.88rem; gap: var(--space-sm); }

    .ratio-bar { display: flex; height: 28px; border-radius: var(--rounded); overflow: hidden; border: var(--hairline); margin: var(--space-sm) 0 var(--space-md); }
    .ratio-seg { display: flex; align-items: center; justify-content: center; color: #fff; font-size: 0.8rem; font-weight: 500; white-space: nowrap; overflow: hidden; padding: 0 6px; }
    .ratio-seg.d { background: var(--data-1); width: 50%; }
    .ratio-seg.t { background: var(--data-2); width: 30%; }
    .ratio-seg.l { background: var(--data-3); width: 20%; }

    .checklist { display: grid; gap: var(--space-sm); }
    .check-row { display: flex; align-items: flex-start; gap: var(--space-sm); padding: var(--space-sm) var(--space-md); border: var(--hairline); border-radius: var(--rounded); cursor: pointer; background: var(--background); }
    .check-row:hover { background: var(--surface-container-high); }
    .check-row.done { background: var(--positive-container); border-color: var(--secondary); }
    .check-row input[type="checkbox"] { width: 18px; height: 18px; margin-top: 3px; accent-color: var(--primary); flex-shrink: 0; }
    .check-title { font-weight: 600; font-size: 0.92rem; display: block; }
    .check-sub { font-size: 0.81rem; color: var(--on-surface-variant); display: block; }

    .filter-bar { display: flex; flex-wrap: wrap; gap: var(--space-sm); align-items: end; }
    .field-group { display: grid; gap: 4px; flex: 1 1 160px; }
    .field-group label { font-size: 0.78rem; color: var(--on-surface-variant); font-weight: 500; }
    .field-control {
      min-height: 40px;
      padding: 0 0.75rem;
      background: var(--background);
      border: var(--hairline-control);
      border-radius: var(--rounded);
      width: 100%;
    }
    textarea.field-control { padding: 0.65rem 0.75rem; min-height: 120px; resize: vertical; font-family: var(--font-mono); font-size: 0.84rem; line-height: 1.5; }

    .flashcard-stage { perspective: 1200px; }
    .fc-card {
      position: relative;
      width: 100%;
      min-height: 360px;
      cursor: pointer;
      transform-style: preserve-3d;
      transition: transform var(--dur-long) var(--ease-out);
      border-radius: var(--rounded-lg);
    }
    .fc-card.flipped { transform: rotateY(180deg); }
    .fc-face {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      background: var(--surface-container-low);
      border: var(--hairline-control);
      border-radius: var(--rounded-lg);
      padding: var(--space-lg);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    .fc-face-back { transform: rotateY(180deg); }
    .fc-word { font-family: 'Outfit', 'Noto Sans SC', sans-serif; font-size: clamp(1.7rem, 1.35rem + 1.3vw, 2.35rem); font-weight: 600; margin: 0; letter-spacing: -0.02em; word-break: break-word; }
    .fc-ipa { font-family: var(--font-mono); font-size: 0.98rem; color: var(--primary); margin: 4px 0 0; }
    .fc-meaning { font-size: 1.25rem; font-weight: 700; margin: 4px 0 0; }
    .fc-ex-box { background: var(--background); border: var(--hairline); border-radius: var(--rounded); padding: var(--space-sm) var(--space-md); margin-top: var(--space-sm); }
    .fc-footer { display: flex; justify-content: space-between; align-items: center; font-size: 0.78rem; color: var(--on-surface-variant); border-top: var(--hairline); padding-top: var(--space-sm); }

    .deck-index-list { max-height: 280px; overflow-y: auto; border: var(--hairline); border-radius: var(--rounded); background: var(--background); margin-top: var(--space-sm); }
    .deck-index-btn {
      width: 100%;
      text-align: left;
      padding: 0.45rem 0.75rem;
      min-height: 38px;
      border: 0;
      border-bottom: var(--hairline);
      background: transparent;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-sm);
      cursor: pointer;
      font-size: 0.84rem;
    }
    .deck-index-btn:last-child { border-bottom: 0; }
    .deck-index-btn:hover { background: var(--surface-container-high); }
    .deck-index-btn.current { background: var(--primary-container); color: var(--on-primary-container); font-weight: 600; }

    .spelling-stage { display: grid; gap: var(--space-md); max-width: 820px; margin: 0 auto; width: 100%; }
    .spelling-prompt { background: var(--background); border: var(--hairline); border-radius: var(--rounded-lg); padding: var(--space-xl) var(--space-lg); text-align: center; display: grid; gap: var(--space-md); }
    .spelling-zh { font-size: clamp(1.3rem, 1.1rem + 0.7vw, 1.75rem); font-weight: 700; margin: 0; }
    .spelling-input {
      width: 100%;
      max-width: 500px;
      margin: 0 auto;
      min-height: 60px;
      padding: 0.4rem 1rem;
      font-family: 'Hanken Grotesk', 'Outfit', sans-serif;
      font-size: clamp(1.4rem, 1.2rem + 0.8vw, 1.95rem);
      font-weight: 600;
      text-align: center;
      background: var(--surface-container-low);
      border: 2px solid var(--outline);
      border-radius: var(--rounded-lg);
    }
    .spelling-input.is-correct { border-color: var(--positive); background: var(--positive-container); }
    .spelling-input.is-wrong { border-color: var(--error); background: var(--error-container); }
    .diff-result { padding: var(--space-md); border-radius: var(--rounded-lg); border: var(--hairline); text-align: center; display: grid; gap: 6px; }
    .diff-result.correct { background: var(--positive-container); border-color: var(--positive); }
    .diff-result.wrong { background: var(--error-container); border-color: var(--error); }
    .diff-chars { display: flex; flex-wrap: wrap; justify-content: center; gap: 3px; font-family: var(--font-mono); font-size: 1.35rem; font-weight: 600; }
    .char-ok { padding: 2px 6px; border-radius: 4px; background: var(--positive-container); color: var(--positive); }
    .char-bad { padding: 2px 6px; border-radius: 4px; background: var(--error); color: var(--on-error); }
    .char-miss { padding: 2px 6px; border-radius: 4px; border: 1px dashed var(--error); color: var(--error); }
    .blank-slot { display: inline-block; min-width: 84px; border-bottom: 2px solid var(--primary); font-family: var(--font-mono); color: var(--primary); }

    .card-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(290px, 100%), 1fr)); gap: var(--space-md); }
    .vocab-card { background: var(--surface-container-low); border: var(--hairline); border-radius: var(--rounded-lg); padding: var(--space-md); display: grid; gap: var(--space-sm); cursor: pointer; }
    .vocab-card:hover { background: var(--background); }
    .vocab-card-back { border-top: var(--hairline); padding-top: var(--space-sm); display: none; gap: 6px; }
    .vocab-card.flipped .vocab-card-back { display: grid; }
    .vocab-actions { display: flex; flex-wrap: wrap; gap: 4px; justify-content: space-between; align-items: center; border-top: var(--hairline); padding-top: var(--space-xs); }

    .sentence-block { padding: var(--space-md); border: var(--hairline); border-radius: var(--rounded); background: var(--background); display: grid; gap: 6px; }
    .sentence-en { font-family: 'Hanken Grotesk', sans-serif; font-size: 1.03rem; line-height: 1.65; }
    .sentence-zh { color: var(--on-surface-variant); font-size: 0.92rem; padding-top: 6px; border-top: var(--hairline); }
    .sentence-zh.hidden-zh { display: none; }
    .sentence-block.revealed .sentence-zh.hidden-zh { display: block; }
    .hl-word { background: var(--highlight-bg); color: var(--highlight-text); padding: 1px 5px; border-radius: 4px; font-weight: 600; cursor: pointer; border: 0; }
    .word-popover { background: var(--surface-container-low); border: 2px solid var(--primary); border-radius: var(--rounded-lg); padding: var(--space-md); display: none; gap: 6px; }
    .word-popover.open { display: grid; }

    .email-preview { background: var(--background); border: var(--hairline); border-radius: var(--rounded); padding: var(--space-lg); font-family: 'Hanken Grotesk', 'Noto Sans SC', sans-serif; line-height: 1.68; white-space: pre-wrap; word-break: break-word; }
    .email-subject-bar { padding-bottom: var(--space-sm); margin-bottom: var(--space-sm); border-bottom: var(--hairline); font-weight: 700; color: var(--primary); }
    .anno-row { padding: var(--space-sm) var(--space-md); border-left: 3px solid var(--primary); background: var(--background); border-radius: 0 var(--rounded) var(--rounded) 0; }
    .dialogue-line { display: grid; gap: 6px; padding: var(--space-md); border-radius: var(--rounded-lg); border: var(--hairline); background: var(--background); }
    .dialogue-line.role-a { border-left: 4px solid var(--primary); }
    .dialogue-line.role-b { border-left: 4px solid var(--secondary); }
    .dialogue-line.masked .line-en-text { filter: blur(6px); user-select: none; cursor: pointer; }
    .dialogue-line.masked.peek .line-en-text { filter: none; }

    .quiz-options { display: grid; gap: var(--space-xs); }
    .quiz-opt-btn { width: 100%; text-align: left; justify-content: flex-start; padding: 0.6rem 0.9rem; min-height: 44px; white-space: normal; }
    .quiz-opt-btn.selected { background: var(--primary-container); border-color: var(--primary); color: var(--on-primary-container); font-weight: 600; }
    .quiz-opt-btn.correct-ans { background: var(--positive-container); border-color: var(--positive); color: var(--positive); }
    .quiz-opt-btn.wrong-ans { background: var(--error-container); border-color: var(--error); color: var(--error); }
    .matching-grid { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-md); }

    .dropzone {
      border: 2px dashed var(--outline);
      border-radius: var(--rounded-lg);
      background: var(--background);
      padding: var(--space-xl) var(--space-lg);
      text-align: center;
      cursor: pointer;
      transition: border-color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .dropzone:hover, .dropzone.dragover { border-color: var(--primary); background: var(--primary-container); }
    .table-wrap { overflow-x: auto; }
    .data-table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
    .data-table th { text-align: left; font-weight: 600; color: var(--on-surface-variant); padding: 0.55rem 0.7rem; border-bottom: var(--hairline-control); white-space: nowrap; }
    .data-table td { padding: 0.5rem 0.7rem; border-bottom: var(--hairline); vertical-align: top; }
    .data-table tbody tr:hover { background: var(--surface-container-high); }

    @media (max-width: 900px) {
      .split-2, .split-eq { grid-template-columns: 1fr; }
      .matching-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 640px) {
      .app-shell { padding: var(--space-sm) var(--space-sm) 2.5rem; }
      .topbar { padding: var(--space-md); }
      .fc-card { min-height: 360px; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header class="topbar">
      <div class="topbar-main">
        <div>
          <h1 class="brand-title">外贸与日常英语 <strong>精修工作台</strong></h1>
          <p class="brand-sub" id="brand-sub-text">Personal English Studio · 统一词库标准 · 支持导入自定义数据复用</p>
        </div>

        <div class="global-search-wrap">
          <div class="search-input-box">
            <i data-lucide="search" class="search-icon" aria-hidden="true"></i>
            <input id="global-search-input" type="search" placeholder="全局搜索单词、短语或例句..." oninput="handleGlobalSearch(this.value)" onfocus="handleGlobalSearch(this.value)" aria-label="全局搜索">
          </div>
          <div id="global-search-results" class="search-results-popover" role="listbox"></div>
        </div>

        <div class="topbar-actions">
          <button type="button" class="btn btn-sm" id="topbar-sync-btn" onclick="openCloudSyncPanel()" title="GitHub Gist 跨设备云同步">
            <i data-lucide="cloud" aria-hidden="true" style="width:15px;height:15px;"></i>
            <span id="topbar-sync-label">云同步</span>
          </button>
          <button type="button" class="btn btn-primary btn-sm" onclick="switchTab('import')">
            <i data-lucide="upload" aria-hidden="true" style="width:15px;height:15px;"></i> 导入数据
          </button>
          <button type="button" class="btn btn-sm" onclick="toggleTheme()" aria-label="切换浅色或深色模式">
            <i data-lucide="moon" aria-hidden="true" style="width:15px;height:15px;"></i>
            <span id="theme-toggle-label">深色</span>
          </button>
          <button type="button" class="btn btn-sm" onclick="exportFullBackupJson()">
            <i data-lucide="download" aria-hidden="true" style="width:15px;height:15px;"></i> 备份
          </button>
          <button type="button" class="btn btn-danger btn-sm" id="reset-progress-btn" onclick="handleResetProgress(this)">
            <i data-lucide="rotate-ccw" aria-hidden="true" style="width:15px;height:15px;"></i> <span>重置进度</span>
          </button>
        </div>
      </div>

      <nav class="nav-bar" aria-label="主功能导航">
        <button type="button" class="nav-btn active" data-tab="dashboard" onclick="switchTab('dashboard')"><i data-lucide="layout-dashboard" aria-hidden="true" style="width:16px;height:16px;"></i> 学习总览</button>
        <button type="button" class="nav-btn" data-tab="flashcards" onclick="switchTab('flashcards')"><i data-lucide="copy" aria-hidden="true" style="width:16px;height:16px;"></i> 闪卡工坊</button>
        <button type="button" class="nav-btn" data-tab="spelling" onclick="switchTab('spelling')"><i data-lucide="keyboard" aria-hidden="true" style="width:16px;height:16px;"></i> 拼写训练营</button>
        <button type="button" class="nav-btn" data-tab="vocab" onclick="switchTab('vocab')"><i data-lucide="layers" aria-hidden="true" style="width:16px;height:16px;"></i> 词库与短语</button>
        <button type="button" class="nav-btn" data-tab="reading" onclick="switchTab('reading')"><i data-lucide="book-open" aria-hidden="true" style="width:16px;height:16px;"></i> 双语精读</button>
        <button type="button" class="nav-btn" data-tab="trade" onclick="switchTab('trade')"><i data-lucide="mail" aria-hidden="true" style="width:16px;height:16px;"></i> 开发信与谈判</button>
        <button type="button" class="nav-btn" data-tab="quiz" onclick="switchTab('quiz')"><i data-lucide="check-square" aria-hidden="true" style="width:16px;height:16px;"></i> 测验与错题本</button>
        <button type="button" class="nav-btn" data-tab="import" onclick="switchTab('import')"><i data-lucide="database" aria-hidden="true" style="width:16px;height:16px;"></i> 数据与导入</button>
      </nav>
      <div id="global-toast" class="inline-toast" role="status" aria-live="polite"></div>
    </header>

    <section id="tab-dashboard" class="module-view active" aria-label="学习总览">
      <div class="kpi-grid">
        <article class="kpi-card">
          <span class="label">统一词库总词汇（含导入）</span>
          <span class="kpi-value" id="kpi-total-vocab">93</span>
          <span class="kpi-caption" id="kpi-vocab-sub">核心 60 + 扩展 33 + 导入 0</span>
        </article>
        <article class="kpi-card">
          <span class="label">已掌握词汇进度</span>
          <span class="kpi-value" id="kpi-mastery-rate">0%</span>
          <div class="progress-track" style="margin-top:4px;">
            <div class="progress-fill-mastered" id="kpi-bar-mastered" style="width:0%"></div>
            <div class="progress-fill-review" id="kpi-bar-review" style="width:0%"></div>
          </div>
          <span class="kpi-caption" id="kpi-mastered-sub">已掌握 0 · 需复习 0</span>
        </article>
        <article class="kpi-card">
          <span class="label">拼写测试正确率</span>
          <span class="kpi-value" id="kpi-spelling-acc">0%</span>
          <span class="kpi-caption" id="kpi-spelling-sub">尚未开始听写</span>
        </article>
        <article class="kpi-card">
          <span class="label">随堂测验与错题本</span>
          <span class="kpi-value" id="kpi-quiz-count">0</span>
          <span class="kpi-caption" id="kpi-quiz-sub">错题本：0 题待巩固</span>
        </article>
        <article class="kpi-card">
          <span class="label">今日 30 分钟打卡</span>
          <span class="kpi-value" id="kpi-daily-text">0 / 4</span>
          <span class="kpi-caption" id="kpi-daily-sub">保持每日微习惯</span>
        </article>
      </div>

      <div class="panel" style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:var(--space-md);">
        <div>
          <h2 class="section-title">快速启动 <strong>今日学习</strong></h2>
          <p class="section-desc">所有模块共享同一套词库与掌握状态，支持随时导入自己的 CSV / JSON 词表持续复用。</p>
        </div>
        <div class="btn-row">
          <button type="button" class="btn btn-primary" onclick="switchTab('flashcards')">开始刷闪卡</button>
          <button type="button" class="btn" onclick="launchQuickSpelling()">听音拼写</button>
          <button type="button" class="btn" onclick="launchDailyReview10()">随机复习 10 词</button>
          <button type="button" class="btn" onclick="switchTab('import')">导入新词包</button>
        </div>
      </div>

      <div class="panel">
        <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:var(--space-sm);">
          <h3 class="subhead">5,000 词黄金配比规划与达成周期模拟</h3>
          <span class="tag">目标词量：5,000 词</span>
        </div>
        <div class="ratio-bar" role="img" aria-label="5,000词黄金配比">
          <div class="ratio-seg d">日常高频 50% (2,500)</div>
          <div class="ratio-seg t">外贸商务 30% (1,500)</div>
          <div class="ratio-seg l">货代物流 20% (1,000)</div>
        </div>
        <div style="display:flex;flex-wrap:wrap;gap:var(--space-md);align-items:center;justify-content:space-between;">
          <div style="flex:1 1 260px;">
            <label for="pace-slider" class="label">每日新学词数：<strong id="pace-val-label" class="mono">20</strong> 词/天</label>
            <input id="pace-slider" type="range" min="10" max="50" step="5" value="20" style="width:100%;accent-color:var(--primary);" oninput="updatePace(this.value)">
          </div>
          <div class="btn-row">
            <span class="label">预计周期：</span>
            <strong id="pace-output" class="mono" style="color:var(--primary);font-size:1.05rem;">250 天（约 8.3 个月）</strong>
          </div>
        </div>
      </div>

      <div class="split-2">
        <article class="panel">
          <div class="section-head">
            <div>
              <h2 class="section-title">分类与词包 <strong>掌握进度</strong></h2>
              <p class="section-desc">实时同步内置分类及你导入的自定义词包</p>
            </div>
          </div>
          <div id="dashboard-progress-list" class="progress-list"></div>
        </article>

        <article class="panel">
          <div class="section-head">
            <div>
              <h2 class="section-title">每日打卡与 <strong>阶段路线</strong></h2>
              <p class="section-desc">勾选状态自动保存在本地浏览器</p>
            </div>
            <div class="segmented" role="group" aria-label="清单切换">
              <button type="button" class="seg-btn active" id="cl-tab-daily" onclick="switchChecklistTab('daily')">每日30分钟</button>
              <button type="button" class="seg-btn" id="cl-tab-plan" onclick="switchChecklistTab('plan')">六阶段计划</button>
            </div>
          </div>
          <div id="dashboard-checklist" class="checklist"></div>
        </article>
      </div>
    </section>

    <section id="tab-flashcards" class="module-view" aria-label="闪卡工坊">
      <div class="panel">
        <div class="section-head" style="margin-bottom:var(--space-sm);">
          <div>
            <h2 class="section-title">3D 交互 <strong>闪卡工坊</strong></h2>
            <p class="section-desc">点击卡片或按空格键翻转，左右方向键切词，自动读取统一词库与导入词包。</p>
          </div>
          <span class="tag tag-primary mono" id="fc-counter">1 / 93</span>
        </div>

        <div class="filter-bar">
          <div class="field-group" style="max-width:220px;">
            <label for="fc-deck-select">选择词包 / 来源</label>
            <select id="fc-deck-select" class="field-control" onchange="rebuildFlashcardQueue(false)"></select>
          </div>
          <div class="field-group" style="max-width:190px;">
            <label for="fc-cat-select">分类筛选</label>
            <select id="fc-cat-select" class="field-control" onchange="rebuildFlashcardQueue(false)">
              <option value="all">全部分类</option>
              <option value="daily">日常高频</option>
              <option value="trade">外贸商务</option>
              <option value="logistics">货代物流</option>
              <option value="custom">自定义分类</option>
            </select>
          </div>
          <div class="field-group" style="max-width:170px;">
            <label for="fc-status-select">掌握状态</label>
            <select id="fc-status-select" class="field-control" onchange="rebuildFlashcardQueue(false)">
              <option value="all">全部状态</option>
              <option value="unlearned">仅未学习</option>
              <option value="review">仅需复习</option>
              <option value="mastered">仅已掌握</option>
            </select>
          </div>
          <button type="button" class="btn" onclick="shuffleFlashcards()">
            <i data-lucide="shuffle" aria-hidden="true" style="width:15px;height:15px;"></i> 随机抽背
          </button>
        </div>
      </div>

      <div class="split-2">
        <div class="panel">
          <div id="fc-empty" class="panel-sage" style="display:none;">
            <h3 class="subhead">当前筛选条件下暂无词卡</h3>
            <p class="section-desc">可切换回「全部状态」或去「数据与导入」添加新词汇。</p>
            <button type="button" class="btn btn-primary btn-sm" style="margin-top:var(--space-sm);" onclick="resetFlashcardFilters()">重置筛选</button>
          </div>

          <div id="fc-stage-wrap">
            <div class="flashcard-stage">
              <div id="fc-card-el" class="fc-card" role="button" tabindex="0" aria-label="点击或按空格翻转闪卡" onclick="flipFlashcard()">
                <div class="fc-face">
                  <div style="display:flex;justify-content:space-between;align-items:center;gap:var(--space-xs);">
                    <div class="btn-row">
                      <span class="tag" id="fc-front-cat">日常高频</span>
                      <span class="tag tag-primary" id="fc-front-deck">核心60词</span>
                      <span class="tag" id="fc-front-status" style="display:none;"></span>
                    </div>
                    <button type="button" class="btn btn-sm" onclick="speakFlashcardWord(event)">
                      <i data-lucide="volume-2" aria-hidden="true" style="width:15px;height:15px;"></i> 发音
                    </button>
                  </div>
                  <div>
                    <h3 class="fc-word" id="fc-word">confirm</h3>
                    <p class="fc-ipa" id="fc-ipa">/kənˈfɜːrm/</p>
                  </div>
                  <div class="fc-footer">
                    <span>点击卡片或按空格键查看释义</span>
                    <span>正面</span>
                  </div>
                </div>

                <div class="fc-face fc-face-back">
                  <div style="display:flex;justify-content:space-between;align-items:center;gap:var(--space-xs);">
                    <div class="btn-row">
                      <span class="tag" id="fc-back-cat">日常高频</span>
                      <span class="mono" id="fc-pos" style="color:var(--secondary);font-size:0.85rem;font-weight:600;">v.</span>
                    </div>
                    <button type="button" class="btn btn-sm" onclick="speakFlashcardExample(event)">
                      <i data-lucide="volume-2" aria-hidden="true" style="width:15px;height:15px;"></i> 听例句
                    </button>
                  </div>
                  <div>
                    <div class="fc-meaning" id="fc-meaning">确认、证实</div>
                    <div class="fc-ex-box">
                      <div id="fc-ex-en" style="font-family:'Hanken Grotesk',sans-serif;font-size:0.95rem;"></div>
                      <div id="fc-ex-zh" style="font-size:0.86rem;color:var(--on-surface-variant);margin-top:4px;"></div>
                    </div>
                    <div id="fc-extra-meta" style="font-size:0.8rem;color:var(--on-surface-variant);margin-top:8px;"></div>
                  </div>
                  <div class="fc-footer">
                    <span>点击翻回正面</span>
                    <span>背面</span>
                  </div>
                </div>
              </div>
            </div>

            <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:var(--space-sm);margin-top:var(--space-md);">
              <div class="btn-row">
                <button type="button" class="btn" onclick="prevFlashcard()">上一张</button>
                <button type="button" class="btn" onclick="flipFlashcard()">翻转</button>
                <button type="button" class="btn" onclick="nextFlashcard()">下一张</button>
              </div>
              <div class="btn-row">
                <button type="button" class="btn btn-warning" onclick="markCurrentFlashcard('review')">需复习</button>
                <button type="button" class="btn btn-positive" onclick="markCurrentFlashcard('mastered')">已掌握</button>
              </div>
            </div>
          </div>
        </div>

        <div class="panel">
          <h3 class="subhead">当前队列词表（点击直达）</h3>
          <p class="section-desc">实时显示当前词包/筛选队列的掌握状态</p>
          <div class="deck-index-list" id="fc-index-list"></div>
        </div>
      </div>
    </section>

    <section id="tab-spelling" class="module-view" aria-label="拼写训练营">
      <div class="panel spelling-stage">
        <div class="section-head" style="margin-bottom:0;">
          <div>
            <h2 class="section-title">打字拼写 <strong>训练营</strong></h2>
            <p class="section-desc">Enter 提交 / 下一题 · Tab 或 Ctrl+Space 重播发音 · 自动收录易错词</p>
          </div>
          <div class="segmented" role="group" aria-label="拼写模式">
            <button type="button" class="seg-btn active" data-spmode="zh" onclick="setSpellingMode('zh')">看中文拼英文</button>
            <button type="button" class="seg-btn" data-spmode="audio" onclick="setSpellingMode('audio')">听发音拼英文</button>
            <button type="button" class="seg-btn" data-spmode="cloze" onclick="setSpellingMode('cloze')">语境挖空</button>
          </div>
        </div>

        <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:var(--space-sm);padding-bottom:var(--space-sm);border-bottom:var(--hairline);">
          <div class="btn-row">
            <span class="tag tag-primary">词库：<strong id="sp-deck-label">全部词库</strong></span>
            <span class="tag tag-positive">连胜：<strong id="sp-streak">0</strong></span>
            <span class="tag">正确率：<strong id="sp-accuracy">0%</strong></span>
            <span class="tag tag-warning">易错：<strong id="sp-wrong-count">0</strong></span>
          </div>
          <div class="btn-row">
            <select id="sp-deck-select" class="field-control" style="width:auto;min-height:34px;" onchange="changeSpellingDeck(this.value)"></select>
            <select id="sp-speed-select" class="field-control" style="width:auto;min-height:34px;" onchange="setSpeechRate(this.value)">
              <option value="0.75">0.75x</option>
              <option value="1" selected>1.0x</option>
              <option value="1.25">1.25x</option>
            </select>
            <button type="button" class="btn btn-sm" onclick="toggleWrongOnlyDrill()">重练易错词</button>
          </div>
        </div>

        <div class="spelling-prompt">
          <div class="btn-row" style="justify-content:center;">
            <span class="tag" id="sp-cat-tag">外贸商务</span>
            <span class="tag tag-primary" id="sp-pos-tag">n.</span>
            <span class="tag mono" id="sp-counter">1 / 93</span>
          </div>
          <p class="spelling-zh" id="sp-zh-prompt">准备中...</p>
          <div id="sp-cloze-box" style="display:none;background:var(--surface-container-low);border:var(--hairline);border-radius:var(--rounded);padding:var(--space-md);"></div>
          <div class="btn-row" style="justify-content:center;">
            <button type="button" class="btn btn-sm" onclick="playCurrentSpellingAudio()">朗读单词 (Tab)</button>
            <button type="button" class="btn btn-sm" onclick="revealFirstLetterHint()">提示开头</button>
            <button type="button" class="btn btn-sm" onclick="revealPhoneticHint()">显示音标</button>
          </div>
          <div id="sp-hint-line" class="mono" style="color:var(--secondary);font-size:0.9rem;min-height:1.25rem;"></div>
        </div>

        <input id="spelling-answer-input" class="spelling-input" type="text" autocomplete="off" autocapitalize="off" spellcheck="false" placeholder="输入英文拼写..." onkeydown="handleSpellingKeydown(event)">

        <div class="btn-row" style="justify-content:center;">
          <button type="button" class="btn btn-primary" id="sp-submit-btn" onclick="submitSpellingAnswer()">提交校验 (Enter)</button>
          <button type="button" class="btn" id="sp-retry-btn" onclick="renderSpellingCard()" style="display:none;">重试</button>
          <button type="button" class="btn" onclick="nextSpellingWord()">下一题</button>
        </div>

        <div id="sp-feedback-box" class="diff-result" style="display:none;"></div>

        <div style="border-top:var(--hairline);padding-top:var(--space-sm);">
          <div class="label" style="margin-bottom:6px;">易错拼写清单（拼对后自动移出）</div>
          <div id="sp-wrong-list" class="btn-row"></div>
        </div>
      </div>
    </section>

    <section id="tab-vocab" class="module-view" aria-label="词库与短语中心">
      <div class="panel">
        <div class="section-head">
          <div>
            <h2 class="section-title">统一词库与 <strong>高频句型中心</strong></h2>
            <p class="section-desc">整合核心 60 词、商务谈判扩展 33 词、日常高频句型与自定义导入词包。</p>
          </div>
          <div class="btn-row">
            <div class="segmented" role="group" aria-label="内容类型切换">
              <button type="button" class="seg-btn active" id="vl-sub-words" onclick="switchVocabSubtab('words')">词汇卡片 (<span id="vl-word-total">93</span>)</button>
              <button type="button" class="seg-btn" id="vl-sub-phrases" onclick="switchVocabSubtab('phrases')">日常句型 (8)</button>
              <button type="button" class="seg-btn" id="vl-sub-patterns" onclick="switchVocabSubtab('patterns')">实战核心句 (18)</button>
            </div>
            <button type="button" class="btn btn-primary btn-sm" onclick="switchTab('import')">+ 新增/导入</button>
          </div>
        </div>

        <div id="vl-filter-bar" class="filter-bar">
          <div class="field-group">
            <label for="vl-deck">词包 / 来源</label>
            <select id="vl-deck" class="field-control" onchange="renderVocabLab()"></select>
          </div>
          <div class="field-group">
            <label for="vl-cat">分类</label>
            <select id="vl-cat" class="field-control" onchange="renderVocabLab()">
              <option value="all">全部分类</option>
              <option value="daily">日常高频</option>
              <option value="trade">外贸商务</option>
              <option value="logistics">货代物流</option>
              <option value="custom">自定义分类</option>
            </select>
          </div>
          <div class="field-group">
            <label for="vl-status">状态</label>
            <select id="vl-status" class="field-control" onchange="renderVocabLab()">
              <option value="all">全部状态</option>
              <option value="new">未学</option>
              <option value="review">需复习</option>
              <option value="mastered">已掌握</option>
            </select>
          </div>
          <div class="field-group">
            <label for="vl-keyword">关键词</label>
            <input id="vl-keyword" class="field-control" type="search" placeholder="搜索英文、中文或搭配..." oninput="renderVocabLab()">
          </div>
        </div>
      </div>

      <div id="vl-content-grid" class="card-grid"></div>
    </section>

    <section id="tab-reading" class="module-view" aria-label="双语精读器">
      <div class="panel">
        <div class="section-head">
          <div>
            <h2 class="section-title">双语精读与 <strong>高亮速查</strong></h2>
            <p class="section-desc">文中黄色高亮词自动关联统一词库（含你导入的新词），点击即可查看释义并加入复习。</p>
          </div>
        </div>
        <div class="filter-bar" style="justify-content:space-between;">
          <div class="field-group" style="max-width:420px;">
            <label for="reading-select">选择精读文章</label>
            <select id="reading-select" class="field-control" onchange="renderReadingArticle()"></select>
          </div>
          <div class="btn-row">
            <div class="segmented">
              <button type="button" class="seg-btn active" data-rmode="bilingual" onclick="setReadingMode('bilingual')">中英对照</button>
              <button type="button" class="seg-btn" data-rmode="en" onclick="setReadingMode('en')">仅英文</button>
              <button type="button" class="seg-btn" data-rmode="blur" onclick="setReadingMode('blur')">隐藏译文</button>
            </div>
            <button type="button" class="btn btn-primary btn-sm" onclick="speakFullReadingArticle()">朗读全篇</button>
            <button type="button" class="btn btn-sm" onclick="stopSpeech()">停止</button>
          </div>
        </div>
      </div>

      <div id="reading-word-popover" class="word-popover" role="region" aria-label="词汇速查"></div>

      <article class="panel">
        <div id="reading-article-body" style="display:grid;gap:var(--space-sm);max-width:74ch;"></div>
      </article>
    </section>

    <section id="tab-trade" class="module-view" aria-label="开发信与谈判实战">
      <div class="panel">
        <div class="section-head">
          <div>
            <h2 class="section-title">B2B 英文开发信 <strong>生成器</strong></h2>
            <p class="section-desc">6 大外贸实战情境模板，修改下方参数实时替换并附逐段写作拆解。</p>
          </div>
          <div class="btn-row">
            <button type="button" class="btn btn-sm" onclick="speakCurrentEmail()">朗读邮件</button>
            <button type="button" class="btn btn-primary btn-sm" onclick="copyCurrentEmail()">复制完整邮件</button>
          </div>
        </div>

        <div id="email-template-pills" class="btn-row" style="margin-bottom:var(--space-md);"></div>

        <div class="filter-bar" style="margin-bottom:var(--space-md);">
          <div class="field-group"><label for="email-recipient">收件人（Recipient）</label><input id="email-recipient" class="field-control" type="text" oninput="updateEmailVar('recipient', this.value)"></div>
          <div class="field-group"><label for="email-sender">发件人（Your Name）</label><input id="email-sender" class="field-control" type="text" oninput="updateEmailVar('sender', this.value)"></div>
          <div class="field-group"><label for="email-company">公司名（Company）</label><input id="email-company" class="field-control" type="text" oninput="updateEmailVar('company', this.value)"></div>
          <div class="field-group"><label for="email-product">核心产品（Product）</label><input id="email-product" class="field-control" type="text" oninput="updateEmailVar('product', this.value)"></div>
        </div>

        <div class="split-2">
          <div class="email-preview">
            <div class="email-subject-bar" id="email-subject-out"></div>
            <div id="email-body-out"></div>
          </div>
          <div id="email-annotations-out" style="display:grid;gap:var(--space-sm);"></div>
        </div>
      </div>

      <div class="split-eq">
        <div class="panel">
          <h3 class="subhead">外贸商务谈判六大阶段话术</h3>
          <p class="section-desc" style="margin-bottom:var(--space-sm);">用条件句和委婉缓冲语推进成交</p>
          <div class="btn-row" style="margin-bottom:var(--space-md);" id="neg-stage-pills"></div>
          <div id="neg-stage-detail"></div>
        </div>

        <div class="panel">
          <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:var(--space-sm);margin-bottom:var(--space-sm);">
            <div>
              <h3 class="subhead">实战角色扮演（Role-Play）</h3>
              <p class="section-desc">可选扮演角色并遮挡台词自测</p>
            </div>
            <button type="button" class="btn btn-sm" id="mask-toggle-btn" onclick="toggleRoleplayMask()">遮挡我的英文台词</button>
          </div>
          <div class="filter-bar" style="margin-bottom:var(--space-md);">
            <div class="field-group">
              <label for="roleplay-select">选择对话场景</label>
              <select id="roleplay-select" class="field-control" onchange="renderRoleplayScene()"></select>
            </div>
            <div class="segmented">
              <button type="button" class="seg-btn active" data-rpview="all" onclick="setRoleplayView('all')">全部</button>
              <button type="button" class="seg-btn" data-rpview="A" onclick="setRoleplayView('A')">我演 A</button>
              <button type="button" class="seg-btn" data-rpview="B" onclick="setRoleplayView('B')">我演 B</button>
            </div>
          </div>
          <div id="roleplay-dialogue-box" style="display:grid;gap:var(--space-sm);"></div>
        </div>
      </div>
    </section>

    <section id="tab-quiz" class="module-view" aria-label="测验与错题本">
      <div class="panel">
        <div class="section-head">
          <div>
            <h2 class="section-title">随堂测验与 <strong>错题本</strong></h2>
            <p class="section-desc">支持按词包或分类出题（含导入词包），涵盖词义单选、语境填空与英汉配对。</p>
          </div>
          <div class="segmented">
            <button type="button" class="seg-btn active" data-qview="exam" onclick="setQuizView('exam')">随堂测验</button>
            <button type="button" class="seg-btn" data-qview="errorbook" onclick="setQuizView('errorbook')">错题本 (<span id="errorbook-tab-count">0</span>)</button>
          </div>
        </div>

        <div id="quiz-exam-pane">
          <div class="filter-bar" style="margin-bottom:var(--space-lg);">
            <div class="field-group" style="max-width:220px;">
              <label for="quiz-deck-select">出题范围</label>
              <select id="quiz-deck-select" class="field-control"></select>
            </div>
            <div class="field-group" style="max-width:170px;">
              <label for="quiz-count-select">题量</label>
              <select id="quiz-count-select" class="field-control">
                <option value="8">8 题（快速）</option>
                <option value="12" selected>12 题（标准）</option>
                <option value="20">20 题（强化）</option>
              </select>
            </div>
            <button type="button" class="btn btn-primary" onclick="startNewQuiz()">生成新测验</button>
          </div>
          <div id="quiz-active-area"></div>
        </div>

        <div id="quiz-errorbook-pane" style="display:none;">
          <div id="errorbook-list" style="display:grid;gap:var(--space-md);"></div>
        </div>
      </div>
    </section>

    <section id="tab-import" class="module-view" aria-label="数据管理与导入工坊">
      <div class="panel">
        <div class="section-head">
          <div>
            <h2 class="section-title">可复用 <strong>数据导入与词包中心</strong></h2>
            <p class="section-desc">导入 CSV / TSV / JSON 文件或粘贴文本，一键生成新的学习词包并同步至闪卡、拼写、精读高亮与测验。</p>
          </div>
          <div class="btn-row">
            <button type="button" class="btn btn-sm" onclick="downloadTemplateCsv()">下载 CSV 模板</button>
            <button type="button" class="btn btn-sm" onclick="downloadTemplateJson()">下载 JSON 模板</button>
            <button type="button" class="btn btn-sm" onclick="exportVocabCsv()">导出全词库 CSV</button>
            <button type="button" class="btn btn-primary btn-sm" onclick="exportFullBackupJson()">导出完整备份 JSON</button>
          </div>
        </div>

        <div class="split-2">
          <div style="display:grid;gap:var(--space-md);">
            <div class="dropzone" id="import-dropzone" onclick="document.getElementById('import-file-input').click()">
              <input id="import-file-input" type="file" accept=".csv,.tsv,.json,.txt" style="display:none;" onchange="handleImportFile(this.files[0])">
              <div style="font-weight:600;margin-bottom:4px;">点击选择文件或拖拽至此区域</div>
              <div class="label">支持 .csv、.tsv、.json（含完整备份恢复 / 精读文章 / 角色扮演 / 开发信模板）与 .txt 词表</div>
            </div>

            <div class="field-group">
              <label for="import-paste-area">或直接粘贴内容（支持 CSV、JSON、或每行 <code>单词 | 释义 | 例句 | 例句翻译</code>）</label>
              <textarea id="import-paste-area" class="field-control" placeholder="例如：&#10;bill of lading | 海运提单 | Please check the draft bill of lading. | 请核对海运提单草稿。&#10;lead time | 交货期 | Our lead time is 15 days. | 我们的交货期是 15 天。"></textarea>
            </div>

            <div class="filter-bar">
              <div class="field-group">
                <label for="import-deck-name">目标词包名称（可自定义）</label>
                <input id="import-deck-name" class="field-control" type="text" placeholder="如：2027广交会高频词">
              </div>
              <div class="field-group" style="max-width:190px;">
                <label for="import-mode-select">导入模式</label>
                <select id="import-mode-select" class="field-control">
                  <option value="new_deck">新建独立词包</option>
                  <option value="merge">合并去重到当前库</option>
                </select>
              </div>
              <button type="button" class="btn btn-primary" onclick="parseImportInput()">解析并预览</button>
            </div>
          </div>

          <div class="panel-sage" style="display:grid;gap:var(--space-sm);">
            <h3 class="subhead">手动快速新增单条词汇</h3>
            <p class="section-desc">随时把工作中遇到的新词加进学习队列</p>
            <div class="filter-bar">
              <div class="field-group"><label for="add-word">英文单词 / 短语 *</label><input id="add-word" class="field-control" type="text" placeholder="e.g. MOQ"></div>
              <div class="field-group"><label for="add-meaning">中文释义 *</label><input id="add-meaning" class="field-control" type="text" placeholder="e.g. 最小起订量"></div>
            </div>
            <div class="filter-bar">
              <div class="field-group"><label for="add-ipa">音标</label><input id="add-ipa" class="field-control" type="text" placeholder="/ˌem oʊ ˈkjuː/"></div>
              <div class="field-group" style="max-width:120px;"><label for="add-pos">词性</label><input id="add-pos" class="field-control" type="text" value="n." placeholder="n. / v. / phrase"></div>
              <div class="field-group" style="max-width:140px;">
                <label for="add-cat">分类</label>
                <select id="add-cat" class="field-control">
                  <option value="trade">外贸商务</option>
                  <option value="daily">日常高频</option>
                  <option value="logistics">货代物流</option>
                  <option value="custom">自定义</option>
                </select>
              </div>
            </div>
            <div class="field-group"><label for="add-ex-en">英文例句</label><input id="add-ex-en" class="field-control" type="text" placeholder="The MOQ is 500 pieces."></div>
            <div class="field-group"><label for="add-ex-zh">例句中文翻译</label><input id="add-ex-zh" class="field-control" type="text" placeholder="最小起订量是 500 件。"></div>
            <div class="field-group"><label for="add-deck">归入词包</label><input id="add-deck" class="field-control" type="text" value="我的生词本" placeholder="自定义词包名"></div>
            <button type="button" class="btn btn-primary" onclick="handleManualAddCard()">添加到工作台并开始学习</button>
          </div>
        </div>

        <div id="import-preview-panel" style="display:none;margin-top:var(--space-lg);border-top:var(--hairline);padding-top:var(--space-md);">
          <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:var(--space-sm);margin-bottom:var(--space-sm);">
            <div>
              <h3 class="subhead">导入预览</h3>
              <p class="section-desc" id="import-preview-summary"></p>
            </div>
            <div class="btn-row">
              <button type="button" class="btn btn-sm" onclick="clearImportPreview()">取消</button>
              <button type="button" class="btn btn-primary btn-sm" onclick="commitImport()">确认导入到工作台</button>
            </div>
          </div>
          <div class="table-wrap" style="max-height:280px;overflow-y:auto;">
            <table class="data-table">
              <thead><tr><th>单词/短语</th><th>释义</th><th>词性/分类</th><th>音标</th><th>例句</th><th>状态</th></tr></thead>
              <tbody id="import-preview-tbody"></tbody>
            </table>
          </div>
        </div>
      </div>

      <div class="panel" id="cloud-sync-panel">
        <div class="section-head">
          <div>
            <h3 class="subhead">GitHub Gist 跨设备云同步（手机与电脑互通）</h3>
            <p class="section-desc">数据加密保存在你自己的 GitHub 私有 Gist 中；Token 仅存于当前设备浏览器，绝不会随备份文件导出或上传。</p>
          </div>
          <span class="tag" id="sync-status-badge">未配置</span>
        </div>

        <div class="split-2">
          <div style="display:grid;gap:var(--space-sm);">
            <div class="field-group">
              <label for="sync-token-input">GitHub Personal Access Token（仅需勾选 <code>gist</code> 权限）</label>
              <div style="display:flex;gap:6px;">
                <input id="sync-token-input" class="field-control" type="password" autocomplete="off" placeholder="ghp_xxxxxxxxxxxxxxxxxxxx">
                <button type="button" class="btn btn-sm" onclick="toggleTokenVisibility()" id="sync-token-eye-btn">显示</button>
              </div>
            </div>

            <div class="field-group">
              <label for="sync-gist-id-input">Gist ID（首次留空，点「推送到云端」会自动创建私有 Gist）</label>
              <div style="display:flex;gap:6px;">
                <input id="sync-gist-id-input" class="field-control mono" type="text" placeholder="自动生成或填入另一台设备的 Gist ID">
                <button type="button" class="btn btn-sm" onclick="copyGistId()">复制 ID</button>
              </div>
            </div>

            <label style="display:flex;align-items:center;gap:8px;font-size:0.86rem;cursor:pointer;">
              <input type="checkbox" id="sync-auto-checkbox" onchange="saveSyncConfig()" style="width:16px;height:16px;accent-color:var(--primary);">
              <span>数据变动时自动推送到云端（防抖 3 秒）</span>
            </label>

            <div class="btn-row" style="margin-top:4px;">
              <button type="button" class="btn btn-primary btn-sm" id="sync-push-btn" onclick="syncPushToGist()">推送到云端（上传）</button>
              <button type="button" class="btn btn-sm" id="sync-pull-btn" onclick="syncPullFromGist()">从云端拉取（覆盖本地）</button>
              <button type="button" class="btn btn-danger btn-sm" onclick="clearSyncConfig(this)">清空配置</button>
            </div>
            <div id="sync-msg" class="label" style="min-height:1.2rem;"></div>
          </div>

          <div class="panel-sage" style="display:grid;gap:6px;font-size:0.86rem;">
            <strong>3 步开启手机电脑互通：</strong>
            <div>1. <a href="https://github.com/settings/tokens/new?scopes=gist&description=Personal-English-Studio-Sync" target="_blank" rel="noopener" style="color:var(--primary);font-weight:600;">点此创建 GitHub Token</a>（已自动预勾 <code>gist</code>），滑到底部点 Generate token 并复制。</div>
            <div>2. <strong>第一台设备（电脑）</strong>：粘贴 Token，Gist ID 留空，点「<strong>推送到云端</strong>」；会自动生成一串 Gist ID。</div>
            <div>3. <strong>第二台设备（手机）</strong>：打开同一网页，填入同样的 <strong>Token + Gist ID</strong>，点「<strong>从云端拉取</strong>」即可同步全部词包、进度与错题本！</div>
          </div>
        </div>
      </div>

      <div class="panel">
        <h3 class="subhead" style="margin-bottom:var(--space-sm);">词包管理（内置 + 自定义导入）</h3>
        <div class="table-wrap">
          <table class="data-table">
            <thead>
              <tr><th>词包名称</th><th>类型</th><th>词汇量</th><th>已掌握</th><th>操作</th></tr>
            </thead>
            <tbody id="deck-manager-tbody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <footer style="border-top:var(--hairline);padding-top:var(--space-md);color:var(--on-surface-variant);font-size:0.82rem;display:flex;flex-wrap:wrap;justify-content:space-between;gap:var(--space-sm);">
      <span>统一数据库标准：核心 60 词 + 扩展 33 词（共 93 词）+ 无限自定义导入词包 · 资料来源整合 BBC / VOA / Duolingo / British Council / italki / BEP / 崴浤科技</span>
      <span>支持浏览器本地持久化存储（localStorage）与 JSON 一键备份恢复</span>
    </footer>
  </div>

  <script>
    const BUILTIN_DB = {"UNIFIED_VOCAB": [{"id": "d01", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "confirm", "ipa": "/kənˈfɜːrm/", "pos": "v.", "meaning": "确认、证实", "exEn": "Please confirm your shipping address before we arrange dispatch.", "exZh": "在我们安排发货前，请先确认您的收货地址。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d02", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "arrange", "ipa": "/əˈreɪndʒ/", "pos": "v.", "meaning": "安排、筹备", "exEn": "We will arrange an online meeting for next Tuesday morning.", "exZh": "我们将安排下周二上午进行一次线上会议。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d03", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "available", "ipa": "/əˈveɪləbl/", "pos": "adj.", "meaning": "有空的；现货可用的", "exEn": "Are you available for a quick 10-minute call tomorrow?", "exZh": "您明天有空进行 10 分钟的简短通话吗？", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d04", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "schedule", "ipa": "/ˈskedʒuːl/", "pos": "n. / v.", "meaning": "日程、船期表；预定", "exEn": "The vessel is right on schedule and will arrive on Friday.", "exZh": "船只准点航行，将于周五到港。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d05", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "appreciate", "ipa": "/əˈpriːʃieɪt/", "pos": "v.", "meaning": "感激、感谢", "exEn": "We truly appreciate your prompt feedback and support.", "exZh": "非常感谢您的及时反馈与支持。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d06", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "regarding", "ipa": "/rɪˈɡɑːrdɪŋ/", "pos": "prep.", "meaning": "关于、至于", "exEn": "I'm writing regarding your recent order for 300 units.", "exZh": "我写信是关于您近期订购的 300 台产品。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d07", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "however", "ipa": "/haʊˈevər/", "pos": "adv.", "meaning": "然而、不过（礼貌转折）", "exEn": "I appreciate your offer; however, our budget is quite tight.", "exZh": "感谢您的报价，不过我们的预算非常紧张。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d08", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "therefore", "ipa": "/ˈðerfɔːr/", "pos": "adv.", "meaning": "因此、所以", "exEn": "Material costs rose sharply; therefore, we had to adjust our price.", "exZh": "原材料成本大幅上涨，因此我们不得不调整价格。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d09", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "provide", "ipa": "/prəˈvaɪd/", "pos": "v.", "meaning": "提供、供应", "exEn": "Could you please provide the exact HS code for customs clearance?", "exZh": "您能提供用于清关的准确海关编码吗？", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d10", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "update", "ipa": "/ˌʌpˈdeɪt/", "pos": "v. / n.", "meaning": "更新；最新进展", "exEn": "I'll update you as soon as the container leaves the port.", "exZh": "集装箱一离港我就马上向您更新进展。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d11", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "recommend", "ipa": "/ˌrekəˈmend/", "pos": "v.", "meaning": "推荐、建议", "exEn": "For urgent orders, we recommend shipping by air freight.", "exZh": "对于加急订单，我们建议走空运。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d12", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "prefer", "ipa": "/prɪˈfɜːr/", "pos": "v.", "meaning": "更喜欢、倾向于", "exEn": "Do you prefer FOB Ningbo or CIF Los Angeles?", "exZh": "您更倾向于宁波 FOB 还是洛杉矶 CIF 报价？", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d13", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "clarify", "ipa": "/ˈklærəfaɪ/", "pos": "v.", "meaning": "澄清、进一步说明", "exEn": "Let me clarify the packaging details to avoid any misunderstanding.", "exZh": "让我说明一下包装细节，以免产生误解。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d14", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "attach", "ipa": "/əˈtætʃ/", "pos": "v.", "meaning": "附上（邮件附件）", "exEn": "Please find the revised quotation attached to this email.", "exZh": "修改后的报价单已附在本邮件中，请查收。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d15", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "discuss", "ipa": "/dɪˈskʌs/", "pos": "v.", "meaning": "讨论、商议", "exEn": "Let's discuss the delivery schedule during tomorrow's call.", "exZh": "我们在明天的通话中再商议交货时间表。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d16", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "flexible", "ipa": "/ˈfleksəbl/", "pos": "adj.", "meaning": "灵活的、可变通的", "exEn": "We are flexible on the delivery date if you confirm by Friday.", "exZh": "如果您周五前确认，交货日期我们可以灵活配合。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d17", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "delay", "ipa": "/dɪˈleɪ/", "pos": "n. / v.", "meaning": "延误、推迟", "exEn": "Bad weather caused a two-day delay at the transit port.", "exZh": "恶劣天气导致中转港延误了两天。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d18", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "solution", "ipa": "/səˈluːʃn/", "pos": "n.", "meaning": "解决方案", "exEn": "We aim to find a practical solution that works for both sides.", "exZh": "我们的目标是找到一个对双方都切实可行的方案。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d19", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "urgent", "ipa": "/ˈɜːrdʒənt/", "pos": "adj.", "meaning": "紧急的、加急的", "exEn": "This is an urgent shipment, so please prioritize customs release.", "exZh": "这是一批加急货物，请优先安排报关放行。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "d20", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "daily", "catLabel": "日常高频", "word": "reach out", "ipa": "/riːtʃ aʊt/", "pos": "phr. v.", "meaning": "主动联系、接洽", "exEn": "Mr. Chen suggested I reach out to you regarding your sourcing plans.", "exZh": "陈先生建议我就您的采购计划主动与您联系。", "collocations": "", "synonyms": "", "topic": "daily", "source": "核心60词"}, {"id": "t01", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Inquiry", "ipa": "/ɪnˈkwaɪəri/", "pos": "n.", "meaning": "询盘、询价", "exEn": "Thank you for your inquiry about our stainless steel valves.", "exZh": "感谢您对我们不锈钢阀门的询盘。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t02", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Quotation", "ipa": "/kwoʊˈteɪʃn/", "pos": "n.", "meaning": "报价、报价单", "exEn": "Our formal quotation is valid for 30 days from today.", "exZh": "我们的正式报价自今日起 30 天内有效。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t03", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "T/T (Telegraphic Transfer)", "ipa": "/ˌtiː ˈtiː/", "pos": "abbr.", "meaning": "电汇（外贸最常见付款方式）", "exEn": "Our standard term is 30% T/T deposit and 70% balance before shipment.", "exZh": "我们的标准条款是 30% 电汇预付定金，70% 发货前付清尾款。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t04", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "L/C (Letter of Credit)", "ipa": "/ˌel ˈsiː/", "pos": "abbr.", "meaning": "信用证（银行担保付款）", "exEn": "For orders over $50,000, we also accept an irrevocable L/C at sight.", "exZh": "对于超过 5 万美元的订单，我们也接受不可撤销即期信用证。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t05", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "MOQ", "ipa": "/ˌem oʊ ˈkjuː/", "pos": "abbr.", "meaning": "最小起订量（Minimum Order Quantity）", "exEn": "The MOQ for customized logo packaging is 500 pieces.", "exZh": "定制商标包装的最小起订量为 500 件。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t06", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Lead Time", "ipa": "/ˈliːd taɪm/", "pos": "n. phr.", "meaning": "交货期、生产周期", "exEn": "The production lead time is around 25 days after receiving your deposit.", "exZh": "收到您的定金后，生产交货期约为 25 天。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t07", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Proforma Invoice (PI)", "ipa": "/prəˈfɔːrmə ˈɪnvɔɪs/", "pos": "n. phr.", "meaning": "形式发票（用于客户付款/开证）", "exEn": "Please check the attached PI and arrange the 30% deposit when ready.", "exZh": "请核对随附的形式发票，确认后请安排 30% 定金。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t08", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Commercial Invoice (CI)", "ipa": "/kəˈmɜːrʃl ˈɪnvɔɪs/", "pos": "n. phr.", "meaning": "商业发票（清关核心单证）", "exEn": "The commercial invoice must show the exact declared value for customs.", "exZh": "商业发票必须列明用于报关的准确申报货值。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t09", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Packing List (PL)", "ipa": "/ˈpækɪŋ lɪst/", "pos": "n. phr.", "meaning": "装箱单（列明箱数、毛重/净重、体积）", "exEn": "We'll send you the packing list and commercial invoice once loading finishes.", "exZh": "装柜完成后我们会把装箱单和商业发票发给您。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t10", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Sample", "ipa": "/ˈsæmpl/", "pos": "n.", "meaning": "样品", "exEn": "We can ship a free sample within 3 working days for your quality test.", "exZh": "我们可以在 3 个工作日内寄出免费样品供您测试质量。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t11", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Specification", "ipa": "/ˌspesɪfɪˈkeɪʃn/", "pos": "n.", "meaning": "产品规格、技术参数（常简写 Spec）", "exEn": "Could you confirm the voltage and plug specifications for your market?", "exZh": "请您确认贵国市场所需的电压和插头规格好吗？", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t12", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Unit Price", "ipa": "/ˈjuːnɪt praɪs/", "pos": "n. phr.", "meaning": "单价", "exEn": "If you increase the quantity to 2,000 sets, we can lower the unit price.", "exZh": "如果您将数量增加到 2,000 套，我们可以降低单价。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t13", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Discount", "ipa": "/ˈdɪskaʊnt/", "pos": "n.", "meaning": "折扣、优惠", "exEn": "We can offer a 5% volume discount on annual contracts.", "exZh": "年度合同我们可以提供 5% 的批量折扣。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t14", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Deposit", "ipa": "/dɪˈpɒzɪt/", "pos": "n.", "meaning": "定金、预付款", "exEn": "Production will start immediately upon receipt of the 30% deposit.", "exZh": "一收到 30% 定金，工厂就会立即排产。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t15", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Balance", "ipa": "/ˈbæləns/", "pos": "n.", "meaning": "尾款、余款", "exEn": "The 70% balance is payable against the copy of the Bill of Lading.", "exZh": "70% 的尾款需凭海运提单副本支付。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t16", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "OEM", "ipa": "/ˌoʊ iː ˈem/", "pos": "abbr.", "meaning": "代工生产、贴牌制造", "exEn": "We supply OEM components for several European equipment brands.", "exZh": "我们为多家欧洲设备品牌提供 OEM 代工零部件。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t17", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Warranty", "ipa": "/ˈwɔːrənti/", "pos": "n.", "meaning": "质保、保修期", "exEn": "All machines come with a 12-month warranty from the B/L date.", "exZh": "所有机器自提单日期起均享有 12 个月质保。", "collocations": "extended warranty / warranty coverage", "synonyms": "guarantee (保证)", "topic": "negotiation", "source": "核心60词（已融合拓展）"}, {"id": "t18", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Negotiate", "ipa": "/nɪˈɡoʊʃieɪt/", "pos": "v.", "meaning": "谈判、协商", "exEn": "We're open to negotiating payment terms for long-term partners.", "exZh": "对于长期合作伙伴，我们愿意协商更灵活的付款条款。", "collocations": "", "synonyms": "", "topic": "trade", "source": "核心60词"}, {"id": "t19", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Concession", "ipa": "/kənˈseʃn/", "pos": "n.", "meaning": "让步、妥协", "exEn": "We are prepared to make that concession if you confirm by Thursday.", "exZh": "如果您能在周四前确认，我们愿意做出这项让步。", "collocations": "make a concession / conditional concession / seek concessions", "synonyms": "compromise (折中), trade-off (权衡交换)", "topic": "negotiation", "source": "核心60词（已融合拓展）"}, {"id": "t20", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "trade", "catLabel": "外贸商务", "word": "Tolerance", "ipa": "/ˈtɒlərəns/", "pos": "n.", "meaning": "公差、容许误差", "exEn": "Selected models can achieve cutting tolerance up to ±0.1mm.", "exZh": "指定型号的切割公差精度可达 ±0.1 毫米。", "collocations": "cutting tolerance / tight tolerance", "synonyms": "precision (精度), margin of error (误差范围)", "topic": "email", "source": "核心60词（已融合拓展）"}, {"id": "l01", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "Incoterms", "ipa": "/ˈɪnkəʊtɜːmz/", "pos": "n.", "meaning": "国际贸易术语解释通则（如 FOB/CIF/DDP）", "exEn": "Please specify which Incoterms rule you prefer for this shipment.", "exZh": "请明确这票货您希望采用哪种国际贸易术语。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l02", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "FOB (Free On Board)", "ipa": "/ˌef oʊ ˈbiː/", "pos": "abbr.", "meaning": "装运港船上交货（卖方负责港前及装船）", "exEn": "Under FOB Shanghai, the buyer arranges and pays for ocean freight.", "exZh": "在 FOB 上海条款下，由买方安排并支付海运费。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l03", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "CIF", "ipa": "/ˌsiː aɪ ˈef/", "pos": "abbr.", "meaning": "成本、保险费加运费（目的港到岸价）", "exEn": "Could you quote CIF Hamburg including marine insurance?", "exZh": "请问能报包含海运保险在内的汉堡 CIF 价吗？", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l04", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "DDP", "ipa": "/ˌdiː diː ˈpiː/", "pos": "abbr.", "meaning": "完税后交货（双清包税门到门）", "exEn": "Amazon FBA sellers often prefer DDP terms to avoid customs hassle.", "exZh": "亚马逊 FBA 卖家通常偏爱 DDP 条款以省去清关麻烦。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l05", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "EXW (Ex Works)", "ipa": "/ˌiː eks ˈdʌbljuː/", "pos": "abbr.", "meaning": "工厂交货（买方承担全部运输与清关）", "exEn": "EXW price only covers the goods at our factory gate.", "exZh": "EXW 价格仅包含我们工厂门口交货的货值。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l06", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "B/L (Bill of Lading)", "ipa": "/ˌbiː ˈel/", "pos": "abbr.", "meaning": "海运提单（货权凭证）", "exEn": "We will release the telex B/L as soon as the balance arrives.", "exZh": "尾款一到账，我们就立即安排电放提单。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l07", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "AWB (Air Waybill)", "ipa": "/ˌeɪ ˈdʌbljuː ˈbiː/", "pos": "abbr.", "meaning": "空运提单（空运货运凭证）", "exEn": "Please check the draft AWB and confirm the consignee details.", "exZh": "请核对空运提单草稿，并确认收货人信息。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l08", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "FCL", "ipa": "/ˌef siː ˈel/", "pos": "abbr.", "meaning": "整箱货（Full Container Load）", "exEn": "Your volume fits one 20GP FCL container nicely.", "exZh": "您的货量刚好能装满一个 20 尺小柜整箱。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l09", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "LCL", "ipa": "/ˌel siː ˈel/", "pos": "abbr.", "meaning": "拼箱货（Less than Container Load）", "exEn": "For 3 CBM of cargo, LCL shipping is much more cost-effective.", "exZh": "3 个方左右的货物，走海运拼箱会划算得多。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l10", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "Customs Clearance", "ipa": "/ˈkʌstəmz ˈklɪrəns/", "pos": "n. phr.", "meaning": "清关、报关放行", "exEn": "Missing certificates may slow down customs clearance at destination.", "exZh": "缺少证书可能会导致目的港清关变慢。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l11", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "THC", "ipa": "/ˌtiː eɪtʃ ˈsiː/", "pos": "abbr.", "meaning": "码头操作费（Terminal Handling Charge）", "exEn": "FOB sellers normally cover origin THC and customs declaration fees.", "exZh": "FOB 卖方通常承担起运港码头操作费和报关费。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l12", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "Demurrage", "ipa": "/dɪˈmɜːrɪdʒ/", "pos": "n.", "meaning": "滞港费（重箱在码头超期堆存费）", "exEn": "Please pick up the container within free days to avoid high demurrage.", "exZh": "请在免箱期内提柜，以免产生高额滞港费。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l13", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "Detention", "ipa": "/dɪˈtenʃn/", "pos": "n.", "meaning": "滞箱费（集装箱在场外超期使用费）", "exEn": "Returning the empty container late will incur daily detention charges.", "exZh": "延迟归还空箱将产生按天计算的滞箱费。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l14", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "ETD", "ipa": "/ˌiː tiː ˈdiː/", "pos": "abbr.", "meaning": "预计离港/开船时间（Estimated Time of Departure）", "exEn": "The vessel ETD is May 18th from Ningbo Port.", "exZh": "这班船预计 5 月 18 日从宁波港开船。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l15", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "ETA", "ipa": "/ˌiː tiː ˈeɪ/", "pos": "abbr.", "meaning": "预计到港时间（Estimated Time of Arrival）", "exEn": "The updated ETA at Rotterdam is June 22nd.", "exZh": "最新预计到达鹿特丹港的时间是 6 月 22 日。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l16", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "Consignee", "ipa": "/ˌkɒnsaɪˈniː/", "pos": "n.", "meaning": "收货人（提单核心栏目）", "exEn": "Please provide the full company name and tax ID of the consignee.", "exZh": "请提供收货人的完整公司名称和税号。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l17", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "Shipper", "ipa": "/ˈʃɪpər/", "pos": "n.", "meaning": "发货人、托运人", "exEn": "Our trading company will be listed as the shipper on the B/L.", "exZh": "提单上的发货人栏目将显示我们外贸公司的名称。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l18", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "Freight Forwarder", "ipa": "/freɪt ˈfɔːrwərdər/", "pos": "n. phr.", "meaning": "货运代理（货代）", "exEn": "Please share your nominated freight forwarder's contact details.", "exZh": "请发一下您指定货代的联系方式。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l19", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "HS Code", "ipa": "/ˌeɪtʃ ˈes koʊd/", "pos": "n. phr.", "meaning": "海关编码（商品归类税号）", "exEn": "The importer uses the HS code to check import duty rates.", "exZh": "进口商用海关编码来核查目的国进口关税税率。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "l20", "deckId": "builtin_core", "deckName": "内置核心词库", "cat": "logistics", "catLabel": "货代物流", "word": "POL / POD", "ipa": "/ˌpiː oʊ ˈel/", "pos": "abbr.", "meaning": "装货港 / 卸货港（Port of Loading / Discharge）", "exEn": "Please confirm both POL and POD before we book vessel space.", "exZh": "在我们订舱前，请先确认装货港和卸货港。", "collocations": "", "synonyms": "", "topic": "logistics", "source": "核心60词"}, {"id": "x01", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "proposal", "ipa": "/prəˈpəʊzəl/", "pos": "n.", "meaning": "提议；合作提案；报价方案", "exEn": "We've reviewed your proposal and we have a few points we'd like to explore with you.", "exZh": "我们已经审阅了贵方的提案，有几个要点想与您进一步探讨。", "collocations": "business proposal / make a proposal / review a proposal", "synonyms": "offer (报价), suggestion (建议)", "topic": "email", "source": "扩展33词"}, {"id": "x02", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "daily", "catLabel": "日常高频", "word": "relevant", "ipa": "/ˈreləvənt/", "pos": "adj.", "meaning": "相关的；切题的", "exEn": "I came across your EV charging projects and thought our OEM connector solutions may be relevant to your work.", "exZh": "我看到了贵司的电动车充电项目，认为我们的 OEM 连接器方案或许与您的工作相关。", "collocations": "be relevant to / relevant information", "synonyms": "applicable (适用的), related (关联的)", "topic": "email", "source": "扩展33词"}, {"id": "x03", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "footprint", "ipa": "/ˈfʊtprɪnt/", "pos": "n.", "meaning": "占地面积；（设备）占用空间", "exEn": "Compared with conventional systems, the new model offers a smaller footprint and easier filter replacement.", "exZh": "与传统系统相比，新款机型占地面积更小，且滤芯更换更简便。", "collocations": "smaller footprint / compact footprint", "synonyms": "space requirement (空间需求), size (尺寸)", "topic": "email", "source": "扩展33词"}, {"id": "x04", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "scalable", "ipa": "/ˈskeɪləbəl/", "pos": "adj.", "meaning": "可扩展的；可按规模调整的", "exEn": "The new model offers scalable output capacity for growing operations.", "exZh": "该新款机型可为不断扩展的业务提供灵活可扩展的产出能力。", "collocations": "scalable output capacity / scalable solution", "synonyms": "expandable (可扩充的), flexible (灵活的)", "topic": "email", "source": "扩展33词"}, {"id": "x05", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "sourcing", "ipa": "/ˈsɔːsɪŋ/", "pos": "n.", "meaning": "采购；供应商寻源", "exEn": "Mr. Chen suggested I reach out to you regarding your sourcing plans for custom metal parts.", "exZh": "陈先生建议我就贵司定制金属件的采购寻源计划与您联系。", "collocations": "material sourcing / sourcing plans / sourcing suppliers", "synonyms": "procurement (采购), purchasing (购买)", "topic": "purchasing", "source": "扩展33词"}, {"id": "x06", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "daily", "catLabel": "日常高频", "word": "appropriate", "ipa": "/əˈprəʊpriət/", "pos": "adj.", "meaning": "合适的；恰当的", "exEn": "Would you mind directing me to the appropriate person?", "exZh": "请问您是否方便帮我转介给负责此事的合适联系人？", "collocations": "appropriate person / appropriate register", "synonyms": "suitable (合适的), right contact (正确窗口)", "topic": "email", "source": "扩展33词"}, {"id": "x07", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "etiquette", "ipa": "/ˈetɪket/", "pos": "n.", "meaning": "礼仪；商务规范", "exEn": "Be sure to follow these fundamental rules on email etiquette when writing to clients.", "exZh": "给客户写邮件时，务必遵循这些基础的邮件礼仪规范。", "collocations": "email etiquette / business etiquette", "synonyms": "protocol (礼节规范), manners (礼貌)", "topic": "bc_email", "source": "扩展33词"}, {"id": "x08", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "proofreading", "ipa": "/ˈpruːfriːdɪŋ/", "pos": "n.", "meaning": "校对；审校拼写与语法", "exEn": "Spelling errors make a poor impression, so careful proofreading before sending is essential.", "exZh": "拼写错误会给人留下糟糕印象，因此发送前仔细校对至关重要。", "collocations": "careful proofreading / check for typos", "synonyms": "editing (编辑), reviewing (复核)", "topic": "bc_email", "source": "扩展33词"}, {"id": "x09", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "daily", "catLabel": "日常高频", "word": "arrangements", "ipa": "/əˈreɪndʒmənts/", "pos": "n.", "meaning": "安排；日程约定", "exEn": "In this unit you can practise common phrases used for making arrangements by email.", "exZh": "在本单元中，你可以练习用电子邮件预约和安排日程的常用表达。", "collocations": "make arrangements / arrange a short call", "synonyms": "schedule (日程), plan (计划)", "topic": "bc_email", "source": "扩展33词"}, {"id": "x10", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "enquiries", "ipa": "/ɪnˈkwaɪəriz/", "pos": "n.", "meaning": "询盘；询问；咨询", "exEn": "Where can you practise the polite ways we ask questions and handle enquiries in emails?", "exZh": "在哪里可以练习邮件中礼貌提问与处理客户询盘的方法？", "collocations": "product enquiries / reply to enquiries", "synonyms": "questions (提问), requests (请求)", "topic": "bc_email", "source": "扩展33词"}, {"id": "x11", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "formalize", "ipa": "/ˈfɔːməlaɪz/", "pos": "v.", "meaning": "使正式化；正式签署确立", "exEn": "If two parties want to formalize an agreement in writing, they sign a contract or lease.", "exZh": "如果双方希望以书面形式正式确立协议，通常会签署合同或租约。", "collocations": "formalize an agreement / put it in writing", "synonyms": "finalize (敲定), sign a deal (签约)", "topic": "collab", "source": "扩展33词"}, {"id": "x12", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "objection", "ipa": "/əbˈdʒekʃən/", "pos": "n.", "meaning": "异议；反对意见", "exEn": "The skill in handling objections is acknowledging them without conceding ground you need to hold.", "exZh": "处理异议的技巧在于先认可对方顾虑，同时不轻易放弃己方必须守住的底线。", "collocations": "handle objections / probe the objection", "synonyms": "concern (顾虑), pushback (抵触)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x13", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "rationale", "ipa": "/ˌræʃəˈnɑːl/", "pos": "n.", "meaning": "基本原理；理由依据", "exEn": "Our position is X, and here's the rationale behind it.", "exZh": "我方的立场是 X，以下是背后的具体依据与原因。", "collocations": "rationale behind / clear rationale", "synonyms": "reasoning (推理), justification (正当理由)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x14", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "register", "ipa": "/ˈredʒɪstər/", "pos": "n.", "meaning": "语域；正式与礼貌程度", "exEn": "Choosing the wrong register in a live negotiation can create unnecessary friction.", "exZh": "在现场谈判中选错礼貌语域可能会引发不必要的摩擦。", "collocations": "professional register / relax register", "synonyms": "tone (语气), formality (正式度)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x15", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "hedging", "ipa": "/ˈhedʒɪŋ/", "pos": "n.", "meaning": "委婉措辞；留有余地的表达", "exEn": "Negotiation English relies heavily on conditional structures and hedging such as \"we'd be prepared to consider\".", "exZh": "谈判英语高度依赖条件句与委婉措辞，例如“我们愿意考虑……”。", "collocations": "hedging language / softened firmness", "synonyms": "softening (缓和语气), indirect phrasing (委婉表达)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x16", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "ceiling", "ipa": "/ˈsiːlɪŋ/", "pos": "n.", "meaning": "（价格或预算）上限", "exEn": "Our ceiling is X per unit. That's firm for this contract.", "exZh": "我方的单价上限是 X。就本份合同而言这是底线。", "collocations": "budget ceiling / price ceiling", "synonyms": "upper limit (上限), cap (封顶)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x17", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "liability cap", "ipa": "/ˌlaɪəˈbɪləti kæp/", "pos": "phrase", "meaning": "责任上限（合同赔偿限额）", "exEn": "The liability cap in section 7 is lower than our standard.", "exZh": "第七条中的责任上限低于我方的标准要求。", "collocations": "raise the liability cap / contract value", "synonyms": "indemnity limit (赔偿限额)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x18", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "collaboration", "ipa": "/kəˌlæbəˈreɪʃən/", "pos": "n.", "meaning": "协作；合作共赢", "exEn": "According to Fisher and Ury, collaboration is the key to negotiating successfully.", "exZh": "根据费希尔和尤里的观点，协作是成功谈判的关键。", "collocations": "role of collaboration / collaborative scenario", "synonyms": "cooperation (合作), partnership (伙伴关系)", "topic": "collab", "source": "扩展33词"}, {"id": "x19", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "compromise", "ipa": "/ˈkɒmprəmaɪz/", "pos": "n.", "meaning": "妥协；折中方案", "exEn": "If they focus only on compromise, each side gets half of what they wanted and neither is fully satisfied.", "exZh": "若只着眼于各退一步的折中，双方各自只得到一半想要的东西，谁都不会完全满意。", "collocations": "propose a compromise / reach a compromise", "synonyms": "middle ground (折中点), concession (让步)", "topic": "collab", "source": "扩展33词"}, {"id": "x20", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "logistics", "catLabel": "货代物流", "word": "turnaround time", "ipa": "/ˈtɜːrnəraʊnd taɪm/", "pos": "phrase", "meaning": "周转时间；交货周期", "exEn": "At a trade show, you can ask potential suppliers about their capabilities and turnaround time.", "exZh": "在展会上，你可以询问潜在供应商的产能与交货周期。", "collocations": "fast turnaround time / production capabilities", "synonyms": "lead time (交期)", "topic": "purchasing", "source": "扩展33词"}, {"id": "x21", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "logistics", "catLabel": "货代物流", "word": "tariff", "ipa": "/ˈtærɪf/", "pos": "n.", "meaning": "关税", "exEn": "After Jenny talks about tariffs, Adam asks about their delivery schedule.", "exZh": "在珍妮谈到关税问题后，亚当进一步询问了交货安排。", "collocations": "import tariffs / tariff impact", "synonyms": "customs duty (海关税)", "topic": "purchasing", "source": "扩展33词"}, {"id": "x22", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "logistics", "catLabel": "货代物流", "word": "penalty", "ipa": "/ˈpenəlti/", "pos": "n.", "meaning": "违约金；逾期罚则", "exEn": "Because delivery and quality are so important, you'll also want to discuss penalties.", "exZh": "由于交期和质量至关重要，你还需要与供应商协商违约罚则。", "collocations": "late delivery penalty / agree on penalties", "synonyms": "fine (罚款), liquidated damages (违约赔偿)", "topic": "purchasing", "source": "扩展33词"}, {"id": "x23", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "profit margin", "ipa": "/ˈprɒfɪt ˈmɑːdʒɪn/", "pos": "phrase", "meaning": "利润率", "exEn": "Bad purchasing decisions can impact profit margins, efficiency, and quality.", "exZh": "糟糕的采购决策会影响利润率、运营效率与产品质量。", "collocations": "improve profit margins / thin margin", "synonyms": "gross margin (毛利)", "topic": "purchasing", "source": "扩展33词"}, {"id": "x24", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "trade-off", "ipa": "/ˈtreɪd ɒf/", "pos": "phrase", "meaning": "权衡；条件交换", "exEn": "We discuss, persuade, and make trade-offs all in the name of closing the deal.", "exZh": "为了促成交易，我们会不断沟通、说服并做出条件交换。", "collocations": "make trade-offs / clear trade-off", "synonyms": "exchange (交换), balance (平衡)", "topic": "purchasing", "source": "扩展33词"}, {"id": "x25", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "consistent", "ipa": "/kənˈsɪstənt/", "pos": "adj.", "meaning": "一贯的；稳定的", "exEn": "Our team supports both flexible production needs and consistent quality standards.", "exZh": "我们团队既能满足柔性生产需求，也能保持始终如一的品质标准。", "collocations": "consistent quality / consistent accuracy", "synonyms": "steady (稳定的), reliable (可靠的)", "topic": "email", "source": "扩展33词"}, {"id": "x26", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "daily", "catLabel": "日常高频", "word": "fluency", "ipa": "/ˈfluːənsi/", "pos": "n.", "meaning": "流利度；表达自如", "exEn": "Negotiation fluency comes from drilling underlying patterns until they feel instinctive.", "exZh": "谈判流利度源于反复操练底层句型，直到能够脱口而出。", "collocations": "build fluency / speaking fluency", "synonyms": "proficiency (熟练度)", "topic": "daily", "source": "扩展33词"}, {"id": "x27", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "daily", "catLabel": "日常高频", "word": "instinctive", "ipa": "/ɪnˈstɪŋktɪv/", "pos": "adj.", "meaning": "本能的；条件反射式的", "exEn": "In a live negotiation, the language needs to be instinctive, not just familiar.", "exZh": "在现场谈判中，语言必须练到本能反应，而不仅仅是看着眼熟。", "collocations": "become instinctive / instinctive response", "synonyms": "automatic (自动化的), natural (自然的)", "topic": "daily", "source": "扩展33词"}, {"id": "x28", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "daily", "catLabel": "日常高频", "word": "bite-sized", "ipa": "/ˈbaɪt saɪzd/", "pos": "adj.", "meaning": "短小精悍的；碎片化易消化的", "exEn": "With quick, bite-sized lessons, you can gain real-world communication skills daily.", "exZh": "通过短小精悍的每日课程，你可以逐步掌握真实世界的沟通技能。", "collocations": "bite-sized lessons / daily routine", "synonyms": "short and focused (短而聚焦的)", "topic": "daily", "source": "扩展33词"}, {"id": "x29", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "daily", "catLabel": "日常高频", "word": "pronunciation", "ipa": "/prəˌnʌnsiˈeɪʃən/", "pos": "n.", "meaning": "发音；读音", "exEn": "If people regularly misunderstand you, targeted pronunciation feedback earns its cost fastest.", "exZh": "如果别人经常听不懂你的话，针对性的发音纠错最值得投入。", "collocations": "pronunciation feedback / clear pronunciation", "synonyms": "articulation (清晰吐字)", "topic": "daily", "source": "扩展33词"}, {"id": "x30", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "provided that", "ipa": "/prəˈvaɪdɪd ðæt/", "pos": "phrase", "meaning": "前提是……；只要……", "exEn": "We could offer a better unit price, provided that you confirm the annual volume.", "exZh": "我们可以提供更优单价，前提是贵方确认年度采购量。", "collocations": "offer X provided that / conditional proposal", "synonyms": "on condition that (在……条件下)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x31", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "offset by", "ipa": "/ˈɒfset baɪ/", "pos": "phrase", "meaning": "由……来抵消/弥补", "exEn": "That's something we can consider, but it would need to be offset by faster payment terms.", "exZh": "这一点我们可以考虑，但需要用更快的付款条件来对冲平衡。", "collocations": "be offset by / offset the cost", "synonyms": "balanced by (由……平衡)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x32", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "circle back", "ipa": "/ˈsɜːrkəl bæk/", "pos": "phrase", "meaning": "回头再讨论/跟进某一点", "exEn": "I'd like to circle back on one point before we close the agreement.", "exZh": "在敲定协议之前，我想先回头确认其中一个细节。", "collocations": "circle back on one point / circle back later", "synonyms": "revisit (重新讨论), follow up (跟进)", "topic": "negotiation", "source": "扩展33词"}, {"id": "x33", "deckId": "builtin_ext", "deckName": "商务与谈判扩展", "cat": "trade", "catLabel": "外贸商务", "word": "subject to", "ipa": "/ˈsʌbdʒɪkt tuː/", "pos": "phrase", "meaning": "取决于……；以……为准", "exEn": "Subject to putting this in writing and legal sign-off, I think we have a deal.", "exZh": "只要落入书面并经法务签批，我想我们就达成一致了。", "collocations": "subject to final approval / subject to legal sign-off", "synonyms": "depending on (视……而定)", "topic": "negotiation", "source": "扩展33词"}], "DAILY_TASKS": [{"id": "task_vocab", "title": "碎片词库打卡（10 分钟）", "meta": "在 Duolingo 或下方「闪卡工坊」刷 15–20 个高频词汇并标记掌握状态"}, {"id": "task_listen", "title": "慢速精听与跟读（10 分钟）", "meta": "听 1 篇 VOA 慢速英语或 BBC Real Easy English，跟读模仿关键词与断句"}, {"id": "task_speak", "title": "低压力开口输出（5 分钟）", "meta": "用英语大声自述手头工作 3 句话，或在 AI 语音/语言交换平台练习 1 段对话"}, {"id": "task_trade", "title": "外贸实战句套用（5 分钟）", "meta": "朗读 1 封开发信模板或 1 个谈判阶段话术，把关键句替换成自己的产品名"}], "DAILY_PHRASES": [{"cat": "greeting", "catLabel": "自我介绍与寒暄", "en": "Hi, I'm Kevin from ABC Tech in China. Nice to meet you.", "ipa": "/haɪ aɪm ˈkevɪn frəm eɪ biː siː tek ɪn ˈtʃaɪnə/", "zh": "你好，我是来自中国 ABC 科技的 Kevin，很高兴认识你。", "tip": "外贸破冰万能句：名字 + 公司名 + 国家，简短直接即可。"}, {"cat": "greeting", "catLabel": "自我介绍与寒暄", "en": "How is everything going on your side this week?", "ipa": "/haʊ ɪz ˈevriθɪŋ ˈɡoʊɪŋ ɒn jʊr saɪd ðɪs wiːk/", "zh": "你那边这周一切都还顺利吗？", "tip": "比教科书式的 \"How are you? I'm fine, thank you\" 更自然。"}, {"cat": "schedule", "catLabel": "电话与预约时间", "en": "Would you be open to a 15-minute video call next Tuesday?", "ipa": "/wʊd juː biː ˈoʊpən tuː ə ˌfɪfˈtiːn ˈmɪnɪt ˈvɪdioʊ kɔːl/", "zh": "下周二方便安排一个 15 分钟的视频通话吗？", "tip": "用 \"Would you be open to...\" 比 \"Can we have...\" 更委婉专业。"}, {"cat": "schedule", "catLabel": "电话与预约时间", "en": "Please let me know what time works best for you.", "ipa": "/pliːz let miː noʊ wʌt taɪm wɜːrks best fɔːr juː/", "zh": "请告诉我哪个时间对你最方便。", "tip": "把选择权交给客户，大幅提高回复率。"}, {"cat": "clarify", "catLabel": "听不清与请求确认", "en": "Sorry, could you say that again a little slower, please?", "ipa": "/ˈsɒri kʊd juː seɪ ðæt əˈɡen ə ˈlɪtl ˈsloʊər pliːz/", "zh": "不好意思，您能再说慢一点吗？", "tip": "基础薄弱时千万别硬猜，礼貌请对方放慢语速是完全正常的。"}, {"cat": "clarify", "catLabel": "听不清与请求确认", "en": "Just to double-check, do you mean 500 pieces by Friday?", "ipa": "/dʒʌst tuː ˈdʌbl tʃek duː juː miːn faɪv ˈhʌndrəd ˈpiːsɪz/", "zh": "为了再次确认，您的意思是周五前要 500 件对吗？", "tip": "外贸/货代核对数量、港口或日期的保命句，避免理解偏差。"}, {"cat": "thanks", "catLabel": "表达感谢与跟进", "en": "Thank you for your quick reply. I really appreciate it.", "ipa": "/θæŋk juː fɔːr jʊr kwɪk rɪˈplaɪ aɪ ˈrɪəli əˈpriːʃieɪt ɪt/", "zh": "感谢您的快速回复，非常感激。", "tip": "\"appreciate it\" 是商务场景中比单纯 \"thank you\" 更显专业的高频表达。"}, {"cat": "thanks", "catLabel": "表达感谢与跟进", "en": "I'll send you the updated details shortly.", "ipa": "/aɪl send juː ði ˌʌpˈdeɪtɪd ˈdiːteɪlz ˈʃɔːrtli/", "zh": "我很快会把更新后的详细信息发给您。", "tip": "收到客户要求报价或改单时，先用这句稳住对方，再整理资料。"}], "CORE_PATTERNS": [{"id": "p1", "topic": "email", "en": "Would you be open to a 15-minute video call next week to discuss how we may support your projects?", "zh": "下周是否方便安排 15 分钟视频通话，探讨我们如何协助贵司项目？"}, {"id": "p2", "topic": "email", "en": "I came across your company while researching suppliers in the outdoor products industry.", "zh": "我在调研户外用品行业供应商时关注到了贵公司。"}, {"id": "p3", "topic": "email", "en": "Who would be the best person to speak with about material sourcing within your company?", "zh": "请问贵司负责材料采购的合适对接人是哪位？"}, {"id": "p4", "topic": "email", "en": "It was a pleasure meeting you at Taipei Pack last week.", "zh": "上周在台北国际包装展上很高兴见到您。"}, {"id": "p5", "topic": "negotiation", "en": "Our goal today is to find an arrangement that works well for both sides.", "zh": "我们今天的目标是找到一个对双方都行之有效的合作方案。"}, {"id": "p6", "topic": "negotiation", "en": "We'd be prepared to move on X if we could agree on Y.", "zh": "如果双方能在 Y 上达成一致，我们愿意在 X 上做出调整。"}, {"id": "p7", "topic": "negotiation", "en": "I appreciate the offer. However, we were expecting something closer to...", "zh": "感谢贵方报价。不过，我们预期的价格更接近于……"}, {"id": "p8", "topic": "negotiation", "en": "I'm afraid that doesn't quite work for us because of our budget ceiling.", "zh": "恐怕这个方案对我们不太可行，因为超出了我们的预算上限。"}, {"id": "p9", "topic": "negotiation", "en": "I understand your concern about the timeline. Let me address that directly.", "zh": "我理解您对交期的顾虑。让我直接针对这一点为您说明。"}, {"id": "p10", "topic": "negotiation", "en": "If we could resolve X, would you be comfortable moving forward on Y?", "zh": "如果我们能解决 X 问题，您是否愿意继续推进 Y？"}, {"id": "p11", "topic": "negotiation", "en": "We're flexible on the timeline, but we'd need something in return on payment terms.", "zh": "我们在时间表上可以灵活配合，但希望在付款条件上得到相应回报。"}, {"id": "p12", "topic": "negotiation", "en": "So, to confirm: you'll do X and we'll do Y. Does that reflect your understanding?", "zh": "那么确认一下：贵方负责 X，我方负责 Y。这与您的理解一致吗？"}, {"id": "p13", "topic": "negotiation", "en": "Following our conversation, I understand the agreed terms are...", "zh": "根据我们刚才的沟通，我理解双方达成的条款如下……"}, {"id": "p14", "topic": "collab", "en": "One person's win doesn't have to equal another person's loss.", "zh": "一方的胜利并不一定意味着另一方的损失。"}, {"id": "p15", "topic": "bc_email", "en": "Please let me know if this does not reflect your understanding.", "zh": "如果上述内容与您的理解有出入，请随时告知我。"}, {"id": "p16", "topic": "purchasing", "en": "We don't have much room to move on the unit price, but tell me more about your constraints.", "zh": "我们在单价上调整空间不大，但请告诉我更多关于贵方的预算限制。"}, {"id": "p17", "topic": "daily", "en": "I'm currently practicing my daily English routine for 15 minutes every morning.", "zh": "我目前每天早上都会坚持做 15 分钟的日常英语练习。"}, {"id": "p18", "topic": "daily", "en": "Could you repeat that a bit more slowly? I want to make sure I caught every detail.", "zh": "您能说得稍微慢一点吗？我想确认自己听清了每一个细节。"}], "EMAIL_TEMPLATES": {"solution": {"subject": "Improve Cutting Efficiency with {{company}} {{product}}", "body": "Hi {{recipient}},\n\nMy name is {{sender}} from {{company}}. We specialize in {{product}} for efficient and accurate production.\n\nI noticed that many manufacturers face challenges such as slow processing speed, inconsistent accuracy, and high labor dependence in daily production. These issues can limit productivity and increase operational costs.\n\nOur {{product}} are designed to improve efficiency through stable control, precise performance, and reduced manual operation. Selected models can achieve tolerance up to ±0.1mm, depending on operating conditions.\n\nWould you be open to a short 15-minute call next week to see if our solutions could support your operation?\n\nBest regards,\n{{sender}}\nSales Manager | {{company}}\nTel: +86-574-8888-8888", "annotations": [{"title": "① 痛点导向主旨", "desc": "直接写明能帮客户解决什么问题（Improve Efficiency），控制在 6–10 词内，不写空泛的 Cooperation Proposal。"}, {"title": "② 简短自我介绍", "desc": "只交代名字、公司与核心产品，不堆砌公司历史和成立年份。"}, {"title": "③ 指出行业常见痛点", "desc": "列举客户在日常生产中最在意的效率、精度与人工成本问题，引发共鸣。"}, {"title": "④ 量化证据与低门槛邀约", "desc": "给出 ±0.1mm 等可验证优势，最后仅请求 15 分钟短通话，降低对方心理负担。"}]}, "tradeshow": {"subject": "Great Meeting You at the Trade Show — {{company}}", "body": "Hi {{recipient}},\n\nIt was a pleasure meeting you at the exhibition last week. I enjoyed hearing about your upcoming production line and expansion plans.\n\nAs discussed at our booth, {{company}} provides {{product}} designed for stable high-speed operation and flexible specifications. Our systems support a wide range of formats and help improve efficiency in mass production environments.\n\nI believe some of our solutions could be a good fit for your upcoming projects. If helpful, I would be happy to send product details or arrange a short online meeting to continue the discussion.\n\nBest regards,\n{{sender}}\n{{company}}", "annotations": [{"title": "① 主旨直带展会背景", "desc": "收件人每天收到大量邮件，主旨写明 \"Great Meeting You\" 能瞬间唤起记忆。"}, {"title": "② 复述当时交谈细节", "desc": "开头提及对方在展会上谈到的产线或扩产计划，证明不是群发广告。"}, {"title": "③ 延展对应解决方案", "desc": "把产品特点与对方当时关心的场景（高稳定性、多规格兼容）绑定。"}, {"title": "④ 双选项温和跟进", "desc": "提供「发资料」或「约短会」两个轻松选项，方便客户按自己节奏回复。"}]}, "newproduct": {"subject": "New Compact Solution for Your Projects — {{company}}", "body": "Hi {{recipient}},\n\nI wanted to share a new product update that may be relevant to your business. {{company}} has recently launched upgraded {{product}} designed for companies that need reliable performance with limited space.\n\nCompared with conventional models, the new version offers a smaller footprint, easier maintenance, and scalable output capacity for growing operations. It has already received strong interest from commercial users.\n\nIf you would like, I'd be happy to send the full specifications, pricing, or discuss whether it fits your current projects.\n\nBest regards,\n{{sender}}\n{{company}}", "annotations": [{"title": "① 主旨突出「新品/新趋势」", "desc": "用 New / Compact 等具体卖点吸引收件人，避免推销式感叹号。"}, {"title": "② 围绕客户利益对比升级点", "desc": "与传统型号对比占地面积、维护便利性与产能扩展，帮客户省钱省空间。"}, {"title": "③ 附带市场反馈背书", "desc": "轻描淡写提及已收到商业用户的积极反馈，建立初步信任。"}, {"title": "④ 顺势引出规格与报价", "desc": "询问是否需要 Full specifications & pricing，自然推进到询盘环节。"}]}, "referral": {"subject": "Mr. Chen Suggested I Reach Out About Your Sourcing Plans", "body": "Hi {{recipient}},\n\nMr. Chen suggested I reach out to you regarding your sourcing plans for {{product}}. He mentioned that your team may be looking for a reliable manufacturing partner.\n\nAt {{company}}, we specialize in customized {{product}} and industrial components. Our team supports both flexible order quantities and consistent quality standards, with experience serving international customers.\n\nIf this is relevant to your current needs, I would be happy to arrange a quick introduction call or send our catalog for your review.\n\nBest regards,\n{{sender}}\n{{company}}", "annotations": [{"title": "① 主旨直接亮出共同联系人", "desc": "熟人名字放在主旨，开信率远高于普通陌生开发信。"}, {"title": "② 第一句即说明引荐原因", "desc": "点明「陈先生提到贵司正在寻找可靠供应商」，瞬间打破陌生戒备。"}, {"title": "③ 强调灵活度与国际经验", "desc": "突出 flexible order quantities 和服务海外客户的经验，打消合作顾虑。"}, {"title": "④ 请求介绍通话或发目录", "desc": "语气礼貌克制，把决定权留给对方。"}]}, "lowpressure": {"subject": "Who Should I Contact About Sourcing {{product}}?", "body": "Hi {{recipient}},\n\nI came across your company while researching partners in your industry, and your product range stood out to me.\n\n{{company}} develops and supplies {{product}} with durable quality and competitive lead times for global brands.\n\nI'm reaching out to ask who would be the best person to contact regarding sourcing and new project development within your company.\n\nI'd appreciate any direction you can share.\n\nBest regards,\n{{sender}}\n{{company}}", "annotations": [{"title": "① 找不到决策人时的破局写法", "desc": "当收件人层级较高或不确定是否对口时，不直接推销报价，而是请求指路。"}, {"title": "② 一句话亮明产品价值", "desc": "点出 durable quality 和 competitive lead times，让收件人知道值得转交。"}, {"title": "③ 低压力小问题 CTA", "desc": "备用问法：Could you please point me to the right contact? / Is there someone on your team who handles this area?"}, {"title": "④ 简短致谢降低回复门槛", "desc": "对方只需回复一个邮箱或转发同事即可完成，极大提升回信率。"}]}, "inquiry": {"subject": "Re: Quotation & Details for {{product}} — {{company}}", "body": "Hi {{recipient}},\n\nThank you for your inquiry regarding our {{product}}. We really appreciate your interest in {{company}}.\n\nPlease find our quotation attached (valid for 30 days) with the key terms below for your reference:\n- MOQ: 500 units per order\n- Lead Time: 20–25 days after deposit confirmation\n- Trade Term: FOB Ningbo / CIF available upon your destination port\n- Payment Term: 30% T/T deposit, 70% balance against copy of B/L\n\nIf you need a sample for quality testing first, please let us know your shipping address and courier account, or we can quote DDP air freight for you.\n\nLooking forward to your feedback.\n\nBest regards,\n{{sender}}\n{{company}}", "annotations": [{"title": "① 感谢询盘建立好感", "desc": "第一时间用 Thank you for your inquiry 回应，展示专业响应速度。"}, {"title": "② 结构化列明四大外贸核心条款", "desc": "用项目符号清晰列出 MOQ（起订量）、Lead Time（交期）、贸易术语（FOB/CIF）与付款方式（T/T + B/L 见提单副本付尾款），客户一眼看懂。"}, {"title": "③ 主动给出「先寄样」选项", "desc": "针对新客户不敢下大单的顾虑，提供寄样或 DDP 空运报价方案。"}, {"title": "④ 明确报价有效期", "desc": "注明 valid for 30 days，既规范又为后续跟进催单留出合理理由。"}]}}, "NEGOTIATION_STAGES": [{"stage": "1. 开场定调（Opening the Negotiation）", "goal": "建立议程、释放合作善意，在亮出底牌前先了解对方核心诉求。", "phrases": [{"en": "Thank you for making the time. I'd like to start by outlining what we're hoping to achieve today.", "fn": "设定今日议程", "zh": "感谢您的时间。我想先简要说明我们今天希望达成的目标。"}, {"en": "I'd like to understand your priorities before presenting our position.", "fn": "先探对方优先级", "zh": "在提出我们的方案前，我想先了解贵方最看重的条件。"}, {"en": "Our goal today is to find an arrangement that works well for both sides.", "fn": "双赢定调", "zh": "我们今天的目标是找到一个对双方都合适的合作方案。"}], "tip": "提示：初次与陌生海外客户谈判默认使用正式（Formal）表达，后续熟悉了再逐步放松语气。"}, {"stage": "2. 报价与提案（Making a Proposal）", "goal": "用「条件句」把己方方案与对方的承诺绑定，保持灵活性。", "phrases": [{"en": "We could offer this price, provided that the order volume reaches 1,000 units.", "fn": "带条件的报价", "zh": "只要订单量达到 1,000 件，我们可以提供这个价格。"}, {"en": "If you were able to commit to quarterly orders, we could look at a better rate.", "fn": "用长期量换单价", "zh": "如果贵司能承诺按季度下单，我们可以考虑更优惠的价格。"}, {"en": "One option we could explore is splitting the shipment into two batches.", "fn": "探索性温和提案", "zh": "我们可以考虑的一个方案是把货物分两批装运。"}], "tip": "提示：核心句型 \"We could do X if you were able to do Y\" 能防止你单方面降价却拿不到任何回报。"}, {"stage": "3. 礼貌还价（Countering an Offer）", "goal": "不直接说 \"No\" 或 \"Not acceptable\"，而是承认对方报价并把对话引向可调整空间。", "phrases": [{"en": "I appreciate the offer. However, we were expecting something closer to $12 per unit.", "fn": "先感谢再还价", "zh": "感谢贵方的报价。不过我们预期的价格更接近每件 12 美元。"}, {"en": "That's a starting point. What flexibility do you have on the payment terms?", "fn": "探寻退让空间", "zh": "这是一个不错的起点。请问在付款条件上还有多少灵活空间？"}, {"en": "I'm afraid that doesn't quite work for us because of rising raw material costs.", "fn": "礼貌拒绝并给理由", "zh": "恐怕这个方案我们目前难以接受，因为原材料成本一直在上涨。"}], "tip": "避坑：不要说 \"That's not acceptable\"（直接关死对话门），改用 \"I'm afraid that doesn't quite work for us\"。"}, {"stage": "4. 处理异议（Handling Objections）", "goal": "先肯定对方担忧的合理性，再核实这是不是真正的卡点，给出应对方案。", "phrases": [{"en": "I understand your concern about lead time. Let me address that directly.", "fn": "共情并正面回应", "zh": "我理解您对交期的担忧，让我直接为您说明。"}, {"en": "Could you help me understand why the warranty period is a concern for you?", "fn": "深挖异议根源", "zh": "您能帮我了解一下，为什么质保期会是贵方主要顾虑吗？"}, {"en": "If we could resolve the shipping delay risk, would you be comfortable moving forward?", "fn": "测试核心卡点", "zh": "如果我们能解决船期延误风险，贵方是否愿意推进订单？"}], "tip": "提示：遇到客户挑刺不要急着辩解，先用 \"That's a fair point.\" 稳住对方情绪。"}, {"stage": "5. 寻求与做出让步（Seeking & Offering Concessions）", "goal": "每一次让步都要是一场「交易（Trade）」，绝不白白送出筹码。", "phrases": [{"en": "We could move on the price if you could meet us on the 40% deposit.", "fn": "条件交换让步", "zh": "如果贵方能接受 40% 预付款，我们可以在价格上让一步。"}, {"en": "If you're able to confirm the order by Friday, we could include free spare parts.", "fn": "限时让步促单", "zh": "如果贵司能在周五前确认订单，我们可以附赠免费备件。"}, {"en": "I'd be willing to take that back to the team and see if there's room to move.", "fn": "争取内部核价时间", "zh": "我愿意把这个条件带回团队商议，看看是否还有调整空间。"}], "tip": "提示：遇到超出权限的砍价，切忌当场答应或当场翻脸，用 \"take that back to the team\" 体面缓冲。"}, {"stage": "6. 成交与书面确认（Closing the Deal）", "goal": "用清晰摘要核对双方权责，并在 24 小时内发英文确认邮件防止扯皮。", "phrases": [{"en": "So, to confirm: you'll handle the customs clearance and we'll cover FOB charges. Does that reflect your understanding?", "fn": "明确核对分工", "zh": "那么确认一下：贵方负责清关，我们承担 FOB 港前费用。这符合您的理解吗？"}, {"en": "Subject to putting this in writing, I think we have a deal.", "fn": "以书面为准成交", "zh": "只要把这些条款落实到书面合同，我想我们就达成一致了。"}, {"en": "Following our conversation, I understand the agreed terms are as follows...", "fn": "会后 24 小时确认信", "zh": "根据我们刚才的沟通，我理解双方达成的条款如下……"}], "tip": "提示：口头达成一致后，务必发邮件总结单价、数量、交期、贸易与付款条款，避免后期出现 \"That's not what I understood\"。"}], "READING_ARTICLES": [{"id": "r_cold_email", "title": "B2B 英文开发信 4 大铁律与 5 大实战情境（崴浤科技指南）", "topic": "email", "sentences": [{"en": "A successful B2B cold email never requires fancy vocabulary; clarity and explicit value dramatically improve open rates.", "zh": "一封成功的 B2B 英文开发信从不需要华丽辞藻；内容清晰、价值明确就能大幅提升开信意愿。"}, {"en": "Keep your subject line between 6 and 10 words, directly stating collaboration direction rather than vague titles like Business Proposal.", "zh": "主旨请控制在 6 到 10 个词以内，直接说明合作方向，避免使用“Business Proposal”这类空泛标题。"}, {"en": "I'm Kevin from ABC Tech in Taiwan; we supply OEM components for EV charging equipment manufacturers.", "zh": "我是来自台湾 ABC Tech 的 Kevin；我们为电动车充电设备制造商提供 OEM 零部件。"}, {"en": "I came across your EV charging projects and thought our OEM connector solutions may be relevant to your work.", "zh": "我关注到贵司的电动车充电项目，认为我们的 OEM 连接器方案或许与您的业务高度相关。"}, {"en": "Selected automatic bandsaw models can achieve cutting tolerance up to ±0.1mm, reducing manual operation and operational costs.", "zh": "部分自动带锯机型号可实现高达 ±0.1 毫米的切割公差，从而减少人工依赖并降低运营成本。"}, {"en": "At trade shows, mention the exhibition name immediately: It was a pleasure meeting you at Taipei Pack last week.", "zh": "展会开发信务必在开头点出展会名称：上周在台北包装展上与您交流非常愉快。"}, {"en": "When launching a new product, highlight real benefits like a smaller footprint, easier filter replacement, and scalable output capacity.", "zh": "新品发布开发信应突出实际优势，例如占地面积更小、滤芯更换更简便以及可扩展的产出能力。"}, {"en": "For busy decision-makers, use a low-pressure request: Who would be the best person to contact regarding material sourcing?", "zh": "面对忙碌的高层或未知窗口，使用低压力提问更容易获回：请问贵司负责材料采购的合适联系人是谁？"}]}, {"id": "r_negotiation_stages", "title": "商务英语谈判六阶段核心策略（italki 谈判指南）", "topic": "negotiation", "sentences": [{"en": "Precision is what moves business negotiations forward; choosing the wrong register can affect the outcome.", "zh": "精准的表达才是推动商务谈判向前的关键；选错礼貌语域可能会直接影响谈判结果。"}, {"en": "In the opening stage, establish the agenda and signal good faith: Our goal today is to find an arrangement that works well for both sides.", "zh": "在开场阶段，先确立议程并释放善意：我们今天的目标是找到对双方都行之有效的合作安排。"}, {"en": "The conditional structure is your most useful tool: We could offer X, provided that you commit to Y.", "zh": "条件句结构是你最有力的工具：只要贵方能承诺 Y，我们就可以提供 X。"}, {"en": "Countering does not mean rejecting; say \"I'm afraid that doesn't quite work for us\" rather than \"That's not acceptable\".", "zh": "还价不等于拒绝；请说“恐怕这对我们不太合适”，而不要生硬地说“这不可接受”。"}, {"en": "When handling objections, validate first: I understand your concern about the timeline. Let me address that directly.", "zh": "处理异议时先表示认可：我理解您对时间表的顾虑。让我直接为您说明。"}, {"en": "Never offer a concession without anything in return; frame every move as a trade-off offset by another term.", "zh": "永远不要毫无条件地单方面让步；把每一次退让都包装成需要对方条款弥补的交换。"}, {"en": "In a live negotiation, phrases like hedging and softened firmness must become instinctive through repeated practice.", "zh": "在实战谈判中，委婉措辞与柔中带刚的表达必须通过反复操练化为本能。"}]}, {"id": "r_orange_quarrel", "title": "协作式谈判与“橘子争端”故事（British Council）", "topic": "collab", "sentences": [{"en": "Many people assume negotiating is either insisting on getting our own way or making a 50 percent compromise.", "zh": "许多人误以为谈判要么是坚持己见强硬取胜，要么是各退一半妥协。"}, {"en": "According to Fisher and Ury in Getting to Yes, collaboration is the real key to negotiating successfully.", "zh": "根据费希尔与尤里在《谈判力》一书中的观点，协作才是成功谈判的真正钥匙。"}, {"en": "Joey and Jenny are arguing over an orange; if they compromise and cut it in half, neither of them is fully satisfied.", "zh": "乔伊和珍妮为争夺一个橘子争吵；如果折中切为两半，两人都只能得到一半，谁都不尽兴。"}, {"en": "By talking openly, they discover Jenny wants the orange peel to make a cake, while Joey only wants to eat the fruit.", "zh": "通过坦诚沟通，他们发现珍妮其实只需要橘皮来做蛋糕，而乔伊只想吃里面的果肉。"}, {"en": "In this collaborative scenario, both sides achieve 100 percent satisfaction without anyone losing.", "zh": "在这个协作双赢的情境中，双方都实现了百分之百的满足，没有任何一方受损。"}, {"en": "Remember that maintaining a good long-term relationship is often one of your core objectives before you formalize a deal.", "zh": "请记住，在正式签署协议前，维护良好的长期合作关系本身往往就是你的核心目标之一。"}]}, {"id": "r_email_etiquette", "title": "商务英语邮件规范与零基础每日习惯（British Council & 双语资源网）", "topic": "bc_email", "sentences": [{"en": "Sending a summary email within 24 hours prevents the common \"that's not what I understood\" situation.", "zh": "会后 24 小时内发送确认摘要邮件，能有效避免常见的“我当时理解的不是这样”的扯皮。"}, {"en": "Organising your writing clearly and careful proofreading ensure spelling errors never make a poor impression.", "zh": "清晰地组织邮件结构并仔细校对，能确保拼写失误不会给海外客户留下糟糕印象。"}, {"en": "For beginners building fluency, combine 15 minutes of daily bite-sized lessons with solo narration and language exchange.", "zh": "对于培养语感的初学者，可将每日 15 分钟短小精悍的课程与自言自语复述及语言交换结合起来。"}, {"en": "Use a simple $0 weekly routine: 10 minutes of AI voice role-play daily, voice notes twice a week, and one live call weekly.", "zh": "执行零成本每周练习计划：每天 10 分钟 AI 语音角色扮演、每周两次语音留言、每周一次真人连线通话。"}]}], "ROLEPLAY_SCENES": [{"id": "rp_price", "title": "供应商价格谈判（italki 实战剧本）", "roleAName": "Buyer（采购方）", "roleBName": "Supplier（供应商）", "lines": [{"role": "A", "en": "Thank you for coming in. We've reviewed your proposal and we'd like to discuss the pricing structure.", "zh": "感谢您的到来。我们已经审阅了贵方的提案，想讨论一下价格结构。"}, {"role": "B", "en": "Of course. We're confident in the value we're offering, but we understand you may have questions.", "zh": "当然可以。我们对所提供的价值很有信心，但也理解您可能会有疑问。"}, {"role": "A", "en": "Your pricing comes in about 15% above what we budgeted for. Is there any flexibility there?", "zh": "贵方的报价比我们的预算高出约 15%。这方面还有调整空间吗？"}, {"role": "B", "en": "I appreciate you being direct. We don't have much room to move on the unit price, but could you tell me more about your budget constraints?", "zh": "感谢您的坦诚。我们在单价上调整余地不大，但您能详细说说贵方的预算限制吗？"}, {"role": "A", "en": "Our ceiling is X per unit. What we can offer in return is a committed 12-month order with quarterly payments.", "zh": "我方的单价上限是 X。作为回报，我们可以承诺 12 个月的长期订单并按季度付款。"}, {"role": "B", "en": "A 12-month commitment changes the picture for us. If you lock in the volume, we could come down to Y per unit.", "zh": "12 个月的订单承诺改变了局面。如果贵方能锁定采购量，我们可以降到单价 Y。"}, {"role": "A", "en": "We could meet you at Z if you're also able to include the extended warranty at no additional cost.", "zh": "如果贵方还能免费包含延保服务，我们可以接受 Z 的价格。"}, {"role": "B", "en": "Let me take that back to my team. If we can confirm by Thursday, would you be comfortable signing the heads of agreement then?", "zh": "我把这个方案带回给团队确认。如果周四前能敲定，届时您方便签署意向协议吗？"}]}, {"id": "rp_contract", "title": "合同条款与责任上限谈判（italki 实战剧本）", "roleAName": "Party A（甲方）", "roleBName": "Party B（乙方）", "lines": [{"role": "A", "en": "We've reviewed the draft contract and we have a few points we'd like to revisit before we sign.", "zh": "我们审阅了合同草案，在签署前有几点希望重新探讨。"}, {"role": "B", "en": "Of course. What are the main concerns?", "zh": "没问题。请问主要的顾虑是什么？"}, {"role": "A", "en": "The liability cap in section 7 is lower than our standard. We'd want to see the cap at 150% of the contract value.", "zh": "第 7 条的责任上限低于我方标准。我们希望将上限提高到合同价值的 150%。"}, {"role": "B", "en": "I'm afraid we can't accept 150% without something in return. If we increase the cap, we'd need a 90-day termination notice rather than 30.", "zh": "如果没有相应条件交换，恐怕我们无法接受 150%。若提高上限，我们需要把解约通知期从 30 天延长到 90 天。"}, {"role": "A", "en": "That's workable on our side. Also, we'd prefer front-loading the first payment to 40% rather than 25%.", "zh": "通知期方面我们这边可行。另外，我们希望把首付款比例从 25% 提高到 40%。"}, {"role": "B", "en": "We could consider 35%. We're not in a position to go to 40% on this project.", "zh": "我们可以考虑 35%。在这个项目上我们无法做到 40%。"}, {"role": "A", "en": "35% works. So: cap at 150%, 90-day notice, first payment at 35%. Shall I send a revised draft?", "zh": "35% 可以。那么确认：150% 责任上限、90 天通知期、首付 35%。我发一份修订稿过去可以吗？"}, {"role": "B", "en": "Yes, let's get that in writing. Subject to legal sign-off, I think we have an agreement.", "zh": "好的，我们落入书面。只要法务部门签批通过，我想我们就达成协议了。"}]}, {"id": "rp_tradeshow", "title": "展会开发与供应商寻源对话（Business English Pod）", "roleAName": "Adam（采购经理）", "roleBName": "Jenny（制造商代表）", "lines": [{"role": "A", "en": "Hello! Your display products really caught my eye. Could you tell me about your manufacturing capabilities?", "zh": "您好！你们展示的产品非常吸引我。能介绍一下贵司的制造能力吗？"}, {"role": "B", "en": "Thank you! We specialize in precision components and serve international equipment brands.", "zh": "谢谢！我们专注于精密零部件制造，服务多家国际设备品牌。"}, {"role": "A", "en": "What is your typical turnaround time for a new custom order, and how do tariffs affect shipping?", "zh": "对于新的定制订单，你们通常的交货周期是多久？关税对运输有何影响？"}, {"role": "B", "en": "Our standard turnaround time is four weeks, and we offer flexible shipping options to manage tariff impact.", "zh": "我们的标准交货周期为四周，并且提供灵活的运输方案来应对关税影响。"}, {"role": "A", "en": "Delivery and quality are critical for our profit margins. Are you open to discussing quality guarantees and late delivery penalties?", "zh": "交期和质量对我们的利润率至关重要。贵司是否愿意探讨质量保证和逾期罚则？"}, {"role": "B", "en": "Certainly. We're looking for long-term partners and would be happy to discuss clear service terms after the show.", "zh": "当然可以。我们也在寻找长期合作伙伴，很乐意在展会后详谈具体的服务条款。"}]}, {"id": "rp_daily_intro", "title": "日常英语破冰与零基础自我介绍（OGIMA & 职场入门）", "roleAName": "Partner（交流伙伴）", "roleBName": "You（学习者）", "lines": [{"role": "A", "en": "Hi there! What brings you to this language exchange today?", "zh": "你好！今天怎么想到来参加这个语言交换练习的？"}, {"role": "B", "en": "Hi! I work in international trade, so I'm building a daily routine to improve my spoken fluency.", "zh": "你好！我从事外贸工作，所以正在建立每日练习习惯来提升口语流利度。"}, {"role": "A", "en": "That's awesome. What kind of products does your company supply?", "zh": "太棒了。你们公司主要供应什么产品？"}, {"role": "B", "en": "We supply custom industrial parts and functional materials for global clients.", "zh": "我们为全球客户供应定制工业零部件和功能性材料。"}, {"role": "A", "en": "Feel free to speak slowly. Don't worry about making small mistakes!", "zh": "请尽管放慢语速说。不要担心犯小错误！"}, {"role": "B", "en": "Thank you! Getting comfortable speaking out loud is my first goal this month.", "zh": "谢谢你！敢于大声开口说英语是我这个月的第一个目标。"}]}], "STUDY_PLAN_ITEMS": [{"id": "plan1", "title": "阶段一：零基础习惯建立（Duolingo & 双语资源网）", "sub": "每日固定 15 分钟，建立 10 词微目标，把手机与日常习惯融入英文环境"}, {"id": "plan2", "title": "阶段二：慢速听力与日常开口（BBC / VOA / OGIMA）", "sub": "跟读 Real Easy English 与 VOA 慢速英语，尝试 AI 语音或语言交换破冰"}, {"id": "plan3", "title": "阶段三：商务邮件基础规范（British Council Emails）", "sub": "掌握邮件开头结尾、预约安排（Making arrangements）、询盘与发送前校对"}, {"id": "plan4", "title": "阶段四：B2B 英文开发信实战（崴浤科技 5 大情境）", "sub": "打磨 6–10 词精准主旨，熟练套用技术解方、展会跟进、新品与低压力请求模板"}, {"id": "plan5", "title": "阶段五：协作式谈判思维（Getting to Yes & BEP 播客）", "sub": "理解“橘子争端”双赢逻辑，熟悉采购交期、关税、利润率与违约罚则词汇"}, {"id": "plan6", "title": "阶段六：六阶段谈判剧本盲背（italki 话术操练）", "sub": "将开场、条件提案、委婉拒绝、异议处理、让步交换与成交确认练成条件反射"}], "SOURCE_TOPICS": [{"id": "daily", "name": "日常入门与自学习惯", "desc": "BBC / VOA / Duolingo / OGIMA / 双语资源网"}, {"id": "email", "name": "B2B 英文开发信 (Cold Email)", "desc": "崴浤科技 5 大实战情境与主旨规范"}, {"id": "bc_email", "name": "商务邮件沟通礼仪", "desc": "British Council English for Emails"}, {"id": "negotiation", "name": "商务谈判六阶段话术", "desc": "italki 报价/还价/让步/成交剧本"}, {"id": "collab", "name": "协作式谈判与橙子故事", "desc": "British Council Getting to Yes 理念"}, {"id": "purchasing", "name": "外贸采购与供应商寻源", "desc": "Business English Pod 展会与条款协商"}]};

    const CAT_LABELS = {
      daily: '日常高频',
      trade: '外贸商务',
      logistics: '货代物流',
      custom: '自定义'
    };

    const STORAGE_KEY = 'personal_english_studio_unified_v1';

    const DEFAULT_STATE = {
      theme: 'light',
      activeTab: 'dashboard',
      mastery: {},
      spellingStats: { attempts: 0, correct: 0, streak: 0, wrongIds: [] },
      quizHistory: [],
      errorBook: [],
      dailyChecklist: {},
      planChecklist: {},
      readingRevealed: {},
      dailyPace: 20,
      activeEmailId: 'solution',
      emailVars: {
        recipient: 'David',
        sender: 'Kevin Lin',
        company: 'ABC Tech',
        product: 'automatic bandsaw machines'
      },
      customDecks: [],
      customVocab: [],
      customArticles: [],
      customRoleplays: [],
      customEmailTemplates: {}
    };

    let appState = JSON.parse(JSON.stringify(DEFAULT_STATE));
    let checklistTab = 'daily';
    let vocabSubtab = 'words';
    let activeNegStage = 0;
    let rpView = 'all';
    let rpMasked = false;
    let readingMode = 'bilingual';
    let speechRate = 1.0;

    let fcQueue = [];
    let fcIndex = 0;
    let fcFlipped = false;

    let spMode = 'zh';
    let spDeck = [];
    let spIdx = 0;
    let spLocked = false;
    let spWrongOnly = false;

    let currentQuiz = null;
    let pendingImport = null;

    function normWord(w) {
      return String(w || '').replace(/\s*\(.*?\)\s*/g, ' ').replace(/\s+/g, ' ').trim().toLowerCase();
    }

    function getAllVocab() {
      return BUILTIN_DB.UNIFIED_VOCAB.concat(appState.customVocab || []);
    }

    function getAllArticles() {
      return BUILTIN_DB.READING_ARTICLES.concat(appState.customArticles || []);
    }

    function getAllRoleplays() {
      return BUILTIN_DB.ROLEPLAY_SCENES.concat(appState.customRoleplays || []);
    }

    function getAllEmailTemplates() {
      return Object.assign({}, BUILTIN_DB.EMAIL_TEMPLATES, appState.customEmailTemplates || {});
    }

    function getAllDecks() {
      const decks = [
        { id: 'builtin_core', name: '内置核心词库 (60词)', builtin: true },
        { id: 'builtin_ext', name: '商务与谈判扩展 (33词)', builtin: true }
      ];
      (appState.customDecks || []).forEach(d => decks.push({ id: d.id, name: d.name, builtin: false, createdAt: d.createdAt }));
      return decks;
    }

    function getWordStatus(id) {
      return appState.mastery[id] || 'new';
    }

    function setWordStatus(id, status) {
      if (!status || status === 'new') delete appState.mastery[id];
      else appState.mastery[id] = status;
      saveState();
      refreshAllCounters();
    }

    async function loadState() {
      let loaded = null;
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) loaded = JSON.parse(raw);
      } catch (e) {}

      if (!loaded && window.notebookAppApi && typeof window.notebookAppApi.getAppState === 'function') {
        try { loaded = await window.notebookAppApi.getAppState(); } catch (e) {}
      }

      if (loaded && typeof loaded === 'object') {
        appState = Object.assign({}, JSON.parse(JSON.stringify(DEFAULT_STATE)), loaded, {
          spellingStats: Object.assign({}, DEFAULT_STATE.spellingStats, loaded.spellingStats || {}),
          emailVars: Object.assign({}, DEFAULT_STATE.emailVars, loaded.emailVars || {}),
          customDecks: Array.isArray(loaded.customDecks) ? loaded.customDecks : [],
          customVocab: Array.isArray(loaded.customVocab) ? loaded.customVocab : [],
          customArticles: Array.isArray(loaded.customArticles) ? loaded.customArticles : [],
          customRoleplays: Array.isArray(loaded.customRoleplays) ? loaded.customRoleplays : [],
          customEmailTemplates: loaded.customEmailTemplates || {},
          quizHistory: Array.isArray(loaded.quizHistory) ? loaded.quizHistory : [],
          errorBook: Array.isArray(loaded.errorBook) ? loaded.errorBook : []
        });
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {}
      if (window.notebookAppApi && typeof window.notebookAppApi.setAppState === 'function') {
        try { window.notebookAppApi.setAppState(appState); } catch (e) {}
      }
      if (typeof scheduleAutoSync === 'function') scheduleAutoSync();
    }

    function escapeHtml(s) {
      return String(s || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    function escapeJs(s) {
      return String(s || '').replace(/\\/g, '\\\\').replace(/'/g, "\\'").replace(/\n/g, ' ');
    }

    function showToast(msg, type) {
      const el = document.getElementById('global-toast');
      if (!el) return;
      el.textContent = msg;
      el.className = 'inline-toast show' + (type ? ' ' + type : '');
      clearTimeout(el._t);
      el._t = setTimeout(() => { el.className = 'inline-toast'; }, 3200);
    }

    function speakText(text) {
      if (!('speechSynthesis' in window)) {
        showToast('当前浏览器不支持语音朗读。', 'error');
        return;
      }
      try {
        window.speechSynthesis.cancel();
        const u = new SpeechSynthesisUtterance(String(text || '').replace(/\s*\(.*?\)\s*/g, ' '));
        u.lang = 'en-US';
        u.rate = speechRate;
        const v = window.speechSynthesis.getVoices().find(x => x.lang && x.lang.startsWith('en'));
        if (v) u.voice = v;
        window.speechSynthesis.speak(u);
      } catch (e) {}
    }
    function stopSpeech() { if ('speechSynthesis' in window) window.speechSynthesis.cancel(); }
    function setSpeechRate(v) { speechRate = parseFloat(v) || 1.0; }

    function refreshIcons() {
      if (window.lucide && typeof window.lucide.createIcons === 'function') {
        window.lucide.createIcons();
      }
    }

    function triggerDownload(filename, content, mime) {
      const blob = new Blob([content], { type: mime || 'text/plain;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    function applyTheme() {
      const lbl = document.getElementById('theme-toggle-label');
      if (appState.theme === 'dark') {
        document.documentElement.setAttribute('data-theme', 'dark');
        if (lbl) lbl.textContent = '浅色';
      } else {
        document.documentElement.removeAttribute('data-theme');
        if (lbl) lbl.textContent = '深色';
      }
    }

    function toggleTheme() {
      appState.theme = appState.theme === 'dark' ? 'light' : 'dark';
      applyTheme();
      saveState();
    }

    function switchTab(tabId) {
      appState.activeTab = tabId;
      document.querySelectorAll('.nav-btn').forEach(b => b.classList.toggle('active', b.dataset.tab === tabId));
      document.querySelectorAll('.module-view').forEach(s => s.classList.toggle('active', s.id === 'tab-' + tabId));
      if (tabId === 'dashboard') renderDashboard();
      if (tabId === 'flashcards') { populateDeckSelectors(); rebuildFlashcardQueue(true); }
      if (tabId === 'spelling') { populateDeckSelectors(); renderSpellingCard(); }
      if (tabId === 'vocab') { populateDeckSelectors(); renderVocabLab(); }
      if (tabId === 'reading') { populateReadingSelector(); renderReadingArticle(); }
      if (tabId === 'trade') { renderEmailTemplatePills(); renderEmailTemplate(); renderNegStage(); populateRoleplaySelector(); renderRoleplayScene(); }
      if (tabId === 'quiz') { populateDeckSelectors(); renderErrorBook(); }
      if (tabId === 'import') { renderDeckManager(); }
      saveState();
      refreshIcons();
    }

    function handleGlobalSearch(q) {
      const pop = document.getElementById('global-search-results');
      if (!pop) return;
      const kw = (q || '').trim().toLowerCase();
      if (!kw) { pop.classList.remove('open'); return; }
      const hits = [];
      getAllVocab().forEach(v => {
        if ((v.word + ' ' + v.meaning + ' ' + v.exEn + ' ' + v.exZh).toLowerCase().includes(kw)) {
          hits.push({
            type: v.catLabel || '词汇',
            title: `${v.word} — ${v.meaning}`,
            meta: v.exEn || v.deckName || '',
            go: () => {
              vocabSubtab = 'words';
              document.getElementById('vl-keyword').value = v.word;
              switchTab('vocab');
            }
          });
        }
      });
      BUILTIN_DB.CORE_PATTERNS.concat(BUILTIN_DB.DAILY_PHRASES.map(p => ({ en: p.en, zh: p.zh }))).forEach(p => {
        if ((p.en + ' ' + p.zh).toLowerCase().includes(kw)) {
          hits.push({ type: '句型', title: p.zh, meta: p.en, go: () => { switchVocabSubtab('patterns'); switchTab('vocab'); } });
        }
      });
      pop.innerHTML = '';
      if (!hits.length) {
        pop.innerHTML = '<div style="padding:0.6rem 0.8rem;color:var(--on-surface-variant);font-size:0.86rem;">未找到匹配内容</div>';
      } else {
        hits.slice(0, 10).forEach(h => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'search-hit';
          btn.innerHTML = `<span class="search-hit-top"><span>${escapeHtml(h.title)}</span><span class="tag">${escapeHtml(h.type)}</span></span><span class="search-hit-meta">${escapeHtml(h.meta)}</span>`;
          btn.onclick = () => { pop.classList.remove('open'); h.go(); };
          pop.appendChild(btn);
        });
      }
      pop.classList.add('open');
    }

    document.addEventListener('click', e => {
      const wrap = document.querySelector('.global-search-wrap');
      const pop = document.getElementById('global-search-results');
      if (wrap && pop && !wrap.contains(e.target)) pop.classList.remove('open');
    });

    function handleResetProgress(btn) {
      if (btn.dataset.armed !== 'true') {
        btn.dataset.armed = 'true';
        btn.classList.add('armed');
        btn.querySelector('span').textContent = '确认重置';
        setTimeout(() => {
          if (btn.dataset.armed === 'true') {
            btn.dataset.armed = 'false';
            btn.classList.remove('armed');
            btn.querySelector('span').textContent = '重置进度';
          }
        }, 4000);
        return;
      }
      btn.dataset.armed = 'false';
      btn.classList.remove('armed');
      btn.querySelector('span').textContent = '重置进度';
      appState.mastery = {};
      appState.spellingStats = { attempts: 0, correct: 0, streak: 0, wrongIds: [] };
      appState.quizHistory = [];
      appState.errorBook = [];
      appState.dailyChecklist = {};
      appState.planChecklist = {};
      saveState();
      refreshAllCounters();
      rebuildFlashcardQueue(false);
      renderSpellingCard();
      renderVocabLab();
      renderErrorBook();
      showToast('已重置学习进度（自定义导入的词包已保留）。', 'success');
    }

    function populateDeckSelectors() {
      const decks = getAllDecks();
      const opts = '<option value="all">全部词库 (' + getAllVocab().length + '词)</option>' +
        decks.map(d => {
          const cnt = getAllVocab().filter(v => v.deckId === d.id).length;
          return `<option value="${escapeHtml(d.id)}">${escapeHtml(d.name)} (${cnt})</option>`;
        }).join('');
      ['fc-deck-select', 'sp-deck-select', 'vl-deck', 'quiz-deck-select'].forEach(id => {
        const el = document.getElementById(id);
        if (!el) return;
        const prev = el.value || 'all';
        el.innerHTML = opts;
        el.value = Array.from(el.options).some(o => o.value === prev) ? prev : 'all';
      });
    }

    function refreshAllCounters() {
      const vocab = getAllVocab();
      const total = vocab.length;
      const customCount = (appState.customVocab || []).length;
      let mastered = 0, review = 0;
      vocab.forEach(v => {
        const st = getWordStatus(v.id);
        if (st === 'mastered') mastered++;
        else if (st === 'review') review++;
      });
      const rate = total ? Math.round((mastered / total) * 100) : 0;
      const revRate = total ? Math.round((review / total) * 100) : 0;

      const setT = (id, val) => { const e = document.getElementById(id); if (e) e.textContent = val; };
      setT('kpi-total-vocab', total);
      setT('kpi-vocab-sub', `核心 60 + 扩展 33 + 导入 ${customCount}`);
      setT('kpi-mastery-rate', rate + '%');
      setT('kpi-mastered-sub', `已掌握 ${mastered} · 需复习 ${review}`);
      const bm = document.getElementById('kpi-bar-mastered'); if (bm) bm.style.width = rate + '%';
      const br = document.getElementById('kpi-bar-review'); if (br) br.style.width = revRate + '%';

      const sp = appState.spellingStats;
      const spAcc = sp.attempts ? Math.round((sp.correct / sp.attempts) * 100) : 0;
      setT('kpi-spelling-acc', spAcc + '%');
      setT('kpi-spelling-sub', sp.attempts ? `已练 ${sp.attempts} 次 · 易错 ${sp.wrongIds.length}` : '尚未开始听写');

      setT('kpi-quiz-count', appState.quizHistory.length);
      setT('kpi-quiz-sub', `错题本：${appState.errorBook.length} 题待巩固`);
      setT('errorbook-tab-count', appState.errorBook.length);
      setT('vl-word-total', total);

      let dailyDone = 0;
      BUILTIN_DB.DAILY_TASKS.forEach(t => { if (appState.dailyChecklist[t.id]) dailyDone++; });
      setT('kpi-daily-text', `${dailyDone} / ${BUILTIN_DB.DAILY_TASKS.length}`);
      setT('kpi-daily-sub', dailyDone === BUILTIN_DB.DAILY_TASKS.length ? '今日打卡已全部完成' : '保持每日微习惯');

      renderDashboardProgress();
    }

    function updatePace(v) {
      const n = parseInt(v, 10) || 20;
      appState.dailyPace = n;
      saveState();
      const days = Math.ceil(5000 / n);
      document.getElementById('pace-val-label').textContent = n;
      document.getElementById('pace-output').textContent = `${days} 天（约 ${(days / 30).toFixed(1)} 个月）`;
    }

    function renderDashboardProgress() {
      const box = document.getElementById('dashboard-progress-list');
      if (!box) return;
      const vocab = getAllVocab();
      const groups = [
        { label: '日常高频（50% 配比）', items: vocab.filter(v => v.cat === 'daily') },
        { label: '外贸商务（30% 配比）', items: vocab.filter(v => v.cat === 'trade') },
        { label: '货代物流（20% 配比）', items: vocab.filter(v => v.cat === 'logistics') }
      ];
      (appState.customDecks || []).forEach(d => {
        groups.push({ label: `导入词包：${d.name}`, items: vocab.filter(v => v.deckId === d.id) });
      });

      box.innerHTML = groups.map(g => {
        const tot = g.items.length;
        const m = g.items.filter(v => getWordStatus(v.id) === 'mastered').length;
        const r = g.items.filter(v => getWordStatus(v.id) === 'review').length;
        const mPct = tot ? Math.round((m / tot) * 100) : 0;
        const rPct = tot ? Math.round((r / tot) * 100) : 0;
        return `
          <div class="progress-item">
            <div class="progress-head">
              <strong>${escapeHtml(g.label)}</strong>
              <span class="mono label">${m}/${tot} 掌握 (${mPct}%)</span>
            </div>
            <div class="progress-track">
              <div class="progress-fill-mastered" style="width:${mPct}%"></div>
              <div class="progress-fill-review" style="width:${rPct}%"></div>
            </div>
          </div>`;
      }).join('');
    }

    function switchChecklistTab(mode) {
      checklistTab = mode;
      document.getElementById('cl-tab-daily').classList.toggle('active', mode === 'daily');
      document.getElementById('cl-tab-plan').classList.toggle('active', mode === 'plan');
      renderDashboardChecklist();
    }

    function renderDashboardChecklist() {
      const box = document.getElementById('dashboard-checklist');
      if (!box) return;
      if (checklistTab === 'daily') {
        box.innerHTML = BUILTIN_DB.DAILY_TASKS.map(t => {
          const checked = !!appState.dailyChecklist[t.id];
          return `<label class="check-row ${checked ? 'done' : ''}">
            <input type="checkbox" ${checked ? 'checked' : ''} onchange="toggleChecklist('daily','${t.id}',this.checked)">
            <span><span class="check-title">${escapeHtml(t.title)}</span><span class="check-sub">${escapeHtml(t.meta)}</span></span>
          </label>`;
        }).join('');
      } else {
        box.innerHTML = BUILTIN_DB.STUDY_PLAN_ITEMS.map(t => {
          const checked = !!appState.planChecklist[t.id];
          return `<label class="check-row ${checked ? 'done' : ''}">
            <input type="checkbox" ${checked ? 'checked' : ''} onchange="toggleChecklist('plan','${t.id}',this.checked)">
            <span><span class="check-title">${escapeHtml(t.title)}</span><span class="check-sub">${escapeHtml(t.sub)}</span></span>
          </label>`;
        }).join('');
      }
    }

    function toggleChecklist(type, id, checked) {
      if (type === 'daily') appState.dailyChecklist[id] = checked;
      else appState.planChecklist[id] = checked;
      saveState();
      renderDashboardChecklist();
      refreshAllCounters();
    }

    function renderDashboard() {
      refreshAllCounters();
      renderDashboardChecklist();
      const ps = document.getElementById('pace-slider');
      if (ps) { ps.value = Math.min(50, Math.max(10, appState.dailyPace || 20)); updatePace(ps.value); }
    }

    function launchQuickSpelling() {
      switchTab('spelling');
      setSpellingMode('audio');
    }

    function launchDailyReview10() {
      spDeck = getAllVocab().slice().sort(() => Math.random() - 0.5).slice(0, 10);
      spIdx = 0;
      spWrongOnly = false;
      switchTab('spelling');
      setSpellingMode('zh');
      document.getElementById('sp-deck-label').textContent = '随机复习 10 词';
      showToast('已为您随机抽取 10 个核心词。');
    }

    function resetFlashcardFilters() {
      document.getElementById('fc-deck-select').value = 'all';
      document.getElementById('fc-cat-select').value = 'all';
      document.getElementById('fc-status-select').value = 'all';
      rebuildFlashcardQueue(false);
    }

    function rebuildFlashcardQueue(keepOrder) {
      const deckVal = document.getElementById('fc-deck-select')?.value || 'all';
      const catVal = document.getElementById('fc-cat-select')?.value || 'all';
      const stVal = document.getElementById('fc-status-select')?.value || 'all';

      fcQueue = getAllVocab().filter(v => {
        if (deckVal !== 'all' && v.deckId !== deckVal) return false;
        if (catVal !== 'all' && v.cat !== catVal) return false;
        const st = getWordStatus(v.id);
        if (stVal === 'unlearned' && st !== 'new') return false;
        if (stVal === 'review' && st !== 'review') return false;
        if (stVal === 'mastered' && st !== 'mastered') return false;
        return true;
      });
      if (!keepOrder || fcIndex >= fcQueue.length) fcIndex = 0;
      fcFlipped = false;
      renderFlashcard();
    }

    function shuffleFlashcards() {
      for (let i = fcQueue.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [fcQueue[i], fcQueue[j]] = [fcQueue[j], fcQueue[i]];
      }
      fcIndex = 0;
      fcFlipped = false;
      renderFlashcard();
    }

    function flipFlashcard() {
      if (!fcQueue.length) return;
      fcFlipped = !fcFlipped;
      document.getElementById('fc-card-el').classList.toggle('flipped', fcFlipped);
    }

    function prevFlashcard() {
      if (!fcQueue.length) return;
      fcIndex = (fcIndex - 1 + fcQueue.length) % fcQueue.length;
      fcFlipped = false;
      renderFlashcard();
    }

    function nextFlashcard() {
      if (!fcQueue.length) return;
      fcIndex = (fcIndex + 1) % fcQueue.length;
      fcFlipped = false;
      renderFlashcard();
    }

    function markCurrentFlashcard(st) {
      if (!fcQueue.length) return;
      const card = fcQueue[fcIndex];
      const cur = getWordStatus(card.id);
      setWordStatus(card.id, cur === st ? 'new' : st);
      const stFilter = document.getElementById('fc-status-select')?.value || 'all';
      if (stFilter !== 'all') rebuildFlashcardQueue(true);
      else renderFlashcard();
    }

    function speakFlashcardWord(e) { if (e) e.stopPropagation(); if (fcQueue[fcIndex]) speakText(fcQueue[fcIndex].word); }
    function speakFlashcardExample(e) { if (e) e.stopPropagation(); if (fcQueue[fcIndex]) speakText(fcQueue[fcIndex].exEn); }

    function renderFlashcard() {
      const empty = document.getElementById('fc-empty');
      const wrap = document.getElementById('fc-stage-wrap');
      const counter = document.getElementById('fc-counter');
      const idxList = document.getElementById('fc-index-list');
      if (!fcQueue.length) {
        empty.style.display = 'block';
        wrap.style.display = 'none';
        counter.textContent = '0 / 0';
        idxList.innerHTML = '<div style="padding:1rem;color:var(--on-surface-variant);font-size:0.85rem;">队列为空</div>';
        return;
      }
      empty.style.display = 'none';
      wrap.style.display = 'block';
      counter.textContent = `${fcIndex + 1} / ${fcQueue.length}`;
      const c = fcQueue[fcIndex];
      document.getElementById('fc-card-el').classList.toggle('flipped', fcFlipped);
      document.getElementById('fc-front-cat').textContent = c.catLabel || CAT_LABELS[c.cat] || c.cat;
      document.getElementById('fc-back-cat').textContent = c.catLabel || CAT_LABELS[c.cat] || c.cat;
      document.getElementById('fc-front-deck').textContent = c.deckName || c.source || '核心词库';
      document.getElementById('fc-word').textContent = c.word;
      document.getElementById('fc-ipa').textContent = c.ipa || '';
      document.getElementById('fc-pos').textContent = c.pos || '';
      document.getElementById('fc-meaning').textContent = c.meaning;
      document.getElementById('fc-ex-en').textContent = c.exEn || '（暂无例句）';
      document.getElementById('fc-ex-zh').textContent = c.exZh || '';
      const extra = [];
      if (c.collocations) extra.push('搭配：' + c.collocations);
      if (c.synonyms) extra.push('近义：' + c.synonyms);
      document.getElementById('fc-extra-meta').textContent = extra.join(' · ');

      const st = getWordStatus(c.id);
      const badge = document.getElementById('fc-front-status');
      if (st === 'mastered') { badge.style.display = 'inline-flex'; badge.className = 'tag tag-positive'; badge.textContent = '已掌握'; }
      else if (st === 'review') { badge.style.display = 'inline-flex'; badge.className = 'tag tag-warning'; badge.textContent = '需复习'; }
      else { badge.style.display = 'none'; }

      idxList.innerHTML = fcQueue.map((item, i) => {
        const s = getWordStatus(item.id);
        const sTxt = s === 'mastered' ? '已掌握' : s === 'review' ? '需复习' : (item.catLabel || '');
        return `<button type="button" class="deck-index-btn ${i === fcIndex ? 'current' : ''}" onclick="fcIndex=${i};fcFlipped=false;renderFlashcard();">
          <span>${escapeHtml(item.word)}</span>
          <span class="label">${escapeHtml(sTxt)}</span>
        </button>`;
      }).join('');
    }

    document.addEventListener('keydown', e => {
      if (appState.activeTab !== 'flashcards') return;
      const tag = document.activeElement?.tagName;
      if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT') return;
      if (e.code === 'Space') { e.preventDefault(); flipFlashcard(); }
      else if (e.key === 'ArrowRight') nextFlashcard();
      else if (e.key === 'ArrowLeft') prevFlashcard();
    });

    function changeSpellingDeck(deckId) {
      spWrongOnly = false;
      spDeck = deckId === 'all' ? getAllVocab() : getAllVocab().filter(v => v.deckId === deckId);
      spIdx = 0;
      const sel = document.getElementById('sp-deck-select');
      document.getElementById('sp-deck-label').textContent = sel.options[sel.selectedIndex]?.text || '全部词库';
      renderSpellingCard();
    }

    function setSpellingMode(m) {
      spMode = m;
      document.querySelectorAll('[data-spmode]').forEach(b => b.classList.toggle('active', b.dataset.spmode === m));
      renderSpellingCard();
      if (m === 'audio') setTimeout(playCurrentSpellingAudio, 120);
    }

    function toggleWrongOnlyDrill() {
      const ids = appState.spellingStats.wrongIds;
      if (!ids.length) { showToast('当前没有易错拼写词！', 'success'); return; }
      spWrongOnly = !spWrongOnly;
      if (spWrongOnly) {
        spDeck = getAllVocab().filter(v => ids.includes(v.id));
        spIdx = 0;
        document.getElementById('sp-deck-label').textContent = '易错词专项';
      } else {
        changeSpellingDeck(document.getElementById('sp-deck-select').value);
      }
      renderSpellingCard();
    }

    function getCurrentSpItem() {
      if (!spDeck.length) spDeck = getAllVocab();
      if (spIdx >= spDeck.length) spIdx = 0;
      return spDeck[spIdx];
    }

    function renderSpellingCard() {
      const item = getCurrentSpItem();
      if (!item) return;
      const sp = appState.spellingStats;
      document.getElementById('sp-streak').textContent = sp.streak;
      document.getElementById('sp-accuracy').textContent = (sp.attempts ? Math.round((sp.correct / sp.attempts) * 100) : 0) + '%';
      document.getElementById('sp-wrong-count').textContent = sp.wrongIds.length;
      document.getElementById('sp-cat-tag').textContent = item.catLabel || CAT_LABELS[item.cat] || item.cat;
      document.getElementById('sp-pos-tag').textContent = item.pos || 'word';
      document.getElementById('sp-counter').textContent = `${spIdx + 1} / ${spDeck.length}`;
      document.getElementById('sp-hint-line').textContent = '';

      const zhEl = document.getElementById('sp-zh-prompt');
      const clozeEl = document.getElementById('sp-cloze-box');
      if (spMode === 'zh') {
        zhEl.textContent = item.meaning;
        clozeEl.style.display = 'none';
      } else if (spMode === 'audio') {
        zhEl.textContent = `听发音拼写（中文：${item.meaning}）`;
        clozeEl.style.display = 'none';
      } else {
        zhEl.textContent = `语境填空：${item.meaning}`;
        const cleanW = item.word.replace(/\s*\(.*?\)\s*/g, '').trim();
        const escaped = cleanW.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
        const masked = (item.exEn || '_____').replace(new RegExp(escaped, 'gi'), '<span class="blank-slot">_____</span>');
        clozeEl.style.display = 'block';
        clozeEl.innerHTML = `${masked}<div style="font-size:0.84rem;color:var(--on-surface-variant);margin-top:6px;">${escapeHtml(item.exZh || '')}</div>`;
      }

      spLocked = false;
      const inp = document.getElementById('spelling-answer-input');
      inp.value = '';
      inp.className = 'spelling-input';
      document.getElementById('sp-feedback-box').style.display = 'none';
      document.getElementById('sp-retry-btn').style.display = 'none';
      document.getElementById('sp-submit-btn').style.display = 'inline-flex';
      renderSpWrongList();
    }

    function playCurrentSpellingAudio() { const it = getCurrentSpItem(); if (it) speakText(it.word); }
    function revealFirstLetterHint() {
      const it = getCurrentSpItem();
      const target = it.word.replace(/\s*\(.*?\)\s*/g, '').trim();
      document.getElementById('sp-hint-line').textContent = `开头提示：${target.slice(0, 2)}___（共 ${target.length} 字符）`;
    }
    function revealPhoneticHint() {
      const it = getCurrentSpItem();
      document.getElementById('sp-hint-line').textContent = `音标：${it.ipa || '暂无'} · 首字母：${it.word[0]}`;
    }

    function handleSpellingKeydown(e) {
      if (e.key === 'Enter') { e.preventDefault(); spLocked ? nextSpellingWord() : submitSpellingAnswer(); }
      else if (e.key === 'Tab' || (e.ctrlKey && e.code === 'Space')) { e.preventDefault(); playCurrentSpellingAudio(); }
    }

    function buildDiffHtml(exp, act) {
      const maxLen = Math.max(exp.length, act.length);
      let h = '<div class="diff-chars">';
      for (let i = 0; i < maxLen; i++) {
        const ec = exp[i], ac = act[i];
        if (ec === undefined) h += `<span class="char-bad">${escapeHtml(ac)}</span>`;
        else if (ac === undefined) h += `<span class="char-miss">${escapeHtml(ec === ' ' ? '␣' : ec)}</span>`;
        else if (ec.toLowerCase() === ac.toLowerCase()) h += `<span class="char-ok">${escapeHtml(ac === ' ' ? '␣' : ac)}</span>`;
        else h += `<span class="char-bad">${escapeHtml(ac === ' ' ? '␣' : ac)}</span>`;
      }
      return h + '</div>';
    }

    function submitSpellingAnswer() {
      if (spLocked) return;
      const inp = document.getElementById('spelling-answer-input');
      const fb = document.getElementById('sp-feedback-box');
      const val = inp.value.trim();
      if (!val) { showToast('请先输入英文拼写。'); return; }
      const item = getCurrentSpItem();
      const expected = item.word.replace(/\s*\(.*?\)\s*/g, '').trim();
      const ok = val.toLowerCase() === expected.toLowerCase() || val.toLowerCase() === item.word.trim().toLowerCase();
      spLocked = true;
      appState.spellingStats.attempts++;
      if (ok) {
        appState.spellingStats.correct++;
        appState.spellingStats.streak++;
        appState.spellingStats.wrongIds = appState.spellingStats.wrongIds.filter(id => id !== item.id);
        if (getWordStatus(item.id) === 'new') appState.mastery[item.id] = 'mastered';
        inp.classList.add('is-correct');
        fb.className = 'diff-result correct';
        fb.innerHTML = `<strong style="color:var(--positive);">拼写完全正确！</strong><div class="mono">${escapeHtml(item.word)} ${escapeHtml(item.ipa || '')}</div><span class="label">按 Enter 进入下一题</span>`;
        speakText(item.word);
      } else {
        appState.spellingStats.streak = 0;
        if (!appState.spellingStats.wrongIds.includes(item.id)) appState.spellingStats.wrongIds.push(item.id);
        appState.mastery[item.id] = 'review';
        inp.classList.add('is-wrong');
        fb.className = 'diff-result wrong';
        fb.innerHTML = `<strong style="color:var(--error);">拼写有误，已收录至易错词</strong>${buildDiffHtml(expected, val)}<div>正确：<strong class="mono">${escapeHtml(item.word)}</strong></div>`;
        document.getElementById('sp-retry-btn').style.display = 'inline-flex';
      }
      document.getElementById('sp-submit-btn').style.display = 'none';
      fb.style.display = 'grid';
      saveState();
      refreshAllCounters();
      renderSpWrongList();
    }

    function nextSpellingWord() {
      if (spWrongOnly) {
        spDeck = getAllVocab().filter(v => appState.spellingStats.wrongIds.includes(v.id));
        if (!spDeck.length) {
          showToast('易错词已全部通关！', 'success');
          spWrongOnly = false;
          changeSpellingDeck('all');
          return;
        }
      }
      spIdx = (spIdx + 1) % spDeck.length;
      renderSpellingCard();
      if (spMode === 'audio') setTimeout(playCurrentSpellingAudio, 120);
    }

    function renderSpWrongList() {
      const box = document.getElementById('sp-wrong-list');
      const ids = appState.spellingStats.wrongIds;
      if (!ids.length) { box.innerHTML = '<span class="label">暂无易错词</span>'; return; }
      const all = getAllVocab();
      box.innerHTML = ids.map(id => {
        const w = all.find(x => x.id === id);
        if (!w) return '';
        return `<button type="button" class="btn btn-sm" onclick="jumpToSpWord('${escapeJs(id)}')">${escapeHtml(w.word)}</button>`;
      }).join('');
    }
    function jumpToSpWord(id) {
      const w = getAllVocab().find(x => x.id === id);
      if (w) { spDeck = [w]; spIdx = 0; renderSpellingCard(); }
    }

    function switchVocabSubtab(sub) {
      vocabSubtab = sub;
      document.getElementById('vl-sub-words').classList.toggle('active', sub === 'words');
      document.getElementById('vl-sub-phrases').classList.toggle('active', sub === 'phrases');
      document.getElementById('vl-sub-patterns').classList.toggle('active', sub === 'patterns');
      document.getElementById('vl-filter-bar').style.display = sub === 'words' ? 'flex' : 'none';
      renderVocabLab();
    }

    function renderVocabLab() {
      const grid = document.getElementById('vl-content-grid');
      if (!grid) return;

      if (vocabSubtab === 'phrases') {
        grid.innerHTML = BUILTIN_DB.DAILY_PHRASES.map(p => `
          <article class="vocab-card" style="cursor:default;">
            <div style="display:flex;justify-content:space-between;align-items:center;">
              <span class="tag">${escapeHtml(p.catLabel)}</span>
              <button type="button" class="btn btn-sm" onclick="speakText('${escapeJs(p.en)}')">朗读</button>
            </div>
            <div style="font-family:'Hanken Grotesk',sans-serif;font-weight:600;">${escapeHtml(p.en)}</div>
            <div class="mono" style="font-size:0.78rem;color:var(--primary);">${escapeHtml(p.ipa)}</div>
            <div style="font-size:0.9rem;color:var(--on-surface-variant);">${escapeHtml(p.zh)}</div>
            <div style="font-size:0.8rem;color:var(--secondary);border-top:var(--hairline);padding-top:6px;">${escapeHtml(p.tip)}</div>
          </article>`).join('');
        return;
      }

      if (vocabSubtab === 'patterns') {
        grid.innerHTML = BUILTIN_DB.CORE_PATTERNS.map(p => `
          <article class="vocab-card" style="cursor:default;">
            <div style="display:flex;justify-content:space-between;align-items:center;">
              <span class="tag tag-primary">${escapeHtml(p.topic)}</span>
              <button type="button" class="btn btn-sm" onclick="speakText('${escapeJs(p.en)}')">朗读</button>
            </div>
            <div style="font-family:'Hanken Grotesk',sans-serif;font-weight:600;">${escapeHtml(p.en)}</div>
            <div style="font-size:0.9rem;color:var(--on-surface-variant);">${escapeHtml(p.zh)}</div>
          </article>`).join('');
        return;
      }

      const dVal = document.getElementById('vl-deck')?.value || 'all';
      const cVal = document.getElementById('vl-cat')?.value || 'all';
      const sVal = document.getElementById('vl-status')?.value || 'all';
      const kw = (document.getElementById('vl-keyword')?.value || '').trim().toLowerCase();

      const list = getAllVocab().filter(v => {
        if (dVal !== 'all' && v.deckId !== dVal) return false;
        if (cVal !== 'all' && v.cat !== cVal) return false;
        if (sVal !== 'all' && getWordStatus(v.id) !== sVal) return false;
        if (kw && !(v.word + ' ' + v.meaning + ' ' + (v.exEn || '') + ' ' + (v.collocations || '')).toLowerCase().includes(kw)) return false;
        return true;
      });

      if (!list.length) {
        grid.innerHTML = '<div class="panel" style="grid-column:1/-1;text-align:center;color:var(--on-surface-variant);">未找到符合条件的词汇。</div>';
        return;
      }

      grid.innerHTML = list.map(v => {
        const st = getWordStatus(v.id);
        const stTag = st === 'mastered' ? '<span class="tag tag-positive">已掌握</span>' : st === 'review' ? '<span class="tag tag-warning">需复习</span>' : '<span class="tag">未学</span>';
        return `
          <article class="vocab-card" onclick="this.classList.toggle('flipped')">
            <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:8px;">
              <div>
                <h3 style="margin:0;font-family:'Hanken Grotesk',sans-serif;font-size:1.25rem;font-weight:700;">${escapeHtml(v.word)}</h3>
                <span class="mono" style="font-size:0.8rem;color:var(--on-surface-variant);">${escapeHtml(v.ipa || '')} · ${escapeHtml(v.pos || '')}</span>
              </div>
              <button type="button" class="btn btn-sm" onclick="event.stopPropagation();speakText('${escapeJs(v.word)}')">读词</button>
            </div>
            <div class="btn-row">
              <span class="tag tag-primary">${escapeHtml(v.catLabel || CAT_LABELS[v.cat] || v.cat)}</span>
              ${stTag}
              <span class="label" style="margin-left:auto;">点击翻面</span>
            </div>
            <div class="vocab-card-back">
              <div style="font-weight:700;">${escapeHtml(v.meaning)}</div>
              <div style="background:var(--background);padding:8px;border-radius:var(--rounded);border:var(--hairline);font-size:0.88rem;">
                <div>${escapeHtml(v.exEn || '（暂无例句）')}</div>
                <div style="color:var(--on-surface-variant);margin-top:3px;">${escapeHtml(v.exZh || '')}</div>
              </div>
              ${v.collocations ? `<div style="font-size:0.82rem;"><strong>搭配：</strong>${escapeHtml(v.collocations)}</div>` : ''}
              ${v.synonyms ? `<div style="font-size:0.82rem;color:var(--on-surface-variant);"><strong>近义：</strong>${escapeHtml(v.synonyms)}</div>` : ''}
            </div>
            <div class="vocab-actions" onclick="event.stopPropagation()">
              <span class="label">${escapeHtml(v.deckName || v.source || '')}</span>
              <div class="btn-row">
                <button type="button" class="btn btn-sm ${st === 'review' ? 'btn-warning' : ''}" onclick="setWordStatus('${escapeJs(v.id)}','review');renderVocabLab();">复习</button>
                <button type="button" class="btn btn-sm ${st === 'mastered' ? 'btn-positive' : ''}" onclick="setWordStatus('${escapeJs(v.id)}','mastered');renderVocabLab();">掌握</button>
              </div>
            </div>
          </article>`;
      }).join('');
    }

    function populateReadingSelector() {
      const sel = document.getElementById('reading-select');
      if (!sel) return;
      const prev = sel.value;
      sel.innerHTML = getAllArticles().map(a => `<option value="${escapeHtml(a.id)}">${escapeHtml(a.title)}</option>`).join('');
      if (prev && Array.from(sel.options).some(o => o.value === prev)) sel.value = prev;
    }

    function setReadingMode(m) {
      readingMode = m;
      document.querySelectorAll('[data-rmode]').forEach(b => b.classList.toggle('active', b.dataset.rmode === m));
      renderReadingArticle();
    }

    function highlightWords(text) {
      const vocab = getAllVocab().slice().sort((a, b) => b.word.length - a.word.length);
      const map = new Map();
      const pats = [];
      vocab.forEach(v => {
        const clean = v.word.replace(/\s*\(.*?\)\s*/g, '').trim();
        if (clean.length < 2) return;
        const lk = clean.toLowerCase();
        if (!map.has(lk)) {
          map.set(lk, v.id);
          pats.push(clean.replace(/[.*+?^${}()|[\]\\]/g, '\\$&'));
        }
      });
      if (!pats.length) return escapeHtml(text);
      const rx = new RegExp(`\\b(${pats.join('|')})\\b`, 'gi');
      let out = '', last = 0, m;
      while ((m = rx.exec(text)) !== null) {
        out += escapeHtml(text.slice(last, m.index));
        const wid = map.get(m[0].toLowerCase());
        out += `<button type="button" class="hl-word" onclick="openWordPopover('${escapeJs(wid)}')">${escapeHtml(m[0])}</button>`;
        last = rx.lastIndex;
      }
      return out + escapeHtml(text.slice(last));
    }

    function openWordPopover(id) {
      const v = getAllVocab().find(x => x.id === id);
      const pop = document.getElementById('reading-word-popover');
      if (!v || !pop) return;
      pop.innerHTML = `
        <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;">
          <div><strong>${escapeHtml(v.word)}</strong> <span class="mono label">${escapeHtml(v.ipa || '')} · ${escapeHtml(v.pos || '')}</span></div>
          <div class="btn-row">
            <button type="button" class="btn btn-sm" onclick="speakText('${escapeJs(v.word)}')">朗读</button>
            <button type="button" class="btn btn-primary btn-sm" onclick="setWordStatus('${escapeJs(v.id)}','review');showToast('已标记为需复习')">加入复习</button>
            <button type="button" class="btn btn-sm" onclick="document.getElementById('reading-word-popover').classList.remove('open')">关闭</button>
          </div>
        </div>
        <div><strong>释义：</strong>${escapeHtml(v.meaning)}</div>
        ${v.collocations ? `<div class="label">搭配：${escapeHtml(v.collocations)}</div>` : ''}`;
      pop.classList.add('open');
    }

    function renderReadingArticle() {
      const sel = document.getElementById('reading-select');
      const body = document.getElementById('reading-article-body');
      const art = getAllArticles().find(a => a.id === sel.value) || getAllArticles()[0];
      if (!art) return;
      body.innerHTML = `<h3 class="subhead">${escapeHtml(art.title)}</h3>` +
        art.sentences.map((s, idx) => {
          const key = art.id + '_' + idx;
          const rev = !!appState.readingRevealed[key];
          const zh = readingMode === 'bilingual'
            ? `<div class="sentence-zh">${escapeHtml(s.zh)}</div>`
            : readingMode === 'blur'
              ? `<div class="sentence-zh hidden-zh">${escapeHtml(s.zh)}</div>` : '';
          return `<div class="sentence-block ${rev ? 'revealed' : ''}">
            <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:8px;">
              <div class="sentence-en">${highlightWords(s.en)}</div>
              <div class="btn-row" style="flex-shrink:0;">
                <button type="button" class="btn btn-sm" onclick="speakText('${escapeJs(s.en)}')">朗读</button>
                ${readingMode === 'blur' ? `<button type="button" class="btn btn-sm" onclick="appState.readingRevealed['${escapeJs(key)}']=!appState.readingRevealed['${escapeJs(key)}'];saveState();renderReadingArticle();">${rev ? '收起' : '译文'}</button>` : ''}
              </div>
            </div>${zh}
          </div>`;
        }).join('');
    }

    function speakFullReadingArticle() {
      const art = getAllArticles().find(a => a.id === document.getElementById('reading-select').value) || getAllArticles()[0];
      if (art) speakText(art.sentences.map(s => s.en).join(' '));
    }

    const EMAIL_LABELS = {
      solution: '1. 解决痛点',
      tradeshow: '2. 展会跟进',
      newproduct: '3. 新品推荐',
      referral: '4. 熟人引荐',
      lowpressure: '5. 找对窗口',
      inquiry: '6. 询盘回复'
    };

    function renderEmailTemplatePills() {
      const box = document.getElementById('email-template-pills');
      const tpls = getAllEmailTemplates();
      box.innerHTML = Object.keys(tpls).map(k =>
        `<button type="button" class="pill-btn ${appState.activeEmailId === k ? 'active' : ''}" onclick="appState.activeEmailId='${escapeJs(k)}';saveState();renderEmailTemplatePills();renderEmailTemplate();">${escapeHtml(EMAIL_LABELS[k] || tpls[k].label || k)}</button>`
      ).join('');
    }

    function interpolateEmail(t) {
      const v = appState.emailVars;
      return String(t || '')
        .replace(/\{\{recipient\}\}/g, v.recipient || 'David')
        .replace(/\{\{sender\}\}/g, v.sender || 'Kevin Lin')
        .replace(/\{\{company\}\}/g, v.company || 'ABC Tech')
        .replace(/\{\{product\}\}/g, v.product || 'automatic bandsaw machines');
    }

    function updateEmailVar(k, val) {
      appState.emailVars[k] = val;
      saveState();
      renderEmailTemplate();
    }

    function renderEmailTemplate() {
      const tpls = getAllEmailTemplates();
      const tpl = tpls[appState.activeEmailId] || tpls.solution;
      document.getElementById('email-subject-out').textContent = 'Subject: ' + interpolateEmail(tpl.subject);
      document.getElementById('email-body-out').textContent = interpolateEmail(tpl.body);
      document.getElementById('email-annotations-out').innerHTML = (tpl.annotations || []).map(a =>
        `<div class="anno-row"><div style="font-weight:600;color:var(--primary);font-size:0.86rem;">${escapeHtml(a.title)}</div><div style="font-size:0.83rem;color:var(--on-surface-variant);margin-top:2px;">${escapeHtml(a.desc)}</div></div>`
      ).join('');
    }

    function copyCurrentEmail() {
      const text = document.getElementById('email-subject-out').textContent + '\n\n' + document.getElementById('email-body-out').textContent;
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => showToast('已复制完整邮件到剪贴板。', 'success')).catch(() => fallbackCopy(text));
      } else fallbackCopy(text);
    }
    function fallbackCopy(t) {
      const ta = document.createElement('textarea');
      ta.value = t; document.body.appendChild(ta); ta.select();
      try { document.execCommand('copy'); showToast('已复制完整邮件。', 'success'); } catch (e) { showToast('请手动选中复制。'); }
      document.body.removeChild(ta);
    }
    function speakCurrentEmail() { speakText(document.getElementById('email-body-out').textContent); }

    function renderNegStage() {
      const pills = document.getElementById('neg-stage-pills');
      pills.innerHTML = BUILTIN_DB.NEGOTIATION_STAGES.map((s, i) =>
        `<button type="button" class="pill-btn ${i === activeNegStage ? 'active' : ''}" onclick="activeNegStage=${i};renderNegStage();">${i + 1}. ${escapeHtml(s.stage.split('（')[0].replace(/^\d+\.\s*/, ''))}</button>`
      ).join('');
      const st = BUILTIN_DB.NEGOTIATION_STAGES[activeNegStage];
      document.getElementById('neg-stage-detail').innerHTML = `
        <div class="panel-sage" style="margin-bottom:var(--space-sm);">
          <div style="font-weight:700;">${escapeHtml(st.stage)}</div>
          <div style="font-size:0.85rem;color:var(--secondary);margin-top:2px;">${escapeHtml(st.goal)}</div>
        </div>
        <div style="display:grid;gap:var(--space-xs);">
          ${st.phrases.map(p => `<div style="border:var(--hairline);border-radius:var(--rounded);padding:0.6rem 0.8rem;background:var(--background);">
            <div style="display:flex;justify-content:space-between;align-items:center;"><span class="tag tag-primary">${escapeHtml(p.fn)}</span><button type="button" class="btn btn-sm" onclick="speakText('${escapeJs(p.en)}')">朗读</button></div>
            <div style="font-family:'Hanken Grotesk',sans-serif;font-weight:600;margin-top:4px;">${escapeHtml(p.en)}</div>
            <div style="font-size:0.84rem;color:var(--on-surface-variant);">${escapeHtml(p.zh)}</div>
          </div>`).join('')}
        </div>
        <p style="font-size:0.82rem;color:var(--secondary);margin:8px 0 0;">${escapeHtml(st.tip)}</p>`;
    }

    function populateRoleplaySelector() {
      const sel = document.getElementById('roleplay-select');
      const prev = sel.value;
      sel.innerHTML = getAllRoleplays().map(s => `<option value="${escapeHtml(s.id)}">${escapeHtml(s.title)}</option>`).join('');
      if (prev && Array.from(sel.options).some(o => o.value === prev)) sel.value = prev;
    }

    function setRoleplayView(v) {
      rpView = v;
      document.querySelectorAll('[data-rpview]').forEach(b => b.classList.toggle('active', b.dataset.rpview === v));
      renderRoleplayScene();
    }

    function toggleRoleplayMask() {
      rpMasked = !rpMasked;
      const b = document.getElementById('mask-toggle-btn');
      b.classList.toggle('btn-primary', rpMasked);
      b.textContent = rpMasked ? '取消遮挡' : '遮挡我的英文台词';
      renderRoleplayScene();
    }

    function renderRoleplayScene() {
      const scene = getAllRoleplays().find(s => s.id === document.getElementById('roleplay-select').value) || getAllRoleplays()[0];
      if (!scene) return;
      document.getElementById('roleplay-dialogue-box').innerHTML = scene.lines.map((l, i) => {
        const isMine = rpView === 'all' || rpView === l.role;
        const mask = rpMasked && isMine;
        return `<div class="dialogue-line ${l.role === 'A' ? 'role-a' : 'role-b'} ${mask ? 'masked' : ''}">
          <div style="display:flex;justify-content:space-between;align-items:center;gap:6px;flex-wrap:wrap;">
            <span class="tag ${l.role === 'A' ? 'tag-primary' : ''}">${escapeHtml(l.role === 'A' ? scene.roleAName : scene.roleBName)} · #${i + 1}</span>
            <div class="btn-row">
              ${mask ? `<button type="button" class="btn btn-sm" onclick="this.closest('.dialogue-line').classList.toggle('peek')">偷看</button>` : ''}
              <button type="button" class="btn btn-sm" onclick="speakText('${escapeJs(l.en)}')">朗读</button>
            </div>
          </div>
          <div class="line-en-text" style="font-family:'Hanken Grotesk',sans-serif;font-weight:500;">${escapeHtml(l.en)}</div>
          <div style="font-size:0.86rem;color:var(--on-surface-variant);">${escapeHtml(l.zh)}</div>
        </div>`;
      }).join('');
    }

    function setQuizView(v) {
      document.querySelectorAll('[data-qview]').forEach(b => b.classList.toggle('active', b.dataset.qview === v));
      document.getElementById('quiz-exam-pane').style.display = v === 'exam' ? 'block' : 'none';
      document.getElementById('quiz-errorbook-pane').style.display = v === 'errorbook' ? 'block' : 'none';
      if (v === 'errorbook') renderErrorBook();
    }

    function startNewQuiz() {
      const deckId = document.getElementById('quiz-deck-select')?.value || 'all';
      const count = parseInt(document.getElementById('quiz-count-select')?.value || '12', 10);
      let pool = deckId === 'all' ? getAllVocab() : getAllVocab().filter(v => v.deckId === deckId);
      if (pool.length < 4) pool = getAllVocab();
      const shuffled = pool.slice().sort(() => Math.random() - 0.5);
      const allVocab = getAllVocab();
      const questions = [];

      for (let i = 0; i < Math.min(count, shuffled.length * 2); i++) {
        const target = shuffled[i % shuffled.length];
        if (i % 5 === 4) {
          const sub = pool.slice().sort(() => Math.random() - 0.5).slice(0, 3);
          questions.push({
            id: 'q_' + i, type: 'match',
            pairs: sub.map(s => ({ en: s.word, zh: s.meaning.split(/[；;，,、]/)[0] })),
            userPairs: {},
            explanation: sub.map(s => `${s.word} = ${s.meaning}`).join('；')
          });
        } else if (i % 3 === 1 && target.exEn) {
          const clean = target.word.replace(/\s*\(.*?\)\s*/g, '').trim();
          const blank = target.exEn.replace(new RegExp(clean.replace(/[.*+?^${}()|[\]\\]/g, '\\$&'), 'gi'), '_____');
          const dist = allVocab.filter(v => v.id !== target.id).sort(() => Math.random() - 0.5).slice(0, 3);
          questions.push({
            id: 'q_' + i, type: 'cloze',
            prompt: `${blank}\n（提示：${target.exZh || target.meaning}）`,
            options: [target, ...dist].sort(() => Math.random() - 0.5).map(o => o.word),
            answer: target.word, userAnswer: '',
            explanation: `正确答案：${target.word}（${target.meaning}）`
          });
        } else {
          const dist = allVocab.filter(v => v.id !== target.id).sort(() => Math.random() - 0.5).slice(0, 3);
          questions.push({
            id: 'q_' + i, type: 'mcq',
            prompt: `请选择 "${target.word}" (${target.pos || ''}) 的准确释义：`,
            options: [target, ...dist].sort(() => Math.random() - 0.5).map(o => o.meaning),
            answer: target.meaning, userAnswer: '',
            explanation: `${target.word} ${target.ipa || ''}：${target.meaning}`
          });
        }
        if (questions.length >= count) break;
      }
      currentQuiz = { questions, submitted: false, selectedEn: null };
      renderActiveQuiz();
    }

    function renderActiveQuiz() {
      const area = document.getElementById('quiz-active-area');
      if (!area || !currentQuiz) return;
      let html = '';
      if (currentQuiz.submitted) {
        const tot = currentQuiz.questions.length;
        const ok = currentQuiz.questions.filter(q => q._ok).length;
        const pct = Math.round((ok / tot) * 100);
        html += `<div class="panel" style="margin-bottom:var(--space-md);background:${pct >= 80 ? 'var(--positive-container)' : 'var(--warning-container)'};">
          <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;">
            <strong>本次得分：${ok} / ${tot}（${pct}%）· 错题已自动加入错题本</strong>
            <button type="button" class="btn btn-primary btn-sm" onclick="startNewQuiz()">再测一组</button>
          </div></div>`;
      }
      currentQuiz.questions.forEach((q, idx) => {
        html += `<div class="panel" style="margin-bottom:var(--space-sm);">
          <div style="margin-bottom:6px;"><span class="tag tag-primary">第 ${idx + 1} 题 · ${q.type === 'mcq' ? '词义单选' : q.type === 'cloze' ? '语境填空' : '英汉配对'}</span></div>`;
        if (q.type === 'match') {
          const right = q.pairs.slice().sort((a, b) => a.zh.localeCompare(b.zh));
          html += `<p style="margin:0 0 8px;font-weight:600;">先点左侧英文，再点右侧中文配对：</p><div class="matching-grid">
            <div style="display:grid;gap:6px;">${q.pairs.map(p => {
              const sel = currentQuiz.selectedEn && currentQuiz.selectedEn.qId === q.id && currentQuiz.selectedEn.en === p.en;
              return `<button type="button" class="btn quiz-opt-btn ${sel ? 'selected' : ''}" onclick="currentQuiz.selectedEn={qId:'${q.id}',en:'${escapeJs(p.en)}'};renderActiveQuiz();">${escapeHtml(p.en)} ${q.userPairs[p.en] ? '→ ' + escapeHtml(q.userPairs[p.en]) : ''}</button>`;
            }).join('')}</div>
            <div style="display:grid;gap:6px;">${right.map(p =>
              `<button type="button" class="btn quiz-opt-btn" onclick="pickMatchZh('${q.id}','${escapeJs(p.zh)}')">${escapeHtml(p.zh)}</button>`
            ).join('')}</div></div>`;
        } else {
          html += `<p style="white-space:pre-line;font-weight:600;margin:0 0 8px;">${escapeHtml(q.prompt)}</p><div class="quiz-options">
            ${q.options.map(opt => {
              let cls = 'btn quiz-opt-btn';
              if (currentQuiz.submitted) {
                if (opt === q.answer) cls += ' correct-ans';
                else if (opt === q.userAnswer) cls += ' wrong-ans';
              } else if (q.userAnswer === opt) cls += ' selected';
              return `<button type="button" class="${cls}" ${currentQuiz.submitted ? 'disabled' : ''} onclick="pickQuizOpt('${q.id}','${escapeJs(opt)}')">${escapeHtml(opt)}</button>`;
            }).join('')}</div>`;
        }
        if (currentQuiz.submitted) {
          html += `<div style="margin-top:8px;padding:8px;background:var(--background);border-radius:var(--rounded);font-size:0.86rem;">
            <strong style="color:${q._ok ? 'var(--positive)' : 'var(--error)'};">${q._ok ? '正确' : '有误'}：</strong>${escapeHtml(q.explanation)}</div>`;
        }
        html += '</div>';
      });
      if (!currentQuiz.submitted) {
        html += `<div style="text-align:center;margin-top:var(--space-md);"><button type="button" class="btn btn-primary" style="min-width:200px;" onclick="submitActiveQuiz()">提交判分</button></div>`;
      }
      area.innerHTML = html;
    }

    function pickQuizOpt(qid, opt) {
      const q = currentQuiz.questions.find(x => x.id === qid);
      if (q) { q.userAnswer = opt; renderActiveQuiz(); }
    }
    function pickMatchZh(qid, zh) {
      if (!currentQuiz.selectedEn || currentQuiz.selectedEn.qId !== qid) { showToast('请先点击左侧英文单词。'); return; }
      const q = currentQuiz.questions.find(x => x.id === qid);
      if (q) { q.userPairs[currentQuiz.selectedEn.en] = zh; currentQuiz.selectedEn = null; renderActiveQuiz(); }
    }
    function submitActiveQuiz() {
      let okCount = 0;
      currentQuiz.questions.forEach(q => {
        q._ok = q.type === 'match' ? q.pairs.every(p => q.userPairs[p.en] === p.zh) : q.userAnswer === q.answer;
        if (q._ok) okCount++;
        else {
          const prompt = q.type === 'match' ? '配对：' + q.pairs.map(p => p.en).join(' / ') : q.prompt;
          if (!appState.errorBook.some(e => e.prompt === prompt)) {
            appState.errorBook.unshift({ id: 'eb_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6), prompt, options: q.options || [], answer: q.type === 'match' ? q.explanation : q.answer, explanation: q.explanation });
          }
        }
      });
      currentQuiz.submitted = true;
      appState.quizHistory.push({ date: new Date().toISOString().slice(0, 10), total: currentQuiz.questions.length, correct: okCount });
      saveState();
      renderActiveQuiz();
      refreshAllCounters();
    }

    function renderErrorBook() {
      const box = document.getElementById('errorbook-list');
      if (!appState.errorBook.length) { box.innerHTML = '<div class="panel" style="text-align:center;color:var(--on-surface-variant);">错题本为空。</div>'; return; }
      box.innerHTML = appState.errorBook.map(e => `
        <div class="panel">
          <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;">
            <span class="tag tag-error">待巩固</span>
            <button type="button" class="btn btn-sm" onclick="appState.errorBook=appState.errorBook.filter(x=>x.id!=='${escapeJs(e.id)}');saveState();renderErrorBook();refreshAllCounters();">移出错题本</button>
          </div>
          <p style="white-space:pre-line;font-weight:600;margin:8px 0;">${escapeHtml(e.prompt)}</p>
          <div style="font-size:0.86rem;background:var(--background);padding:8px;border-radius:var(--rounded);">${escapeHtml(e.explanation)}</div>
        </div>`).join('');
    }

    function initDropzone() {
      const dz = document.getElementById('import-dropzone');
      if (!dz) return;
      ['dragenter', 'dragover'].forEach(ev => dz.addEventListener(ev, e => { e.preventDefault(); dz.classList.add('dragover'); }));
      ['dragleave', 'drop'].forEach(ev => dz.addEventListener(ev, e => { e.preventDefault(); dz.classList.remove('dragover'); }));
      dz.addEventListener('drop', e => {
        if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files[0]) {
          handleImportFile(e.dataTransfer.files[0]);
        }
      });
    }

    function handleImportFile(file) {
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        const text = ev.target.result || '';
        document.getElementById('import-paste-area').value = text;
        const deckInput = document.getElementById('import-deck-name');
        if (!deckInput.value.trim()) {
          deckInput.value = file.name.replace(/\.[^.]+$/, '');
        }
        parseImportInput();
      };
      reader.readAsText(file, 'UTF-8');
    }

    function mapCategory(raw) {
      const s = String(raw || '').trim().toLowerCase();
      if (['daily', '日常', '日常高频', '生活'].includes(s)) return { cat: 'daily', catLabel: '日常高频' };
      if (['logistics', 'freight', '货代', '物流', '货代物流', 'shipping'].includes(s)) return { cat: 'logistics', catLabel: '货代物流' };
      if (['trade', 'business', '外贸', '商务', '外贸商务', 'email', 'negotiation'].includes(s)) return { cat: 'trade', catLabel: '外贸商务' };
      return { cat: 'custom', catLabel: raw && String(raw).trim() ? String(raw).trim() : '自定义' };
    }

    function splitCsvLine(line, delim) {
      const res = [];
      let cur = '', inQ = false;
      for (let i = 0; i < line.length; i++) {
        const ch = line[i];
        if (ch === '"') {
          if (inQ && line[i + 1] === '"') { cur += '"'; i++; }
          else inQ = !inQ;
        } else if (ch === delim && !inQ) {
          res.push(cur.trim()); cur = '';
        } else cur += ch;
      }
      res.push(cur.trim());
      return res;
    }

    function normalizeImportedCard(obj) {
      const word = (obj.word || obj.en || obj.term || obj['单词'] || obj['英文'] || '').trim();
      const meaning = (obj.meaning || obj.zh || obj.def || obj.definition || obj['释义'] || obj['中文'] || '').trim();
      if (!word || !meaning) return null;
      const catInfo = mapCategory(obj.cat || obj.category || obj.catLabel || obj['分类'] || 'trade');
      return {
        word,
        meaning,
        ipa: (obj.ipa || obj.phonetic || obj['音标'] || '').trim(),
        pos: (obj.pos || obj['词性'] || '').trim(),
        cat: catInfo.cat,
        catLabel: catInfo.catLabel,
        exEn: (obj.exEn || obj.example || obj.exampleEn || obj['例句'] || obj['英文例句'] || '').trim(),
        exZh: (obj.exZh || obj.exampleZh || obj['例句翻译'] || obj['中文例句'] || '').trim(),
        collocations: (obj.collocations || obj['搭配'] || '').trim(),
        synonyms: (obj.synonyms || obj['近义词'] || '').trim()
      };
    }

    function parseImportInput() {
      const raw = (document.getElementById('import-paste-area').value || '').trim();
      if (!raw) { showToast('请先上传文件或粘贴要导入的内容。', 'error'); return; }

      const deckName = (document.getElementById('import-deck-name').value || '').trim() || ('导入词包 ' + new Date().toISOString().slice(5, 10));
      const existingNorms = new Set(getAllVocab().map(v => normWord(v.word)));

      let cards = [];
      let backupObj = null;
      let extraArticles = [];
      let extraRoleplays = [];

      if (raw.startsWith('{') || raw.startsWith('[')) {
        try {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed)) {
            cards = parsed.map(normalizeImportedCard).filter(Boolean);
          } else if (parsed && typeof parsed === 'object') {
            if (parsed.backupVersion === 1 || parsed.appState) {
              backupObj = parsed.appState || parsed;
            } else {
              const list = parsed.vocab || parsed.cards || parsed.words || parsed.FLASHCARDS || parsed.VOCAB_DATA || [];
              if (Array.isArray(list)) cards = list.map(normalizeImportedCard).filter(Boolean);
              if (Array.isArray(parsed.articles)) extraArticles = parsed.articles;
              if (Array.isArray(parsed.roleplays)) extraRoleplays = parsed.roleplays;
            }
          }
        } catch (e) {
          showToast('JSON 格式解析失败，请检查语法。', 'error');
          return;
        }
      } else {
        const lines = raw.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
        const first = lines[0];
        const delim = first.includes('\t') ? '\t' : (first.includes('|') ? '|' : ',');
        const cols0 = splitCsvLine(first, delim).map(c => c.toLowerCase());
        const headerKeys = ['word', 'en', 'term', '单词', '英文', 'meaning', 'zh', '释义', '中文'];
        const hasHeader = cols0.some(c => headerKeys.includes(c));

        if (hasHeader) {
          const headers = splitCsvLine(lines[0], delim);
          for (let i = 1; i < lines.length; i++) {
            const vals = splitCsvLine(lines[i], delim);
            const obj = {};
            headers.forEach((h, idx) => { obj[h.trim()] = vals[idx] || ''; });
            const c = normalizeImportedCard(obj);
            if (c) cards.push(c);
          }
        } else {
          for (let i = 0; i < lines.length; i++) {
            const vals = splitCsvLine(lines[i], delim);
            if (vals.length >= 2) {
              const c = normalizeImportedCard({
                word: vals[0], meaning: vals[1],
                exEn: vals[2] || '', exZh: vals[3] || '',
                ipa: vals[4] || '', cat: vals[5] || 'custom'
              });
              if (c) cards.push(c);
            }
          }
        }
      }

      if (backupObj) {
        pendingImport = { isBackup: true, backupObj, deckName };
        document.getElementById('import-preview-panel').style.display = 'block';
        document.getElementById('import-preview-summary').textContent = `检测到完整工作台备份 JSON（含 ${(backupObj.customVocab || []).length} 条自定义词汇、${(backupObj.customDecks || []).length} 个词包）。点击确认将恢复此备份。`;
        document.getElementById('import-preview-tbody').innerHTML = '<tr><td colspan="6">完整备份文件，包含学习进度、错题本、打卡记录与自定义词包。</td></tr>';
        return;
      }

      if (!cards.length && !extraArticles.length && !extraRoleplays.length) {
        showToast('未识别到有效的词汇记录，请参考模板格式。', 'error');
        return;
      }

      const dupCount = cards.filter(c => existingNorms.has(normWord(c.word))).length;
      pendingImport = { isBackup: false, deckName, cards, extraArticles, extraRoleplays };

      document.getElementById('import-preview-panel').style.display = 'block';
      document.getElementById('import-preview-summary').textContent =
        `词包「${deckName}」识别出 ${cards.length} 条词汇（其中 ${dupCount} 条与现有词库重名）` +
        (extraArticles.length ? `，附带 ${extraArticles.length} 篇精读文章` : '') +
        (extraRoleplays.length ? `，附带 ${extraRoleplays.length} 个对话剧本` : '');

      document.getElementById('import-preview-tbody').innerHTML = cards.slice(0, 60).map(c => {
        const isDup = existingNorms.has(normWord(c.word));
        return `<tr>
          <td><strong>${escapeHtml(c.word)}</strong></td>
          <td>${escapeHtml(c.meaning)}</td>
          <td>${escapeHtml(c.pos || '-')} / ${escapeHtml(c.catLabel)}</td>
          <td class="mono">${escapeHtml(c.ipa || '-')}</td>
          <td style="max-width:260px;">${escapeHtml(c.exEn || '-')}</td>
          <td><span class="tag ${isDup ? 'tag-warning' : 'tag-positive'}">${isDup ? '重名' : '新增'}</span></td>
        </tr>`;
      }).join('');
    }

    function clearImportPreview() {
      pendingImport = null;
      document.getElementById('import-preview-panel').style.display = 'none';
    }

    function commitImport() {
      if (!pendingImport) return;
      if (pendingImport.isBackup) {
        const b = pendingImport.backupObj;
        appState = Object.assign({}, JSON.parse(JSON.stringify(DEFAULT_STATE)), b);
        saveState();
        clearImportPreview();
        initUI();
        showToast('完整备份已恢复！', 'success');
        return;
      }

      const mode = document.getElementById('import-mode-select').value;
      const deckId = 'deck_' + Date.now();
      const deckName = pendingImport.deckName;
      const existingNorms = new Set(getAllVocab().map(v => normWord(v.word)));

      let added = 0;
      if (pendingImport.cards.length) {
        if (mode === 'new_deck') {
          appState.customDecks.push({ id: deckId, name: deckName, createdAt: new Date().toISOString().slice(0, 10) });
        }
        pendingImport.cards.forEach((c, i) => {
          if (mode === 'merge' && existingNorms.has(normWord(c.word))) return;
          appState.customVocab.push(Object.assign({}, c, {
            id: 'imp_' + Date.now() + '_' + i + '_' + Math.random().toString(36).slice(2, 5),
            deckId: mode === 'new_deck' ? deckId : 'builtin_core',
            deckName: mode === 'new_deck' ? deckName : '内置核心词库 (60词)',
            source: deckName
          }));
          existingNorms.add(normWord(c.word));
          added++;
        });
      }

      (pendingImport.extraArticles || []).forEach((a, i) => {
        if (a && a.title && Array.isArray(a.sentences)) {
          appState.customArticles.push(Object.assign({ id: 'art_imp_' + Date.now() + '_' + i }, a));
        }
      });
      (pendingImport.extraRoleplays || []).forEach((r, i) => {
        if (r && r.title && Array.isArray(r.lines)) {
          appState.customRoleplays.push(Object.assign({ id: 'rp_imp_' + Date.now() + '_' + i }, r));
        }
      });

      saveState();
      clearImportPreview();
      document.getElementById('import-paste-area').value = '';
      populateDeckSelectors();
      populateReadingSelector();
      populateRoleplaySelector();
      renderDeckManager();
      refreshAllCounters();
      rebuildFlashcardQueue(false);
      showToast(`导入成功：新增 ${added} 条词汇${mode === 'new_deck' ? `至词包「${deckName}」` : ''}！`, 'success');
    }

    function handleManualAddCard() {
      const word = document.getElementById('add-word').value.trim();
      const meaning = document.getElementById('add-meaning').value.trim();
      if (!word || !meaning) { showToast('请填写英文单词和中文释义。', 'error'); return; }
      const deckName = document.getElementById('add-deck').value.trim() || '我的生词本';
      let deck = appState.customDecks.find(d => d.name === deckName);
      if (!deck) {
        deck = { id: 'deck_' + Date.now(), name: deckName, createdAt: new Date().toISOString().slice(0, 10) };
        appState.customDecks.push(deck);
      }
      const cat = document.getElementById('add-cat').value;
      appState.customVocab.push({
        id: 'man_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
        deckId: deck.id,
        deckName: deck.name,
        cat,
        catLabel: CAT_LABELS[cat] || '自定义',
        word,
        meaning,
        ipa: document.getElementById('add-ipa').value.trim(),
        pos: document.getElementById('add-pos').value.trim() || 'n.',
        exEn: document.getElementById('add-ex-en').value.trim(),
        exZh: document.getElementById('add-ex-zh').value.trim(),
        collocations: '', synonyms: '', source: deck.name
      });
      saveState();
      ['add-word', 'add-meaning', 'add-ipa', 'add-ex-en', 'add-ex-zh'].forEach(id => document.getElementById(id).value = '');
      populateDeckSelectors();
      renderDeckManager();
      refreshAllCounters();
      showToast(`已将「${word}」加入词包「${deck.name}」！`, 'success');
    }

    function renderDeckManager() {
      const tbody = document.getElementById('deck-manager-tbody');
      if (!tbody) return;
      const vocab = getAllVocab();
      tbody.innerHTML = getAllDecks().map(d => {
        const items = vocab.filter(v => v.deckId === d.id);
        const m = items.filter(v => getWordStatus(v.id) === 'mastered').length;
        return `<tr>
          <td><strong>${escapeHtml(d.name)}</strong></td>
          <td><span class="tag ${d.builtin ? 'tag-primary' : 'tag-positive'}">${d.builtin ? '内置' : '自定义导入'}</span></td>
          <td class="mono">${items.length}</td>
          <td class="mono">${m} / ${items.length}</td>
          <td>
            <div class="btn-row">
              <button type="button" class="btn btn-sm" onclick="studyDeck('${escapeJs(d.id)}')">去刷卡</button>
              <button type="button" class="btn btn-sm" onclick="exportSingleDeckCsv('${escapeJs(d.id)}','${escapeJs(d.name)}')">导出CSV</button>
              ${d.builtin ? '' : `<button type="button" class="btn btn-danger btn-sm" onclick="deleteCustomDeck('${escapeJs(d.id)}',this)">删除</button>`}
            </div>
          </td>
        </tr>`;
      }).join('');
    }

    function studyDeck(deckId) {
      populateDeckSelectors();
      document.getElementById('fc-deck-select').value = deckId;
      switchTab('flashcards');
      rebuildFlashcardQueue(false);
    }

    function deleteCustomDeck(deckId, btn) {
      if (btn.dataset.armed !== 'true') {
        btn.dataset.armed = 'true';
        btn.classList.add('armed');
        btn.textContent = '确认删除';
        setTimeout(() => { if (btn.dataset.armed === 'true') { btn.dataset.armed = 'false'; btn.classList.remove('armed'); btn.textContent = '删除'; } }, 3500);
        return;
      }
      appState.customDecks = appState.customDecks.filter(d => d.id !== deckId);
      appState.customVocab = appState.customVocab.filter(v => v.deckId !== deckId);
      saveState();
      populateDeckSelectors();
      renderDeckManager();
      refreshAllCounters();
      showToast('已删除自定义词包。', 'success');
    }

    function downloadTemplateCsv() {
      const csv = 'word,meaning,ipa,pos,category,example,exampleZh,collocations,synonyms\n' +
        'bill of lading,海运提单,/bɪl əv ˈleɪdɪŋ/,n.,logistics,"Please send the copy of B/L for balance payment.",请发送提单副本以便支付尾款。,"telex B/L, draft B/L",shipping document\n' +
        'lead time,交货期,/ˈliːd taɪm/,n. phr.,trade,"The lead time is 20 days after deposit.",定金后交货期为20天。,production lead time,turnaround time\n';
      triggerDownload('english-studio-import-template.csv', csv, 'text/csv;charset=utf-8');
    }

    function downloadTemplateJson() {
      const tpl = {
        vocab: [
          { word: 'consignee', meaning: '收货人', ipa: '/ˌkɒnsaɪˈniː/', pos: 'n.', cat: 'logistics', exEn: 'Confirm the consignee details.', exZh: '请确认收货人信息。' }
        ],
        articles: [
          { title: '示例精读文章标题', topic: 'trade', sentences: [{ en: 'Please confirm the consignee details before shipment.', zh: '发货前请确认收货人信息。' }] }
        ],
        roleplays: [
          { title: '示例谈判对话', roleAName: 'Buyer', roleBName: 'Supplier', lines: [{ role: 'A', en: 'What is your lead time?', zh: '你们的交期是多久？' }, { role: 'B', en: 'About 20 days.', zh: '大约 20 天。' }] }
        ]
      };
      triggerDownload('english-studio-import-template.json', JSON.stringify(tpl, null, 2), 'application/json;charset=utf-8');
    }

    function exportCsvRows(list, filename) {
      const esc = v => '"' + String(v || '').replace(/"/g, '""') + '"';
      const lines = ['word,meaning,ipa,pos,category,example,exampleZh,collocations,synonyms,status'];
      list.forEach(c => {
        lines.push([c.word, c.meaning, c.ipa, c.pos, c.catLabel || c.cat, c.exEn, c.exZh, c.collocations, c.synonyms, getWordStatus(c.id)].map(esc).join(','));
      });
      triggerDownload(filename, lines.join('\n'), 'text/csv;charset=utf-8');
      showToast(`已导出 ${list.length} 条词汇至 ${filename}`, 'success');
    }

    function exportVocabCsv() { exportCsvRows(getAllVocab(), 'english-studio-all-vocab.csv'); }
    function exportSingleDeckCsv(deckId, name) { exportCsvRows(getAllVocab().filter(v => v.deckId === deckId), `${name}.csv`); }

    function exportFullBackupJson() {
      const payload = { backupVersion: 1, exportedAt: new Date().toISOString(), appState };
      triggerDownload('personal-english-studio-backup.json', JSON.stringify(payload, null, 2), 'application/json;charset=utf-8');
      showToast('已导出完整备份 JSON（含进度与自定义词包）。', 'success');
    }

    // =========================================================
    // 13.5 GITHUB GIST CLOUD SYNC
    // =========================================================
    const SYNC_CONFIG_KEY = 'personal_english_studio_sync_v1';
    const SYNC_FILENAME = 'personal-english-studio-sync.json';
    let syncConfig = { token: '', gistId: '', autoSync: false, lastSyncAt: '' };
    let autoSyncTimer = null;

    function loadSyncConfig() {
      try {
        const raw = localStorage.getItem(SYNC_CONFIG_KEY);
        if (raw) syncConfig = Object.assign({ token: '', gistId: '', autoSync: false, lastSyncAt: '' }, JSON.parse(raw));
      } catch (e) {}
    }

    function saveSyncConfig() {
      const tEl = document.getElementById('sync-token-input');
      const gEl = document.getElementById('sync-gist-id-input');
      const aEl = document.getElementById('sync-auto-checkbox');
      if (tEl) syncConfig.token = tEl.value.trim();
      if (gEl) syncConfig.gistId = gEl.value.trim();
      if (aEl) syncConfig.autoSync = !!aEl.checked;
      try {
        localStorage.setItem(SYNC_CONFIG_KEY, JSON.stringify(syncConfig));
      } catch (e) {}
      renderSyncUI();
    }

    function renderSyncUI() {
      const tEl = document.getElementById('sync-token-input');
      const gEl = document.getElementById('sync-gist-id-input');
      const aEl = document.getElementById('sync-auto-checkbox');
      const badge = document.getElementById('sync-status-badge');
      const topLbl = document.getElementById('topbar-sync-label');
      if (tEl && document.activeElement !== tEl) tEl.value = syncConfig.token || '';
      if (gEl && document.activeElement !== gEl) gEl.value = syncConfig.gistId || '';
      if (aEl) aEl.checked = !!syncConfig.autoSync;

      if (syncConfig.token && syncConfig.gistId) {
        if (badge) { badge.className = 'tag tag-positive'; badge.textContent = syncConfig.lastSyncAt ? '已同步 ' + syncConfig.lastSyncAt.slice(5, 16).replace('T', ' ') : '已连接'; }
        if (topLbl) topLbl.textContent = '已同步';
      } else if (syncConfig.token) {
        if (badge) { badge.className = 'tag tag-warning'; badge.textContent = '待首次推送'; }
        if (topLbl) topLbl.textContent = '待推送';
      } else {
        if (badge) { badge.className = 'tag'; badge.textContent = '未配置'; }
        if (topLbl) topLbl.textContent = '云同步';
      }
    }

    function openCloudSyncPanel() {
      switchTab('import');
      renderSyncUI();
      const el = document.getElementById('cloud-sync-panel');
      if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function toggleTokenVisibility() {
      const tEl = document.getElementById('sync-token-input');
      const bEl = document.getElementById('sync-token-eye-btn');
      if (!tEl) return;
      if (tEl.type === 'password') { tEl.type = 'text'; if (bEl) bEl.textContent = '隐藏'; }
      else { tEl.type = 'password'; if (bEl) bEl.textContent = '显示'; }
    }

    function copyGistId() {
      saveSyncConfig();
      if (!syncConfig.gistId) { showToast('当前还没有 Gist ID，请先推送一次。', 'error'); return; }
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(syncConfig.gistId).then(() => showToast('已复制 Gist ID，发到手机填入即可。', 'success')).catch(() => fallbackCopy(syncConfig.gistId));
      } else fallbackCopy(syncConfig.gistId);
    }

    function clearSyncConfig(btn) {
      if (btn.dataset.armed !== 'true') {
        btn.dataset.armed = 'true';
        btn.classList.add('armed');
        btn.textContent = '确认清空';
        setTimeout(() => { if (btn.dataset.armed === 'true') { btn.dataset.armed = 'false'; btn.classList.remove('armed'); btn.textContent = '清空配置'; } }, 3500);
        return;
      }
      btn.dataset.armed = 'false';
      btn.classList.remove('armed');
      btn.textContent = '清空配置';
      syncConfig = { token: '', gistId: '', autoSync: false, lastSyncAt: '' };
      try { localStorage.removeItem(SYNC_CONFIG_KEY); } catch (e) {}
      const msg = document.getElementById('sync-msg');
      if (msg) msg.textContent = '已清空本机同步配置（云端 Gist 与本地学习数据不受影响）。';
      renderSyncUI();
      showToast('已清空本机云同步配置。', 'success');
    }

    function scheduleAutoSync() {
      if (!syncConfig.autoSync || !syncConfig.token || !syncConfig.gistId) return;
      clearTimeout(autoSyncTimer);
      autoSyncTimer = setTimeout(() => { syncPushToGist(true); }, 3000);
    }

    function explainSyncError(status) {
      if (status === 401) return 'Token 无效、已过期，或未勾选 gist 权限（401）。';
      if (status === 403) return '权限不足或触发频率限制（403）。';
      if (status === 404) return '找不到该 Gist ID，请核对是否复制完整（404）。';
      return '请求失败，状态码：' + status;
    }

    async function syncPushToGist(silent) {
      saveSyncConfig();
      const msg = document.getElementById('sync-msg');
      if (!syncConfig.token) {
        if (!silent) showToast('请先填入 GitHub Token（勾选 gist 权限）。', 'error');
        if (msg) msg.textContent = '请先填写 GitHub Token。';
        return;
      }
      const nowIso = new Date().toISOString();
      const payload = JSON.stringify({ backupVersion: 1, updatedAt: nowIso, appState });
      const isCreate = !syncConfig.gistId;
      const url = isCreate ? 'https://api.github.com/gists' : ('https://api.github.com/gists/' + encodeURIComponent(syncConfig.gistId));
      const bodyObj = isCreate
        ? { description: 'Personal English Studio Cloud Sync', public: false, files: { [SYNC_FILENAME]: { content: payload } } }
        : { files: { [SYNC_FILENAME]: { content: payload } } };

      const pushBtn = document.getElementById('sync-push-btn');
      if (pushBtn && !silent) pushBtn.disabled = true;
      if (msg) msg.textContent = isCreate ? '正在创建私有 Gist 并上传...' : '正在推送到云端...';

      try {
        const res = await fetch(url, {
          method: isCreate ? 'POST' : 'PATCH',
          headers: {
            'Accept': 'application/vnd.github+json',
            'Authorization': 'Bearer ' + syncConfig.token,
            'Content-Type': 'application/json'
          },
          body: JSON.stringify(bodyObj)
        });
        if (!res.ok) {
          const errText = explainSyncError(res.status);
          if (msg) msg.textContent = errText;
          if (!silent) showToast(errText, 'error');
          return;
        }
        const data = await res.json();
        if (data && data.id) syncConfig.gistId = data.id;
        syncConfig.lastSyncAt = nowIso;
        try { localStorage.setItem(SYNC_CONFIG_KEY, JSON.stringify(syncConfig)); } catch (e) {}
        renderSyncUI();
        const okMsg = isCreate ? ('已自动创建私有 Gist 并推送成功！Gist ID：' + syncConfig.gistId) : ('推送成功（' + nowIso.slice(11, 19) + ' UTC）');
        if (msg) msg.textContent = okMsg;
        if (!silent) showToast(isCreate ? '云同步已开启！请复制 Gist ID 到另一台设备。' : '进度与词包已推送到云端。', 'success');
      } catch (e) {
        if (msg) msg.textContent = '网络请求失败，请检查网络连接。';
        if (!silent) showToast('推送失败：请检查网络。', 'error');
      } finally {
        if (pushBtn && !silent) pushBtn.disabled = false;
      }
    }

    async function syncPullFromGist() {
      saveSyncConfig();
      const msg = document.getElementById('sync-msg');
      if (!syncConfig.token || !syncConfig.gistId) {
        showToast('拉取前请同时填入 GitHub Token 和 Gist ID。', 'error');
        if (msg) msg.textContent = '请先填写 Token 和 Gist ID。';
        return;
      }
      const pullBtn = document.getElementById('sync-pull-btn');
      if (pullBtn) pullBtn.disabled = true;
      if (msg) msg.textContent = '正在从云端拉取...';

      try {
        const res = await fetch('https://api.github.com/gists/' + encodeURIComponent(syncConfig.gistId), {
          headers: {
            'Accept': 'application/vnd.github+json',
            'Authorization': 'Bearer ' + syncConfig.token
          }
        });
        if (!res.ok) {
          const errText = explainSyncError(res.status);
          if (msg) msg.textContent = errText;
          showToast(errText, 'error');
          return;
        }
        const gist = await res.json();
        const fileObj = (gist.files && gist.files[SYNC_FILENAME]) || (gist.files && Object.values(gist.files)[0]);
        if (!fileObj || (!fileObj.content && !fileObj.raw_url)) {
          if (msg) msg.textContent = '该 Gist 中没有找到同步数据文件。';
          showToast('未找到同步数据文件。', 'error');
          return;
        }
        let rawContent = fileObj.content || '';
        if (fileObj.truncated && fileObj.raw_url) {
          if (msg) msg.textContent = '数据较大，正在拉取完整云端文件...';
          const rawRes = await fetch(fileObj.raw_url);
          if (!rawRes.ok) {
            const errText = '拉取完整云端文件失败，状态码：' + rawRes.status;
            if (msg) msg.textContent = errText;
            showToast(errText, 'error');
            return;
          }
          rawContent = await rawRes.text();
        }
        const parsed = JSON.parse(rawContent);
        const incoming = parsed.appState || parsed;
        appState = Object.assign({}, JSON.parse(JSON.stringify(DEFAULT_STATE)), incoming, {
          spellingStats: Object.assign({}, DEFAULT_STATE.spellingStats, incoming.spellingStats || {}),
          emailVars: Object.assign({}, DEFAULT_STATE.emailVars, incoming.emailVars || {}),
          customDecks: Array.isArray(incoming.customDecks) ? incoming.customDecks : [],
          customVocab: Array.isArray(incoming.customVocab) ? incoming.customVocab : [],
          customArticles: Array.isArray(incoming.customArticles) ? incoming.customArticles : [],
          customRoleplays: Array.isArray(incoming.customRoleplays) ? incoming.customRoleplays : [],
          customEmailTemplates: incoming.customEmailTemplates || {},
          quizHistory: Array.isArray(incoming.quizHistory) ? incoming.quizHistory : [],
          errorBook: Array.isArray(incoming.errorBook) ? incoming.errorBook : []
        });
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(appState)); } catch (e) {}
        syncConfig.lastSyncAt = parsed.updatedAt || new Date().toISOString();
        try { localStorage.setItem(SYNC_CONFIG_KEY, JSON.stringify(syncConfig)); } catch (e) {}
        initUI();
        if (msg) msg.textContent = '已从云端拉取最新数据（共 ' + getAllVocab().length + ' 词）。';
        showToast('云端数据拉取成功，已刷新全部模块！', 'success');
      } catch (e) {
        if (msg) msg.textContent = '拉取或解析失败，请检查网络或 Gist 内容。';
        showToast('拉取失败，请重试。', 'error');
      } finally {
        if (pullBtn) pullBtn.disabled = false;
      }
    }

    function initUI() {
      applyTheme();
      populateDeckSelectors();
      populateReadingSelector();
      populateRoleplaySelector();
      document.getElementById('email-recipient').value = appState.emailVars.recipient;
      document.getElementById('email-sender').value = appState.emailVars.sender;
      document.getElementById('email-company').value = appState.emailVars.company;
      document.getElementById('email-product').value = appState.emailVars.product;
      spDeck = getAllVocab();
      renderDashboard();
      rebuildFlashcardQueue(false);
      renderSpellingCard();
      renderVocabLab();
      renderReadingArticle();
      renderEmailTemplatePills();
      renderEmailTemplate();
      renderNegStage();
      renderRoleplayScene();
      startNewQuiz();
      renderErrorBook();
      renderDeckManager();
      renderSyncUI();
      switchTab(appState.activeTab || 'dashboard');
      refreshIcons();
    }

    document.addEventListener('DOMContentLoaded', async () => {
      loadSyncConfig();
      await loadState();
      initDropzone();
      initUI();
      if (window.notebookAppApi && typeof window.notebookAppApi.notifyAppReady === 'function') {
        try { window.notebookAppApi.notifyAppReady(); } catch (e) {}
      }
    });
  </script>
</body>
</html>
