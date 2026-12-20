<!doctype html><html lang="tr"><head><meta charset="utf-8"><meta name="apple-mobile-web-app-capable" content="yes"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-title" content="GünlükVird"><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>GünlükVird.53</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Literata:opsz,wght@7..72,500;7..72,600&family=Noto+Naskh+Arabic:wght@400;500&display=swap">
<style>
  /* Layout: one narrow column, a date header with a thin progress line, then big tappable rows.
     Palette: cool mist ground, deep pine accent, rust only for "missed yesterday". */
  :root {
    --bg: #F1F5F3;
    --surface: #FFFFFF;
    --ink: #14282A;
    --muted: #587070;
    --line: #D6E0DB;
    --accent: #1D6B58;
    --accent-ink: #FFFFFF;
    --warn: #9A4A1C;
    --track: #DCE6E1;
    --c-sabah: #A8650F; --c-sabah-ink: #FFFFFF;
    --c-aksam: #5A55C8; --c-aksam-ink: #FFFFFF;
    --c-hadis: #0E7490; --c-hadis-ink: #FFFFFF;
    --font-display: 'Literata', Georgia, 'Times New Roman', serif;
    --font-body: 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
  }
  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --bg: #0D1816;
      --surface: #14241F;
      --ink: #E4EFEA;
      --muted: #8FA7A0;
      --line: #25393A;
      --accent: #4FC2A2;
      --accent-ink: #06211B;
      --warn: #E5A275;
      --track: #1F322E;
      --c-sabah: #E9B25A; --c-sabah-ink: #2A1A02;
      --c-aksam: #A3A1F2; --c-aksam-ink: #15143A;
      --c-hadis: #5CC3DB; --c-hadis-ink: #062A33;
      color-scheme: dark;
    }
  }
  :root[data-theme="dark"] {
    --bg: #0D1816;
    --surface: #14241F;
    --ink: #E4EFEA;
    --muted: #8FA7A0;
    --line: #25393A;
    --accent: #4FC2A2;
    --accent-ink: #06211B;
    --warn: #E5A275;
    --track: #1F322E;
    --c-sabah: #E9B25A; --c-sabah-ink: #2A1A02;
    --c-aksam: #A3A1F2; --c-aksam-ink: #15143A;
    --c-hadis: #5CC3DB; --c-hadis-ink: #062A33;
    color-scheme: dark;
  }

  * { box-sizing: border-box; }
  body {
    background: var(--bg);
    color: var(--ink);
    font-family: var(--font-body);
    font-size: 16px;
    line-height: 1.45;
    padding-block: 20px 40px;
    padding-left: max(16px, env(safe-area-inset-left, 0px));
    padding-right: max(16px, env(safe-area-inset-right, 0px));
  }
  .wrap { max-width: 560px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; padding-bottom: calc(150px + env(safe-area-inset-bottom, 0px)); }

  .top { display: flex; align-items: flex-end; justify-content: space-between; gap: 12px; }
  .weekday { margin: 0; font-size: 12px; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); font-weight: 600; }
  h1 { margin: 2px 0 0; font-family: var(--font-display); font-weight: 600; font-size: 32px; line-height: 1.1; text-wrap: balance; }

  button { font: inherit; color: inherit; cursor: pointer; }
  button:focus-visible, input:focus-visible, summary:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
  .ghost {
    background: transparent; border: 1px solid var(--line); border-radius: 999px;
    padding: 8px 16px; font-size: 14px; font-weight: 500; color: var(--ink);
  }
  .ghost[aria-pressed="true"] { background: var(--accent); border-color: var(--accent); color: var(--accent-ink); }

  .progress { display: flex; flex-direction: column; gap: 8px; }
  .bar { height: 6px; border-radius: 3px; background: var(--track); overflow: hidden; }
  .bar span { display: block; height: 100%; width: 0; background: var(--accent); border-radius: 3px; transition: width .3s ease; }
  .progress p { margin: 0; font-size: 14px; color: var(--muted); font-variant-numeric: tabular-nums; }

  ul { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 10px; }
  li { transition: opacity .22s ease, transform .22s ease; }
  li.leaving { opacity: 0; transform: translateX(28px); }

  .row {
    width: 100%; display: flex; align-items: center; gap: 14px; text-align: left;
    background: var(--surface); border: 1px solid var(--line); border-radius: 14px;
    padding: 14px 16px; min-height: 64px;
  }
  .row .box {
    flex: none; width: 30px; height: 30px; border-radius: 50%;
    border: 2px solid var(--accent); display: grid; place-items: center; color: var(--accent-ink);
  }
  .row .box svg { width: 18px; height: 18px; opacity: 0; }
  .row .count { flex: none; font-weight: 600; font-size: 20px; color: var(--accent); font-variant-numeric: tabular-nums; min-width: 3.2ch; }
  .row .text { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 2px; overflow-wrap: anywhere; }
  .row .name { font-weight: 500; }
  .row .missed { font-size: 12px; color: var(--warn); font-weight: 500; }
  .row .note.clamp { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 2; line-clamp: 2; overflow: hidden; }
  .row .note { font-size: 13px; line-height: 1.4; color: var(--muted); }
  .row:active { transform: scale(.99); }

  .row.todo:active { transform: none; }
  li.g-sabah { --gc: var(--c-sabah); --gc-ink: var(--c-sabah-ink); }
  li.g-gun { --gc: var(--accent); --gc-ink: var(--accent-ink); }
  li.g-aksam { --gc: var(--c-aksam); --gc-ink: var(--c-aksam-ink); }
  li.g-hadis { --gc: var(--c-hadis); --gc-ink: var(--c-hadis-ink); }
  li.gsec.g-hadis { border-bottom: 2px solid var(--gc); padding-bottom: 6px; }
  .row .note.clamp3 { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 3; line-clamp: 3; overflow: hidden; }
  .tesb { flex: none; width: 52px; height: 56px; border-radius: 12px; border: 2px solid var(--gc, var(--accent)); background: transparent; color: var(--gc, var(--accent)); display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 1px; font-weight: 700; font-size: 15px; touch-action: manipulation; font-variant-numeric: tabular-nums; }
  .tesb svg { width: 24px; height: 24px; }
  .sidectr { position: fixed; z-index: 25; right: max(10px, env(safe-area-inset-right, 0px)); bottom: calc(var(--dockh, 150px) + 14px); width: 72px; min-height: 84px; border-radius: 18px; border: 0; background: var(--accent); color: var(--accent-ink); display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px; font-weight: 700; box-shadow: 0 4px 16px rgba(0,0,0,.25); touch-action: manipulation; }
  .sidectr .plus { font-size: 12px; opacity: .85; }
  .sidectr .cur { font-size: 26px; line-height: 1; font-variant-numeric: tabular-nums; }
  .sidectr .of { font-size: 12px; opacity: .85; }
  .duas.withctr .duas-in { padding-right: 84px; }
  .duas, .duas-in, .dua, .dua .body, .dua .body > div { min-width: 0; max-width: 100%; }
  .duas { overflow-x: hidden; -webkit-text-size-adjust: 100%; text-size-adjust: 100%; }
  .duas-in { width: 100%; }
  .dua summary { overflow-wrap: anywhere; }
  .dua .tr, .dua .mean, .dua .ar, .dua .note { overflow-wrap: anywhere; word-break: break-word; white-space: pre-line; max-width: 100%; min-width: 0; }
  .dua .ar { white-space: pre-line; }
  .duas, .duas * { box-sizing: border-box; }
  .duas { max-width: 100vw; overflow-x: hidden; }
  .duactr { position: sticky; top: env(safe-area-inset-top, 0px); z-index: 5; display: flex; align-items: baseline; flex-wrap: wrap; gap: 4px 8px; padding: 10px 14px; border-radius: 14px; background: var(--accent); color: var(--accent-ink); box-shadow: 0 4px 14px rgba(0, 0, 0, .18); user-select: none; -webkit-user-select: none; }
  .duactr .cur { font-family: var(--font-display); font-size: 34px; font-weight: 600; line-height: 1; font-variant-numeric: tabular-nums; }
  .duactr .of { font-size: 18px; opacity: .85; font-variant-numeric: tabular-nums; }
  .targetrow { display: flex; align-items: center; gap: 8px; padding: 6px 4px 0 6px; font-size: 13px; color: var(--muted, var(--ink)); }
  .targetsw { display: inline-flex; border: 1px solid var(--line); border-radius: 999px; overflow: hidden; }
  .targetsw button { background: transparent; color: var(--ink); border: 0; padding: 6px 16px; min-height: 32px; font-size: 14px; font-weight: 600; font-variant-numeric: tabular-nums; touch-action: manipulation; }
  .targetsw button.on { background: var(--accent); color: var(--accent-ink); }
  .duactr .targetsw { border-color: rgba(255,255,255,.55); }
  .duactr .targetsw button { color: var(--accent-ink); min-height: 28px; padding: 3px 12px; font-size: 13px; }
  .duactr .targetsw button.on { background: var(--accent-ink); color: var(--accent); }
  .duactr .hint { margin-left: auto; font-size: 12px; opacity: .85; }
  .duactr.pulse { transform: scale(1.02); }
  .duactr { transition: transform .08s ease; }
  .dock.compact .tasbih .steps button { min-height: 44px; font-size: 18px; border-radius: 12px; }
  .dock.compact { padding-top: 8px; padding-bottom: calc(8px + env(safe-area-inset-bottom, 0px)); }
  .dock.compact .tasbih .total { font-size: 20px; }
  .duas .dua .ar { font-size: calc(clamp(20px, 6.2vw, 28px) * var(--dz, 1)); }
  .duas .dua .tr { font-size: calc(17px * var(--dz, 1)); }
  .duas .dua .mean { font-size: calc(15px * var(--dz, 1)); }
  .duas .dua summary { font-size: calc(16px * var(--dz, 1)); }
  .duas { touch-action: pan-y; }
  .zbtn { min-width: 44px; padding-left: 10px; padding-right: 10px; font-weight: 700; }
  .dua .acts2 { display: flex; flex-wrap: wrap; gap: 8px; }
  .spk { display: inline-flex; align-items: center; gap: 6px; background: transparent; border: 1px solid var(--line); border-radius: 999px; padding: 8px 14px; font-size: 14px; color: var(--ink); touch-action: manipulation; }
  .spk svg { width: 18px; height: 18px; }
  .spk.on { border-color: var(--accent); color: var(--accent); font-weight: 600; }
  li[class*="g-"] > .row.todo { border-left: 5px solid var(--gc); }
  li[class*="g-"] .combo, li[class*="g-"] .docbtn { background: var(--gc); color: var(--gc-ink); }
  li[class*="g-"] .tick.sq, li[class*="g-"] .tick.sq .cap { border-color: var(--gc); color: var(--gc); }
  li[class*="g-"] .tick.sq .cap { border: 0; }
  li.gsec { list-style: none; display: flex; flex-wrap: wrap; align-items: baseline; gap: 4px 10px; padding: 14px 4px 2px; color: var(--gc); font-weight: 700; font-size: 13px; letter-spacing: .06em; text-transform: uppercase; }
  li.gsec .times { font-weight: 500; letter-spacing: 0; text-transform: none; font-size: 13px; color: var(--muted); font-variant-numeric: tabular-nums; }
  li.gsec.g-sabah, li.gsec.g-gun, li.gsec.g-aksam { border-bottom: 2px solid var(--gc); padding-bottom: 6px; }
  .city { display: flex; align-items: center; gap: 8px; font-size: 13px; color: var(--muted); }
  .cust { display: flex; flex-wrap: wrap; gap: 8px; align-items: flex-end; margin-top: 8px; }
  .cust label { display: flex; flex-direction: column; gap: 4px; font-size: 12px; color: var(--muted); flex: 1; min-width: 120px; }
  .cust input { font: inherit; font-size: 16px; color: var(--ink); background: var(--surface); border: 1px solid var(--line); border-radius: 10px; padding: 9px 10px; width: 100%; }
  .cust p { flex-basis: 100%; margin: 0; font-size: 12px; color: var(--muted); }
  .city select { font: inherit; font-size: 14px; color: var(--ink); background: var(--surface); border: 1px solid var(--line); border-radius: 999px; padding: 6px 12px; }
  .tick { flex: none; background: transparent; border: 0; padding: 8px; margin: -8px; display: flex; flex-direction: column; align-items: center; gap: 3px; touch-action: manipulation; }
  .tick.sq {
    flex: none; width: 66px; height: 56px; margin: 0; padding: 4px; gap: 2px; justify-content: center;
    border: 2px solid var(--accent); border-radius: 12px; color: var(--accent);
  }
  .tick.sq svg { width: 24px; height: 24px; opacity: 1; }
  .tick.sq .cap { font-size: 13px; line-height: 1; font-weight: 700; }
  .tick.sq .cap.long { font-size: 11px; letter-spacing: -.2px; }
  .tick .cap { font-size: 11px; font-weight: 600; color: var(--accent); }
  .ctr {
    flex: none; min-width: 72px; min-height: 52px; display: flex; flex-direction: column; align-items: center; justify-content: center;
    background: var(--accent); color: var(--accent-ink); border: 0; border-radius: 14px; padding: 6px 10px;
    font-variant-numeric: tabular-nums; touch-action: manipulation; user-select: none; -webkit-user-select: none;
  }
  .combo {
    flex: 1; min-width: 0; display: flex; align-items: center; gap: 8px; text-align: left;
    background: var(--accent); color: var(--accent-ink); border: 0; border-radius: 14px; padding: 10px 10px;
    touch-action: manipulation; user-select: none; -webkit-user-select: none;
  }
  .cumbar { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 6px 6px 0; font-size: 12px; color: var(--muted); }
  .cumreset { flex: none; background: transparent; border: 1px solid var(--line); border-radius: 999px; padding: 6px 12px; font-size: 13px; color: var(--muted); touch-action: manipulation; }
  .cumreset.confirm { border-color: var(--warn); color: var(--warn); font-weight: 600; }
  .combo:active { transform: scale(.98); }
  .combo .text { color: inherit; }
  .combo .name, .combo .note, .combo .missed { color: inherit; }
  .combo .note { opacity: .85; }
  .combo .missed { opacity: .9; text-decoration: underline; }
  .combo .ctr { flex: none; min-width: 46px; min-height: 0; background: transparent; padding: 0; border-radius: 0; border-left: 1px solid currentColor; padding-left: 8px; }
  .ctr .cur { font-size: 20px; font-weight: 600; line-height: 1.1; }
  .ctr .of { font-size: 12px; opacity: .8; }
  .ctr .plus { font-size: 11px; font-weight: 600; letter-spacing: .04em; opacity: .85; }
  .undo { flex: none; border: 1px solid var(--line); border-radius: 999px; padding: 6px 12px; font-size: 13px; color: var(--muted); }
  .ctr:active { transform: scale(.95); }
  .row.todo { gap: 6px; padding: 8px; }
  .docbtn {
    flex: none; width: 48px; height: 56px; border-radius: 12px; border: 0; background: var(--accent);
    color: var(--accent-ink); display: grid; place-items: center; touch-action: manipulation;
  }
  .docbtn svg { width: 26px; height: 26px; }
  .duas-actions { display: flex; flex-wrap: wrap; gap: 8px; }
  .duas-actions .ghost { white-space: nowrap; }
  .duas-head { flex-wrap: wrap; }
  .acts { flex: none; display: flex; flex-direction: column; gap: 6px; align-items: stretch; }
  .editbtn {
    background: transparent; border: 2px solid var(--accent); border-radius: 999px; padding: 8px 14px;
    font-size: 14px; font-weight: 600; color: var(--accent); touch-action: manipulation;
  }
  .row.editf { flex-direction: column; align-items: stretch; gap: 10px; }
  .editf label { display: flex; flex-direction: column; gap: 4px; font-size: 12px; color: var(--muted); font-weight: 500; }
  .editf input, .editf textarea {
    font: inherit; font-size: 16px; color: var(--ink); background: var(--bg); border: 1px solid var(--line);
    border-radius: 10px; padding: 10px 12px; width: 100%; min-width: 0; resize: vertical;
  }
  .editf .btns { display: flex; gap: 8px; }
  .savebtn { background: var(--accent); color: var(--accent-ink); border: 0; border-radius: 10px; padding: 11px 18px; font-weight: 600; }
  .dua .body .ghost { align-self: flex-start; }

  .dur {
    flex: none; min-width: 72px; min-height: 52px; display: flex; align-items: center; justify-content: center;
    padding: 6px 12px; border: 2px solid var(--accent); border-radius: 14px; color: var(--accent);
    font-size: 18px; font-weight: 600; font-variant-numeric: tabular-nums; white-space: nowrap;
  }

  .stepper { flex: none; display: flex; align-items: center; gap: 6px; }
  .sbtn {
    width: 40px; height: 40px; border-radius: 50%; border: 2px solid var(--accent); background: transparent;
    color: var(--accent); font-size: 22px; font-weight: 600; line-height: 1; display: grid; place-items: center;
    touch-action: manipulation; user-select: none; -webkit-user-select: none;
  }
  .sbtn:active { background: var(--accent); color: var(--accent-ink); }
  .sval { min-width: 56px; text-align: center; font-size: 16px; font-weight: 600; font-variant-numeric: tabular-nums; white-space: nowrap; }

  .row.is-done { background: transparent; }
  .row.is-done .box { background: var(--accent); }
  .row.is-done .box svg { opacity: 1; }
  .row.is-done .count, .row.is-done .name { color: var(--muted); text-decoration: line-through; }
  .row.is-done .count { min-width: 0; }

  .row.edit { cursor: default; }
  .row.edit.dim .name, .row.edit.dim .count { color: var(--muted); }
  .del {
    flex: none; background: transparent; border: 2px solid var(--warn); border-radius: 999px;
    padding: 10px 18px; font-size: 15px; font-weight: 600; color: var(--warn); touch-action: manipulation;
  }
  .del.confirm { background: var(--warn); color: var(--bg); }

  .add { display: grid; grid-template-columns: 1fr 84px 108px auto; gap: 8px; align-items: end; }
  .add label { display: flex; flex-direction: column; gap: 4px; font-size: 12px; color: var(--muted); font-weight: 500; min-width: 0; }
  .add input, .add select {
    font: inherit; font-size: 16px; color: var(--ink); background: var(--surface);
    border: 1px solid var(--line); border-radius: 10px; padding: 10px 12px; width: 100%; min-width: 0;
  }
  .add .primary {
    background: var(--accent); color: var(--accent-ink); border: 0; border-radius: 10px;
    padding: 11px 16px; font-weight: 600;
  }
  @media (max-width: 420px) {
    .add { grid-template-columns: 1fr 1fr; }
    .add label:first-child { grid-column: 1 / -1; }
    .add .primary { grid-column: 1 / -1; }
  }

  .finish {
    border: 1px dashed var(--line); border-radius: 14px; padding: 22px 18px; text-align: center;
  }
  .finish p { margin: 0; }
  .finish .big { font-family: var(--font-display); font-size: 20px; font-weight: 600; }
  .finish .small { margin-top: 4px; font-size: 14px; color: var(--muted); }

  details summary { cursor: pointer; font-weight: 600; font-size: 14px; color: var(--muted); padding: 6px 0 12px; list-style: none; }
  details summary::-webkit-details-marker { display: none; }
  details summary::before { content: "▸"; display: inline-block; margin-right: 8px; transition: transform .15s; }
  details[open] summary::before { transform: rotate(90deg); }

  .dock {
    position: fixed; left: 0; right: 0; bottom: 0; z-index: 30;
    background: var(--surface); border-top: 1px solid var(--line);
    box-shadow: 0 -6px 20px rgba(0, 0, 0, .12);
    padding: 12px max(16px, env(safe-area-inset-right, 0px)) calc(12px + env(safe-area-inset-bottom, 0px)) max(16px, env(safe-area-inset-left, 0px));
  }
  .dock-in { max-width: 560px; margin: 0 auto; display: flex; align-items: stretch; gap: 10px; }
  .tasbih { flex: 1; min-width: 0; display: flex; flex-direction: row; align-items: center; gap: 12px; }

  .duaBtn {
    flex: none; width: 84px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 6px;
    background: var(--surface); color: var(--accent); border: 2px solid var(--accent); border-radius: 14px;
    font-size: 13px; font-weight: 600; touch-action: manipulation;
  }
  .topbtns { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; justify-content: flex-end; min-width: 0; }
  .duaBtn[hidden] { display: none; }
  .duaBtn svg { width: 30px; height: 30px; }
  .duaBtn[aria-expanded="true"] { background: var(--accent); color: var(--accent-ink); }

  .duas {
    position: fixed; inset: 0; z-index: 20; overflow-y: auto; overscroll-behavior: contain;
    background: var(--bg); color: var(--ink);
    padding: calc(16px + env(safe-area-inset-top, 0px)) max(16px, env(safe-area-inset-right, 0px)) calc(var(--dockh, 150px) + 24px) max(16px, env(safe-area-inset-left, 0px));
  }
  .duas-in { max-width: 560px; margin: 0 auto; display: flex; flex-direction: column; gap: 14px; }
  .duas-head { display: flex; align-items: center; justify-content: space-between; gap: 12px; }
  .duas h2 { margin: 0; font-family: var(--font-display); font-size: 28px; font-weight: 600; }
  .dua-list { display: flex; flex-direction: column; gap: 10px; }
  .dua { background: var(--surface); border: 1px solid var(--line); border-radius: 14px; }
  .dua summary { display: flex; align-items: center; gap: 4px; padding: 14px 16px; font-size: 16px; font-weight: 600; color: var(--ink); }
  .dua summary .n { margin-left: auto; padding-left: 12px; color: var(--accent); font-variant-numeric: tabular-nums; }
  .dua .body { padding: 0 16px 16px; display: flex; flex-direction: column; gap: 14px; }
  .dua .lbl { margin-bottom: 4px; font-size: 11px; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); font-weight: 600; }
  .dua .ar { direction: rtl; text-align: right; white-space: pre-line; font-family: 'Noto Naskh Arabic', 'Amiri', 'Traditional Arabic', serif; font-size: 26px; line-height: 2; }
  .dua .tr { white-space: pre-line; font-size: 17px; line-height: 1.6; }
  .dua .mean { white-space: pre-line; font-size: 15px; line-height: 1.55; color: var(--muted); }
  .tasbih-head { flex: none; width: 84px; display: flex; flex-direction: column; align-items: flex-start; justify-content: center; gap: 10px; }
  .tasbih .total.small { font-size: 24px; }
  .tasbih .reset {
    background: transparent; border: 1px solid var(--line); border-radius: 999px;
    padding: 6px 14px; font-size: 13px; color: var(--muted); touch-action: manipulation;
  }
  .tasbih .reset.confirm { border-color: var(--warn); color: var(--warn); font-weight: 600; }
  .tasbih .total {
    font-family: var(--font-display); font-weight: 600; font-size: 44px; line-height: 1;
    font-variant-numeric: tabular-nums; overflow-wrap: anywhere; min-width: 0;
  }
  .tasbih .steps { flex: 1; min-width: 0; display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
  .tasbih .sc { display: flex; flex-direction: column; gap: 6px; min-width: 0; }
  .tasbih .sc > [data-step] { width: 100%; }
  .tasbih .lock { display: none; align-items: center; justify-content: center; gap: 6px; background: transparent !important; color: var(--muted, var(--ink)) !important; border: 1px solid var(--line) !important; border-radius: 999px !important; min-height: 28px !important; padding: 0 6px; font-size: 12px !important; font-weight: 600; }
  .dock.compact .tasbih .lock { display: inline-flex; }
  .tasbih .sc.x11 { display: none; }
  .dock.compact .tasbih .sc.x11 { display: flex; }
  .dock.compact .tasbih .tasbih-head { display: none; }
  .dock.compact .tasbih .steps { grid-template-columns: repeat(5, 1fr); gap: 6px; }
  .dock.compact .tasbih .steps button { font-size: 17px; }
  .dock.compact .tasbih .lock { padding: 0 3px; gap: 3px; font-size: 11px !important; }
  .tasbih .lock i { width: 22px; height: 12px; border-radius: 999px; background: var(--line); position: relative; flex: none; transition: background .12s; }
  .tasbih .lock i::after { content: ''; position: absolute; top: 2px; left: 2px; width: 8px; height: 8px; border-radius: 50%; background: var(--surface); box-shadow: 0 0 0 1px rgba(0,0,0,.25); transition: transform .12s; }
  .tasbih .lock[aria-checked="true"] { border-color: var(--accent) !important; color: var(--accent) !important; }
  .tasbih .lock[aria-checked="true"] i { background: var(--accent); }
  .tasbih .lock[aria-checked="true"] i::after { transform: translateX(10px); }
  .tasbih .steps button {
    background: var(--accent); color: var(--accent-ink); border: 0; border-radius: 14px;
    min-height: 68px; font-size: 24px; font-weight: 600; font-variant-numeric: tabular-nums;
    touch-action: manipulation; user-select: none; -webkit-user-select: none;
  }
  .tasbih .steps button:active { transform: scale(.96); }

  .status { margin: 0; font-size: 12px; color: var(--muted); min-height: 1.4em; }

  @media (prefers-reduced-motion: reduce) {
    li, .bar span, details summary::before { transition: none; }
  }
</style>

<div class="wrap">
  <header class="top">
    <div>
      <p class="weekday" id="weekday"></p>
      <h1 id="date"></h1>
    </div>
    <div class="topbtns"><button class="ghost" id="allDuas" type="button">Dualar</button>
    <button class="ghost" id="editBtn" type="button" aria-pressed="false">Düzenle</button>
    <button class="ghost" id="saveBtn" type="button">Kaydet</button></div>
  </header>

  <section class="progress" aria-label="Bugünün ilerlemesi">
    <div class="bar"><span id="barFill"></span></div>
    <p id="progressText"></p>
    <label class="city" hidden><span>Namaz vakitleri:</span><select id="citySel" aria-label="Şehir"></select></label>
    <form class="cust" id="custForm" hidden>
      <label>Enlem <input id="custLat" type="text" inputmode="decimal" placeholder="Örn. 41.0082"></label>
      <label>Boylam <input id="custLon" type="text" inputmode="decimal" placeholder="Örn. 28.9784"></label>
      <button class="savebtn" type="submit">Kaydet</button>
      <p>Enlem ve boylamı Google Haritalar’da yerine uzun basarak bulabilirsin. Saat dilimi telefonundan alınır.</p>
    </form>
  </section>

  <form class="add" id="addForm" hidden>
    <label>Yeni iş
      <input id="newName" type="text" maxlength="80" placeholder="Örn. Ayetel Kürsi oku" autocomplete="off" required>
    </label>
    <label>Miktar
      <input id="newCount" type="number" inputmode="numeric" min="1" max="100000" placeholder="30">
    </label>
    <label>Birim
      <select id="newUnit">
        <option value="">Adet</option>
        <option value="dk">Dakika</option>
        <option value="sa">Saat</option>
      </select>
    </label>
    <button class="primary" type="submit">Ekle</button>
  </form>

  <ul id="list"></ul>

  <div class="finish" id="finish" hidden>
    <p class="big">Bugünkü işlerin tamam.</p>
    <p class="small">Allah kabul etsin. Liste yarın yeniden başlar.</p>
  </div>

  <details id="doneBox" hidden>
    <summary>Tamamlananlar <span id="doneCount"></span></summary>
    <ul id="doneList"></ul>
  </details>

  <p class="status" id="status" aria-live="polite"></p>

  <div class="dock"><div class="dock-in">
  <section class="tasbih" aria-label="Sayaç">
    <div class="tasbih-head">
      <div class="total" id="tasbihCount">0</div>
      <button class="reset" id="resetBtn" type="button">Sıfırla</button>
    </div>
    <div class="steps">
      <div class="sc"><button type="button" data-step="1" aria-label="1 artır">+1</button><button type="button" class="lock" data-lock="1" role="switch" aria-checked="false" aria-label="Dokununca +1 say"><i></i><span>Off</span></button></div>
      <div class="sc"><button type="button" data-step="3" aria-label="3 artır">+3</button><button type="button" class="lock" data-lock="3" role="switch" aria-checked="false" aria-label="Dokununca +3 say"><i></i><span>Off</span></button></div>
      <div class="sc"><button type="button" data-step="5" aria-label="5 artır">+5</button><button type="button" class="lock" data-lock="5" role="switch" aria-checked="false" aria-label="Dokununca +5 say"><i></i><span>Off</span></button></div>
      <div class="sc"><button type="button" data-step="7" aria-label="7 artır">+7</button><button type="button" class="lock" data-lock="7" role="switch" aria-checked="false" aria-label="Dokununca +7 say"><i></i><span>Off</span></button></div>
      <div class="sc x11"><button type="button" data-step="11" aria-label="11 artır">+11</button><button type="button" class="lock" data-lock="11" role="switch" aria-checked="false" aria-label="Dokununca +11 say"><i></i><span>Off</span></button></div>
    </div>
  </section>
  <button class="duaBtn" id="duaBtn" type="button" hidden aria-expanded="false" aria-controls="duas">
    <svg id="icoBook" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 6.5C10.5 5.3 8.3 4.7 5 4.7v13c3.3 0 5.5.6 7 1.8 1.5-1.2 3.7-1.8 7-1.8v-13c-3.3 0-5.5.6-7 1.8z"/><path d="M12 6.5v13"/></svg>
    <svg id="icoX" hidden viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18"/></svg>
    <span id="duaLbl">Dualar</span>
  </button>
  </div></div>

  <div class="duas" id="duas" hidden role="dialog" aria-label="Dualar">
    <div class="duas-in">
      <div class="duas-head">
        <h2 id="duasTitle">Dualar</h2>
        <div class="duas-actions">
          <button class="ghost zbtn" id="zMinus" type="button" aria-label="Yazıyı küçült">A−</button>
          <button class="ghost zbtn" id="zPlus" type="button" aria-label="Yazıyı büyüt">A+</button>
          <button class="ghost" id="duasAll" type="button" hidden>Tüm dualar</button>
          <button class="ghost" id="duasClose" type="button">Kapat</button>
        </div>
      </div>
      <div class="duactr" id="duaCtr" hidden aria-live="polite"><span class="cur" id="duaCur">0</span><span class="of" id="duaOf"></span><span class="targetsw" id="duaAlt"></span><span class="hint">Ekranın herhangi bir yerine dokun</span></div>
      <div class="dua-list" id="duaList"></div>
    </div>
    <button class="sidectr" id="sideCtr" type="button" hidden aria-label="Sayacı bir artır"><span class="plus">+1</span><span class="cur" id="sideCur">0</span><span class="of" id="sideOf"></span></button>
  </div>
</div>

<script>
(function () {
  var SRC0 = '<!doctype html>' + document.documentElement.outerHTML;
  var LS = 'gunluk-vird-v1';
  var reduceMotion = window.matchMedia && matchMedia('(prefers-reduced-motion: reduce)').matches;
  var pad = function (n) { return String(n).padStart(2, '0'); };
  var keyOf = function (d) { return d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate()); };
  /* Zikir günü akşam namazında değişir. İstanbul güneş batışı hesaplanır (UTC+3),
     Diyanet'in akşam vaktine yakın olması için +6 dk eklenir (yaklaşık ±2 dk). */
  var CITIES = {};
  var TR = 'Europe/Istanbul';
  function addC(list, tz) { list.forEach(function (c) { CITIES[c[0]] = [c[1], c[2], tz]; }); }
  addC([['İstanbul', 41.0082, 28.9784], ['Ankara', 39.9334, 32.8597], ['İzmir', 38.4237, 27.1428], ['Bursa', 40.1885, 29.061],
    ['Antalya', 36.8969, 30.7133], ['Konya', 37.8746, 32.4932], ['Adana', 37.0, 35.3213], ['Gaziantep', 37.0662, 37.3833],
    ['Kayseri', 38.7312, 35.4787], ['Trabzon', 41.0027, 39.7168], ['Erzurum', 39.9043, 41.2679], ['Diyarbakır', 37.9144, 40.2306],
    ['Samsun', 41.2867, 36.33], ['Eskişehir', 39.7767, 30.5206], ['Van', 38.4891, 43.4089], ['Mardin', 37.3212, 40.7245],
    ['Şanlıurfa', 37.1591, 38.7969], ['Malatya', 38.3552, 38.3095], ['Sivas', 39.7477, 37.0179], ['Edirne', 41.6771, 26.5557],
    ['Kocaeli', 40.7654, 29.9408], ['Sakarya', 40.7889, 30.4053], ['Tekirdağ', 40.978, 27.511], ['Balıkesir', 39.6484, 27.8826],
    ['Denizli', 37.7765, 29.0864], ['Muğla', 37.2153, 28.3636], ['Mersin', 36.8121, 34.6415], ['Hatay', 36.2, 36.16]], TR);
  addC([['New York (ABD)', 40.7128, -74.006], ['Washington DC (ABD)', 38.9072, -77.0369], ['Boston (ABD)', 42.3601, -71.0589],
    ['Philadelphia (ABD)', 39.9526, -75.1652], ['Atlanta (ABD)', 33.749, -84.388], ['Miami (ABD)', 25.7617, -80.1918],
    ['Detroit (ABD)', 42.3314, -83.0458]], 'America/New_York');
  addC([['Chicago (ABD)', 41.8781, -87.6298], ['Houston (ABD)', 29.7604, -95.3698], ['Dallas (ABD)', 32.7767, -96.797],
    ['Minneapolis (ABD)', 44.9778, -93.265]], 'America/Chicago');
  addC([['Denver (ABD)', 39.7392, -104.9903]], 'America/Denver');
  addC([['Phoenix (ABD)', 33.4484, -112.074]], 'America/Phoenix');
  addC([['Los Angeles (ABD)', 34.0522, -118.2437], ['San Francisco (ABD)', 37.7749, -122.4194], ['Seattle (ABD)', 47.6062, -122.3321]], 'America/Los_Angeles');
  addC([['Toronto (Kanada)', 43.6532, -79.3832]], 'America/Toronto');
  addC([['Londra', 51.5072, -0.1276]], 'Europe/London');
  addC([['Berlin', 52.52, 13.405], ['Köln', 50.9375, 6.9603], ['Amsterdam', 52.3676, 4.9041], ['Paris', 48.8566, 2.3522],
    ['Viyana', 48.2082, 16.3738], ['Brüksel', 50.8503, 4.3517]], 'Europe/Berlin');
  var CITY_KEY = 'gunluk-vird-sehir', CUSTOM_KEY = 'gunluk-vird-konum';
  var CUSTOM = '— Başka konum —';
  var custom = null;
  try { custom = JSON.parse(localStorage.getItem(CUSTOM_KEY)); } catch (e) {}
  if (!custom || typeof custom.lat !== 'number' || typeof custom.lon !== 'number') custom = null;
  var deviceTz = 'Europe/Istanbul';
  try { deviceTz = Intl.DateTimeFormat().resolvedOptions().timeZone || deviceTz; } catch (e) {}
  /* Konum otomatik: izin verilirse cihaz konumu, yoksa telefonun saat dilimine en yakın şehir. */
  var city = 'İstanbul';
  Object.keys(CITIES).some(function (n) { if (CITIES[n][2] === deviceTz) { city = n; return true; } return false; });
  if (custom) city = CUSTOM;
  function place() {
    if (city === CUSTOM && custom) return [custom.lat, custom.lon, deviceTz];
    return CITIES[city] || CITIES['İstanbul'];
  }
  function tzOffset(tz, ms) {
    try {
      var f = new Intl.DateTimeFormat('en-US', { timeZone: tz, hourCycle: 'h23', year: 'numeric', month: 'numeric', day: 'numeric', hour: 'numeric', minute: 'numeric', second: 'numeric' });
      var q = {};
      f.formatToParts(new Date(Math.floor(ms / 1000) * 1000)).forEach(function (x) { q[x.type] = x.value; });
      return (Date.UTC(+q.year, +q.month - 1, +q.day, +q.hour % 24, +q.minute, +q.second) - Math.floor(ms / 1000) * 1000) / 60000;
    } catch (e) { return 180; }
  }
  /* Vakitler hesapla bulunur (UTC+3). Diyanet cetveline yaklaşmak için küçük payler eklenir; 1-3 dk fark olabilir. */
  function prayerTimes(y, m, d) {
    var pl = place(), lat = pl[0], lon = pl[1], R = Math.PI / 180;
    var N = Math.round((Date.UTC(y, m, d) - Date.UTC(y, 0, 0)) / 864e5);
    var g = 2 * Math.PI / 365 * (N - 1);
    var eq = 229.18 * (0.000075 + 0.001868 * Math.cos(g) - 0.032077 * Math.sin(g) - 0.014615 * Math.cos(2 * g) - 0.040849 * Math.sin(2 * g));
    var dc = 0.006918 - 0.399912 * Math.cos(g) + 0.070257 * Math.sin(g) - 0.006758 * Math.cos(2 * g) + 0.000907 * Math.sin(2 * g) - 0.002697 * Math.cos(3 * g) + 0.00148 * Math.sin(3 * g);
    var noon = 720 - 4 * lon - eq + tzOffset(pl[2], Date.UTC(y, m, d, 12) - lon * 240000);
    function ha(a) {
      var c = (Math.sin(a * R) - Math.sin(lat * R) * Math.sin(dc)) / (Math.cos(lat * R) * Math.cos(dc));
      return Math.acos(Math.max(-1, Math.min(1, c))) / R * 4;
    }
    var asrAlt = Math.atan(1 / (1 + Math.tan(Math.abs(lat * R - dc)))) / R;
    return {
      imsak: noon - ha(-18), gunes: noon - ha(-0.833) - 7, ogle: noon + 5,
      ikindi: noon + ha(asrAlt) + 3.5, aksam: noon + ha(-0.833) + 6, yatsi: noon + ha(-17)
    };
  }
  function sunsetMin(y, m, d) { return prayerTimes(y, m, d).aksam; }
  function hhmm(mins) {
    var t = Math.round(mins);
    return ('0' + Math.floor(t / 60) % 24).slice(-2) + ':' + ('0' + t % 60).slice(-2);
  }
  function zikirDate() {
    var u = new Date(Date.now() + tzOffset(place()[2], Date.now()) * 60000);
    var y = u.getUTCFullYear(), mo = u.getUTCMonth(), d = u.getUTCDate();
    if (u.getUTCHours() * 60 + u.getUTCMinutes() >= sunsetMin(y, mo, d)) d += 1;
    return new Date(y, mo, d, 12);
  }
  var today = keyOf(zikirDate());
  var yesterday = function () { var d = zikirDate(); d.setDate(d.getDate() - 1); return keyOf(d); };

  var SEED_V = 18;

  function seedItems() {
    var t = today;
    return [
      { id: 'hd', name: "Günün hadisi", target: null, created: t },
      { id: 'ev1', name: `Evden çıkmadan önce yapılacaklar`, target: null, note: `7 madde, her biri 3'er defa; sonra Ayet-el Kürsî 7 defa. Maddeler kitap ikonunda.`, created: t },
      { id: 'p1', name: "Sabah namazı", target: null, created: t },
      { id: 'p2', name: "Öğle namazı", target: null, created: t },
      { id: 'p3', name: "İkindi namazı", target: null, created: t },
      { id: 'p4', name: "Akşam namazı", target: null, created: t },
      { id: 'p5', name: "Yatsı namazı", target: null, created: t },
      { id: 'n2', name: "Ya Tevvab, sabah namazından önce", target: 409, created: t },
      { id: 'n3', name: "Ya Tevvab, sabah namazından sonra", target: 409, created: t },
      { id: 'n4', name: "Li-ilafi (Kureyş Suresi), sabah namazından sonra", target: 21, created: t },
      { id: 'n25', name: `Yâsîn-i Şerif, sabah namazından sonra`, target: null, note: `1 tane Yâsîn-i Şerif.`, created: t },
      { id: 'n14', name: `Sabah namazının sünnetinde`, target: null, note: `1. rekatta Fil'den Kâfirûn'a, 2. rekatta Nasr'dan Nas'a kadar oku (ikisi dâhil). Sonra kunut tekbiri alıp Ahzâb duasını oku.`, created: t },
      { id: 'n15', name: `Niyet, ardından Bela ve musibetlerden muhafaza duası, sabah`, target: 3, note: `Sabah ve akşam 3 veya 129 defa (sağdaki düğmeden seç). Önce niyet: Ya Zatının, sıfatının, esmanın, efalinin hudutsuzca şükürler olsun.`, created: t },
      { id: 'n16', name: `Afet duası, sabah`, target: 3, created: t },
      { id: 'n17', name: `Mu'min suresi ilk 3 ayet + Ayet-el Kürsî, sabah`, target: 3, note: `Önce Mu'min (Gâfir) suresinin ilk üç ayeti, sonra Ayet-el Kürsî. Bu üç defa tekrar edilir.`, created: t },
      { id: 'd2', name: "İstiğfar getir", target: 100, created: t },
      { id: 'd3', name: "Salavat-ı şerife getir", target: 100, created: t },
      { id: 'n21', name: `Salât-ı Nâriye`, target: 4444, note: `Hatim usulüne göre okunur.`, created: t },
      { id: 'n5', name: "Kelime-i Tevhid Hatmi (La ilahe illallah)", target: 400, note: "Haftada 2000 olması için her gün en az 400 tane.", created: t },
      { id: 'n6', name: "İhlas Suresi", target: 100, created: t },
      { id: 'n7', name: "Sübhaneke duası", target: 100, note: "Sübhaneke Allahümme ve bihamdik ve tebarekesmük ve teala ceddük ve la ilahe gayrük", created: t },
      { id: 'n8', name: "Besmele-i şerife", target: 786, created: t },
      { id: 'n27', name: "Fâtır Suresi'nin 41. ayeti", target: 11, note: "Her gün 11 defa.", created: t },
      { id: 'n28', name: "Vallâhu Gâlibün Alâ Emrihî", target: 100, note: "99 defa: “Vallâhu gâlibün alâ emrihî.” 100. okuyuşta: “Vallâhi inneke le gâlibün alâ emrike.”", created: t },
      { id: 'n10', name: "Vela havle vela kuvvete illa billahil aliyyil azim", target: 100, created: t },
      { id: 'n11', name: "Cünnetül Esma", target: 19, created: t },
      { id: 'n12', name: "Kur'an-ı Kerim, 1 cüz oku", target: null, created: t },
      { id: 'n22', name: `Vakit namazların çoğunda dört rekatlı sünnetler`, target: null, note: `1. rekatında Kâfirûn, 2. rekatında İhlas, 3. rekatında Felak, 4. rekatında Nas suresi.`, created: t },
      { id: 'n23', name: `Ya Vahhab`, target: 14, note: `Farz namazlardan sonra okunur.`, created: t },
      { id: 'n29', name: `Salât-ı Münciye`, target: 14, note: `Her gün 14 defa okunacaktır.`, created: t },
      { id: 'n30', name: `Secde ayetleriyle iltica`, target: null, note: `Çarşamba günü Hatm-i Şerif'ten önce secde namazı.`, dow: 3, created: t },
      { id: 'n13', name: "Li-ilafi (Kureyş Suresi), akşam namazından sonra", target: 21, created: t },
      { id: 'n26', name: `Yâsîn-i Şerif, akşam namazından sonra`, target: null, note: `1 tane Yâsîn-i Şerif.`, created: t },
      { id: 'n18', name: `Niyet, ardından Bela ve musibetlerden muhafaza duası, akşam`, target: 3, note: `Sabah ve akşam 3 veya 129 defa (sağdaki düğmeden seç). Önce niyet: Ya Zatının, sıfatının, esmanın, efalinin hudutsuzca şükürler olsun.`, created: t },
      { id: 'n19', name: `Afet duası, akşam`, target: 3, created: t },
      { id: 'n20', name: `Mu'min suresi ilk 3 ayet + Ayet-el Kürsî, akşam`, target: 3, note: `Önce Mu'min (Gâfir) suresinin ilk üç ayeti, sonra Ayet-el Kürsî. Bu üç defa tekrar edilir.`, created: t }
    ];
  }

  function defaults() {
    return { v: 1, seed: SEED_V, items: seedItems(), done: {}, prog: {}, texts: {} };
  }

  /* Eski kayıtlara yeni listeyi ekler; sonradan kendi eklediğin işler korunur. */
  function migrate(s) {
    if (s.seed >= SEED_V) return s;
    var seeds = seedItems();
    var seedIds = {};
    seeds.forEach(function (x) { seedIds[x.id] = 1; });
    var old = {};
    s.items.forEach(function (i) { old[i.id] = i; });
    var PATCH = { ev1: ['note'], n15: ['name', 'note'], n18: ['name', 'note'], n4: ['note'], n13: ['note'], n5: ['name', 'target', 'note'], n11: ['name'], n16: ['target'], n19: ['target'] };
    seeds.forEach(function (x) {
      var o = old[x.id];
      if (!o) return;
      x.created = o.created;
      var keep = PATCH[x.id] || [];
      ['name', 'target', 'note', 'unit'].forEach(function (f) {
        if (keep.indexOf(f) !== -1) return;
        if (o[f] != null && o[f] !== '') x[f] = o[f]; else delete x[f];
      });
      if (keep.indexOf('target') === -1) x.target = typeof o.target === 'number' ? o.target : null;
    });
    var tx = s.texts || {};
    if (tx['Cennetül Esma']) { tx['Cünnetül Esma'] = Object.assign({}, tx['Cennetül Esma'], tx['Cünnetül Esma'] || {}); delete tx['Cennetül Esma']; }
    var custom = s.items.filter(function (i) { return !seedIds[i.id] && i.id !== 'd1' && i.id !== 'n24' && i.id !== 'n1' && i.id !== 'n9' && !/^[qr]\d+[sa]$/.test(i.id); });
    return { v: 1, seed: SEED_V, items: seeds.concat(custom), done: s.done, prog: s.prog || {}, texts: tx };
  }

  function sanitize(raw) {
    if (!raw || !Array.isArray(raw.items)) return null;
    var items = raw.items.filter(function (i) { return i && typeof i.id === 'string' && typeof i.name === 'string'; })
      .map(function (i) {
        var o = { id: i.id, name: i.name, target: typeof i.target === 'number' ? i.target : null, created: typeof i.created === 'string' ? i.created : today };
        if (typeof i.note === 'string' && i.note) o.note = i.note;
        if (i.unit === 'dk' || i.unit === 'sa') o.unit = i.unit;
        if (typeof i.dow === 'number' && i.dow >= 0 && i.dow <= 6) o.dow = i.dow;
        return o;
      });
    var done = {};
    if (raw.done && typeof raw.done === 'object') {
      Object.keys(raw.done).forEach(function (k) {
        if (Array.isArray(raw.done[k])) done[k] = raw.done[k].filter(function (x) { return typeof x === 'string'; });
      });
    }
    var prog = {};
    if (raw.prog && typeof raw.prog === 'object') {
      Object.keys(raw.prog).forEach(function (k) {
        var src = raw.prog[k];
        if (!src || typeof src !== 'object') return;
        prog[k] = {};
        Object.keys(src).forEach(function (id) {
          if (typeof src[id] === 'number' && src[id] > 0) prog[k][id] = Math.floor(src[id]);
        });
      });
    }
    var texts = {};
    if (raw.texts && typeof raw.texts === 'object') {
      Object.keys(raw.texts).forEach(function (k) {
        var src = raw.texts[k];
        if (!src || typeof src !== 'object') return;
        var c = {};
        if (typeof src.t === 'string' && src.t) c.t = src.t;
        if (typeof src.tr === 'string' && src.tr) c.tr = src.tr;
        if (c.t || c.tr) texts[k] = c;
      });
    }
    return { v: 1, seed: typeof raw.seed === 'number' ? raw.seed : 1, items: items, done: done, prog: prog, texts: texts };
  }

  var state = null;
  try { state = sanitize(JSON.parse(localStorage.getItem(LS))); } catch (e) { state = null; }
  if (!state && window.__GV_STATE__) { try { state = sanitize(window.__GV_STATE__); } catch (e) { state = null; } }
  if (!state) state = defaults();
  else {
    var migrated = migrate(state);
    if (migrated !== state) {
      state = migrated;
      try { localStorage.setItem(LS, JSON.stringify(state)); } catch (e) {}
    }
  }

  var editMode = false;
  var confirmId = null;
  var editingId = null;
  var busy = {};

  var $ = function (id) { return document.getElementById(id); };
  var list = $('list'), doneList = $('doneList'), doneBox = $('doneBox'), finish = $('finish');

  function setStatus(t) { $('status').textContent = t || ''; }

  function doneSet() { return new Set(state.done[today] || []); }

  function fmt(n) { return n == null ? '' : n.toLocaleString('tr-TR'); }
  function amt(item) { return fmt(item.target) + (item.unit === 'dk' ? ' dk' : item.unit === 'sa' ? ' sa' : ''); }

  function tick() {
    var s = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
    s.setAttribute('viewBox', '0 0 24 24');
    s.setAttribute('fill', 'none');
    s.setAttribute('stroke', 'currentColor');
    s.setAttribute('stroke-width', '3');
    s.setAttribute('stroke-linecap', 'round');
    s.setAttribute('stroke-linejoin', 'round');
    s.setAttribute('aria-hidden', 'true');
    var p = document.createElementNS('http://www.w3.org/2000/svg', 'path');
    p.setAttribute('d', 'M5 12.5l4.5 4.5L19 7.5');
    s.appendChild(p);
    return s;
  }

  function el(tag, cls, text) {
    var e = document.createElement(tag);
    if (cls) e.className = cls;
    if (text != null) e.textContent = text;
    return e;
  }

  function missedYesterday(item) {
    var y = yesterday();
    if (!item.created || item.created > y) return false;
    return (state.done[y] || []).indexOf(item.id) === -1;
  }

  function rowParts(item) {
    var box = el('span', 'box'); box.appendChild(tick());
    var parts = [box];
    if (item.target != null) parts.push(el('span', 'count', amt(item)));
    var text = el('span', 'text');
    text.appendChild(el('span', 'name', item.name));
    if (noteOf(item)) text.appendChild(el('span', 'note', noteOf(item)));
    return { parts: parts, text: text };
  }

  function todoRow(item) {
    var li = el('li');
    var r = el('div', 'row todo');
    var tk = el('button', 'tick'); tk.type = 'button';
    tk.className = 'tick sq';
    tk.appendChild(tick());
    tk.appendChild(el('span', item.id === 'hd' ? 'cap long' : 'cap', PRAYER_OF[item.id] ? 'Kıldım' : item.id === 'hd' ? 'Ezberledim' : 'Okundu'));
    tk.setAttribute('aria-label', item.name + ': tamamlandı olarak işaretle');
    tk.addEventListener('click', function () { toggle(item.id, li); });
    r.appendChild(tk);
    var dk = DUA_OF[item.id];
    if (dk) {
      var ib = el('button', 'docbtn'); ib.type = 'button';
      ib.setAttribute('aria-label', item.name + ': duanın metnini aç');
      ib.appendChild(bookIcon());
      ib.addEventListener('click', function () { setFilter(dk, item); setDuas(true); });
      r.appendChild(ib);
    }
    var text = el('span', 'text');
    text.appendChild(el('span', 'name', item.name));
    if (noteOf(item)) text.appendChild(el('span', item.id === 'hd' ? 'note clamp3' : DUA_OF[item.id] ? 'note clamp' : 'note', noteOf(item)));
    var isCtr = item.target != null && !item.unit;
    if (!isCtr) r.appendChild(text);
    if (item.id === 'hd') {
      var tb = el('button', 'tesb'); tb.type = 'button';
      tb.setAttribute('aria-label', 'Hadisi kaç kez okudun: bir artır');
      tb.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="4.5" r="2.2"/><circle cx="18.2" cy="8.6" r="2.2"/><circle cx="18.2" cy="15.4" r="2.2"/><circle cx="12" cy="19.5" r="2.2"/><circle cx="5.8" cy="15.4" r="2.2"/><circle cx="5.8" cy="8.6" r="2.2"/></svg>';
      var tbn = el('span', null, String((state.prog[today] || {}).hd || 0));
      tb.appendChild(tbn);
      tb.addEventListener('click', function () {
        var pp = state.prog[today] = state.prog[today] || {};
        pp.hd = (pp.hd || 0) + 1;
        tbn.textContent = String(pp.hd);
        save();
      });
      r.appendChild(tb);
    }
    if (item.target != null && item.unit) {
      var step = item.unit === 'sa' ? 0.5 : 5;
      var maxV = item.unit === 'sa' ? 24 : 1440;
      var st = el('div', 'stepper');
      var mi = el('button', 'sbtn', '−'); mi.type = 'button'; mi.setAttribute('aria-label', item.name + ': azalt');
      var pl = el('button', 'sbtn', '+'); pl.type = 'button'; pl.setAttribute('aria-label', item.name + ': artır');
      var val = el('span', 'sval', amt(item));
      var adj = function (d) {
        var v = Math.round((item.target + d) * 10) / 10;
        if (v < step) v = step;
        if (v > maxV) v = maxV;
        if (v === item.target) return;
        item.target = v;
        val.textContent = amt(item);
        save();
      };
      mi.addEventListener('click', function () { adj(-step); });
      pl.addEventListener('click', function () { adj(step); });
      st.appendChild(mi); st.appendChild(val); st.appendChild(pl);
      r.appendChild(st);
    } else if (item.target != null) {
      var cur = (state.prog[progKey(item)] || {})[item.id] || 0;
      var c = el('button', 'combo'); c.type = 'button';
      c.appendChild(text);
      var cn = el('span', 'ctr');
      var curEl = el('span', 'cur', fmt(cur));
      cn.appendChild(el('span', 'plus', '+1'));
      cn.appendChild(curEl);
      cn.appendChild(el('span', 'of', '/' + fmt(item.target)));
      c.appendChild(cn);
      c.setAttribute('aria-label', item.name + ': bir artır');
      c.addEventListener('click', function () { bump(item, li, curEl); });
      r.appendChild(c);
      if (CUMUL[item.id]) {
        li.appendChild(r);
        var cb = el('div', 'cumbar');
        cb.appendChild(el('span', null, 'Bu sayaç günlük sıfırlanmaz, kaldığın yerden devam eder.'));
        var rb = el('button', 'cumreset', 'Sıfırla'); rb.type = 'button';
        var rt = null;
        rb.addEventListener('click', function () {
          if (rb.classList.contains('confirm')) {
            clearTimeout(rt);
            if (state.prog.cum) delete state.prog.cum[item.id];
            save(); render();
          } else {
            rb.classList.add('confirm'); rb.textContent = 'Emin misin?';
            rt = setTimeout(function () { rb.classList.remove('confirm'); rb.textContent = 'Sıfırla'; }, 3000);
          }
        });
        cb.appendChild(rb);
        li.appendChild(cb);
        return li;
      }
    }
    li.appendChild(r);
    return li;
  }

  var ALT_T = { n15: [3, 129], n18: [3, 129] };
  function targetSwitch(item) {
    var opts = ALT_T[item.id];
    if (!opts) return null;
    var w = el('div', 'targetsw'); w.setAttribute('role', 'group'); w.setAttribute('aria-label', 'Adet');
    opts.forEach(function (v) {
      var b = el('button', item.target === v ? 'on' : '', String(v)); b.type = 'button';
      b.setAttribute('aria-pressed', item.target === v ? 'true' : 'false');
      b.addEventListener('click', function (e) {
        e.stopPropagation();
        if (item.target === v) return;
        item.target = v; save(); render(); refreshSide();
      });
      w.appendChild(b);
    });
    return w;
  }

  function doneRow(item) {
    var li = el('li');
    var b = el('button', 'row is-done'); b.type = 'button';
    var rp = rowParts(item);
    rp.parts.forEach(function (p) { b.appendChild(p); });
    b.appendChild(rp.text);
    b.appendChild(el('span', 'undo', 'Geri al'));
    b.setAttribute('aria-label', item.name + ': geri al');
    b.addEventListener('click', function () { toggle(item.id, li); });
    li.appendChild(b);
    return li;
  }

  function editRow(item, isDone) {
    if (editingId === item.id) return editForm(item);
    var li = el('li');
    var r = el('div', 'row edit' + (isDone ? ' dim' : ''));
    var rp = rowParts(item);
    rp.parts.slice(1).forEach(function (p) { r.appendChild(p); });
    r.appendChild(rp.text);
    var del = el('button', 'del' + (confirmId === item.id ? ' confirm' : ''), confirmId === item.id ? 'Emin misin?' : 'Sil');
    del.type = 'button';
    del.setAttribute('aria-label', item.name + ' işini sil');
    del.addEventListener('click', function () {
      if (confirmId === item.id) { confirmId = null; removeItem(item.id); }
      else { confirmId = item.id; render(); }
    });
    var acts = el('div', 'acts');
    var eb = el('button', 'editbtn', 'Değiştir'); eb.type = 'button';
    eb.setAttribute('aria-label', item.name + ' işini değiştir');
    eb.addEventListener('click', function () { editingId = item.id; confirmId = null; render(); });
    acts.appendChild(eb);
    acts.appendChild(del);
    r.appendChild(acts);
    li.appendChild(r);
    return li;
  }

  function editForm(item) {
    var li = el('li');
    var f = el('form', 'row edit editf');
    var oldName = item.name;
    function field(label, node) {
      var l = el('label');
      l.appendChild(el('span', null, label));
      l.appendChild(node);
      f.appendChild(l);
      return node;
    }
    var nm = el('input'); nm.type = 'text'; nm.maxLength = 80; nm.required = true; nm.value = item.name;
    var ct = el('input'); ct.type = 'number'; ct.min = '0'; ct.step = 'any'; ct.setAttribute('inputmode', 'decimal');
    ct.value = item.target == null ? '' : String(item.target);
    var tx = el('textarea'); tx.rows = 4;
    var keys = DUA_OF[item.id];
    tx.value = item.note || (keys ? duaTr(keys[0]) : '') || '';
    field('İsim', nm);
    field(item.unit === 'dk' ? 'Dakika' : item.unit === 'sa' ? 'Saat' : 'Adet', ct);
    field('Okunuş', tx);
    var btns = el('div', 'btns');
    var ok = el('button', 'savebtn', 'Kaydet'); ok.type = 'submit';
    var cancel = el('button', 'ghost', 'Vazgeç'); cancel.type = 'button';
    cancel.addEventListener('click', function () { editingId = null; render(); });
    btns.appendChild(ok); btns.appendChild(cancel);
    f.appendChild(btns);
    f.addEventListener('submit', function (e) {
      e.preventDefault();
      var name = nm.value.trim();
      if (!name) return;
      var t = tx.value.trim();
      var n = parseFloat(ct.value);
      item.name = name;
      item.target = isFinite(n) && n > 0 ? n : null;
      if (t) item.note = t; else delete item.note;
      var ks = DUA_OF[item.id];
      if (ks && ks[0]) {
        state.texts = state.texts || {};
        var key = ks[0];
        var ov = state.texts[key] || {};
        if (t) ov.tr = t; else delete ov.tr;
        if (name !== oldName) {
          var users = 0;
          Object.keys(DUA_OF).forEach(function (id) { if (DUA_OF[id][0] === key) users++; });
          if (users === 1) ov.t = name;
        }
        if (ov.t || ov.tr) state.texts[key] = ov; else delete state.texts[key];
      }
      editingId = null;
      save();
      buildDuas();
      render();
    });
    li.appendChild(f);
    return li;
  }

  function updateHeader() {
    var d = zikirDate();
    $('weekday').textContent = d.toLocaleDateString('tr-TR', { weekday: 'long' });
    $('date').textContent = d.toLocaleDateString('tr-TR', { day: 'numeric', month: 'long' });
  }

  function render() {
    var ds = doneSet();
    var wd = zikirDate().getDay();
    var vis = state.items.filter(function (i) { return i.dow == null || i.dow === wd; });
    var todo = vis.filter(function (i) { return !ds.has(i.id); });
    var done = vis.filter(function (i) { return ds.has(i.id); });

    list.textContent = '';
    doneList.textContent = '';

    if (editMode) {
      sortItems(state.items).forEach(function (i) { list.appendChild(editRow(i, ds.has(i.id))); });
      finish.hidden = true;
      doneBox.hidden = true;
    } else {
      var lastG = null;
      sortItems(todo).forEach(function (i) {
        var g = groupOf(i);
        if (g !== lastG) { list.appendChild(groupHead(g)); lastG = g; }
        var row = todoRow(i);
        row.classList.add('g-' + g);
        list.appendChild(row);
      });
      sortItems(done).forEach(function (i) { doneList.appendChild(doneRow(i)); });
      finish.hidden = !(vis.length > 0 && todo.length === 0);
      doneBox.hidden = done.length === 0;
      $('doneCount').textContent = '(' + done.length + ')';
    }

    var total = vis.length;
    $('progressText').textContent = total === 0 ? 'Henüz iş eklenmedi. Düzenle’ye dokunup ekleyebilirsin.' : done.length + ' / ' + total + ' tamamlandı';
    $('barFill').style.width = total === 0 ? '0%' : Math.round(done.length / total * 100) + '%';
  }

  /* ---- persistence: private db doc when available, always mirrored on this device ---- */
  var docRef = null, writing = false, pending = false;

  function payload() { return JSON.parse(JSON.stringify(state)); }

  function mirror() { try { localStorage.setItem(LS, JSON.stringify(state)); } catch (e) {} }

  async function flush() {
    if (!docRef) return;
    if (writing) { pending = true; return; }
    writing = true;
    do {
      pending = false;
      try { await docRef.set(payload()); setStatus('Kaydedildi'); }
      catch (e) { setStatus('Buluta kaydedilemedi, liste bu cihazda tutuluyor.'); }
    } while (pending);
    writing = false;
  }

  function save() {
    var keys = Object.keys(state.done).sort();
    while (keys.length > 14) delete state.done[keys.shift()];
    var pk = Object.keys(state.prog).filter(function (k) { return k !== 'cum'; }).sort();
    while (pk.length > 14) delete state.prog[pk.shift()];
    mirror();
    flush();
  }

  /* ---- actions ---- */
  function toggle(id, li) {
    if (busy[id]) return;
    busy[id] = true;
    var commit = function () {
      var arr = state.done[today] || [];
      var i = arr.indexOf(id);
      if (i === -1) arr.push(id); else arr.splice(i, 1);
      state.done[today] = arr;
      if (state.prog[today]) delete state.prog[today][id];
      busy[id] = false;
      save();
      render();
    };
    if (li && !reduceMotion) { li.classList.add('leaving'); setTimeout(commit, 230); }
    else commit();
  }

  var CUMUL = { n21: true };
  /* Günün hadisi: Diyanet sitesine sayfadan erişilemediği için sık bilinen sahih hadisler günlük sırayla gösterilir. */
  var HADITHS = [
    ['Ameller niyetlere göredir. Herkes için yalnızca niyet ettiği şey vardır.', 'Buhârî, Müslim', 'إِنَّمَا الْأَعْمَالُ بِالنِّيَّاتِ وَإِنَّمَا لِكُلِّ امْرِئٍ مَا نَوَى'],
    ['Müslüman, dilinden ve elinden diğer Müslümanların güvende olduğu kimsedir.', 'Buhârî, Müslim', 'الْمُسْلِمُ مَنْ سَلِمَ الْمُسْلِمُونَ مِنْ لِسَانِهِ وَيَدِهِ'],
    ['Sizden biriniz, kendisi için istediğini kardeşi için de istemedikçe gerçek anlamda iman etmiş olmaz.', 'Buhârî, Müslim', 'لَا يُؤْمِنُ أَحَدُكُمْ حَتَّى يُحِبَّ لِأَخِيهِ مَا يُحِبُّ لِنَفْسِهِ'],
    ['Kolaylaştırınız, zorlaştırmayınız; müjdeleyiniz, nefret ettirmeyiniz.', 'Buhârî, Müslim', 'يَسِّرُوا وَلَا تُعَسِّرُوا وَبَشِّرُوا وَلَا تُنَفِّرُوا'],
    ['Sizin en hayırlınız, Kur’an’ı öğrenen ve öğretendir.', 'Buhârî', 'خَيْرُكُمْ مَنْ تَعَلَّمَ الْقُرْآنَ وَعَلَّمَهُ'],
    ['Temizlik imanın yarısıdır.', 'Müslim', 'الطُّهُورُ شَطْرُ الْإِيمَانِ'],
    ['Kim Allah’a ve ahiret gününe inanıyorsa ya hayır söylesin ya da sussun.', 'Buhârî, Müslim', 'مَنْ كَانَ يُؤْمِنُ بِاللَّهِ وَالْيَوْمِ الْآخِرِ فَلْيَقُلْ خَيْرًا أَوْ لِيَصْمُتْ'],
    ['Güzel söz sadakadır.', 'Buhârî, Müslim', 'وَالْكَلِمَةُ الطَّيِّبَةُ صَدَقَةٌ'],
    ['Kardeşinin yüzüne tebessüm etmen sadakadır.', 'Tirmizî', 'تَبَسُّمُكَ فِي وَجْهِ أَخِيكَ لَكَ صَدَقَةٌ'],
    ['Merhamet etmeyene merhamet olunmaz.', 'Buhârî, Müslim', 'مَنْ لَا يَرْحَمْ لَا يُرْحَمْ'],
    ['Allah’a en sevimli gelen amel, az da olsa devamlı olandır.', 'Buhârî, Müslim', 'أَحَبُّ الْأَعْمَالِ إِلَى اللَّهِ أَدْوَمُهَا وَإِنْ قَلَّ'],
    ['Hayra vesile olan, onu yapan gibidir.', 'Müslim, Tirmizî', 'الدَّالُّ عَلَى الْخَيْرِ كَفَاعِلِهِ'],
    ['Dua ibadetin özüdür.', 'Tirmizî', 'الدُّعَاءُ هُوَ الْعِبَادَةُ'],
    ['Hayâ imandandır.', 'Buhârî, Müslim', 'الْحَيَاءُ مِنَ الْإِيمَانِ'],
    ['Güçlü mümin, zayıf mümininden daha hayırlı ve Allah’a daha sevimlidir. Her ikisinde de hayır vardır.', 'Müslim', 'الْمُؤْمِنُ الْقَوِيُّ خَيْرٌ وَأَحَبُّ إِلَى اللَّهِ مِنَ الْمُؤْمِنِ الضَّعِيفِ وَفِي كُلٍّ خَيْرٌ'],
    ['Kim bir müminin dünya sıkıntılarından birini giderirse, Allah da onun kıyamet günü sıkıntılarından birini giderir.', 'Müslim', 'مَنْ نَفَّسَ عَنْ مُؤْمِنٍ كُرْبَةً مِنْ كُرَبِ الدُّنْيَا نَفَّسَ اللَّهُ عَنْهُ كُرْبَةً مِنْ كُرَبِ يَوْمِ الْقِيَامَةِ'],
    ['Doğruluk iyiliğe, iyilik de cennete götürür.', 'Buhârî, Müslim', 'عَلَيْكُمْ بِالصِّدْقِ فَإِنَّ الصِّدْقَ يَهْدِي إِلَى الْبِرِّ وَإِنَّ الْبِرَّ يَهْدِي إِلَى الْجَنَّةِ'],
    ['Allah sizin suretlerinize ve mallarınıza bakmaz; kalplerinize ve amellerinize bakar.', 'Müslim', 'إِنَّ اللَّهَ لَا يَنْظُرُ إِلَى صُوَرِكُمْ وَأَمْوَالِكُمْ وَلَكِنْ يَنْظُرُ إِلَى قُلُوبِكُمْ وَأَعْمَالِكُمْ'],
    ['Birbirinize buğzetmeyiniz, birbirinize haset etmeyiniz, birbirinize sırt çevirmeyiniz. Ey Allah’ın kulları, kardeş olunuz.', 'Buhârî, Müslim', 'لَا تَبَاغَضُوا وَلَا تَحَاسَدُوا وَلَا تَدَابَرُوا وَكُونُوا عِبَادَ اللَّهِ إِخْوَانًا'],
    ['Komşusunun kötülüğünden emin olmayan kimse cennete giremez.', 'Müslim', 'لَا يَدْخُلُ الْجَنَّةَ مَنْ لَا يَأْمَنُ جَارُهُ بَوَائِقَهُ'],
    ['Beş vakit namaz, aralarında işlenen günahlara kefarettir.', 'Müslim', 'الصَّلَوَاتُ الْخَمْسُ كَفَّارَاتٌ لِمَا بَيْنَهُنَّ'],
    ['Mümin, bir delikten iki defa ısırılmaz.', 'Buhârî, Müslim', 'لَا يُلْدَغُ الْمُؤْمِنُ مِنْ جُحْرٍ وَاحِدٍ مَرَّتَيْنِ'],
    ['İki kelime vardır ki dile hafif, mizanda ağır, Rahmân’a sevimlidir: Sübhânallâhi ve bihamdihî, Sübhânallâhil azîm.', 'Buhârî, Müslim', 'كَلِمَتَانِ خَفِيفَتَانِ عَلَى اللِّسَانِ ثَقِيلَتَانِ فِي الْمِيزَانِ حَبِيبَتَانِ إِلَى الرَّحْمَنِ: سُبْحَانَ اللَّهِ وَبِحَمْدِهِ سُبْحَانَ اللَّهِ الْعَظِيمِ'],
    ['Merhamet edenlere Rahmân merhamet eder. Yeryüzündekilere merhamet edin ki gökte olan da size merhamet etsin.', 'Ebû Dâvûd, Tirmizî', 'الرَّاحِمُونَ يَرْحَمُهُمُ الرَّحْمَنُ ارْحَمُوا مَنْ فِي الْأَرْضِ يَرْحَمْكُمْ مَنْ فِي السَّمَاءِ'],
    ['Gerçek zenginlik mal çokluğu değil, gönül zenginliğidir.', 'Buhârî, Müslim', 'لَيْسَ الْغِنَى عَنْ كَثْرَةِ الْعَرَضِ وَلَكِنَّ الْغِنَى غِنَى النَّفْسِ'],
    ['Pehlivan, güreşte rakibini yenen değil, öfkelendiği zaman nefsine hâkim olandır.', 'Buhârî, Müslim', 'لَيْسَ الشَّدِيدُ بِالصُّرَعَةِ إِنَّمَا الشَّدِيدُ الَّذِي يَمْلِكُ نَفْسَهُ عِنْدَ الْغَضَبِ'],
    ['Seni şüpheye düşüren şeyi bırak, şüpheye düşürmeyene bak.', 'Tirmizî, Nesâî', 'دَعْ مَا يَرِيبُكَ إِلَى مَا لَا يَرِيبُكَ'],
    ['Kişinin kendisini ilgilendirmeyen şeyleri terk etmesi, Müslümanlığının güzelliğindendir.', 'Tirmizî, İbn Mâce', 'مِنْ حُسْنِ إِسْلَامِ الْمَرْءِ تَرْكُهُ مَا لَا يَعْنِيهِ'],
    ['Kim ilim öğrenmek için bir yola girerse, Allah ona cennete giden bir yolu kolaylaştırır.', 'Müslim, Tirmizî', 'وَمَنْ سَلَكَ طَرِيقًا يَلْتَمِسُ فِيهِ عِلْمًا سَهَّلَ اللَّهُ لَهُ بِهِ طَرِيقًا إِلَى الْجَنَّةِ'],
    ['Müminin müminle ilişkisi, birbirini destekleyen bir bina gibidir.', 'Buhârî, Müslim', 'الْمُؤْمِنُ لِلْمُؤْمِنِ كَالْبُنْيَانِ يَشُدُّ بَعْضُهُ بَعْضًا'],
    ['İnsanların en hayırlısı, insanlara en faydalı olandır.', 'Taberânî', 'خَيْرُ النَّاسِ أَنْفَعُهُمْ لِلنَّاسِ']
  ];
  function hadisOfDay() {
    var d = zikirDate();
    var n = Math.floor(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()) / 864e5);
    return HADITHS[((n % HADITHS.length) + HADITHS.length) % HADITHS.length];
  }
  var PRAYER_OF = { p1: 'sabah', p2: 'ogle', p3: 'ikindi', p4: 'aksam', p5: 'yatsi' };
  var GROUP_ORDER = {
    hadis: ['hd', 'ev1'],
    sabah: ['n15', 'n2', 'p1', 'n3', 'n4', 'n25', 'n14', 'n16', 'n17'],
    gun: ['p2', 'p3', 'd2', 'd3', 'n21', 'n5', 'n6', 'n7', 'n8', 'n27', 'n28', 'n10', 'n11', 'n12', 'n22', 'n23', 'n29', 'n30'],
    aksam: ['p4', 'n13', 'n26', 'n18', 'n19', 'n20', 'p5']
  };
  var GROUP_OF = {}, ORDER_OF = {};
  Object.keys(GROUP_ORDER).forEach(function (g) { GROUP_ORDER[g].forEach(function (id, k) { GROUP_OF[id] = g; ORDER_OF[id] = k; }); });
  var GRANK = { hadis: -1, sabah: 0, gun: 1, aksam: 2 };
  function groupOf(item) { return GROUP_OF[item.id] || 'gun'; }
  function sortItems(arr) {
    return arr.map(function (i, k) { return { i: i, g: GRANK[groupOf(i)], o: ORDER_OF[i.id] != null ? ORDER_OF[i.id] : 500 + k }; })
      .sort(function (a, b) { return a.g - b.g || a.o - b.o; })
      .map(function (x) { return x.i; });
  }
  function dayTimes() { var d = zikirDate(); return prayerTimes(d.getFullYear(), d.getMonth(), d.getDate()); }
  function noteOf(item) {
    if (item.id === 'hd') return hadisOfDay()[0];
    var pr = PRAYER_OF[item.id];
    if (pr) {
      var t = dayTimes();
      if (pr === 'sabah') return 'Vakit: ' + hhmm(t.imsak) + ' – ' + hhmm(t.gunes);
      if (pr === 'ogle') return 'Vakit: ' + hhmm(t.ogle) + ' – ' + hhmm(t.ikindi);
      if (pr === 'ikindi') return 'Vakit: ' + hhmm(t.ikindi) + ' – ' + hhmm(t.aksam);
      if (pr === 'aksam') return 'Vakit: ' + hhmm(t.aksam) + ' – ' + hhmm(t.yatsi);
      return 'Vakit: ' + hhmm(t.yatsi) + ' – ' + hhmm(t.imsak);
    }
    return item.note;
  }
  var GTITLE = { hadis: 'Günün hadisi', sabah: 'Sabah', gun: 'Gün içi', aksam: 'Akşam' };
  function groupTimes(g) {
    var t = dayTimes();
    if (g === 'hadis') return 'Kaynak: ' + hadisOfDay()[1];
    if (g === 'sabah') return 'İmsak ' + hhmm(t.imsak) + ' · Güneş ' + hhmm(t.gunes);
    if (g === 'gun') return 'Öğle ' + hhmm(t.ogle) + ' · İkindi ' + hhmm(t.ikindi);
    return 'Akşam ' + hhmm(t.aksam) + ' · Yatsı ' + hhmm(t.yatsi);
  }
  function groupHead(g) {
    var li = el('li', 'gsec g-' + g);
    li.appendChild(el('span', null, GTITLE[g]));
    li.appendChild(el('span', 'times', groupTimes(g)));
    return li;
  }
  function progKey(item) { return CUMUL[item.id] ? 'cum' : today; }
  var ACX = null;
  function beep(freq, dur) {
    try {
      if (!ACX) ACX = new (window.AudioContext || window.webkitAudioContext)();
      if (ACX.state === 'suspended') ACX.resume();
      var o = ACX.createOscillator(), g = ACX.createGain();
      o.type = 'sine'; o.frequency.value = freq;
      g.gain.value = 0.0001;
      o.connect(g); g.connect(ACX.destination);
      var t0 = ACX.currentTime;
      g.gain.exponentialRampToValueAtTime(0.25, t0 + 0.02);
      g.gain.exponentialRampToValueAtTime(0.0001, t0 + dur);
      o.start(t0); o.stop(t0 + dur + 0.02);
    } catch (e) {}
  }
  function countdownBeep(remaining) {
    if (remaining === 3) beep(520, 0.12);
    else if (remaining === 2) beep(620, 0.12);
    else if (remaining === 1) beep(760, 0.18);
  }
  function bump(item, li, curEl) {
    if (busy[item.id]) return;
    var p = state.prog[progKey(item)] = state.prog[progKey(item)] || {};
    if (CUMUL[item.id] && (p[item.id] || 0) >= item.target) { toggle(item.id, li); return; }
    var n = (p[item.id] || 0) + 1;
    if (n >= item.target) {
      if (CUMUL[item.id]) { p[item.id] = item.target; save(); } else { delete p[item.id]; }
      toggle(item.id, li); return;
    }
    p[item.id] = n;
    curEl.textContent = fmt(n);
    save();
    countdownBeep(item.target - n);
  }

  function removeItem(id) {
    state.items = state.items.filter(function (i) { return i.id !== id; });
    Object.keys(state.done).forEach(function (k) {
      state.done[k] = state.done[k].filter(function (x) { return x !== id; });
    });
    save();
    render();
  }

  $('editBtn').addEventListener('click', function () {
    editMode = !editMode;
    confirmId = null;
    editingId = null;
    this.setAttribute('aria-pressed', String(editMode));
    this.textContent = editMode ? 'Bitti' : 'Düzenle';
    $('addForm').hidden = !editMode;
    render();
  });

  $('addForm').addEventListener('submit', function (e) {
    e.preventDefault();
    var name = $('newName').value.trim();
    if (!name) return;
    var n = parseInt($('newCount').value, 10);
    state.items.push({
      id: 'i' + Date.now().toString(36) + Math.random().toString(36).slice(2, 5),
      name: name,
      target: isFinite(n) && n > 0 ? n : null,
      created: today
    });
    var u = $('newUnit').value;
    if (u === 'dk' || u === 'sa') state.items[state.items.length - 1].unit = u;
    $('newName').value = '';
    $('newCount').value = '';
    $('newUnit').value = '';
    save();
    render();
    $('newName').focus();
  });

  /* ---- new day ---- */
  function checkDay() {
    var k = keyOf(zikirDate());
    if (k !== today) { today = k; updateHeader(); buildDuas(); render(); }
  }
  setInterval(checkDay, 30000);
  document.addEventListener('visibilitychange', function () { if (!document.hidden) checkDay(); });

  /* ---- dualar ---- */
  var DUALAR = [
    { t: `Evden çıkmadan önce yapılacaklar`, lbl: `Maddeler`, tr: `Önce evden çıkarken: Bismillâhi tevekkeltü alallâhi lâ havle ve lâ kuvvete illâ billâh. (Kayıtta anlatıldığına göre bunu diyene melek "bu sana yeter" dermiş.)

Aşağıdaki 7 maddenin her biri 3'er defa okunur:

1. Bismillâhi mecrâhâ ve mürsâhâ, inne Rabbî le Gafûrun Rahîm.

2. Bismillâhi tevekkeltü alallâhi lâ havle ve lâ kuvvete illâ billâhil azîm.

3. Lâ ilâhe illallâhu vahdehû lâ şerîke leh, lehül mülkü ve lehül hamdü yuhyî ve yümît ve hüve hayyün lâ yemût, bi yedihil hayr, ve hüve alâ külli şey'in kadîr.

4. Allâhümme … (Kayıttan anlaşılan parçalar: "…nefhatel mürselîn / ilhâmel enbiyâ ve fehmel evliyâ … bi rahmetike yâ Rabbî". Tam metin net çıkmadı, henüz eklenmedi.)

5. Allâhümme bi hubbi zâtike … yâ Allah, lâ ilâhe illallâh. (Kayıttan anlaşılan parçalar: "yâ Allah yâ Gâfir yâ Fettâh … iftah lenâ bi'l-hayr". Tam metin net çıkmadı, henüz eklenmedi.)

6. Ni'mel Hâfızullâh. Yâ Hâfız. (Sonu net çıkmadı.)

7. Yâ Rabbî, zatının, sıfatının, esmanın ve ef'âlinin hudutsuzluğu hakkı için: Yâ Hâfızu, hıfzına min külli kazâin ve belâin, lâ havle ve lâ kuvvete illâ billâhil azîm.

Sonra Ayet-el Kürsî 7 defa okunur. Her okuyuşta sırayla: ön, sağ, arka, sol, üst, alt. Yedincisinde Cenâb-ı Hakk'ı ismiyle yavaş yavaş zikreder. (Yedinci kısmın tarifi kayıttan net çıkmadı.)

Kayıtta anlatılan hatıra: 1959 imtihanı için yola çıkan talebelere "Yâ Rabbî, zatının, sıfatının, esmanın ve ef'âlinin hudutsuzluğu hakkı için, Yâ Hâfızu hıfzına min külli kazâin ve belâin, lâ havle ve lâ kuvvete illâ billâh" denmesi öğütlenmiş; evine dönünceye kadar Allah'ın hıfzında kalınacağı söylenmiş.`, note: `4 ve 5. maddenin tam metni ses kaydından net anlaşılmadı. Yazılı halini gönderirsen eklerim. Diğer maddeleri de bir kaynaktan kontrol et.` },
    { t: `Niyet ve şükür`, tr: `Ya Zatının, sıfatının, esmanın, efalinin hudutsuzca şükürler olsun.` },
    { t: `Ya Tevvab`, n: `×409`, ar: `يَا تَوَّابُ`, tr: `Yâ Tevvâb`, mean: `Tövbeleri çok kabul eden Allah'ım.` },
    { t: `Fatiha Suresi`, ar: `بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ\nالْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ\nالرَّحْمَٰنِ الرَّحِيمِ\nمَالِكِ يَوْمِ الدِّينِ\nإِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ\nاهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ\nصِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلَا الضَّالِّينَ`, tr: `Bismillâhirrahmânirrahîm.\nElhamdü lillâhi rabbil-âlemîn.\nEr-rahmânir-rahîm.\nMâliki yevmid-dîn.\nİyyâke na'büdü ve iyyâke nesta'în.\nİhdinas-sırâtal-müstakîm.\nSırâtallezîne en'amte aleyhim ğayril-mağdûbi aleyhim ve led-dâllîn.`, mean: `Rahman ve Rahim olan Allah'ın adıyla.\nHamd, âlemlerin Rabbi Allah'a mahsustur.\nO, Rahman'dır, Rahim'dir.\nDin gününün sahibidir.\nYalnız sana kulluk eder, yalnız senden yardım dileriz.\nBizi doğru yola ilet.\nKendilerine nimet verdiklerinin yoluna; gazaba uğrayanların ve sapıkların yoluna değil.`, note: `Her Li-ilafi'den önce 7 defa okunur.` },
    { t: `Li-ilafi (Kureyş Suresi)`, n: `×21`, ar: `لِإِيلَافِ قُرَيْشٍ\nإِيلَافِهِمْ رِحْلَةَ الشِّتَاءِ وَالصَّيْفِ\nفَلْيَعْبُدُوا رَبَّ هَٰذَا الْبَيْتِ\nالَّذِي أَطْعَمَهُمْ مِنْ جُوعٍ وَآمَنَهُمْ مِنْ خَوْفٍ`, tr: `Li-îlâfi Kureyş.\nÎlafihim rıhleteiş-şitâi ves-sayf.\nFelya'büdû rabbe hâzel-beyt.\nEllezî et'amehum min cû'in ve âmenehum min havf.`, mean: `Kureyş'e alışkanlık verdiği için; onlara kış ve yaz yolculuğunda alışkanlık verdiği için; onlar bu evin Rabbine kulluk etsinler.\nO ki onları açlıktan doyurdu ve korkudan emin kıldı.`, note: `Sabah ve akşam namazından sonra ayrı ayrı 21 defa. Her birinden önce 7 Fatiha.` },
    { t: `İhlas Suresi`, n: `×100`, ar: `قُلْ هُوَ اللَّهُ أَحَدٌ\nاللَّهُ الصَّمَدُ\nلَمْ يَلِدْ وَلَمْ يُولَدْ\nوَلَمْ يَكُنْ لَهُ كُفُوًا أَحَدٌ`, tr: `Kul hüvallâhü ehad.\nAllâhüs-samed.\nLem yelid ve lem yûled.\nVe lem yekün lehû küfüven ehad.`, mean: `De ki: O Allah birdir.\nAllah sameddir (her şey O'na muhtaçtır, O hiçbir şeye muhtaç değildir).\nDoğurmamış ve doğurulmamıştır.\nHiçbir şey O'na denk değildir.` },
    { t: `İstiğfar`, n: `×100`, ar: `أَسْتَغْفِرُ اللَّهَ`, tr: `Estağfirullâh`, mean: `Allah'tan bağışlanma dilerim.`, note: `İstiğfar hatmi 1001 defa: Estağfirullâhel azîm ve etûbü ileyh. Uzun hali: Estağfirullâhel-azîm ellezî lâ ilâhe illâ hüvel-hayyel-kayyûme ve etûbü ileyh.` },
    { t: `Salavat-ı şerife`, n: `×100`, ar: `اللَّهُمَّ صَلِّ عَلَى سَيِّدِنَا مُحَمَّدٍ وَعَلَى آلِ سَيِّدِنَا مُحَمَّدٍ`, tr: `Allâhümme salli alâ seyyidinâ Muhammedin ve alâ âli seyyidinâ Muhammed.`, mean: `Allah'ım, efendimiz Muhammed'e ve âline salat eyle.`, note: `Hocanızın öğrettiği salavat biçimi farklıysa ona uyun, adet aynı kalır.` },
    { t: `La ilahe illallah`, n: `×100`, ar: `لَا إِلَٰهَ إِلَّا اللَّهُ`, tr: `Lâ ilâhe illâllâh`, mean: `Allah'tan başka ilah yoktur.`, note: `Kelime-i Tevhid hatmi: 70.000 defa okunur. 99 defa okunduktan sonra 100.cü de “Lâ ilâhe illallah Muhammedün Resûlullah” denir. Haftada 2000 olması için günde en az 400.` },
    { t: `Sübhaneke duası`, n: `×100`, ar: `سُبْحَانَكَ اللَّهُمَّ وَبِحَمْدِكَ وَتَبَارَكَ اسْمُكَ وَتَعَالَى جَدُّكَ وَلَا إِلَٰهَ غَيْرُكَ`, tr: `Sübhâneke Allâhümme ve bihamdik ve tebârekesmük ve teâlâ ceddük ve lâ ilâhe ğayrük.`, mean: `Allah'ım! Seni her türlü eksiklikten uzak tutar, sana hamd ederim. Senin adın mubarektir, şanın yücedir, senden başka ilah yoktur.` },
    { t: `Besmele-i şerife`, n: `×786`, ar: `بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ`, tr: `Bismillâhirrahmânirrahîm`, mean: `Rahman ve Rahim olan Allah'ın adıyla.` },
    { t: `Vela havle vela kuvvete`, n: `×100`, ar: `لَا حَوْلَ وَلَا قُوَّةَ إِلَّا بِاللَّهِ الْعَلِيِّ الْعَظِيمِ`, tr: `Lâ havle ve lâ kuvvete illâ billâhil-alîyyil-azîm`, mean: `Güç ve kuvvet ancak yüce ve büyük olan Allah'tandır.`, note: `Başında ve sonunda 100 Salavat-ı şerife ile 100 adet. Tek başına (münferit) okunacaksa başında ve sonunda Salavat-ı şerife ile 500 adet.` },
    { t: `Ahzâb duası`, n: `sabah sünneti`, ar: `اللَّهُمَّ مُنْزِلَ الْكِتَابِ سَرِيعَ الْحِسَابِ اهْزِمِ الْأَحْزَابَ\nاللَّهُمَّ اهْزِمْهُمْ وَانْصُرْنَا عَلَيْهِمْ وَزَلْزِلْهُمْ\nاللَّهُمَّ يَا مُجِيبَ الْمُضْطَرِّينَ وَيَا صَرِيخَ الْمَكْرُوبِينَ اكْشِفْ عَنَّا هَمَّنَا وَغَمَّنَا وَكُرُوبَنَا فَإِنَّكَ تَرَى مَا نَزَلَ بِنَا وَبِالْمُؤْمِنِينَ جَمِيعًا\nاللَّهُمَّ اسْتُرْ عَوْرَاتِنَا وَآمِنْ رَوْعَاتِنَا يَا أَكْرَمَ الْأَكْرَمِينَ وَيَا أَرْحَمَ الرَّاحِمِينَ\nبِحَقِّ اسْمِكَ الْعَظِيمِ الْأَعْظَمِ وَبِمَعَاقِدِ الْعِزِّ مِنْ عَرْشِكَ وَمُنْتَهَى الرَّحْمَةِ مِنْ كِتَابِكَ وَمُنْتَهَى الْفَضْلِ فِي نَبِيِّكَ الرَّحْمَةِ وَبِحَقِّ حُبِّ ذَاتِكَ\nاللَّهُمَّ بِحُبِّ ذَاتِكَ تَحَصَّنَّا يَا اللَّهُ يَا لَا إِلَهَ إِلَّا اللَّهُ سَيِّدُنَا مُحَمَّدٌ رَسُولُ اللَّهِ حَقًّا وَصِدْقًا\nاللَّهُمَّ شَفِّعْهُ فِينَا بِجَاهِهِ عِنْدَكَ إِنَّكَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ\nلَا حَوْلَ وَلَا قُوَّةَ إِلَّا بِاللَّهِ الْعَلِيِّ الْعَظِيمِ`, tr: `Allâhümme münzilel kitâbi serî'al hisâb, ihzimil ahzâb. Allâhümmehzimhüm ve ensurnâ aleyhim ve zelzilhüm. Allâhümme yâ mücîbel mudtarrîn ve yâ sarîhal mekrûbîn, ikşif annâ hemmenâ ve gammenâ ve kürbetenâ fe innke terâ mâ nezele binâ ve bil mü'minîne cemî'â. Allâhümmestür avrâtinâ ve âmin ravâtinâ yâ ekramel ekramîn ve yâ erhamer râhimîn, bi hakkı ismikel azîmil a'zam ve bi me'âkıdil izzi min arşik ve müntehar rahmeti min kitâbik ve müntehel fadli fî nebiyyikerrahme, ve bi hakkı hubbi zâtik. Allâhümme bi hubbi zâtike tahassanâ yâ Allah lâ ilâhe illallah seyyidinâ Muhammedün resûlullâhi hakkan ve sıdkan. Allâhümme şeffi'hu fînâ bi câhihî indek. İnneke alâ külli şey'in kadîr. Lâ havle ve lâ kuvvete illâ billâhil aliyyil azîm.`, mean: `Allah'ım! Ey Kitab'ı indiren, hesabı çabuk gören! Düşman toplulukları bozguna uğrat. Allah'ım, onları yenilgiye uğrat, bize onlara karşı yardım et ve onları sarsıp titret. Allah'ım! Ey darda kalanların duasına cevap veren, ey sıkıntıya düşenlerin feryadına yetişen! Bizden tasamızı, kederimizi ve sıkıntımızı gider; sen bize ve bütün müminlere gelen her şeyi görürsün. Allah'ım! Ayıplarımızı ört, korkularımızı gider, bizi emniyette kıl; ey ikramı en bol olan, ey merhametlilerin en merhametlisi! Büyük ismin hakkı için, Arş'ın izzet ve kudret kaynaklarının hakkı için, Kitabındaki rahmetin zirvesi ve Peygamberindeki fazlın nihayeti hakkı için, Zâtını sevmenin hakkı için, Allah'ım! “Lâ ilâhe illallah, Seyyidimiz Muhammed Allah'ın Resûlüdür” hakkı için: Allah'ım! Onu katındaki mevkii hürmetine bizim hakkımızda şefaatçi kıl. Şüphesiz sen her şeye kadirsin. Güç ve kuvvet ancak yüce ve büyük Allah'ındır.`, note: `Sabah namazının sünnetinde (2. rekatta Nasr'dan Nâs'a kadar okunduktan sonra) kunut tekbiri aldıktan sonra okunur. Arapçası kâğıttan. Okunuş ve anlam serbest çeviridir, bilen birine kontrol ettirin.` },
    { t: `Bela ve musibetlerden muhafaza duası`, n: `×3 veya ×129 sabah-akşam`, ar: `بِسْمِ اللَّهِ الَّذِي لَا يَضُرُّ مَعَ اسْمِهِ شَيْءٌ فِي الْأَرْضِ وَلَا فِي السَّمَاءِ وَهُوَ السَّمِيعُ الْعَلِيمُ\nأَعُوذُ بِكَلِمَاتِ اللَّهِ التَّامَّاتِ كُلِّهَا مِنْ شَرِّ مَا خَلَقَ`, tr: `Bismillâhillezî lâ yedurru me'asmihî şey'un fîl-ardı ve lâ fîs-semâi ve hüves-semîul-alîm.\nE'ûzü bi-kelimâtillâhit-tâmmâti küllihâ min şerri mâ halak.`, mean: `Yerde ve gökte, adıyla birlikte hiçbir şeyin zarar veremediği Allah'ın adıyla. O işiten ve bilendir.\nAllah'ın yarattığı şeylerin şerrinden, O'nun eksiksiz sözleriyle sığınırım.`, note: `Sabah ve akşam 3 defa okunur, istenirse 129 defa.` },
    { t: `Afet duası`, n: `sabah-akşam`, ar: `اللَّهُمَّ أَنْتَ رَبِّي لَا إِلَهَ إِلَّا أَنْتَ عَلَيْكَ تَوَكَّلْتُ وَأَنْتَ رَبُّ الْعَرْشِ الْعَظِيمِ\nلَا حَوْلَ وَلَا قُوَّةَ إِلَّا بِاللَّهِ الْعَلِيِّ الْعَظِيمِ\nمَا شَاءَ اللَّهُ كَانَ وَمَا لَمْ يَشَأْ لَمْ يَكُنْ\nأَعْلَمُ أَنَّ اللَّهَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ\nوَأَنَّ اللَّهَ قَدْ أَحَاطَ بِكُلِّ شَيْءٍ عِلْمًا\nوَأَحْصَى كُلَّ شَيْءٍ عَدَدًا\nاللَّهُمَّ إِنِّي أَعُوذُ بِكَ مِنْ شَرِّ كُلِّ نَفْسٍ وَمِنْ شَرِّ كُلِّ دَابَّةٍ أَنْتَ آخِذٌ بِنَاصِيَتِهَا إِنَّ رَبِّي عَلَى صِرَاطٍ مُسْتَقِيمٍ`, tr: `Allahümme ente rabbi la ilahe illa ente aleyke tevekkeltü ve ente rabbul arşil azim la havle ve la kuvvete illa billahil aliyyil azim maşaallahu kane vema lem yeşe' lem yekün a'lemü ennallahe ala külli şeyin kadiyr ve ennallahe gad ehâda bi külli şey in ilma ve ahsaa külle şey in adedaa allahümme inni euzü bike min şerri nefsi ve min şerri külli daabbetin ente âhizun bi nasiyetiha inne rabbi ala sırâdın mustakim`, mean: `Allah'ım! Sen benim Rabbimsin, senden başka ilah yoktur. Sana dayandım, sen yüce Arş'ın Rabbisin. Güç ve kuvvet ancak yüce ve büyük Allah'ındır. Allah ne dilerse olur, dilemediği olmaz. Bilirim ki Allah her şeye kadirdir; ilmiyle her şeyi kuşatmış ve her şeyi tek tek saymıştır. Allah'ım! Nefsimin şerrinden ve alnından tutup yönettiğin her canlının şerrinden sana sığınırım. Şüphesiz Rabbim dosdoğru yol üzerindedir.`, note: `Sabah 3 defa, akşam 3 defa okunur.` },
    { t: `Mu'min (Gâfir) suresi, ilk 3 ayet`, n: `×3`, ar: `بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ\nحم تَنْزِيلُ الْكِتَابِ مِنَ اللَّهِ الْعَزِيزِ الْعَلِيمِ\nغَافِرِ الذَّنْبِ وَقَابِلِ التَّوْبِ شَدِيدِ الْعِقَابِ\nذِي الطَّوْلِ لَا إِلَٰهَ إِلَّا هُوَ إِلَيْهِ الْمَصِيرُ`, note: `Sabah ve akşam önce bu ilk üç ayet, sonra Ayet-el Kürsî okunur. Bu üç defa tekrar edilir.`, tr: `1. ayet: Hâ Mîm.\n2. ayet: Tenzîlül kitâbi minallâhil azîzil alîm.\n3. ayet: Gâfirizzenbi ve kâbilit tevbi şedîdil ikâbi zit tavl. Lâ ilâhe illâ hüve ileyhil masîr.`, mean: `Hâ Mîm. Bu Kitab'ın indirilmesi, mutlak güç sahibi, her şeyi bilen Allah tarafındandır. O, günahı bağışlayan, tövbeyi kabul eden, azabı çetin olan, lütuf sahibidir. O'ndan başka ilâh yoktur; dönüş yalnızca O'nadır.` },
    { t: `Ayet-el Kürsî`, n: `×3`, ar: `اللَّهُ لَا إِلَٰهَ إِلَّا هُوَ الْحَيُّ الْقَيُّومُ لَا تَأْخُذُهُ سِنَةٌ وَلَا نَوْمٌ لَهُ مَا فِي السَّمَاوَاتِ وَمَا فِي الْأَرْضِ مَنْ ذَا الَّذِي يَشْفَعُ عِنْدَهُ إِلَّا بِإِذْنِهِ يَعْلَمُ مَا بَيْنَ أَيْدِيهِمْ وَمَا خَلْفَهُمْ وَلَا يُحِيطُونَ بِشَيْءٍ مِنْ عِلْمِهِ إِلَّا بِمَا شَاءَ وَسِعَ كُرْسِيُّهُ السَّمَاوَاتِ وَالْأَرْضَ وَلَا يَئُودُهُ حِفْظُهُمَا وَهُوَ الْعَلِيُّ الْعَظِيمُ`, tr: `Allâhü lâ ilâhe illâ hüvel hayyül kayyûm, lâ te'huzühû sinetün ve lâ nevm, lehû mâ fîs semâvâti ve mâ fîl ard, men zellezî yeşfeu indehû illâ bi iznih, ya'lemü mâ beyne eydîhim ve mâ halfehüm, ve lâ yühîtûne bi şey'in min ilmihî illâ bi mâ şâ', vesia kürsiyyühüs semâvâti vel ard, ve lâ yeûdühû hıfzuhümâ, ve hüvel aliyyül azîm.`, mean: `Allah, kendisinden başka ilâh olmayandır; Hayy'dır, Kayyûm'dur. Kendisini ne uyuklama tutar ne uyku. Göklerdeki her şey, yerdeki her şey O'nundur. İzni olmadan katında kim şefaat edebilir? O, kulların önlerindekini ve arkalarındakini bilir. Onlar, O'nun ilminden dilediği kadarından başka bir şey kavrayamazlar. O'nun kürsüsü gökleri ve yeri kaplamıştır. Onları korumak O'na ağır gelmez. O çok yücedir, çok büyüktür.`, note: `Mu'min suresinin ilk üç ayetinden sonra okunur. Bu üç defa tekrar edilir. Arapçası kâğıtta yok, ben ekledim; kontrol edin.` },
    { t: `Salât-ı Nâriye`, n: `×4444`, ar: `اللَّهُمَّ صَلِّ صَلَاةً كَامِلَةً وَسَلِّمْ سَلَامًا تَامًّا عَلَى سَيِّدِنَا مُحَمَّدٍ الَّذِي تَنْحَلُّ بِهِ الْعُقَدُ وَتَنْفَرِجُ بِهِ الْكُرَبُ وَتُقْضَى بِهِ الْحَوَائِجُ وَتُنَالُ بِهِ الرَّغَائِبُ وَحُسْنُ الْخَوَاتِمِ وَيُسْتَسْقَى الْغَمَامُ بِوَجْهِهِ الْكَرِيمِ وَعَلَى آلِهِ وَصَحْبِهِ فِي كُلِّ لَمْحَةٍ وَنَفَسٍ بِعَدَدِ كُلِّ مَعْلُومٍ لَكَ`, tr: `Allâhümme salli salâten kâmileten ve sellim selâmen tâmmen alâ seyyidinâ Muhammedinillezî tenhallü bihil ukad, ve tenfericü bihil kürab, ve tukdâ bihil havâic, ve tunâlü bihir regâib, ve hüsnül havâtîm, ve yüstesqal gamâmü bi vechihil kerîm, ve alâ âlihî ve sahbihî fî külli lemhatin ve nefesin bi adedi külli ma'lûmin lek.`, mean: `Allah'ım! Efendimiz Muhammed'e tam ve eksiksiz bir salât ve selâm eyle; onun vesilesiyle düğümler çözülür, sıkıntılar açılır, ihtiyaçlar giderilir, arzulara ulaşılır, güzel sonlar nasip olur ve mübarek yüzü hürmetine yağmur istenir. Âline ve ashabına da her göz kırpışta ve her nefeste, senin ilminde olan her şeyin sayısınca salât ve selâm eyle.`, note: `4444 adet hatim usulüne göre okunur. Arapçası kâğıttan. Okunuşu ve anlamı kâğıtta yok; ben yazdım, kontrol ettirin.` },
    { t: `Salât-ı Münciye`, n: `×1000`, ar: `اللَّهُمَّ صَلِّ عَلَى سَيِّدِنَا مُحَمَّدٍ وَعَلَى آلِ سَيِّدِنَا مُحَمَّدٍ صَلَاةً تُنْجِينَا بِهَا مِنْ جَمِيعِ الْأَهْوَالِ وَالْآفَاتِ وَتَقْضِي لَنَا بِهَا جَمِيعَ الْحَاجَاتِ وَتُطَهِّرُنَا بِهَا مِنْ جَمِيعِ السَّيِّئَاتِ وَتَرْفَعُنَا بِهَا عِنْدَكَ أَعْلَى الدَّرَجَاتِ وَتُبَلِّغُنَا بِهَا أَقْصَى الْغَايَاتِ مِنْ جَمِيعِ الْخَيْرَاتِ فِي الْحَيَاةِ وَبَعْدَ الْمَمَاتِ إِنَّكَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ`, tr: `Allâhümme salli alâ seyyidinâ Muhammedin ve alâ âli seyyidinâ Muhammed, salâten tuncînâ bihâ min cemî'il ehvâli vel âfât, ve takdî lenâ bihâ cemî'al hâcât, ve tutahhirunâ bihâ min cemî'is seyyiât, ve terfe'unâ bihâ indeke a'led derecât, ve tüblignâ bihâ aksâl gâyât min cemî'il hayrât fîl hayâti ve ba'del memât, inneke alâ külli şey'in kadîr.`, mean: `Allah'ım! Efendimiz Muhammed'e ve âline öyle bir salât et ki, onunla bizi bütün korkulardan ve âfetlerden kurtarasın, bütün ihtiyaçlarımızı karşılayasın, bizi bütün kötülüklerden arındırasın, katında derecelerimizi yükseltesin, hayatta ve ölümden sonra hayırların en son noktasına ulaştırasın. Şüphesiz sen her şeye kadirsin.`, note: `1000 adet hatim usulüne göre okunur. Arapçası kâğıttan. Okunuşu ve anlamı kâğıtta yok; ben yazdım, kontrol ettirin.` },
    { t: `Secde ayetleriyle iltica`, n: `secdede`, ar: `أَعُوذُ بِرِضَاكَ مِنْ سَخَطِكَ وَأَعُوذُ بِمُعَافَاتِكَ مِنْ عُقُوبَتِكَ وَأَعُوذُ بِكَ مِنْكَ`, tr: `E'ûzü bi ridâke min sahatik, ve e'ûzü bi mu'âfâtike min ukûbetik, ve e'ûzü bike mink.`, mean: `Allah'ım! Gazabından rızana sığınırım, cezandan affına sığınırım, senden sana sığınırım.`, note: `Kur'ân-ı Kerîm'deki 14 secde âyeti okunur, hepsi için ayrı ayrı secde yapılır ve secdede bu dua okunur. Çarşamba günü Hatm-i Şerif'ten önce secde namazı. Arapçası kâğıttan. Okunuşu ve anlamı kâğıtta yok; ben yazdım, kontrol ettirin.` },
    { t: `Kaside-i Bürde`, n: `beyitler`, ar: `يَا اللَّهُ يَا كَافِي يَا مُفْتِحُ فَتِّحْ بِالْخَيْرِ بِحَقِّ\nسَرَيْتُ مِنْ حَرَمٍ لَيْلًا إِلَى حَرَمٍ كَمَا سَرَى الْبَدْرُ فِي دَاجٍ مِنَ الظُّلَمِ\n\nوِقَايَةُ اللَّهِ أَغْنَتْ عَنْ مُضَاعَفَةٍ مِنَ الدُّرُوعِ وَعَنْ عَالٍ مِنَ الْأُطُمِ\nهُوَ الْحَبِيبُ الَّذِي تُرْجَى شَفَاعَتُهُ لِكُلِّ هَوْلٍ مِنَ الْأَهْوَالِ مُقْتَحِمِ\nمَوْلَايَ صَلِّ وَسَلِّمْ دَائِمًا أَبَدًا عَلَى حَبِيبِكَ خَيْرِ الْخَلْقِ كُلِّهِمِ\n\nوَلَنْ تَرَى مِنْ وَلِيٍّ غَيْرِ مُنْتَصِرٍ بِهِ وَلَا مِنْ عَدُوٍّ غَيْرِ مُنْقَصِمِ`, tr: `Yâ Allâhü yâ Kâfî yâ Müftih, fettih bil hayri bi hakkı.\nSeretü min haremin leylen ilâ haremin kemâ serel bedru fî dâcin minez zulem.\n\nVikâyetüllâhi ağnet an mudâ'afetin minedürû'i ve an âlin minel utumi.\nHüvel habîbüllezî türcâ şefâ'atühû li külli hevlin minel ehvâli müktehami.\nMevlâye salli ve sellim dâimen ebeden alâ habîbike hayril halkı küllihimi.\n\nVe len terâ min veliyyin gayri müntesırin bihî ve lâ min adüvvin gayri münkasimi.`, mean: `1) Ey Allah, ey yeten, ey açan! Hayırla bir fetih ver, hak ile.\n2) Karanlık gecede dolunayın yürüdüğü gibi, sen bir geceyi bir haremden (Mescid-i Haram) diğer harem'e (Mescid-i Aksa) yürüdün.\n3) Allah'ın koruması, kat kat zırhlardan ve yüksek kalelerden sana yetti.\n4) O, her korkunç tehlikeye dalmış olanlara şefaatine umut bağlanan sevgilidir.\n5) Mevlâm! Her zaman ve ebediyen, yaratılmışların en hayırlısı olan Habîbin üzerine salât ve selâm eyle.\n6) Onunla yardım görmemiş bir dost, onunla kırılıp yenilmemiş bir düşman göremezsin.`, note: `Kâğıtta üç bölüm var. Her birinde önce 1 Fatiha ve 3 İhlâs-ı Şerif okunup hediye edilir, sonra ilk beyit (Yâ Allah yâ Kâfî…) bir defa okunur. Ardından: 1) Vikâyetullâhi… beyitleri 7 defa; 2) Ve len terâ… ile Hüvel habîb ve Mevlâye beyitleri 7 defa; 3) Hüvel habîb ve Mevlâye beyitleri 1001 defa okunur. Arapçası kâğıttan; okunuşu ve anlamı serbest çeviridir, bilen birine kontrol ettirin.` },
    { t: `Sabah namazının kılınışı`, n: `2 rekât sünnet + 2 rekât farz`, tr: `Önce 2 rekât sünnet, sonra 2 rekât farz kılınır.\n\nNiyet edilir ve “Allâhü Ekber” diyerek eller kulak hizasına kaldırılıp bağlanır (iftitah tekbiri).\nSübhâneke okunur, Eûzü-Besmele çekilir.\nFâtiha ve bir sure okunur (farzın 3. ve 4. rekâtlarında yalnız Fâtiha).\nRükûya gidilir: üç defa “Sübhâne rabbiyel azîm”. Doğrulurken “Semiallâhü limen hamideh”, ardından “Rabbenâ lekel hamd”.\nİki secde yapılır: her birinde üç defa “Sübhâne rabbiyel a'lâ”.\nİkinci rekâtın sonunda oturulup Ettehiyyâtü okunur. Son oturuşta Ettehiyyâtü, Allâhümme salli, Allâhümme bârik ve Rabbenâ âtinâ, Rabbenağfirlî okunur.\nSağa ve sola “Esselâmü aleyküm ve rahmetullâh” diyerek selam verilir.`, note: `Genel kılınış özetidir; ayrıntı için dinî bir kaynağa veya hocana bak.` },
    { t: `Öğle namazının kılınışı`, n: `4 sünnet + 4 farz + 2 son sünnet`, tr: `Önce 4 rekât ilk sünnet, sonra 4 rekât farz, sonra 2 rekât son sünnet kılınır.\n\nNiyet edilir ve “Allâhü Ekber” diyerek eller kulak hizasına kaldırılıp bağlanır (iftitah tekbiri).\nSübhâneke okunur, Eûzü-Besmele çekilir.\nFâtiha ve bir sure okunur (farzın 3. ve 4. rekâtlarında yalnız Fâtiha).\nRükûya gidilir: üç defa “Sübhâne rabbiyel azîm”. Doğrulurken “Semiallâhü limen hamideh”, ardından “Rabbenâ lekel hamd”.\nİki secde yapılır: her birinde üç defa “Sübhâne rabbiyel a'lâ”.\nİkinci rekâtın sonunda oturulup Ettehiyyâtü okunur. Son oturuşta Ettehiyyâtü, Allâhümme salli, Allâhümme bârik ve Rabbenâ âtinâ, Rabbenağfirlî okunur.\nSağa ve sola “Esselâmü aleyküm ve rahmetullâh” diyerek selam verilir.`, note: `Genel kılınış özetidir; ayrıntı için dinî bir kaynağa veya hocana bak.` },
    { t: `İkindi namazının kılınışı`, n: `4 sünnet + 4 farz`, tr: `Önce 4 rekât sünnet, sonra 4 rekât farz kılınır.\n\nNiyet edilir ve “Allâhü Ekber” diyerek eller kulak hizasına kaldırılıp bağlanır (iftitah tekbiri).\nSübhâneke okunur, Eûzü-Besmele çekilir.\nFâtiha ve bir sure okunur (farzın 3. ve 4. rekâtlarında yalnız Fâtiha).\nRükûya gidilir: üç defa “Sübhâne rabbiyel azîm”. Doğrulurken “Semiallâhü limen hamideh”, ardından “Rabbenâ lekel hamd”.\nİki secde yapılır: her birinde üç defa “Sübhâne rabbiyel a'lâ”.\nİkinci rekâtın sonunda oturulup Ettehiyyâtü okunur. Son oturuşta Ettehiyyâtü, Allâhümme salli, Allâhümme bârik ve Rabbenâ âtinâ, Rabbenağfirlî okunur.\nSağa ve sola “Esselâmü aleyküm ve rahmetullâh” diyerek selam verilir.`, note: `Genel kılınış özetidir; ayrıntı için dinî bir kaynağa veya hocana bak.` },
    { t: `Akşam namazının kılınışı`, n: `3 farz + 2 sünnet`, tr: `Önce 3 rekât farz, sonra 2 rekât sünnet kılınır. Farzın 2. rekâtında oturulur, 3. rekâtta yalnız Fâtiha okunur.\n\nNiyet edilir ve “Allâhü Ekber” diyerek eller kulak hizasına kaldırılıp bağlanır (iftitah tekbiri).\nSübhâneke okunur, Eûzü-Besmele çekilir.\nFâtiha ve bir sure okunur (farzın 3. ve 4. rekâtlarında yalnız Fâtiha).\nRükûya gidilir: üç defa “Sübhâne rabbiyel azîm”. Doğrulurken “Semiallâhü limen hamideh”, ardından “Rabbenâ lekel hamd”.\nİki secde yapılır: her birinde üç defa “Sübhâne rabbiyel a'lâ”.\nİkinci rekâtın sonunda oturulup Ettehiyyâtü okunur. Son oturuşta Ettehiyyâtü, Allâhümme salli, Allâhümme bârik ve Rabbenâ âtinâ, Rabbenağfirlî okunur.\nSağa ve sola “Esselâmü aleyküm ve rahmetullâh” diyerek selam verilir.`, note: `Genel kılınış özetidir; ayrıntı için dinî bir kaynağa veya hocana bak.` },
    { t: `Yatsı namazının kılınışı`, n: `4 sünnet + 4 farz + 2 sünnet + 3 vitir`, tr: `Önce 4 rekât sünnet, 4 rekât farz, 2 rekât son sünnet, sonra 3 rekât vitir kılınır. Vitirde 2. rekâtta oturulur, 3. rekâtta Fâtiha ve sure okunduktan sonra tekbir alınıp Kunut duaları okunur.\n\nNiyet edilir ve “Allâhü Ekber” diyerek eller kulak hizasına kaldırılıp bağlanır (iftitah tekbiri).\nSübhâneke okunur, Eûzü-Besmele çekilir.\nFâtiha ve bir sure okunur (farzın 3. ve 4. rekâtlarında yalnız Fâtiha).\nRükûya gidilir: üç defa “Sübhâne rabbiyel azîm”. Doğrulurken “Semiallâhü limen hamideh”, ardından “Rabbenâ lekel hamd”.\nİki secde yapılır: her birinde üç defa “Sübhâne rabbiyel a'lâ”.\nİkinci rekâtın sonunda oturulup Ettehiyyâtü okunur. Son oturuşta Ettehiyyâtü, Allâhümme salli, Allâhümme bârik ve Rabbenâ âtinâ, Rabbenağfirlî okunur.\nSağa ve sola “Esselâmü aleyküm ve rahmetullâh” diyerek selam verilir.`, note: `Genel kılınış özetidir; ayrıntı için dinî bir kaynağa veya hocana bak.` },
    { t: `Bazı hatim ve nafile ibadetler`, tr: `Kur'ân-ı Kerîm, Yâsîn-i Şerîf, Ayet-el Kürsî hatimleri, Hatm-i Enbiyâ ve Evrâd-ı Şerîfe.\nHâcet namazı, Teshîh namazı, Teheccüd namazı, Evvâbîn namazı ve Duhâ namazı.` },
    { t: `Ya Vahhab`, n: `×14`, ar: `يَا وَهَّابُ`, tr: `Yâ Vehhâb`, mean: `Karşılıksız çok veren Allah'ım.`, note: `Farz namazlardan sonra okunur.` },
    { t: `Fâtır Suresi'nin 41. ayeti`, n: `×11`, ar: `إِنَّ اللَّهَ يُمْسِكُ السَّمَاوَاتِ وَالْأَرْضَ أَنْ تَزُولَا وَلَئِنْ زَالَتَا إِنْ أَمْسَكَهُمَا مِنْ أَحَدٍ مِنْ بَعْدِهِ إِنَّهُ كَانَ حَلِيمًا غَفُورًا`, tr: `İnnallâhe yumsikus semâvâti vel arda en tezûlâ. Ve lein zâletâ in emsekehumâ min ehadin min ba'dihî. İnnehû kâne halîmen gafûrâ.`, mean: `Şüphesiz Allah, gökleri ve yeri yok olmasınlar diye tutuyor. Andolsun, eğer yok olacak olsalar, onları kendisinden sonra hiç kimse tutamaz. O, halîmdir, çok bağışlayandır. (Fâtır 35/41)`, note: `Her gün 11 defa.` },
    { t: `Vallâhu Gâlibün Alâ Emrihî`, n: `×100`, tr: `99 defa: “Vallâhu gâlibün alâ emrihî.”\n100. okuyuşta: “Vallâhi inneke le gâlibün alâ emrike.”`, ar: `وَاللَّهُ غَالِبٌ عَلَى أَمْرِهِ\nوَاللَّهِ إِنَّكَ لَغَالِبٌ عَلَى أَمْرِكَ`, mean: `1) “Allah emrinde galiptir.” (Yûsuf 12/21)\n2) “Allah'a yemin olsun ki sen, emrinde galipsin.”`, note: `Kâğıtta hatim şöyle: ayet-i kerime her yüzde “Vallâhi inneke le gâlibün alâ emrike” diye söylenerek 1461 adet okunur. Bu adet tamamlandıktan sonra “Vallâhi inneke le gâlibün alâ emrike” 1461 adet okunur.` },
    { t: `Cünnetül Esma`, n: `×19`, ar: `بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ فَرْدٌ حَيٌّ قَيُّومٌ حَكَمٌ عَدْلٌ قُدُّوسٌ عَنَتِ الْوُجُوهُ لِلْحَيِّ الْقَيُّومِ\nبِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ فَرْدٌ حَيٌّ قَيُّومٌ حَكَمٌ عَدْلٌ قُدُّوسٌ نَجِّنَا مِنَ الْقَوْمِ الظَّالِمِينَ`, tr: `1) Bismillâhirrahmânirrahîm. Ferdün hayyün kayyûmün hakemün adlün kuddûsün anetil vücûhü lil hayyil kayyûm.\n2) Bismillâhirrahmânirrahîm. Ferdün hayyün kayyûmün hakemün adlün kuddûsün neccinâ minel kavmiz zâlimîn.`, mean: `1) Bismillâhirrahmânirrahîm. Ferd (tek), Hayy (diri), Kayyûm (her şeyi ayakta tutan), Hakem (hüküm veren), Adl (adaletli), Kuddûs (her noksandan uzak) olan Allah'ın adıyla. Bütün yüzler Hayy ve Kayyûm olan Allah'a boyun eğmiştir. (Tâhâ 20/111)\n2) Aynı isimlerle: ...bizi zalimler topluluğundan kurtar. (Kasas 28/21'deki dualara benzer)`, note: `Kâğıtta iki dua var, her biri Besmele ile 19 defa okunur. Arapçası kâğıttan. Okunuş ve anlam serbest çeviridir, bilen birine kontrol ettirin.` }
  ];
  var DUA_OF = {
    n2: ['Ya Tevvab'], n3: ['Ya Tevvab'],
    n4: ['Li-ilafi (Kureyş Suresi)'], n13: ['Li-ilafi (Kureyş Suresi)'],
    n14: ['Ahzâb duası'],
    n15: ['Niyet ve şükür', 'Bela ve musibetlerden muhafaza duası'], n18: ['Niyet ve şükür', 'Bela ve musibetlerden muhafaza duası'],
    n16: ['Afet duası'], n19: ['Afet duası'],
    n17: ["Mu'min (Gâfir) suresi, ilk 3 ayet", 'Ayet-el Kürsî'], n20: ["Mu'min (Gâfir) suresi, ilk 3 ayet", 'Ayet-el Kürsî'],
    d2: ['İstiğfar'], d3: ['Salavat-ı şerife'], n21: ['Salât-ı Nâriye'],
    n5: ['La ilahe illallah'], n6: ['İhlas Suresi'], n7: ['Sübhaneke duası'], n8: ['Besmele-i şerife'],
    n10: ['Vela havle vela kuvvete'], n27: ["Fâtır Suresi'nin 41. ayeti"], n28: ['Vallâhu Gâlibün Alâ Emrihî'], n11: ['Cünnetül Esma'], n23: ['Ya Vahhab'], n29: ['Salât-ı Münciye'], n30: ['Secde ayetleriyle iltica'],
    hd: ['Günün hadisi'],
    ev1: ['Evden çıkmadan önce yapılacaklar'],
    p1: ['Sabah namazının kılınışı'], p2: ['Öğle namazının kılınışı'], p3: ['İkindi namazının kılınışı'], p4: ['Akşam namazının kılınışı'], p5: ['Yatsı namazının kılınışı']
  };
  function duaTr(key) {
    var ov = (state.texts || {})[key];
    if (ov && ov.tr) return ov.tr;
    for (var i = 0; i < DUALAR.length; i++) { if (DUALAR[i].t === key) return DUALAR[i].tr || ''; }
    return '';
  }
  function bookIcon() {
    var NS = 'http://www.w3.org/2000/svg';
    var s = document.createElementNS(NS, 'svg');
    s.setAttribute('viewBox', '0 0 24 24');
    s.setAttribute('fill', 'none');
    s.setAttribute('stroke', 'currentColor');
    s.setAttribute('stroke-width', '1.8');
    s.setAttribute('stroke-linecap', 'round');
    s.setAttribute('stroke-linejoin', 'round');
    s.setAttribute('aria-hidden', 'true');
    var p1 = document.createElementNS(NS, 'path');
    p1.setAttribute('d', 'M12 6.5C10.5 5.3 8.3 4.7 5 4.7v13c3.3 0 5.5.6 7 1.8 1.5-1.2 3.7-1.8 7-1.8v-13c-3.3 0-5.5.6-7 1.8z');
    var p2 = document.createElementNS(NS, 'path');
    p2.setAttribute('d', 'M12 6.5v13');
    s.appendChild(p1); s.appendChild(p2);
    return s;
  }
  var duaList = $('duaList'), duasEl = $('duas'), duaBtn = $('duaBtn');
  var SPEECH = !!(window.speechSynthesis && window.SpeechSynthesisUtterance);
  var SPK_ICON = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 9v6h4l5 4V5L8 9H4z"/><path d="M16.5 8.5a5 5 0 0 1 0 7"/><path d="M19 6a8.5 8.5 0 0 1 0 12"/></svg>';
  var speakingBtn = null;
  function arVoice() {
    try { return window.speechSynthesis.getVoices().filter(function (v) { return /^ar/i.test(v.lang); })[0] || null; } catch (e) { return null; }
  }
  function stopSpeak() {
    try { if (SPEECH) window.speechSynthesis.cancel(); } catch (e) {}
    if (speakingBtn) { speakingBtn.classList.remove('on'); var sp = speakingBtn.querySelector('span'); if (sp) sp.textContent = speakingBtn.dataset.lbl; speakingBtn = null; }
  }
  function speak(btn, text, lang) {
    var same = speakingBtn === btn;
    stopSpeak();
    if (same) return;
    try {
      var u = new SpeechSynthesisUtterance(String(text).replace(/\n+/g, '. '));
      u.lang = lang; u.rate = 0.85;
      if (lang === 'ar-SA') { var v = arVoice(); if (v) u.voice = v; }
      else { var tv = window.speechSynthesis.getVoices().filter(function (x) { return /^tr/i.test(x.lang); })[0]; if (tv) u.voice = tv; }
      btn.dataset.lbl = btn.querySelector('span').textContent;
      btn.classList.add('on'); btn.querySelector('span').textContent = 'Durdur';
      speakingBtn = btn;
      u.onend = u.onerror = function () { if (speakingBtn === btn) stopSpeak(); };
      window.speechSynthesis.speak(u);
    } catch (e) { stopSpeak(); }
  }
  if (SPEECH) { try { window.speechSynthesis.onvoiceschanged = function () { buildDuasSafe(); }; } catch (e) {} }
  function buildDuasSafe() { if (duasEl.hidden) buildDuas(); }
  var curTitles = null;
  function buildDuas() {
  var wasOpen = {};
  Array.prototype.forEach.call(duaList.children, function (d) { wasOpen[d.dataset.t] = d.open; });
  duaList.textContent = '';
  var hd = hadisOfDay();
  DUALAR.concat([{ t: 'Günün hadisi', lbl: 'Hadis', ar: hd[2], tr: hd[0], note: 'Kaynak: ' + hd[1] }]).forEach(function (raw) {
    var ov = (state.texts || {})[raw.t] || {};
    var d = Object.assign({}, raw);
    if (ov.t) d.t = ov.t;
    if (ov.tr) { d.tr = ov.tr; if (raw.t === 'Cünnetül Esma') d.note = ''; }
    var det = el('details', 'dua');
    det.dataset.t = raw.t;
    var sum = el('summary');
    sum.appendChild(el('span', null, d.t));
    if (d.n) sum.appendChild(el('span', 'n', d.n));
    det.appendChild(sum);
    var body = el('div', 'body');
    function block(label, cls, text) {
      if (!text) return;
      var w = el('div');
      w.appendChild(el('div', 'lbl', label));
      var t = el('div', cls, text);
      if (cls === 'ar') t.setAttribute('lang', 'ar');
      w.appendChild(t);
      body.appendChild(w);
    }
    block('Arapça', 'ar', d.ar);
    block(d.lbl || 'Okunuşu', 'tr', d.tr);
    block('Anlamı', 'mean', d.mean);
    block('Not', 'mean', d.note);
    var ac = el('div', 'acts2');
    if (SPEECH && (d.tr || d.ar)) {
      var sb = el('button', 'spk'); sb.type = 'button';
      sb.innerHTML = SPK_ICON + '<span>Sesle oku</span>';
      sb.addEventListener('click', function () { speak(sb, d.tr || d.ar, d.tr ? 'tr-TR' : 'ar-SA'); });
      ac.appendChild(sb);
      if (d.ar && arVoice()) {
        var ab = el('button', 'spk'); ab.type = 'button';
        ab.innerHTML = SPK_ICON + '<span>Arapça oku</span>';
        ab.addEventListener('click', function () { speak(ab, d.ar, 'ar-SA'); });
        ac.appendChild(ab);
      }
    }
    body.appendChild(ac);
    det.appendChild(body);
    if (curTitles) { det.hidden = curTitles.indexOf(raw.t) === -1; det.open = !det.hidden && wasOpen[raw.t] !== false; }
    else if (wasOpen[raw.t]) det.open = true;
    duaList.appendChild(det);
  });
  }
  buildDuas();
  var dz = 1;
  try { var zs = parseFloat(localStorage.getItem('gunluk-vird-yazi')); if (zs >= 0.8 && zs <= 2.2) dz = zs; } catch (e) {}
  function setZoom(v, keep) {
    dz = Math.max(0.8, Math.min(2.2, v));
    duasEl.style.setProperty('--dz', String(dz));
    if (!keep) { try { localStorage.setItem('gunluk-vird-yazi', String(dz)); } catch (e) {} }
  }
  setZoom(dz, true);
  $('zMinus').addEventListener('click', function () { setZoom(dz - 0.15); });
  $('zPlus').addEventListener('click', function () { setZoom(dz + 0.15); });
  (function () {
    var d0 = 0, z0 = 1;
    function dist(t) { var dx = t[0].clientX - t[1].clientX, dy = t[0].clientY - t[1].clientY; return Math.sqrt(dx * dx + dy * dy); }
    duasEl.addEventListener('touchstart', function (e) { if (e.touches.length === 2) { d0 = dist(e.touches); z0 = dz; } }, { passive: true });
    duasEl.addEventListener('touchmove', function (e) {
      if (e.touches.length === 2 && d0) { e.preventDefault(); setZoom(z0 * dist(e.touches) / d0, true); }
    }, { passive: false });
    duasEl.addEventListener('touchend', function (e) {
      if (d0 && e.touches.length < 2) { d0 = 0; try { localStorage.setItem('gunluk-vird-yazi', String(dz)); } catch (e2) {} }
    });
    document.addEventListener('touchmove', function (e) { if (!duasEl.hidden && e.touches.length > 1) e.preventDefault(); }, { passive: false });
    document.addEventListener('gesturestart', function (e) { if (!duasEl.hidden) e.preventDefault(); });
    document.addEventListener('gesturechange', function (e) { if (!duasEl.hidden) e.preventDefault(); });
  })();
  var activeItem = null;
  var lockStep = 0;
  function syncLock() {
    document.querySelectorAll('.tasbih [data-lock]').forEach(function (b) {
      var on = parseInt(b.getAttribute('data-lock'), 10) === lockStep;
      b.setAttribute('aria-checked', on ? 'true' : 'false');
      b.querySelector('span').textContent = on ? 'On' : 'Off';
    });
    var h = document.querySelector('#duaCtr .hint');
    if (h) h.textContent = lockStep > 1 ? 'Dokununca +' + lockStep : (lockStep === 1 ? 'Dokununca +1' : 'Ekranın herhangi bir yerine dokun');
  }
  document.querySelectorAll('.tasbih [data-lock]').forEach(function (b) {
    b.addEventListener('click', function () {
      var k = parseInt(b.getAttribute('data-lock'), 10);
      lockStep = (lockStep === k) ? 0 : k;
      syncLock();
    });
  });
  function dockItem() {
    var it = activeItem;
    return (it && it.target != null && !it.unit && !duasEl.hidden && !doneSet().has(it.id)) ? it : null;
  }
  function refreshSide() {
    $('sideCtr').hidden = true;
    duasEl.classList.remove('withctr');
    if (typeof tEl !== 'undefined' && tEl) tShow();
    var dk2 = document.querySelector('.dock');
    if (dk2 && !duasEl.hidden) duasEl.style.setProperty('--dockh', dk2.offsetHeight + 'px');
  }
  duasEl.addEventListener('click', function (e) {
    var di = dockItem();
    if (!di) return;
    if (e.target.closest && e.target.closest('button, a, select, input, textarea, .duas-head')) return;
    e.preventDefault();
    addProg(di, lockStep || 1);
    var dc = $('duaCtr'); dc.classList.add('pulse'); setTimeout(function () { dc.classList.remove('pulse'); }, 90);
  });
  function addProg(it, k) {
    if (busy[it.id]) return;
    var p = state.prog[progKey(it)] = state.prog[progKey(it)] || {};
    var n = (p[it.id] || 0) + k;
    if (n >= it.target) {
      if (CUMUL[it.id]) { p[it.id] = it.target; save(); } else { delete p[it.id]; }
      toggle(it.id, null);
      setDuas(false); activeItem = null;
    } else { p[it.id] = n; save(); countdownBeep(it.target - n); }
    refreshSide();
  }
  function setFilter(titles, item) {
    activeItem = item || null;
    curTitles = titles || null;
    var all = !titles;
    Array.prototype.forEach.call(duaList.children, function (det) {
      var show = all || titles.indexOf(det.dataset.t) !== -1;
      det.hidden = !show;
      det.open = !all && show;
    });
    $('duasTitle').textContent = all ? 'Dualar' : 'Dua';
    $('duasAll').hidden = all;
  }
  function setDuas(open) {
    duasEl.hidden = !open;
    if (!open) stopSpeak();
    duaBtn.setAttribute('aria-expanded', String(open));
    $('icoBook').hidden = open;
    $('icoX').hidden = !open;
    $('duaLbl').textContent = open ? 'Kapat' : 'Dualar';
    if (open) {
      duasEl.scrollTop = 0;
      var dkEl = document.querySelector('.dock');
      duasEl.style.setProperty('--dockh', (dkEl ? dkEl.offsetHeight : 150) + 'px');
    }
    refreshSide();
  }
  $('allDuas').addEventListener('click', function () { setFilter(null); setDuas(true); });
  duaBtn.addEventListener('click', function () { if (duasEl.hidden) setFilter(null); setDuas(duasEl.hidden); });
  $('duasAll').addEventListener('click', function () { setFilter(null); duasEl.scrollTop = 0; });
  $('duasClose').addEventListener('click', function () { setDuas(false); });
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') setDuas(false); });

  /* ---- sayaç: sadece bu cihazda tutulur, elle sıfırlanır ---- */
  var TL = 'gunluk-vird-sayac';
  var tcount = 0;
  try { var tv = parseInt(localStorage.getItem(TL), 10); if (isFinite(tv) && tv > 0) tcount = tv; } catch (e) {}
  var tEl = $('tasbihCount'), resetBtn = $('resetBtn'), resetTimer = null;
  function tShow() {
    var di = dockItem();
    if (di) tEl.textContent = fmt((state.prog[progKey(di)] || {})[di.id] || 0) + '/' + fmt(di.target);
    else tEl.textContent = tcount.toLocaleString('tr-TR');
    tEl.classList.toggle('small', !!di);
    var dk = document.querySelector('.dock'); if (dk) dk.classList.toggle('compact', !!di);
    var dc = $('duaCtr');
    dc.hidden = !di;
    var alt = $('duaAlt');
    if (alt) {
      alt.textContent = '';
      var ts2 = di ? targetSwitch(di) : null;
      if (ts2) { while (ts2.firstChild) alt.appendChild(ts2.firstChild); alt.hidden = false; } else alt.hidden = true;
    }
    if (di) { $('duaCur').textContent = fmt((state.prog[progKey(di)] || {})[di.id] || 0); $('duaOf').textContent = ' / ' + fmt(di.target); }
  }
  function tSave() { try { localStorage.setItem(TL, String(tcount)); } catch (e) {} }
  function resetIdle() { clearTimeout(resetTimer); resetBtn.classList.remove('confirm'); resetBtn.textContent = 'Sıfırla'; }
  document.querySelectorAll('.tasbih [data-step]').forEach(function (b) {
    b.addEventListener('click', function () {
      var k = parseInt(b.getAttribute('data-step'), 10), di = dockItem();
      if (di) { addProg(di, k); resetIdle(); return; }
      tcount += k;
      tShow(); tSave(); resetIdle();
    });
  });
  resetBtn.addEventListener('click', function () {
    if (resetBtn.classList.contains('confirm')) {
      var di = dockItem();
      if (di) { var pp = state.prog[progKey(di)]; if (pp) { delete pp[di.id]; save(); } }
      else { tcount = 0; tSave(); }
      tShow(); resetIdle();
    }
    else { resetBtn.classList.add('confirm'); resetBtn.textContent = 'Emin misin?'; resetTimer = setTimeout(resetIdle, 3000); }
  });
  tShow();

  var citySel = $('citySel'), custForm = $('custForm');
  Object.keys(CITIES).forEach(function (n) { var o = el('option', null, n); o.value = n; citySel.appendChild(o); });
  var oc = el('option', null, CUSTOM); oc.value = CUSTOM; citySel.appendChild(oc);
  citySel.value = city;
  function applyCity() {
    try { localStorage.setItem(CITY_KEY, city); } catch (e) {}
    today = keyOf(zikirDate());
    updateHeader();
    render();
  }
  function showCust() {
    custForm.hidden = true;
    if (custom) { $('custLat').value = String(custom.lat); $('custLon').value = String(custom.lon); }
  }
  showCust();
  try {
    if (navigator.geolocation) {
      navigator.geolocation.getCurrentPosition(function (pos) {
        var la = pos.coords.latitude, lo = pos.coords.longitude;
        if (!isFinite(la) || !isFinite(lo)) return;
        if (custom && Math.abs(custom.lat - la) < 0.05 && Math.abs(custom.lon - lo) < 0.05) return;
        custom = { lat: la, lon: lo };
        try { localStorage.setItem(CUSTOM_KEY, JSON.stringify(custom)); } catch (e2) {}
        city = CUSTOM; citySel.value = CUSTOM;
        applyCity();
      }, function () {}, { timeout: 8000, maximumAge: 6 * 3600000 });
    }
  } catch (e) {}
  citySel.addEventListener('change', function () {
    showCust();
    if (citySel.value === CUSTOM && !custom) return;
    city = citySel.value;
    applyCity();
  });
  custForm.addEventListener('submit', function (e) {
    e.preventDefault();
    var la = parseFloat($('custLat').value.replace(',', '.')), lo = parseFloat($('custLon').value.replace(',', '.'));
    if (!isFinite(la) || !isFinite(lo) || Math.abs(la) > 66 || Math.abs(lo) > 180) { return; }
    custom = { lat: la, lon: lo };
    try { localStorage.setItem(CUSTOM_KEY, JSON.stringify(custom)); } catch (e2) {}
    city = CUSTOM;
    applyCity();
  });
  updateHeader();
  render();

  /* ---- Kaydet: programı ve yapılanları tek bir HTML dosyası olarak indir ---- */
  function buildFile() {
    var doc = new DOMParser().parseFromString(SRC0, 'text/html');
    Array.prototype.slice.call(doc.querySelectorAll('script[src]')).forEach(function (n) {
      if (!/^https:\/\/(cdnjs\.cloudflare\.com|cdn\.jsdelivr\.net)\//.test(n.src)) n.parentNode.removeChild(n);
    });
    Array.prototype.slice.call(doc.querySelectorAll('script:not([src])')).forEach(function (n) {
      if (n.textContent.indexOf('__GV_STATE__=') === 0) n.parentNode.removeChild(n);
    });
    var inl = doc.querySelectorAll('script:not([src])');
    var main = inl[inl.length - 1];
    var st = doc.createElement('script');
    st.textContent = 'window.__GV_STATE__=' + JSON.stringify(state).replace(/</g, '\\u003c') + ';';
    main.parentNode.insertBefore(st, main);
    return '<!doctype html>\n' + doc.documentElement.outerHTML;
  }
  var saveBtn = $('saveBtn'), saveT = null;
  function saveMsg(t) { saveBtn.textContent = t; clearTimeout(saveT); saveT = setTimeout(function () { saveBtn.textContent = 'Kaydet'; }, 2500); }
  saveBtn.addEventListener('click', async function () {
    var html;
    try { html = buildFile(); } catch (e) { saveMsg('Hata'); return; }
    var name = 'GunlukVird.html';
    try {
      var dl = (window.claude && window.claude.use) ? await window.claude.use('downloads') : null;
      if (dl) { await dl.save({ filename: name, data: html }); saveMsg('Kaydedildi'); return; }
    } catch (e) { saveMsg('Kaydedilmedi'); return; }
    try {
      var a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([html], { type: 'text/html' }));
      a.download = name; document.body.appendChild(a); a.click(); a.remove();
      saveMsg('Kaydedildi');
    } catch (e) { saveMsg('Kaydedilmedi'); }
  });

  /* ---- connect the private store ---- */
  (async function connect() {
    try {
      if (!window.claude || !window.claude.use) return;
      var db = await window.claude.use('db');
      var user = await window.claude.use('user');
      var uid = user ? await user.id() : null;
      if (!db || !uid) { setStatus('Liste bu cihazda tutuluyor.'); return; }
      docRef = db.doc('data/users/' + uid + '/state');
      var timer = setTimeout(function () { setStatus('Bulut yanıt vermedi, bu cihazdaki kayıt gösteriliyor.'); }, 10000);
      docRef.onSnapshot(function (snap) {
        if (!snap.metadata.fromCache) { clearTimeout(timer); if ($('status').textContent.indexOf('yanıt vermedi') !== -1) setStatus(''); }
        if (writing || pending) return;
        if (snap.exists) {
          var s = sanitize(snap.data());
          if (s) {
            var m = migrate(s);
            state = m; mirror(); buildDuas(); render();
            if (m !== s) flush();
          }
        } else if (!snap.metadata.fromCache) {
          flush();
        }
      }, function () { clearTimeout(timer); setStatus('Bulut kaydına ulaşılamadı, liste bu cihazda tutuluyor.'); });
    } catch (e) { setStatus('Liste bu cihazda tutuluyor.'); }
  })();
})();
</script>


</body></html>
