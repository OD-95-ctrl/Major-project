/* Same palette and layout, grouped to reduce line count. */
:root { --ink:#26352f; --muted:#718078; --green:#315b48; --green-dark:#254735; --cream:#fbf8f1; --paper:#fff; --line:#e8e8df; --gold:#d99a36; --soft-green:#edf3ed; --shadow:0 14px 36px rgba(36,54,44,.07); }
* { box-sizing:border-box; } button,input,select { font:inherit; } body { margin:0; background:var(--cream); color:var(--ink); font:16px/1.5 Arial,Helvetica,sans-serif; }
.site-header { border-bottom:1px solid rgba(49,91,72,.09); background:#ffffffc7; } .header-inner,.page-shell,.site-footer { width:min(1120px,calc(100% - 48px)); margin-inline:auto; }
.header-inner { min-height:76px; display:flex; align-items:center; justify-content:space-between; gap:20px; }
.brand { display:inline-flex; align-items:center; gap:10px; color:var(--green-dark); font-weight:700; letter-spacing:-.03em; text-decoration:none; }
.brand-mark { width:34px; height:34px; display:grid; place-items:center; border-radius:11px; background:var(--green); color:#fff; font:21px Georgia,'Times New Roman',serif; }
.header-note,.intro-copy,.interaction-hint,.site-footer { color:var(--muted); } .header-note { margin:0; font-size:.9rem; } .page-shell { padding-block:54px 76px; }
.intro { margin-bottom:32px; } .eyebrow { margin:0 0 8px; color:var(--green); font-size:.7rem; font-weight:700; letter-spacing:.16em; } h1,h2,p { margin-top:0; } h1,h2 { font-family:Georgia,'Times New Roman',serif; letter-spacing:-.035em; }
h1 { max-width:640px; margin-bottom:10px; font-size:clamp(2.25rem,5vw,3.55rem); line-height:1.08; }
.intro-copy { margin-bottom:0; font-size:1.02rem; }
.summary-panel { margin-bottom:56px; padding:28px 32px; border:1px solid rgba(49,91,72,.08); border-radius:20px; background:var(--paper); box-shadow:var(--shadow); }
.summary-heading,.section-heading { display:flex; align-items:flex-end; justify-content:space-between; gap:20px; } .summary-heading h2,.section-heading h2 { margin-bottom:0; font-size:1.65rem; }
.summary-icon { color:var(--gold); font-size:1.6rem; } .summary-items { display:flex; margin-top:24px; padding-top:20px; border-top:1px solid var(--line); } .summary-item { flex:1; display:flex; flex-direction:column; gap:3px; padding-inline:24px; border-left:1px solid var(--line); }
.summary-item:first-child { padding-left:0; border-left:0; } .summary-label { color:var(--muted); font-size:.82rem; } .summary-item strong { color:var(--green-dark); font-size:1.45rem; } .section-heading { margin-bottom:20px; }
.interaction-hint { margin-bottom:4px; font-size:.82rem; text-align:right; } .toolbar { display:flex; align-items:center; gap:12px; margin-bottom:24px; } .search-label,.sort-label { position:absolute; width:1px; height:1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap; }
.search-control { flex:1; display:flex; align-items:center; gap:10px; min-width:220px; padding:0 14px; border:1px solid var(--line); border-radius:11px; background:var(--paper); color:var(--muted); transition:border-color .16s,box-shadow .16s; }
.search-control:focus-within,.toolbar select:focus-visible { border-color:var(--green); box-shadow:0 0 0 3px rgba(49,91,72,.12); outline:0; }
.search-control>span { font-size:1.4rem; line-height:1; } .search-control input { width:100%; min-height:46px; border:0; outline:0; background:transparent; color:var(--ink); } .search-control input::placeholder { color:#9ba49e; }
.toolbar select { min-height:48px; padding:0 38px 0 14px; border:1px solid var(--line); border-radius:11px; background:var(--paper); color:var(--ink); cursor:pointer; }
.status-message { margin:22px 0; color:var(--muted); text-align:center; } .error-message { padding:16px; border:1px solid #f0c7ba; border-radius:12px; background:#fff2ed; color:#8c3e2a; }
.dish-list { display:flex; flex-wrap:wrap; gap:18px; }
.dish-card { position:relative; flex:1 1 calc(33.333% - 12px); display:flex; flex-direction:column; min-width:250px; min-height:222px; padding:22px; overflow:hidden; border:1px solid var(--line); border-radius:16px; background:var(--paper); box-shadow:0 4px 14px rgba(36,54,44,.035); transition:transform .18s,box-shadow .18s,border-color .18s; }
.dish-card:hover { transform:translateY(-4px); border-color:#cad9cc; box-shadow:var(--shadow); } .dish-card:focus-within { outline:3px solid rgba(49,91,72,.18); outline-offset:2px; }
.dish-category { align-self:flex-start; margin:0 0 13px; padding:5px 9px; border-radius:999px; background:var(--soft-green); color:var(--green); font-size:.7rem; font-weight:700; letter-spacing:.04em; }
.dish-name { margin:0 0 11px; font:1.28rem/1.2 Georgia,'Times New Roman',serif; }
.dish-rating-line { display:flex; align-items:baseline; gap:8px; margin-bottom:13px; } .average-rating { color:var(--green-dark); font-size:1.35rem; font-weight:700; } .rating-count-label { color:var(--muted); font-size:.78rem; } .star-controls { display:flex; align-items:center; gap:3px; margin-top:auto; }
.star-button { padding:1px 2px; border:0; background:transparent; color:#d8ddd8; cursor:pointer; font-size:1.45rem; line-height:1.2; transition:color .15s,transform .15s; }
.star-button.is-filled,.star-button:hover { color:var(--gold); } .star-button:hover { transform:scale(1.16); }
.star-button:focus-visible { border-radius:4px; outline:2px solid var(--green); outline-offset:2px; } .star-help { margin:7px 0 0; color:#8b958e; font-size:.69rem; }
.thank-you-toast { position:absolute; inset:0; z-index:1; display:grid; place-items:center; border-radius:inherit; background:rgba(37,71,53,.9); color:#fff; font:1.65rem Georgia,'Times New Roman',serif; pointer-events:none; animation:thankYouPop 1.15s ease both; }
@keyframes thankYouPop { 0% { opacity:0; transform:scale(.94); } 20%,70% { opacity:1; transform:scale(1); } 100% { opacity:0; transform:scale(1.03); } }
.site-footer { padding-block:22px 30px; border-top:1px solid var(--line); font-size:.82rem; text-align:center; } .site-footer p { margin:0; }
@media (max-width:768px) {
  .header-inner,.page-shell,.site-footer { width:min(100% - 36px,640px); }
  .page-shell { padding-top:42px; } .summary-panel { margin-bottom:42px; padding:24px; }
  .dish-card { flex-basis:calc(50% - 9px); min-width:220px; }
  .section-heading { align-items:flex-start; flex-direction:column; gap:8px; } .interaction-hint { margin:0; text-align:left; }
}
@media (max-width:480px) {
  .header-inner,.page-shell,.site-footer { width:calc(100% - 28px); } .header-inner { min-height:64px; }
  .header-note { max-width:130px; font-size:.72rem; text-align:right; } .page-shell { padding-block:34px 52px; }
  .summary-panel { padding:20px 17px; border-radius:16px; } .summary-items { margin-top:18px; padding-top:16px; }
  .summary-item { padding-inline:10px; } .summary-item strong { font-size:1.18rem; } .summary-label { font-size:.69rem; }
  .toolbar { align-items:stretch; flex-direction:column; } .search-control { min-width:0; } .toolbar select { width:100%; }
  .dish-list { gap:12px; } .dish-card { flex-basis:100%; min-width:0; min-height:205px; padding:19px; }
}
@media (prefers-reduced-motion:reduce) {
  *,*::before,*::after { scroll-behavior:auto!important; animation-duration:.01ms!important; transition-duration:.01ms!important; }
}
