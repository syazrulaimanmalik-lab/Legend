<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="dark">
<meta name="theme-color" content="#060b14">
<meta name="description" content="Track and confirm document handovers from registration to receipt.">
<title>E-VERIFICATION | Document Dispatch &amp; Control Portal</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..24,400,0,0&display=swap" rel="stylesheet">
<script>
tailwind.config={theme:{extend:{fontFamily:{sans:['Inter','system-ui','sans-serif'],display:['Plus Jakarta Sans','Inter','sans-serif']},colors:{corp:{950:'#060b14',900:'#0b1220',850:'#111a2e',800:'#18233c'}}}}}
</script>
<style type="text/tailwindcss">
@layer components{
 .card{@apply bg-corp-900 rounded-3xl p-6 sm:p-8 border border-slate-800 shadow-2xl}
 .panel{@apply bg-corp-900 rounded-2xl p-6 border border-slate-800 shadow-lg}
 .sub{@apply bg-corp-950 p-4 rounded-xl border border-slate-800}
 .inp{@apply w-full px-4 py-3 bg-corp-950 border border-slate-700 rounded-xl text-sm font-semibold text-white focus:outline-none focus:ring-2 focus:ring-emerald-500}
 .lbl{@apply block text-xs font-bold text-slate-300 uppercase mb-1.5}
 .btn{@apply px-6 py-3.5 font-extrabold text-xs uppercase tracking-wider rounded-xl shadow-lg transition flex items-center justify-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed}
 .btn-g{@apply btn bg-emerald-500 hover:bg-emerald-400 text-slate-950}
 .btn-a{@apply btn bg-amber-500 hover:bg-amber-400 text-slate-950}
 .btn-s{@apply btn bg-slate-800 hover:bg-slate-700 text-white normal-case tracking-normal shadow-none}
 .modal{@apply fixed inset-0 bg-slate-950/85 backdrop-blur-md z-50 flex items-center justify-center p-4 overflow-y-auto}
 .xbtn{@apply absolute top-5 right-5 w-8 h-8 rounded-lg bg-slate-800 text-slate-400 hover:text-white flex items-center justify-center}
 .pill{@apply px-2.5 py-1 rounded-full text-[10px] font-bold border}
 .th{@apply p-3.5}
 .back{@apply text-xs font-semibold text-slate-400 hover:text-white flex items-center gap-2 bg-corp-900 px-3.5 py-2 rounded-xl border border-slate-800 transition}
 .empty{@apply text-center py-10 bg-corp-950/50 rounded-2xl border border-dashed border-slate-800 text-slate-400 text-xs}
}
</style>
<style>
:root{color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{font-family:Inter,system-ui,sans-serif;background:#060b14;color:#f1f5f9;background-image:radial-gradient(rgba(51,65,85,.25) 1px,transparent 1px);background-size:24px 24px}
h1,h2,h3,h4{font-family:'Plus Jakarta Sans',Inter,sans-serif}
.ms{font-family:'Material Symbols Outlined';font-style:normal;font-weight:400;line-height:1;display:inline-block;font-size:1.15em;vertical-align:-.2em;text-transform:none;white-space:nowrap;font-feature-settings:'liga'}
.grad{background:linear-gradient(90deg,#fff,#6ee7b7 55%,#38bdf8);-webkit-background-clip:text;background-clip:text;color:transparent}
main>section:not(.hidden){animation:rise .4s ease both}
@keyframes rise{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
:focus-visible{outline:2px solid #34d399;outline-offset:2px}
::-webkit-scrollbar{width:6px;height:6px}::-webkit-scrollbar-thumb{background:#243354;border-radius:4px}
@media print{body *{visibility:hidden}#slip,#slip *{visibility:visible}#slip{position:fixed;left:0;top:0;width:100%;background:#fff!important;color:#000!important;padding:24px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body class="min-h-screen flex flex-col selection:bg-emerald-500 selection:text-slate-950">
<noscript><p class="p-8 text-center">Please enable JavaScript to use this portal.</p></noscript>

<header class="bg-corp-900/95 backdrop-blur-md border-b border-slate-800/80 sticky top-0 z-40">
 <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center h-20">
  <button onclick="showLanding()" class="flex items-center gap-3.5 text-left group">
   <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-700 text-white flex items-center justify-center shadow-lg border border-emerald-400/20 group-hover:scale-105 transition"><i class="ms text-xl">verified_user</i></div>
   <div><div class="font-display font-extrabold text-lg tracking-tight text-white">E-VERIFICATION</div><p class="text-[11px] text-slate-400 font-medium">Document Dispatch &amp; Control Portal</p></div>
  </button>
  <div class="flex items-center gap-3">
   <div class="hidden md:flex items-center gap-2 px-3 py-1.5 rounded-lg bg-corp-950 border border-slate-800 text-[11px] text-slate-400"><span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span><span id="clock" class="font-mono"></span></div>
   <button onclick="showLanding()" class="px-4 py-2.5 text-xs font-semibold text-slate-300 hover:text-white rounded-xl hover:bg-slate-800/80 transition flex items-center gap-2"><i class="ms">home</i><span>Home</span></button>
   <div id="admin-nav"></div>
  </div>
 </div>
</header>

<div id="toasts" role="status" aria-live="polite" class="fixed top-24 right-5 z-50 flex flex-col gap-2.5 max-w-sm w-full pointer-events-none"></div>

<main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 w-full flex-grow flex flex-col">

 <!-- LANDING -->
 <section id="view-landing" class="my-auto py-6 space-y-12">
  <div class="text-center max-w-3xl mx-auto space-y-4">
   <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-900 border border-slate-800 text-xs font-medium text-slate-300"><i class="ms text-emerald-400">lock</i><span>Integrated Document Tracking &amp; Dispatch System</span></div>
   <h1 class="grad text-4xl sm:text-6xl font-extrabold tracking-tight leading-[1.08] pb-1">Select Your Access Role</h1>
   <p class="text-sm sm:text-base text-slate-400 max-w-2xl mx-auto">Record departmental document transfers, or confirm receipt of documents routed to you.</p>
  </div>
  <div id="role-cards" class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto"></div>
 </section>

 <!-- REPRESENTATIVE -->
 <section id="view-wakil" class="hidden max-w-3xl mx-auto space-y-6 w-full">
  <div class="flex items-center justify-between"><button onclick="showLanding()" class="back"><i class="ms">arrow_back</i><span>Back to Main Portal</span></button><span class="text-xs font-semibold text-amber-400 bg-amber-500/10 px-3 py-1.5 rounded-lg border border-amber-500/20">Department Representative</span></div>
  <div class="card space-y-6">
   <div class="border-b border-slate-800 pb-5"><h2 class="text-2xl font-extrabold text-white">Document Dispatch by Department Representative</h2><p class="text-xs text-slate-400 mt-1">Enter the Tracking No. (e.g. HR/2026/0001) to inspect the record and submit handover details.</p></div>
   <div id="wk-box"></div>
   <div id="wk-card" class="hidden sub p-6 space-y-6">
    <div class="flex items-center justify-between border-b border-slate-800 pb-4"><div><span class="text-[10px] font-bold uppercase tracking-wider text-slate-500">Document Record Located</span><h3 id="wk-name" class="text-lg font-extrabold text-white"></h3></div><span id="wk-badge"></span></div>
    <div id="wk-stepper"></div>
    <div class="grid sm:grid-cols-3 gap-3 text-xs">
     <div class="bg-corp-900 sub"><span class="text-slate-500 font-semibold block mb-1">Tracking No.</span><b id="wk-idv" class="text-sm text-amber-400 font-mono"></b></div>
     <div class="bg-corp-900 sub"><span class="text-slate-500 font-semibold block mb-1">Report To</span><b id="wk-rep" class="text-sm text-white"></b></div>
     <div class="bg-corp-900 sub"><span class="text-slate-500 font-semibold block mb-1">Registered On</span><b id="wk-meta" class="text-slate-300"></b></div>
     <div class="sm:col-span-3 bg-corp-900 sub flex flex-wrap justify-between gap-2"><span class="text-slate-400 font-semibold">Physical Dispatch Status from Admin:</span><b id="wk-hand"></b></div>
    </div>
    <div id="wk-form" class="space-y-4 pt-3 border-t border-slate-800">
     <div class="grid sm:grid-cols-2 gap-4">
 <div><label class="lbl" for="wk-rid">Representative Employee No. *</label><input id="wk-rid" class="inp uppercase font-mono" autocomplete="off"></div>
 <div><label class="lbl" for="wk-rname">Representative Name *</label><input id="wk-rname" class="inp" autocomplete="off"></div>
</div>
     <div><label class="lbl" for="wk-remarks">Dispatch Remarks (Optional)</label><input id="wk-remarks" class="inp font-normal" autocomplete="off"></div>
     <button onclick="submitWakil()" class="btn-a w-full py-4"><i class="ms">send</i><span>Dispatch to Final Recipient</span></button>
    </div>
    <div id="wk-done" class="hidden bg-slate-900 border border-slate-800 rounded-xl p-4 text-xs text-slate-300 flex items-center gap-3"><i class="ms text-emerald-400">info</i><span id="wk-done-text"></span></div>
   </div>
   <div id="wk-empty" class="empty"></div>
  </div>
 </section>

 <!-- FINAL RECIPIENT -->
 <section id="view-penerima" class="hidden max-w-4xl mx-auto space-y-6 w-full">
  <div class="flex items-center justify-between"><button onclick="showLanding()" class="back"><i class="ms">arrow_back</i><span>Back to Main Portal</span></button><span class="text-xs font-semibold text-emerald-400 bg-emerald-500/10 px-3 py-1.5 rounded-lg border border-emerald-500/20">Final Recipient</span></div>
  <div class="card space-y-6">
   <div class="border-b border-slate-800 pb-5"><h2 class="text-2xl font-extrabold text-white">Document Receipt Confirmation</h2><p class="text-xs text-slate-400 mt-1">Enter your Employee No. to view letters dispatched to you. For each letter, enter the Employee No. shown on the letter to confirm receipt. Confirmed letters are cleared from your list once you close the portal.</p></div>
   <div id="pn-box"></div>
   <div id="pn-list" class="hidden space-y-4">
    <div class="flex justify-between items-center sub"><h3 class="text-xs font-bold uppercase tracking-wider text-slate-300">Incoming Letters</h3><span id="pn-count" class="px-3 py-1 bg-emerald-500/10 text-emerald-400 text-xs font-extrabold rounded-full border border-emerald-500/20"></span></div>
<input id="pn-filter" oninput="filterPenerima()" placeholder="Search by Tracking No." aria-label="Search by Tracking No." class="inp text-xs" autocomplete="off">
    <div id="pn-cards" class="space-y-4"></div>
   </div>
   <div id="pn-empty" class="empty py-12"></div>
  </div>
 </section>

 <!-- ADMIN -->
 <section id="view-admin" class="hidden w-full space-y-6">
  <div class="panel p-5 flex flex-wrap justify-between items-center gap-4">
   <div class="flex items-center gap-3.5"><div class="w-11 h-11 rounded-xl bg-emerald-500/10 border border-emerald-500/20 text-emerald-400 flex items-center justify-center"><i class="ms">admin_panel_settings</i></div>
    <div><div class="flex items-center gap-2"><h2 class="font-extrabold text-lg text-white">Administration Control Center</h2><span class="px-2 py-0.5 text-[10px] font-bold bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 rounded">ACTIVE</span></div><p id="admin-label" class="text-xs text-slate-400"></p></div></div>
   <div class="flex gap-2.5">
    <button onclick="exportCSV()" class="btn-s px-3.5 py-2 text-xs border border-slate-700"><i class="ms text-emerald-400">download</i><span>Export CSV</span></button>
    <button onclick="logout()" class="btn-s px-3.5 py-2 text-xs bg-rose-500/10 hover:bg-rose-500/20 text-rose-400 border border-rose-500/20"><i class="ms">logout</i><span>Sign Out</span></button>
   </div>
  </div>
  <div class="grid lg:grid-cols-12 gap-6 items-start">
   <aside id="admin-nav-list" class="lg:col-span-3 panel p-3 space-y-1.5"></aside>
   <div class="lg:col-span-9 space-y-6">

    <div id="av-overview" class="space-y-6">
     <div id="kpis" class="grid sm:grid-cols-2 xl:grid-cols-4 gap-4"></div>
<div id="stats" class="space-y-6"></div>
     <div class="grid lg:grid-cols-12 gap-6">
      <div class="lg:col-span-5 panel space-y-5"><div><h3 class="text-sm font-extrabold text-white">Workflow Status Distribution</h3><p class="text-xs text-slate-400">Current document status metrics</p></div><div id="bars" class="space-y-4"></div>
       <div class="pt-4 border-t border-slate-800 flex justify-between text-xs"><span class="text-slate-400">Quick Action:</span><button onclick="adminView('records')" class="text-emerald-400 hover:text-emerald-300 font-bold">+ Register New Letter &rarr;</button></div></div>
      <div class="lg:col-span-7 panel space-y-4"><div class="flex justify-between items-center"><div><h3 class="text-sm font-extrabold text-white">Recent System Activity</h3><p class="text-xs text-slate-400">Latest 5 audit transactions</p></div><button onclick="adminView('audit')" class="text-xs font-semibold text-slate-300 hover:text-white underline">View All</button></div><div id="recent-logs" class="space-y-2.5"></div></div>
     </div>
    </div>

    <div id="av-records" class="hidden space-y-6">
     <div class="panel p-6 sm:p-8 space-y-5"><div class="border-b border-slate-800 pb-4"><h3 class="text-base font-extrabold text-white">New Letter Registration</h3><p class="text-xs text-slate-400">Enter the Employee No. first. If the staff already has a record, the other details are filled in automatically. The same Employee No. can be registered any number of times.</p></div>
     <form onsubmit="addRecord(event)" class="grid md:grid-cols-3 gap-4">
 <div><label class="lbl" for="a-id">Employee No. (On Letter) *</label><input id="a-id" class="inp uppercase" required autocomplete="off"></div>
 <div><label class="lbl" for="a-name">Full Name *</label><input id="a-name" class="inp" required autocomplete="off"></div>
 <div><label class="lbl" for="a-rep">Report To *</label><input id="a-rep" class="inp uppercase" required autocomplete="off"></div>
 <div><label class="lbl" for="a-repname">Report To Name</label><input id="a-repname" class="inp" readonly tabindex="-1" placeholder="Auto-filled"></div>
 <div><label class="lbl" for="a-dept">Department / Unit</label><input id="a-dept" class="inp" required autocomplete="off"></div>
 <div><label class="lbl" for="a-cat">Document Category</label><select id="a-cat" class="inp"></select></div>
 <div class="flex items-end md:col-span-3"><button class="btn-g w-full"><i class="ms">save</i><span>Save Record</span></button></div>
</form></div>
     <div class="panel p-6 sm:p-8 space-y-5">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4"><div><h4 class="text-base font-extrabold text-white">Document Records Database</h4><p class="text-xs text-emerald-400">* Click any row to view its tracking timeline</p></div>
       <div class="flex flex-col sm:flex-row gap-2.5"><input id="t-search" oninput="page=1;renderTable()" placeholder="Search records" aria-label="Search records" class="inp text-xs sm:w-56" autocomplete="off"><select id="t-filter" onchange="page=1;renderTable()" class="inp text-xs w-auto" aria-label="Filter by status"></select></div></div>
      <div class="overflow-x-auto rounded-xl border border-slate-800"><table class="w-full text-left text-xs"><thead><tr class="bg-corp-950 text-slate-400 font-bold uppercase tracking-wider border-b border-slate-800"><th class="th">Tracking No.</th><th class="th">Employee No.</th><th class="th">Full Name</th><th class="th">Report To</th><th class="th">Report To Name</th><th class="th">Physical Dispatch</th><th class="th">Status</th><th class="th text-center">Actions</th></tr></thead><tbody id="t-body" class="divide-y divide-slate-800/70 text-slate-300"></tbody></table></div>
      <div id="pager" class="flex flex-wrap items-center justify-between gap-3 text-xs text-slate-400"></div>
     </div>
    </div>

    <div id="av-handoff" class="hidden space-y-6">
<div id="ho-pending" class="panel p-6 sm:p-8 space-y-5">
 <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4"><div><h3 class="text-base font-extrabold text-white">Pending Physical Dispatch</h3><p class="text-xs text-slate-400">Registered letters not yet handed to the Department Representative.</p></div><span id="ho-count" class="pill bg-amber-500/10 text-amber-400 border-amber-500/20"></span></div>
 <input id="ho-filter" oninput="renderHandoffList()" placeholder="Filter by name, Employee No., Tracking No. or Report To" aria-label="Filter pending letters" class="inp text-xs sm:w-80" autocomplete="off">
 <div id="ho-list" class="space-y-2.5 max-h-[420px] overflow-y-auto pr-1"></div>
</div>
<div class="panel p-6 sm:p-8 space-y-6">
     <div class="border-b border-slate-800 pb-4"><h3 class="text-base font-extrabold text-white">Physical Letter Dispatch to Department Representative</h3><p class="text-xs text-slate-400">Confirm physical handover from Admin to the Department Representative.</p></div>
     <div class="max-w-2xl space-y-6"><div id="ho-box"></div>
      <div id="ho-card" class="hidden sub p-6 space-y-6">
       <div class="grid sm:grid-cols-2 gap-4 text-xs">
        <div class="bg-corp-900 sub"><span class="text-slate-500 font-semibold block mb-1 uppercase">Full Name</span><b id="ho-name" class="text-base text-white"></b></div>
        <div class="bg-corp-900 sub"><span class="text-slate-500 font-semibold block mb-1 uppercase">Tracking No.</span><b id="ho-trk" class="text-base text-amber-400 font-mono"></b></div>
<div class="bg-corp-900 sub"><span class="text-slate-500 font-semibold block mb-1 uppercase">Employee No.</span><b id="ho-idv" class="text-base text-emerald-400 font-mono"></b></div>
        <div class="sm:col-span-2 bg-corp-900 sub flex justify-between"><span class="text-slate-400 font-semibold">Physical Handover Status:</span><b id="ho-state"></b></div>
       </div>
       <div class="grid sm:grid-cols-2 gap-4 pt-3 border-t border-slate-800">
 <div><label class="lbl" for="ho-pic-id">Recipient Employee No. *</label><input id="ho-pic-id" class="inp uppercase font-mono" autocomplete="off" placeholder="Person receiving the letter"></div>
 <div><label class="lbl" for="ho-pic-name">Recipient Full Name *</label><input id="ho-pic-name" class="inp" autocomplete="off"></div>
</div>
<button id="ho-btn" onclick="submitHandoff()" class="btn-g w-full py-4" disabled><i class="ms">handshake</i><span>Confirm Physical Dispatch</span></button>
      </div>
      <div id="ho-empty" class="empty"></div></div>
    </div>
    </div>

    <div id="av-audit" class="hidden panel p-6 sm:p-8 space-y-5">
     <div class="flex flex-wrap justify-between items-center gap-4 border-b border-slate-800 pb-4"><div><h3 class="text-base font-extrabold text-white">System Audit Log &amp; Transaction Trail</h3><p class="text-xs text-slate-400">Chronological record of all actions across the portal.</p></div><button onclick="exportCSV()" class="px-4 py-2 bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-400 text-xs font-bold rounded-xl border border-emerald-500/20 transition"><i class="ms mr-1">download</i>Download CSV</button></div>
     <div id="audit-list" class="space-y-2.5 max-h-[520px] overflow-y-auto pr-1"></div>
    </div>

    <div id="av-settings" class="hidden space-y-6">
     <div class="panel p-6 sm:p-8 space-y-6"><div class="border-b border-slate-800 pb-4"><h3 class="text-base font-extrabold text-white">Administrator Account Management</h3><p class="text-xs text-slate-400">Manage administrators permitted to register and dispatch letters.</p></div>
      <form onsubmit="addAdmin(event)" class="grid sm:grid-cols-4 gap-3 sub">
       <div><label class="lbl" for="n-name">Admin Name *</label><input id="n-name" class="inp text-xs" required autocomplete="off"></div>
       <div><label class="lbl" for="n-user">Username *</label><input id="n-user" class="inp text-xs" required autocomplete="off"></div>
       <div><label class="lbl" for="n-pass">Password *</label><input id="n-pass" type="password" class="inp text-xs" required autocomplete="new-password"></div>
       <div class="flex items-end"><button class="btn-g w-full py-2.5 rounded-lg">+ Add Admin</button></div>
      </form>
      <div class="overflow-x-auto rounded-xl border border-slate-800"><table class="w-full text-left text-xs"><thead><tr class="bg-corp-950 text-slate-400 font-bold uppercase border-b border-slate-800"><th class="th">Administrator</th><th class="th">Username</th><th class="th">Access Level</th><th class="th text-center">Action</th></tr></thead><tbody id="admins-body" class="divide-y divide-slate-800/70 text-slate-300"></tbody></table></div>
     </div>
     <div class="panel border-rose-500/20 flex flex-col sm:flex-row sm:items-center justify-between gap-4"><div><h4 class="text-sm font-extrabold text-rose-400">Database Maintenance</h4><p class="text-xs text-slate-400">Clear all letter records and audit logs.</p></div><button onclick="resetAll()" class="px-5 py-2.5 bg-rose-500/10 hover:bg-rose-500/20 text-rose-400 font-bold text-xs rounded-xl border border-rose-500/30 transition whitespace-nowrap"><i class="ms mr-1">delete</i>Reset All Data</button></div>
    </div>

   </div>
  </div>
 </section>
</main>

<!-- MODALS -->
<div id="m-timeline" class="modal hidden"><div class="card max-w-xl w-full relative space-y-6">
 <button onclick="closeM('m-timeline')" class="xbtn" aria-label="Close"><i class="ms">close</i></button>
 <div class="border-b border-slate-800 pb-4 pr-8"><div class="flex flex-wrap items-center gap-2 mb-1.5"><span class="px-2.5 py-0.5 bg-emerald-500/10 text-emerald-400 font-bold text-[10px] rounded uppercase border border-emerald-500/20">Status Timeline</span><span id="tl-id" class="text-xs font-extrabold text-amber-400 font-mono"></span></div><h3 id="tl-name" class="text-xl font-extrabold text-white"></h3><p id="tl-sub" class="text-xs text-slate-400 mt-1"></p></div>
 <div id="tl-steps" class="relative border-l-2 border-slate-800 ml-4 space-y-5 my-2"></div>
 <div class="flex gap-3 pt-2"><button id="tl-print" class="btn-g flex-1 py-3 bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-400 border border-emerald-500/20 shadow-none normal-case tracking-normal"><i class="ms">print</i><span>Print Handover Slip</span></button><button onclick="closeM('m-timeline')" class="btn-s flex-1 py-3">Close</button></div>
</div></div>

<div id="m-slip" class="modal hidden"><div class="card max-w-xl w-full space-y-5">
 <div class="flex justify-between items-center"><span class="text-xs font-bold uppercase tracking-wider text-emerald-400">Document Preview</span><button onclick="closeM('m-slip')" class="w-8 h-8 rounded-lg bg-slate-800 text-slate-400 hover:text-white flex items-center justify-center" aria-label="Close"><i class="ms">close</i></button></div>
 <div id="slip" class="bg-white text-slate-900 p-6 sm:p-8 rounded-2xl border border-slate-300 space-y-5 text-xs"></div>
 <div class="flex gap-3"><button onclick="printSlip()" class="btn-g flex-1"><i class="ms">print</i><span>Print / Save as PDF</span></button><button onclick="closeM('m-slip')" class="btn-s px-6">Close</button></div>
</div></div>

<div id="m-edit" class="modal hidden"><div class="card max-w-md w-full relative space-y-5">
 <button onclick="closeM('m-edit')" class="xbtn" aria-label="Close"><i class="ms">close</i></button>
 <h3 class="text-lg font-extrabold text-white">Update Record Details</h3>
 <form onsubmit="saveEdit(event)" class="space-y-4">
  <div><label class="lbl" for="e-id">Employee No.</label><input id="e-id" disabled class="inp text-slate-500 font-mono"></div>
  <div><label class="lbl" for="e-name">Full Name *</label><input id="e-name" class="inp" required autocomplete="off"></div>
  <div><label class="lbl" for="e-rep">Report To *</label><input id="e-rep" class="inp uppercase font-mono" required autocomplete="off"></div>
  <div class="grid grid-cols-2 gap-3"><div><label class="lbl" for="e-dept">Department</label><input id="e-dept" class="inp text-xs" required autocomplete="off"></div><div><label class="lbl" for="e-cat">Category</label><select id="e-cat" class="inp text-xs"></select></div></div>
  <button class="btn-g w-full">Save Changes</button>
 </form>
</div></div>

<div id="m-confirm" class="modal hidden"><div class="card max-w-sm w-full text-center space-y-5">
 <div id="c-icon" class="w-14 h-14 rounded-2xl flex items-center justify-center mx-auto text-2xl border"></div>
 <div class="space-y-1.5"><h3 id="c-title" class="text-lg font-extrabold text-white"></h3><p id="c-msg" class="text-xs text-slate-400 leading-relaxed"></p></div>
 <div class="flex gap-3 pt-2"><button onclick="closeM('m-confirm')" class="btn-s flex-1 py-3">Cancel</button><button id="c-ok" class="btn flex-1 py-3 normal-case tracking-normal"></button></div>
</div></div>

<div id="m-login" class="modal hidden"><div class="card max-w-md w-full relative space-y-6">
 <button onclick="closeM('m-login')" class="xbtn" aria-label="Close"><i class="ms">close</i></button>
 <div class="text-center space-y-2"><div class="w-14 h-14 bg-emerald-500/10 text-emerald-400 rounded-2xl flex items-center justify-center mx-auto text-2xl border border-emerald-500/20"><i class="ms">admin_panel_settings</i></div><h3 class="text-xl font-extrabold text-white">Admin Portal Sign In</h3><p class="text-xs text-slate-400">Enter authorized administrator credentials.</p></div>
 <form onsubmit="login(event)" class="space-y-4">
  <div><label class="lbl" for="l-user">Username</label><input id="l-user" class="inp py-3.5" required autocomplete="off"></div>
  <div><label class="lbl" for="l-pass">Password</label><div class="relative"><input id="l-pass" type="password" class="inp py-3.5 pr-12" required autocomplete="off"><button type="button" onclick="togglePw()" class="absolute right-3 top-3 text-slate-400 hover:text-white" aria-label="Show or hide password"><i class="ms" id="pw-eye">visibility</i></button></div></div>
  <button class="btn-g w-full py-4">Sign In</button>
 </form>
</div></div>

<footer class="bg-corp-900/80 border-t border-slate-800/80 py-5 mt-12"><div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row justify-between items-center gap-2 text-[11px] text-slate-500 font-medium"><span>&copy; 2026 E-VERIFICATION. All Rights Reserved.</span><span>Document Control &amp; Audit Compliance</span></div></footer>

<script>
/* ============ CONFIG ============ */
const SESSION_KEY='everification_session_v2', SEEN_KEY='everification_recipient_seen_v1';
const DEPARTMENTS=[], CATEGORIES=['Official Department Letter','Internal Memorandum','Confidential / HR Document','Confirmation / Compensation Letter','Notice & Circular'];
const ST={WAKIL:'Awaiting Representative',PENERIMA:'Awaiting Final Recipient',DONE:'Received'};
const PAGE_SIZE=10;
/* Tampal URL Web App dari Google Apps Script (Deploy > Web app) */
const API_URL='https://script.google.com/macros/s/AKfycbyFhD3Tda-7EW79Nd_ZBgMtHHbWwzOzEsOKlG390JmVeRU1gfk_k8UA7uM2dQXyZY6n/exec';

/* ============ HELPERS ============ */
const $=id=>document.getElementById(id), show=el=>(typeof el==='string'?$(el):el).classList.remove('hidden'), hide=el=>(typeof el==='string'?$(el):el).classList.add('hidden');
const set=(id,v)=>$(id).innerText=v, now=()=>new Date().toLocaleString('en-GB');
const esc=t=>t==null?'':String(t).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#39;');
/* Multi-letter support: A123 (1st), A123~2 (2nd), A123~3 (3rd) ... shown as "A123 #2" */
const baseOf=s=>String(s||'').split('~')[0], seqOf=r=>+String(r.staffId).split('~')[1]||1, label=r=>baseOf(r.staffId), keysFor=id=>[id,...Array.from({length:14},(_,i)=>`${id}~${i+2}`)];
const lettersOf=id=>records.filter(x=>baseOf(x.staffId)===id).sort((a,b)=>seqOf(a)-seqOf(b));
const mem={};
const ssGet=k=>{try{return sessionStorage.getItem(k)}catch(e){return mem[k]??null}};
const ssSet=(k,v)=>{try{sessionStorage.setItem(k,v)}catch(e){mem[k]=v}};
const ssDel=k=>{try{sessionStorage.removeItem(k)}catch(e){delete mem[k]}};
const parse=(s,f)=>{try{return s?JSON.parse(s):f}catch(e){return f}};
const seenIds=()=>new Set(parse(ssGet(SEEN_KEY),[]));
function toast(msg,type='success'){
 const ok=type==='success',t=document.createElement('div');
 t.className=`bg-corp-900 text-white ${ok?'border-emerald-500/50':'border-rose-500/50'} pointer-events-auto px-4 py-3.5 rounded-2xl shadow-2xl text-xs font-semibold flex items-center gap-3 border transition-all duration-300`;
 t.innerHTML=`<div class="w-7 h-7 rounded-lg flex items-center justify-center shrink-0 ${ok?'bg-emerald-500/20 text-emerald-400':'bg-rose-500/20 text-rose-400'}"><i class="ms">${ok?'check':'priority_high'}</i></div><span>${esc(msg)}</span>`;
 $('toasts').appendChild(t);setTimeout(()=>{t.classList.add('opacity-0');setTimeout(()=>t.remove(),300)},3500);
}
const openM=id=>show(id), closeM=id=>hide(id);
function confirmBox(title,msg,onOk,tone='danger',btn='Yes, Proceed'){
 const g=tone==='success';
 $('c-icon').className=`w-14 h-14 rounded-2xl flex items-center justify-center mx-auto text-2xl border ${g?'bg-emerald-500/10 border-emerald-500/20 text-emerald-400':'bg-rose-500/10 border-rose-500/20 text-rose-400'}`;
 $('c-icon').innerHTML=`<i class="ms">${g?'inventory_2':'warning'}</i>`;
 set('c-title',title);set('c-msg',msg);
 const b=$('c-ok');b.innerText=btn;b.className=`btn flex-1 py-3 normal-case tracking-normal ${g?'bg-emerald-500 hover:bg-emerald-400 text-slate-950':'bg-rose-500 hover:bg-rose-400 text-white'}`;
 b.onclick=()=>{closeM('m-confirm');onOk()};openM('m-confirm');
}
const lookupBox=(id,label,fn,color,icon,btn)=>`<div class="sub p-5 space-y-2"><label class="lbl" for="${id}">${label}</label><div class="flex flex-col sm:flex-row gap-2.5"><input id="${id}" autocomplete="off" class="inp py-3.5 uppercase tracking-wider font-bold focus:ring-${color}-500"><button onclick="${fn}()" class="${color==='amber'?'btn-a':'btn-g'}"><i class="ms">${icon}</i><span>${btn}</span></button></div></div>`;
const statusClass=s=>s===ST.PENERIMA?'bg-sky-500/10 text-sky-400 border-sky-500/20':s===ST.DONE?'bg-emerald-500/10 text-emerald-400 border-emerald-500/20':'bg-amber-500/10 text-amber-400 border-amber-500/20';

/* ============ DATA LAYER (Google Sheets via Apps Script) ============ */
let wseq=0;
let records=[],auditLogs=[],adminList=[],session=null,page=1,curWakil=null,curHandoff=null,editId=null,pending=Promise.resolve(),snap=new Map();
const dbErr=e=>{console.error(e);toast('Database error: '+(e.message||e),'error')};
async function api(action,data={}){
 const res=await fetch(API_URL,{method:'POST',headers:{'Content-Type':'text/plain;charset=utf-8'},body:JSON.stringify({action,...data})});
 const j=await res.json();if(j&&j.error)throw new Error(j.error);return j;
}
const creds=()=>session?{user:session.username,pass:session.ic}:{};
const fromRow=r=>({staffId:String(r.staff_id??'').trim().toUpperCase(),name:r.name,reportUnder:String(r.report_under??'').trim().toUpperCase(),reportUnderName:String(r.report_under_name??'').trim().toUpperCase(),department:r.department,category:r.category,status:r.status,timeAdmin:r.time_admin,createdBy:r.created_by,handedOver:r.handed_over===true||String(r.handed_over).toUpperCase()==='TRUE',timeHandover:r.time_handover,wakilName:r.wakil_name,wakilStaffId:r.wakil_staff_id,wakilRemarks:r.wakil_remarks,timeWakil:r.time_wakil,timePenerima:r.time_penerima,handedBy:r.handed_by,trackingNo:String(r.tracking_no??'').trim(),handedToName:r.handed_to_name,handedToId:r.handed_to_id});
const toRow=r=>({staff_id:r.staffId,name:r.name,report_under:r.reportUnder,report_under_name:r.reportUnderName??null,department:r.department??null,category:r.category??null,status:r.status,time_admin:r.timeAdmin??null,created_by:r.createdBy??null,handed_over:!!r.handedOver,time_handover:r.timeHandover??null,wakil_name:r.wakilName??null,wakil_staff_id:r.wakilStaffId??null,wakil_remarks:r.wakilRemarks??null,time_wakil:r.timeWakil??null,time_penerima:r.timePenerima??null,handed_by:r.handedBy??null,tracking_no:r.trackingNo??null,handed_to_name:r.handedToName??null,handed_to_id:r.handedToId??null});
async function loadRecords(q){
 await pending;
 const v=wseq;
 try{
  let rows;
  if(q){
   rows=await api('lettersPublic',{id:q});
  }else rows=session?await api('lettersAdmin',creds()):[];
  if(!Array.isArray(rows))throw new Error('Unexpected server response. Check login or deployment.');
  if(!q&&v!==wseq)return;
  records=[...new Map(rows.map(fromRow).map(r=>[r.staffId,r])).values()];
  snap=new Map(records.map(r=>[r.staffId,JSON.stringify(toRow(r))]));
  if(session)refreshAdmin();
 }catch(e){dbErr(e)}
}
function saveRecords(){
 wseq++;
 if(session)refreshAdmin();
 pending=pending.then(async()=>{
  const cur=new Map(records.map(r=>[r.staffId,toRow(r)]));
  const up=[...cur].filter(([id,row])=>snap.get(id)!==JSON.stringify(row)).map(([,row])=>row);
  const del=[...snap.keys()].filter(id=>!cur.has(id));
  try{
   if(up.length)await api('save',{...creds(),rows:up});
   if(del.length)await api('del',{...creds(),ids:del});
   cur.forEach((row,id)=>snap.set(id,JSON.stringify(row)));del.forEach(id=>snap.delete(id));
  }catch(e){dbErr(e)}
 });
 return pending;
}
async function loadAudit(){
 if(!session)return;
 try{const rows=await api('auditList',creds());auditLogs=rows.map(r=>({id:r.id,timestamp:r.ts,actionType:r.action_type,staffId:r.staff_id,actor:r.actor,details:r.details}));renderAudit()}catch(e){dbErr(e)}
}
function logAudit(actionType,staffId,actor,details){
 const ts=now();auditLogs.unshift({id:Date.now(),timestamp:ts,actionType,staffId,actor,details});if(session)renderAudit();
 api('auditAdd',{entry:{ts,action_type:actionType,staff_id:staffId,actor,details}}).catch(dbErr);
}
const actor=()=>session?`${session.name} (${session.username})`:'Admin';

/* ============ NAVIGATION & AUTH ============ */
const VIEWS=['landing','admin','wakil','penerima'];
function showLanding(){VIEWS.forEach(v=>hide('view-'+v));show('view-landing')}
function switchRole(role){
 VIEWS.forEach(v=>hide('view-'+v));
 if(role==='wakil'){show('view-wakil');resetWakil()}
 else if(role==='penerima'){show('view-penerima');resetPenerima()}
 else if(session){show('view-admin');adminView('overview')}
 else{showLanding();openLogin()}
}
function openLogin(){$('l-user').value='';$('l-pass').value='';openM('m-login');setTimeout(()=>$('l-user').focus(),100)}
function togglePw(){const i=$('l-pass'),s=i.type==='password';i.type=s?'text':'password';set('pw-eye',s?'visibility_off':'visibility')}
async function login(e){
 e.preventDefault();const u=$('l-user').value.trim(),ic=$('l-pass').value.trim();
 try{
  const r=await api('login',{user:u,pass:ic});
  if(!r||!r.username)return toast('Invalid username or password.','error');
  session={username:r.username,name:r.name,isPrimary:r.is_primary,ic};ssSet(SESSION_KEY,JSON.stringify(session));
  closeM('m-login');renderNav();logAudit('ADMIN SIGN IN','-',actor(),'Administrator signed into Admin Portal.');toast(`Welcome, ${session.name}`);switchRole('admin');
 }catch(err){dbErr(err)}
}
function logout(){
 if(session)logAudit('ADMIN SIGN OUT','-',actor(),'Administrator session ended.');
 ssDel(SESSION_KEY);session=null;renderNav();toast('You have signed out.');showLanding();
}
function renderNav(){
 $('admin-nav').innerHTML=session
  ?`<button onclick="switchRole('admin')" class="btn-g px-4 py-2.5 normal-case tracking-normal"><i class="ms">dashboard</i><span>Admin Dashboard</span></button>`
  :`<button onclick="switchRole('admin')" class="btn-s px-4 py-2.5 border border-slate-700"><i class="ms text-emerald-400">admin_panel_settings</i><span>Admin Portal</span></button>`;
 if(session)set('admin-label',`Signed in as: ${session.name} (${session.username})`);
}

/* ============ ADMIN DASHBOARD ============ */
const NAV=[['overview','pie_chart','Overview & Analytics'],['records','create_new_folder','Records & Registration','total'],['handoff','handshake','Physical Dispatch to Rep','unhanded'],['audit','assignment','System Audit Log'],['settings','manage_accounts','Admin Access Management']];
function adminView(name){
 $('admin-nav-list').innerHTML=NAV.map(([k,ic,l,badge])=>`<button onclick="adminView('${k}')" class="w-full flex items-center justify-between px-3.5 py-3 rounded-xl text-xs transition ${k===name?'bg-emerald-500 text-slate-950 font-bold shadow-md':'font-semibold text-slate-400 hover:text-white hover:bg-slate-800/70'}"><span class="flex items-center gap-2.5"><i class="ms">${ic}</i><span>${l}</span></span>${badge?`<span id="badge-${badge}" class="px-2 py-0.5 text-[10px] rounded-full bg-slate-800 text-slate-300">0</span>`:''}</button>`).join('');
 NAV.forEach(([k])=>$('av-'+k).classList.toggle('hidden',k!==name));
 refreshAdmin();loadRecords();loadAudit();loadStaff();
 if(name==='handoff')resetHandoff();if(name==='settings')loadAdmins();
}
function refreshAdmin(){
 const total=records.length,un=records.filter(r=>!r.handedOver).length,c=s=>records.filter(r=>r.status===s).length,pW=c(ST.WAKIL),pP=c(ST.PENERIMA),done=c(ST.DONE);
 const K=[['Total Records','layers',total,'text-white','bg-slate-800 text-slate-300','All registered letters'],['Pending Physical Dispatch','hourglass_top',un,'text-rose-400','bg-rose-500/10 text-rose-400','Awaiting Admin handover'],['In Transit / With Rep','sync',pW+pP,'text-amber-400','bg-amber-500/10 text-amber-400','With Representative / Recipient'],['Received','check_circle',done,'text-emerald-400','bg-emerald-500/10 text-emerald-400','Confirmed by Final Recipient']];
 $('kpis').innerHTML=K.map(([l,ic,v,tc,bc,d])=>`<div class="panel p-5"><div class="flex items-center justify-between"><span class="text-xs font-semibold text-slate-400">${l}</span><div class="w-8 h-8 rounded-lg ${bc} flex items-center justify-center"><i class="ms">${ic}</i></div></div><div class="text-3xl font-extrabold ${tc} mt-3">${v}</div><p class="text-[11px] text-slate-500 mt-1">${d}</p></div>`).join('');
 const pct=n=>total?Math.round(n/total*100):0;
 $('bars').innerHTML=[['Awaiting Representative','amber',pW],['Awaiting Final Recipient','sky',pP],['Received','emerald',done]].map(([l,c,n])=>`<div><div class="flex justify-between text-xs font-semibold mb-1.5"><span class="text-${c}-400">${l}</span><span class="text-slate-300">${n} (${pct(n)}%)</span></div><div class="w-full bg-corp-950 h-2.5 rounded-full overflow-hidden border border-slate-800"><div class="bg-${c}-500 h-full transition-all duration-500" style="width:${pct(n)}%"></div></div></div>`).join('');
 const b1=$('badge-total'),b2=$('badge-unhanded');if(b1)b1.innerText=total;if(b2){b2.innerText=un;b2.className='px-2 py-0.5 text-[10px] rounded-full bg-amber-500/20 text-amber-400'}
 renderTable();renderAudit();renderHandoffList();renderStats();
}
async function addRecord(e){
 e.preventDefault();
 const btn=e.target.querySelector('button');btn.disabled=true;
 try{
  await loadRecords();
  const name=$('a-name').value.trim(),reportUnder=$('a-rep').value.trim().toUpperCase(),base=$('a-id').value.trim().toUpperCase().replace(/~/g,'');
const reportUnderName=($('a-repname').value==='NOT FOUND')?'':$('a-repname').value.trim().toUpperCase();
  let n=1;while(records.some(r=>r.staffId===(n>1?`${base}~${n}`:base)))n++;
  const staffId=n>1?`${base}~${n}`:base;
  records.unshift({staffId,trackingNo:'',name,reportUnder,reportUnderName,department:$('a-dept').value.trim(),category:$('a-cat').value,status:ST.WAKIL,timeAdmin:now(),createdBy:actor(),handedOver:false});
  await saveRecords();   // server jana tracking no
  await loadRecords();   // ambil semula untuk dapat nombor tu
  const tn=(records.find(r=>r.staffId===staffId)||{}).trackingNo||'';
if(!tn){toast('Save failed. Please check your connection and try again.','error');return}
  logAudit('NEW LETTER REGISTERED',n>1?`${base} #${n}`:base,actor(),`Registered letter ${tn} for ${name} (Report To: ${reportUnder}).`);
  ['a-name','a-id','a-rep','a-repname','a-dept'].forEach(id=>$(id).value='');
  toast(`Saved. Tracking No: ${tn}`);
  }catch(err){dbErr(err)}finally{btn.disabled=false}
}
function renderTable(){
 const body=$('t-body');if(!body)return;
 const term=($('t-search').value||'').trim().toUpperCase(),sf=$('t-filter').value||'ALL';
 const f=records.filter(r=>(!term||[r.staffId,r.trackingNo,r.name,r.reportUnder].some(x=>String(x||'').toUpperCase().includes(term)))&&(sf==='ALL'||r.status===sf));
 const pages=Math.max(1,Math.ceil(f.length/PAGE_SIZE));if(page>pages)page=pages;
 const from=f.length?(page-1)*PAGE_SIZE+1:0,to=Math.min(f.length,page*PAGE_SIZE),pb=(l,p,off)=>`<button ${off?'disabled':''} onclick="page=${p};renderTable()" class="px-3 py-1.5 rounded-lg border border-slate-700 font-semibold ${off?'opacity-40 cursor-not-allowed':'hover:bg-slate-800 text-slate-200'}">${l}</button>`;
 $('pager').innerHTML=`<span>Showing <b class="text-slate-200">${from}&ndash;${to}</b> of <b class="text-slate-200">${f.length}</b></span><div class="flex items-center gap-2">${pb('Prev',page-1,page<=1)}<span class="px-2">Page ${page} / ${pages}</span>${pb('Next',page+1,page>=pages)}</div>`;
 if(!f.length){body.innerHTML='<tr><td colspan="8" class="p-8 text-center text-slate-500">No records found.</td></tr>';return}
 body.innerHTML='';
 f.slice((page-1)*PAGE_SIZE,page*PAGE_SIZE).forEach(r=>{
  const id=esc(r.staffId),tr=document.createElement('tr');tr.className='hover:bg-slate-800/40 cursor-pointer transition';
  tr.onclick=e=>{if(!e.target.closest('button'))openTimeline(r.staffId)};
  const ab=(fn,ic,cls,t)=>`<button data-id="${id}" onclick="${fn}(this.dataset.id)" title="${t}" aria-label="${t}" class="p-2 rounded-lg bg-slate-800 ${cls} transition"><i class="ms">${ic}</i></button>`;
  tr.innerHTML=`<td class="th font-extrabold text-emerald-400 font-mono">${esc(r.trackingNo||'-')}</td>
<td class="th font-bold font-mono">${esc(label(r))}</td>
   <td class="th"><div class="font-bold text-white">${esc(r.name)}</div><div class="text-[10px] text-slate-500">${esc(r.department||'')}</div></td>
   <td class="th font-bold font-mono">${esc(r.reportUnder)}</td>
   <td class="th">${esc(r.reportUnderName||'-')}</td>
   <td class="th">${r.handedOver?'<span class="text-emerald-400 font-semibold">Dispatched</span>':'<span class="text-rose-400 font-semibold">Pending</span>'}</td>
   <td class="th"><span class="pill ${statusClass(r.status)}">${esc(r.status)}</span>${overdue(r)?`<div class="mt-1"><span class="pill bg-rose-500/10 text-rose-400 border-rose-500/20">Overdue ${ageDays(r)}d</span></div>`:''}</td>
   <td class="th text-center"><div class="inline-flex gap-1.5">${ab('openSlip','print','text-slate-300 hover:text-white','Print slip')}${ab('openEdit','edit','text-amber-400 hover:bg-amber-500/20','Edit')}${ab('deleteRecord','delete','text-rose-400 hover:bg-rose-500/20','Delete')}</div></td>`;
  body.appendChild(tr);
 });
}
const auditItem=l=>`<div class="sub flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs"><div class="space-y-0.5"><div class="flex flex-wrap items-center gap-2"><span class="px-2 py-0.5 rounded bg-slate-800 text-emerald-400 font-bold text-[10px]">${esc(l.actionType)}</span>${l.staffId!=='-'?`<span class="font-mono font-bold text-amber-400">${esc(l.staffId)}</span>`:''}<span class="text-slate-400 font-semibold">by ${esc(l.actor)}</span></div><p class="text-slate-300 text-[11px]">${esc(l.details)}</p></div><span class="text-[10px] font-mono text-slate-500 whitespace-nowrap">${esc(l.timestamp)}</span></div>`;
function renderAudit(){
 const a=$('recent-logs'),b=$('audit-list');
 if(a)a.innerHTML=auditLogs.length?auditLogs.slice(0,5).map(auditItem).join(''):'<p class="text-xs text-slate-500 py-4 text-center">No activity logged yet.</p>';
 if(b)b.innerHTML=auditLogs.length?auditLogs.map(auditItem).join(''):'<p class="text-xs text-slate-500 py-8 text-center">No audit logs.</p>';
}

/* ============ TIMELINE / SLIP / EDIT / DELETE ============ */
function stepper(r){
 const S=[['Registered',1],['Dispatched',r.handedOver],['With Rep',r.timeWakil],['Received',r.timePenerima]];
 return `<div class="flex items-start w-full">`+S.map(([l,d],i)=>`<div class="flex items-start ${i<3?'flex-1':''}"><div class="flex flex-col items-center"><div class="w-7 h-7 rounded-full flex items-center justify-center text-[11px] font-bold ${d?'bg-emerald-500 text-slate-950':'bg-slate-800 text-slate-500'}">${d?'<i class="ms">check</i>':i+1}</div><span class="text-[10px] mt-1 font-semibold ${d?'text-emerald-400':'text-slate-500'}">${l}</span></div>${i<3?`<div class="flex-1 h-0.5 mx-2 mt-3.5 ${S[i+1][1]?'bg-emerald-500':'bg-slate-800'}"></div>`:''}</div>`).join('')+'</div>';
}
function openEdit(id){
 const r=records.find(x=>x.staffId===id);if(!r)return;
 editId=r.staffId;
 $('e-id').value=label(r);$('e-name').value=r.name;$('e-rep').value=r.reportUnder;$('e-dept').value=r.department||'';if(r.category)$('e-cat').value=r.category;openM('m-edit');
}
function saveEdit(e){
 e.preventDefault();const r=records.find(x=>x.staffId===editId);if(!r)return;
 Object.assign(r,{name:$('e-name').value.trim(),reportUnder:$('e-rep').value.trim().toUpperCase(),reportUnderName:repName($('e-rep').value)||'',department:$('e-dept').value.trim(),category:$('e-cat').value});
 saveRecords();logAudit('UPDATE RECORD',label(r),actor(),`Updated record details for ${r.name}.`);closeM('m-edit');toast('Record updated successfully.');
}
function deleteRecord(id){
 const r0=records.find(x=>x.staffId===id),lb=r0?label(r0):id;
 confirmBox('Delete Letter Record?',`Delete the record for Employee No. ${lb}? This cannot be undone.`,()=>{records=records.filter(r=>r.staffId!==id);saveRecords();logAudit('DELETE RECORD',lb,actor(),`Deleted record ${lb}.`);toast('Record deleted.')});
}
function resetAll(){
 confirmBox('Reset All System Data?','All letter records and audit logs will be permanently deleted. The Primary Administrator account remains.',async()=>{
  records=[];auditLogs=[];saveRecords();try{await api('auditClear',creds())}catch(e){dbErr(e)}refreshAdmin();toast('All system data cleared.');
 });
}

/* ============ ADMIN ACCOUNTS ============ */
async function loadAdmins(){
 if(!session)return;
 try{adminList=(await api('adminList',creds())).map(a=>({username:a.username,name:a.name,isPrimary:a.is_primary}));
  $('admins-body').innerHTML=adminList.map(a=>`<tr><td class="th font-bold text-white">${esc(a.name)}</td><td class="th font-mono font-bold text-emerald-400">${esc(a.username)}</td><td class="th"><span class="px-2.5 py-0.5 rounded text-[10px] font-bold ${a.isPrimary?'bg-emerald-500/10 text-emerald-400 border border-emerald-500/20':'bg-slate-800 text-slate-300'}">${a.isPrimary?'Primary':'Secondary'} Administrator</span></td><td class="th text-center">${a.isPrimary?'<span class="text-slate-600 text-[11px]">Protected</span>':`<button data-u="${esc(a.username)}" onclick="removeAdmin(this.dataset.u)" class="text-rose-400 hover:underline font-bold">Remove</button>`}</td></tr>`).join('');
 }catch(e){dbErr(e)}
}
async function addAdmin(e){
 e.preventDefault();const name=$('n-name').value.trim(),username=$('n-user').value.trim(),pw=$('n-pass').value.trim();
 try{await api('adminAdd',{...creds(),name,username,password:pw});logAudit('ADD ADMINISTRATOR','-',actor(),`Created administrator: ${name} (${username}).`);['n-name','n-user','n-pass'].forEach(id=>$(id).value='');toast('New administrator added.');loadAdmins()}
 catch(err){toast(/duplicate|unique/i.test(err.message)?'That username already exists.':'Could not add administrator.','error')}
}
function removeAdmin(u){
 confirmBox('Remove Administrator Access?',`Revoke access for username ${u}?`,async()=>{try{await api('adminRemove',{...creds(),username:u});logAudit('REMOVE ADMINISTRATOR','-',actor(),`Revoked access for ${u}.`);toast('Administrator removed.');loadAdmins()}catch(e){dbErr(e)}});
}

/* ============ ADMIN HANDOFF ============ */
function hoCheck(){
 const r=curHandoff&&records.find(x=>x.staffId===curHandoff.staffId);
 $('ho-btn').disabled=!(r&&!r.handedOver&&$('ho-pic-id').value.trim()&&$('ho-pic-name').value.trim());
}
function showHandoff(r){
 curHandoff=r;hide('ho-empty');show('ho-card');
 set('ho-name',r.name);set('ho-trk',r.trackingNo||'-');set('ho-idv',label(r));
 const s=$('ho-state');s.className=r.handedOver?'text-emerald-400 font-bold':'text-amber-400 font-bold';
 s.innerText=r.handedOver?`Dispatched (${r.timeHandover})`:'Not Yet Dispatched';
 const lock=!!r.handedOver;
 $('ho-pic-id').value=lock?(r.handedToId||''):'';$('ho-pic-name').value=lock?(r.handedToName||''):'';
 $('ho-pic-id').disabled=lock;$('ho-pic-name').disabled=lock;
const hh=$('ho-hint');if(hh)hh.textContent='';
 hoCheck();
}
async function searchHandoff(){
 await loadRecords();
 const raw=$('ho-id').value.trim().toUpperCase();
 if(!raw)return toast('Please enter the Employee No., Tracking No. or Full Name.','error');
 /* priority: exact Tracking No -> Employee No -> Full Name (contains) */
 let list=records.filter(x=>String(x.trackingNo||'').toUpperCase()===raw);
 if(!list.length)list=lettersOf(raw.replace(/~/g,''));
 if(!list.length)list=records.filter(x=>String(x.name||'').toUpperCase().includes(raw));
 const r=list.find(x=>!x.handedOver)||list[list.length-1];
 if(!r){curHandoff=null;hide('ho-card');show('ho-empty');$('ho-empty').innerHTML=`<p class="text-rose-400 font-bold">Record ${esc(raw)} not found.</p>`;return}
 showHandoff(r);
}
function pickHandoff(id){
 const r=records.find(x=>x.staffId===id);if(!r||r.handedOver)return;
 $('ho-id').value=r.trackingNo||label(r);
 showHandoff(r);
 $('ho-card').scrollIntoView({behavior:'smooth',block:'center'});
 setTimeout(()=>$('ho-pic-id').focus(),300);
}
function resetHandoff(){curHandoff=null;$('ho-id').value='';hide('ho-card');show('ho-empty');set('ho-empty','Please enter the Employee No., Tracking No. or Full Name above.')}
function submitHandoff(){
 if(!curHandoff)return;const r=records.find(x=>x.staffId===curHandoff.staffId);if(!r||r.handedOver)return;
 const toId=$('ho-pic-id').value.trim().toUpperCase().replace(/~/g,''),toName=$('ho-pic-name').value.trim();
 if(!toId||!toName)return toast('Please enter the recipient Employee No. and Full Name.','error');
 confirmBox('Confirm Physical Dispatch?',`Letter ${r.trackingNo||label(r)} (${r.name}) will be handed to ${toName} (${toId}). This cannot be changed afterwards.`,()=>{
  Object.assign(r,{handedOver:true,timeHandover:now(),handedBy:actor(),handedToId:toId,handedToName:toName});
  saveRecords();
  logAudit('ADMIN PHYSICAL DISPATCH',label(r),actor(),`Physical letter ${r.trackingNo||''} for ${r.name} dispatched to ${toName} (${toId}).`);
  toast(`Physical dispatch for ${r.trackingNo||label(r)} confirmed.`);
  showHandoff(r);renderHandoffList();
 },'success','Yes, Dispatched');
}
/* ============ REPRESENTATIVE ============ */
function resetWakil(){$('wk-id').value='';hide('wk-card');show('wk-empty');$('wk-empty').innerHTML='<i class="ms text-2xl text-slate-600 mb-2 block">folder_open</i>Please enter the Tracking No. above.'}

/* ============ FINAL RECIPIENT ============ */
let pnId='';
async function searchPenerima(){
 const id=$('pn-id').value.trim().toUpperCase().replace(/~/g,'');
 if(!id)return toast('Please enter your Employee No.','error');
 await loadRecords(id);
 pnId=id;
 const seen=seenIds();
 // Received letters stay visible only in the session where receipt was confirmed
 const m=records.filter(r=>r.reportUnder===id&&r.status!==ST.WAKIL&&(r.status!==ST.DONE||seen.has(r.staffId))).sort((a,b)=>String(a.trackingNo).localeCompare(String(b.trackingNo)));
 set('pn-count',`${m.length} Record${m.length===1?'':'s'}`);const w=$('pn-cards');w.innerHTML='';
 if(!m.length){hide('pn-list');show('pn-empty');$('pn-empty').innerHTML=`<p class="font-bold text-amber-400">No Pending Letters</p><p class="text-slate-400 text-xs">No letters for Employee No. ${esc(id)} are waiting for your confirmation.</p>`;return}
 hide('pn-empty');show('pn-list');$('pn-filter').value='';
 m.forEach(r=>{
  const done=r.status===ST.DONE,c=document.createElement('div');c.dataset.trk=r.trackingNo||'';  c.className=`sub p-6 border ${done?'border-emerald-500/30':'border-slate-800'} space-y-4`;
  c.innerHTML=`<div class="flex flex-wrap justify-between items-start gap-2 border-b border-slate-800/80 pb-4"><div><h4 class="text-lg font-extrabold text-white font-mono">${esc(r.trackingNo||'-')}</h4><p class="text-[11px] text-slate-400">${esc(r.category||'-')}</p></div><span class="pill px-3 py-1 text-xs ${statusClass(r.status)}">${esc(r.status)}</span></div>${stepper(r)}
  <div class="grid sm:grid-cols-2 gap-3 text-xs bg-corp-900 sub"><div><span class="text-slate-500 font-semibold block mb-0.5">Department Representative:</span><b class="text-white">${esc(r.wakilName)} (${esc(r.wakilStaffId)})</b></div><div><span class="text-slate-500 font-semibold block mb-0.5">Dispatched on:</span><span class="font-semibold text-slate-300">${esc(r.timeWakil)}</span></div>
  ${r.wakilRemarks?`<div class="sm:col-span-2 pt-2 border-t border-slate-800 text-slate-300"><span class="text-slate-500 font-semibold">Remarks:</span> ${esc(r.wakilRemarks)}</div>`:''}
  ${done?`<div class="sm:col-span-2 pt-2 border-t border-slate-800 text-emerald-400 font-bold">Received on: ${esc(r.timePenerima)}</div>`:''}</div>
  ${done?'':`<div><label class="lbl">Employee No. (On Letter) *</label><input class="inp uppercase font-mono pn-verify" autocomplete="off" placeholder="Enter the Employee No. shown on the letter"></div>
  <button class="btn-g w-full py-4 pn-btn" disabled><i class="ms">done_all</i><span>Confirm Receipt</span></button>`}`;
  w.appendChild(c);
  if(!done){
   const inp=c.querySelector('.pn-verify'),btn=c.querySelector('.pn-btn');
   const ok=()=>{const v=inp.value.trim().toUpperCase().replace(/~/g,'');return !!v&&v===baseOf(r.staffId)};
   inp.addEventListener('input',()=>{btn.disabled=!ok()});
   inp.addEventListener('keydown',e=>{if(e.key==='Enter'&&ok())confirmReceipt(r,inp.value)});
   btn.addEventListener('click',()=>confirmReceipt(r,inp.value));
  }
 });
}
function confirmReceipt(r,val){
 const emp=String(val||'').trim().toUpperCase().replace(/~/g,'');
 if(!emp)return toast('Please enter the Employee No. on the letter.','error');
 confirmBox('Confirm Receipt?',`Confirm that you have received letter ${r.trackingNo}. This is recorded with the current date and time.`,async()=>{
  try{
   await api('receive',{tracking:r.trackingNo,empId:emp,reportUnder:pnId,time:now()});
   ssSet(SEEN_KEY,JSON.stringify([...seenIds(),r.staffId]));
   logAudit('FINAL RECIPIENT RECEIPT',r.trackingNo,`Recipient (${r.reportUnder})`,`Receipt confirmed for letter ${r.trackingNo}.`);
   toast(`Letter ${r.trackingNo} marked as received.`);
   searchPenerima();
  }catch(e){toast(/match/i.test(e.message)?'Employee No. does not match this letter.':'Could not confirm receipt: '+e.message,'error')}
 },'success','Yes, I Received It');
}
function resetPenerima(){pnId='';$('pn-id').value='';$('pn-filter').value='';hide('pn-list');show('pn-empty');$('pn-empty').innerHTML='<i class="ms text-2xl text-slate-600 mb-2 block">inbox</i>Please enter your Employee No. above to check incoming documents.'}
function filterPenerima(){
 const term=($('pn-filter').value||'').trim().toUpperCase();
 let shown=0;
 [...$('pn-cards').children].forEach(c=>{
  const ok=!term||(c.dataset.trk||'').toUpperCase().includes(term);
  c.classList.toggle('hidden',!ok);
  if(ok)shown++;
 });
 set('pn-count',`${shown} Record${shown===1?'':'s'}`);
}

/* ============ CSV ============ */
function exportCSV(){
 if(!records.length)return toast('No records to export.','error');
 const q=v=>`"${String(v??'').replace(/"/g,'""')}"`;
 const head=['Tracking No.','Employee No.','Letter #','Full Name','Report To','Department','Category','Status','Admin Physical Dispatch','Representative','Representative Employee No.','Registration Time','Physical Dispatch Time','Representative Dispatch Time','Receipt Confirmed Time','Handed To Name','Handed To Employee No.'];
 const rows=records.map(r=>[r.trackingNo,baseOf(r.staffId),seqOf(r),r.name,r.reportUnder,r.department,r.category,r.status,r.handedOver?'Dispatched':'Pending',r.wakilName,r.wakilStaffId,r.timeAdmin,r.timeHandover,r.timeWakil,r.timePenerima,r.handedToName,r.handedToId].map(q).join(','));
 const url=URL.createObjectURL(new Blob(['\ufeff'+head.map(q).join(',')+'\n'+rows.join('\n')],{type:'text/csv;charset=utf-8'}));
 const a=document.createElement('a');a.href=url;a.download=`E-Verification_Report_${new Date().toISOString().slice(0,10)}.csv`;a.click();setTimeout(()=>URL.revokeObjectURL(url),1000);toast('CSV report downloaded.');
}

/* ============ INIT ============ */
window.onload=()=>{
 const fill=(id,items)=>$(id).innerHTML=items.map(v=>`<option value="${esc(v)}">${esc(v)}</option>`).join('');
 fill('a-cat',CATEGORIES);fill('e-cat',CATEGORIES);fill('t-filter',['ALL',...Object.values(ST)]);$('t-filter').options[0].text='All Statuses';
 $('role-cards').innerHTML=[['wakil','amber','edit_note','DEPARTMENT REPRESENTATIVE','Look up document records using the Employee No. (On Letter) and log handover details for dispatch to the Final Recipient.','Access Representative Module'],['penerima','emerald','inventory_2','FINAL RECIPIENT','View documents routed to you and confirm that you have received them.','Access Final Recipient Module']]
  .map(([k,c,ic,t,d,a])=>`<button onclick="switchRole('${k}')" class="group relative bg-corp-900 hover:bg-corp-850 rounded-3xl p-8 sm:p-10 border border-slate-800 hover:border-${c}-500/60 shadow-2xl hover:-translate-y-1.5 transition-all duration-300 text-left flex flex-col justify-between overflow-hidden"><div class="space-y-6"><div class="w-16 h-16 rounded-2xl bg-${c}-500/10 border border-${c}-500/20 text-${c}-400 flex items-center justify-center text-3xl"><i class="ms">${ic}</i></div><div class="space-y-2"><h2 class="text-2xl sm:text-3xl font-extrabold text-white tracking-tight">${t}</h2><p class="text-xs sm:text-sm text-slate-400 leading-relaxed">${d}</p></div></div><div class="mt-10 pt-6 border-t border-slate-800/80 flex items-center justify-between text-xs font-bold uppercase tracking-wider text-${c}-400"><span>${a}</span><i class="ms group-hover:translate-x-1 transition-transform">arrow_forward</i></div></button>`).join('');
 $('wk-box').innerHTML=lookupBox('wk-id','Tracking No.','searchWakil','amber','search','Search Record');
 $('pn-box').innerHTML=lookupBox('pn-id','Your Employee No. (Report To)','searchPenerima','emerald','checklist','Display List');
 $('ho-box').innerHTML=lookupBox('ho-id','Employee No. / Tracking No. / Full Name','searchHandoff','emerald','search','Search Record');
 [['wk-id',searchWakil],['pn-id',searchPenerima],['ho-id',searchHandoff]].forEach(([id,fn])=>$(id).addEventListener('keydown',e=>{if(e.key==='Enter')fn()}));
 $('a-id').addEventListener('change',autofill);
 document.querySelectorAll('.modal').forEach(m=>{m.setAttribute('role','dialog');m.setAttribute('aria-modal','true')});
 const tick=()=>$('clock').innerText=new Date().toLocaleDateString('en-GB',{day:'2-digit',month:'short',year:'numeric'})+' | '+new Date().toLocaleTimeString('en-GB');tick();setInterval(tick,1000);
['ho-pic-id','ho-pic-name'].forEach(id=>$(id).addEventListener('input',hoCheck));
 session=parse(ssGet(SESSION_KEY),null);renderNav();loadRecords();loadAudit();resetHandoff();resetWakil();resetPenerima();showLanding();
};
document.addEventListener('keydown',e=>{if(e.key==='Escape')document.querySelectorAll('.modal').forEach(m=>m.classList.add('hidden'))});
/* ============ TIME HELPERS ============ */
const pd=s=>{const m=String(s||'').match(/(\d+)\/(\d+)\/(\d+),?\s+(\d+):(\d+)(?::(\d+))?/);return m?new Date(+m[3],m[2]-1,+m[1],+m[4],+m[5],+(m[6]||0)):null};
const dur=(a,b)=>{a=pd(a);b=pd(b);if(!a||!b||b<a)return'';const s=Math.round((b-a)/1000),d=Math.floor(s/86400),h=Math.floor(s%86400/3600),m=Math.floor(s%3600/60);return d?`${d}d ${h}h`:h?`${h}h ${m}m`:`${m}m`};
const OVERDUE_DAYS=7;
const ageDays=r=>{const t=pd(r.timeHandover);return t?Math.floor((Date.now()-t.getTime())/864e5):0};
const overdue=r=>{if(!r.handedOver||r.status===ST.DONE)return false;const t=pd(r.timeHandover);return !!t&&(Date.now()-t.getTime())>OVERDUE_DAYS*864e5};
const fmtMs=ms=>{const s=Math.round(ms/1000),d=Math.floor(s/86400),h=Math.floor(s%86400/3600),m=Math.floor(s%3600/60);return d?`${d}d ${h}h`:h?`${h}h ${m}m`:`${m}m`};

/* ============ ADMIN: PENDING DISPATCH LIST ============ */
function renderHandoffList(){
 const box=$('ho-list');if(!box)return;
 const term=($('ho-filter').value||'').trim().toUpperCase();
 const all=records.filter(r=>!r.handedOver).reverse();
 const list=all.filter(r=>!term||[r.staffId,r.trackingNo,r.name,r.reportUnder].some(x=>String(x||'').toUpperCase().includes(term)));
 set('ho-count',`${all.length} Pending`);
 box.innerHTML=list.length?'':`<div class="empty">${all.length?'No matching letters.':'All registered letters have been dispatched.'}</div>`;
 list.forEach(r=>{
  const d=document.createElement('div');d.className='sub flex flex-col sm:flex-row sm:items-center justify-between gap-3 text-xs';
  d.innerHTML=`<div class="space-y-0.5 min-w-0"><div class="flex flex-wrap items-center gap-2"><span class="font-mono font-extrabold text-emerald-400">${esc(r.trackingNo||label(r))}</span><span class="font-mono text-slate-500">${esc(label(r))}</span><button data-id="${esc(r.staffId)}" onclick="openTimeline(this.dataset.id)" class="font-bold text-white hover:underline text-left">${esc(r.name)}</button></div><p class="text-slate-400">Report To: <span class="font-mono text-slate-300">${esc(r.reportUnder)}</span> • ${esc(r.department||'-')} • ${esc(r.category||'-')}</p><p class="text-[10px] text-slate-500">Registered ${esc(r.timeAdmin||'-')} by ${esc(r.createdBy||'-')}</p></div><button data-id="${esc(r.staffId)}" onclick="pickHandoff(this.dataset.id)" class="btn-g px-4 py-2.5 shrink-0"><i class="ms">handshake</i><span>Dispatch</span></button>`;
  box.appendChild(d);
 });
}
/* ============ OVERVIEW: STATISTICS & OVERDUE ============ */
function renderStats(){
 const box=$('stats');if(!box)return;
 const wk=Date.now()-7*864e5;
 const week=records.filter(r=>{const t=pd(r.timeAdmin);return t&&t.getTime()>=wk}).length;
 const ts=records.map(r=>{const a=pd(r.timeAdmin),b=pd(r.timePenerima);return a&&b&&b>=a?b-a:null}).filter(x=>x!==null);
 const avg=ts.length?fmtMs(ts.reduce((s,x)=>s+x,0)/ts.length):'-';
 const dep={};records.forEach(r=>{const d=String(r.department||'-').toUpperCase();dep[d]=(dep[d]||0)+1});
 const top=Object.entries(dep).sort((a,b)=>b[1]-a[1]).slice(0,5),max=top.length?top[0][1]:1;
 const od=records.filter(overdue).sort((a,b)=>pd(a.timeHandover)-pd(b.timeHandover));
 const card=(l,v,sub,c)=>`<div class="panel p-5"><span class="text-xs font-semibold text-slate-400">${l}</span><div class="text-3xl font-extrabold ${c} mt-3">${v}</div><p class="text-[11px] text-slate-500 mt-1">${sub}</p></div>`;
 const depHtml=top.length?top.map(([d,n])=>`<div><div class="flex justify-between text-xs font-semibold mb-1.5"><span class="text-slate-300 truncate pr-2">${esc(d)}</span><span class="text-slate-400">${n}</span></div><div class="w-full bg-corp-950 h-2 rounded-full overflow-hidden border border-slate-800"><div class="bg-emerald-500 h-full" style="width:${Math.round(n/max*100)}%"></div></div></div>`).join(''):'<p class="text-xs text-slate-500 py-4 text-center">No data yet.</p>';
const odHtml=od.length?od.map(r=>`<div class="sub flex flex-wrap items-center justify-between gap-2 text-xs"><div class="min-w-0"><button data-id="${esc(r.staffId)}" onclick="openTimeline(this.dataset.id)" class="font-mono font-extrabold text-emerald-400 hover:underline">${esc(r.trackingNo||label(r))}</button><span class="text-white font-bold ml-2">${esc(r.name)}</span><p class="text-slate-400">Report To: ${esc(r.reportUnderName||r.reportUnder)}</p></div><div class="text-right"><span class="pill bg-rose-500/10 text-rose-400 border-rose-500/20">${ageDays(r)} days</span><p class="text-[10px] text-slate-500 mt-1">${esc(r.status)}</p></div></div>`).join(''):'<p class="text-xs text-emerald-400 py-4 text-center">No overdue letters.</p>';
 box.innerHTML=`<div class="grid sm:grid-cols-3 gap-4">${card('Registered (Last 7 Days)',week,'New letters this week','text-white')}${card('Average Turnaround',avg,`Registered to received (${ts.length} letters)`,'text-emerald-400')}${card('Overdue Letters',od.length,`Dispatched, not received in ${OVERDUE_DAYS}+ days`,od.length?'text-rose-400':'text-emerald-400')}</div>
 <div class="grid lg:grid-cols-12 gap-6"><div class="lg:col-span-5 panel space-y-4"><div><h3 class="text-sm font-extrabold text-white">Top Departments</h3><p class="text-xs text-slate-400">By number of letters</p></div>${depHtml}</div>
  <div class="lg:col-span-7 panel space-y-3"><div><h3 class="text-sm font-extrabold text-white">Overdue Letters</h3><p class="text-xs text-slate-400">Oldest first. Click Tracking No. to view timeline.</p></div><div class="space-y-3 max-h-[360px] overflow-y-auto pr-1">${odHtml}</div></div></div>`;
}


/* ============ REPRESENTATIVE (locked until Admin dispatches) ============ */
async function searchWakil(){
 const raw=$('wk-id').value.trim().toUpperCase();
 if(!raw)return toast('Please enter the Tracking No.','error');
 if(!/^[A-Z]+\/\d{4}\/\d{4}$/.test(raw))return toast('Invalid format. Example: HR/2026/0001','error');
 await loadRecords(raw);
 const r=records.find(x=>String(x.trackingNo||'').toUpperCase()===raw);
 if(!r){curWakil=null;hide('wk-card');show('wk-empty');$('wk-empty').innerHTML=`<p class="text-rose-400 font-bold">Tracking No. ${esc(raw)} not found.</p>`;return}
 curWakil=r;hide('wk-empty');show('wk-card');
 set('wk-name',r.category||'Document');set('wk-idv',r.trackingNo);set('wk-rep',r.reportUnderName||r.reportUnder);set('wk-meta',r.timeAdmin||'-');
 $('wk-stepper').innerHTML=stepper(r);const b=$('wk-badge');b.className='pill px-3 py-1 text-xs '+statusClass(r.status);b.innerText=r.status;
 const h=$('wk-hand');h.className=r.handedOver?'text-emerald-400 font-bold':'text-amber-400 font-bold';
 h.innerText=r.handedOver?`Dispatched (${r.timeHandover}${r.handedBy?' by '+r.handedBy:''})`:'Pending Dispatch from Admin';
 const f=$('wk-form'),btn=f.querySelector('button');let n=$('wk-lock');
 if(!n){n=document.createElement('div');n.id='wk-lock';n.className='hidden bg-amber-500/10 border border-amber-500/20 text-amber-400 rounded-xl p-3 text-xs font-semibold flex items-center gap-2';n.innerHTML='<i class="ms">lock</i><span>Locked: Admin has not confirmed the physical dispatch of this letter yet. You can only dispatch once it has been handed to you.</span>';f.insertBefore(n,btn)}
const hh=$('wk-hint');if(hh)hh.textContent='';
 if(r.status===ST.WAKIL){
  show('wk-form');hide('wk-done');const lk=!r.handedOver,ins=['wk-rname','wk-rid','wk-remarks'];
  ins.forEach(i=>{$(i).value='';$(i).disabled=lk});n.classList.toggle('hidden',!lk);btn.disabled=lk;
 }else{hide('wk-form');show('wk-done');set('wk-done-text',`Dispatched to the Final Recipient by ${r.wakilName} (${r.wakilStaffId}) on ${r.timeWakil}.`)}
}
function submitWakil(){
 if(!curWakil)return;const wakilName=$('wk-rname').value.trim(),wakilStaffId=$('wk-rid').value.trim().toUpperCase(),wakilRemarks=$('wk-remarks').value.trim();
 const r=records.find(x=>x.staffId===curWakil.staffId);if(!r)return;
 if(!r.handedOver)return toast('Admin has not confirmed the physical dispatch yet.','error');
 if(!wakilName||!wakilStaffId)return toast('Please complete Representative Name and Employee No.','error');
 Object.assign(r,{wakilName,wakilStaffId,wakilRemarks,timeWakil:now(),status:ST.PENERIMA});saveRecords();
 logAudit('REPRESENTATIVE DISPATCH',label(r),`${wakilName} (${wakilStaffId})`,`Dispatched document to Final Recipient (${r.reportUnder}).`);toast('Dispatch details submitted.');searchWakil();
}

/* ============ TIMELINE & SLIP ============ */
function openTimeline(id){
 const r=records.find(x=>x.staffId===id);if(!r)return;
 set('tl-id',r.trackingNo||label(r));set('tl-name',r.name);set('tl-sub',`${r.department||'-'} (${r.category||'-'})`);
 let info=$('tl-info');if(!info){info=document.createElement('div');info.id='tl-info';info.className='grid grid-cols-2 gap-3 text-xs';$('tl-steps').before(info)}
 const kv=(l,v)=>`<div class="sub"><span class="text-slate-500 font-semibold block mb-0.5">${l}</span><b class="text-slate-200">${v}</b></div>`;
 info.innerHTML=kv('Status',`<span class="pill ${statusClass(r.status)}">${esc(r.status)}</span>`)+kv('Report To',`<span class="font-mono">${esc(r.reportUnder)}</span>${r.reportUnderName?`<div class="font-normal text-slate-400">${esc(r.reportUnderName)}</div>`:''}`)+kv('Registered By',esc(r.createdBy||'-'))+kv('Turnaround',r.timePenerima?esc(dur(r.timeAdmin,r.timePenerima)||'-'):'In progress');
 const el=(a,b)=>{const d=dur(a,b);return d?`<p class="text-slate-500">+${d} since previous step</p>`:''};
 const S=[
  ['New Record Registration (Admin)',`<p class="text-white font-bold">${esc(r.createdBy||'-')}</p><p class="text-emerald-400 font-semibold">Registered on: ${esc(r.timeAdmin||'-')}</p>`,1,'emerald'],
  ['Physical Dispatch to Representative',r.handedOver?`<p class="text-white font-bold">${esc(r.handedBy||'Admin')}</p><p class="text-emerald-400 font-semibold">Dispatched on: ${esc(r.timeHandover||'-')}</p>${r.handedToName?`<p class="text-slate-300">Handed to: ${esc(r.handedToName)} (${esc(r.handedToId)})</p>`:''}${el(r.timeAdmin,r.timeHandover)}`:'<span class="text-amber-400 font-semibold">Pending physical dispatch by Admin</span>',r.handedOver,'emerald'],
  ['Department Representative Dispatch',r.timeWakil?`<p class="text-white font-bold">${esc(r.wakilName)} (${esc(r.wakilStaffId)})</p><p class="text-amber-400 font-semibold">Dispatched on: ${esc(r.timeWakil)}</p>${r.wakilRemarks?`<p class="text-slate-400 italic">Remarks: &ldquo;${esc(r.wakilRemarks)}&rdquo;</p>`:''}${el(r.timeHandover,r.timeWakil)}`:'<span class="text-slate-500">Awaiting Department Representative</span>',r.timeWakil,'amber'],
  ['Final Recipient Receipt',r.timePenerima?`<p class="text-white font-bold">Recipient (${esc(r.reportUnder)})</p><p class="text-emerald-400 font-bold">Received on: ${esc(r.timePenerima)}</p>${el(r.timeWakil,r.timePenerima)}`:'<span class="text-slate-500">Awaiting Final Recipient</span>',r.timePenerima,'emerald']];
 $('tl-steps').innerHTML=S.map(([t,d,done,c],i)=>`<div class="relative pl-6"><div class="absolute -left-[17px] top-0 w-8 h-8 rounded-full flex items-center justify-center text-xs font-extrabold ${done?`bg-${c}-500 text-slate-950`:'bg-slate-800 text-slate-500'}">${done?'<i class="ms">check</i>':i+1}</div><div class="sub"><h4 class="text-xs font-extrabold text-white uppercase">${t}</h4><div class="text-xs font-medium text-slate-400 mt-1 space-y-1">${d}</div></div></div>`).join('');
 $('tl-print').onclick=()=>{closeM('m-timeline');openSlip(r.staffId)};openM('m-timeline');
}
function openSlip(id){
 const r=records.find(x=>x.staffId===id);if(!r)return;
 const f=(l,v,m)=>`<div><span class="text-[10px] font-bold uppercase text-slate-500 block">${l}</span><span class="font-bold text-slate-900 ${m?'font-mono':''}">${esc(v||'-')}</span></div>`;
 const row=(n,st,by,t,x)=>`<tr class="align-top"><td class="py-2 pr-2 font-bold text-slate-600">${n}. ${st}</td><td class="py-2 pr-2 font-semibold">${esc(by||'-')}${x?`<div class="font-normal text-slate-500">${esc(x)}</div>`:''}</td><td class="py-2 text-right font-semibold whitespace-nowrap">${esc(t||'Pending')}</td></tr>`;
 const tat=r.timePenerima?dur(r.timeAdmin,r.timePenerima):'';
 $('slip').innerHTML=`<div class="flex justify-between items-start border-b-2 border-slate-900 pb-4"><div><h3 class="text-lg font-extrabold text-slate-950">DOCUMENT HANDOVER SLIP</h3><p class="text-[11px] font-semibold text-slate-600">E-VERIFICATION PORTAL</p></div><div class="text-right"><span class="px-2.5 py-1 bg-slate-900 text-white font-mono font-bold text-[11px] rounded">REF: ${esc(r.trackingNo||label(r))}</span><p class="text-[10px] text-slate-500 mt-1">Printed: ${now()}${session?' by '+esc(actor()):''}</p></div></div>
 <div class="grid grid-cols-2 gap-3 bg-slate-50 p-4 rounded-xl border border-slate-200">${f('Full Name',r.name)}${f('Employee No.',label(r),1)}${f('Report To',r.reportUnderName?`${r.reportUnderName} (${r.reportUnder})`:r.reportUnder,1)}${f('Status',r.status)}${f('Department',r.department)}${f('Category',r.category)}</div>
 <div><h4 class="font-extrabold uppercase text-[11px] text-slate-700 border-b border-slate-200 pb-1">Workflow Verification Log</h4><table class="w-full text-[11px]"><thead><tr class="text-left text-[10px] uppercase text-slate-500"><th class="py-1.5">Stage</th><th class="py-1.5">Handled By</th><th class="py-1.5 text-right">Date / Time</th></tr></thead><tbody class="divide-y divide-slate-200">${row(1,'Registered',r.createdBy,r.timeAdmin)}${row(2,'Physical Dispatch',r.handedOver?(r.handedBy||'Admin'):'',r.handedOver?r.timeHandover:'',r.handedToName?`Handed to: ${r.handedToName} (${r.handedToId})`:'')}${row(3,'Representative Dispatch',r.timeWakil?`${r.wakilName} (${r.wakilStaffId})`:'',r.timeWakil,r.wakilRemarks?'Remarks: '+r.wakilRemarks:'')}${row(4,'Receipt Confirmed',r.timePenerima?`Recipient (${r.reportUnder})`:'',r.timePenerima)}</tbody></table></div>
 <div class="pt-4 border-t border-dashed border-slate-300 flex justify-between items-end text-[10px] text-slate-500"><span>Computer-generated by E-Verification Portal.${tat?`<br>Total turnaround: <b class="text-slate-800">${esc(tat)}</b>`:''}</span><b class="text-slate-800 uppercase">STATUS: ${esc(r.status)}</b></div>`;
 openM('m-slip');
}
(function(){
 const st=document.createElement('style');
 st.textContent='#slip,#slip table,#slip td,#slip th,#slip tbody,#slip thead{color:#0f172a}#slip th{color:#64748b}#slip .text-slate-400{color:#94a3b8}#slip .text-slate-500{color:#64748b}';
 document.head.appendChild(st);
})();
function printSlip(){
 const slip=$('slip');if(!slip||!slip.innerHTML.trim())return;
 const w=window.open('','_blank');
 if(!w){toast('Pop-up blocked. Please allow pop-ups for this site and try again.','error');return}
 w.document.write(`<!DOCTYPE html><html><head><meta charset="UTF-8"><title>Handover Slip</title>
 <script src="https://cdn.tailwindcss.com/3.4.17"><\/script>
 <style>
  body{font-family:Inter,system-ui,sans-serif;background:#fff;color:#0f172a;margin:0;padding:24px}
  #wrap{max-width:720px;margin:0 auto}
  .bar{max-width:720px;margin:0 auto 16px;display:flex;gap:8px;align-items:center;flex-wrap:wrap}
  .bar button{padding:10px 18px;border-radius:10px;border:0;font-weight:700;cursor:pointer;background:#10b981;color:#052e22}
  .bar button.s{background:#e2e8f0;color:#0f172a}
  .bar span{font-size:12px;color:#64748b}
  @media print{.bar{display:none}body{padding:0}@page{margin:12mm}}
 </style></head><body>
 <div class="bar"><button onclick="try{window.print()}catch(e){alert('Please press Ctrl + P to print.')}">Print / Save as PDF</button><button class="s" onclick="window.close()">Close</button><span>If the button does not work, press Ctrl + P (Cmd + P on Mac).</span></div>
 <div id="wrap" class="space-y-5 text-xs">${slip.innerHTML}</div>
 </body></html>`);
 w.document.close();
}

/* ============ STAFF DIRECTORY & AUTO-FILL ============ */
let masterStaff=new Map(),autoFilled=false;
async function loadStaff(){
 if(!session)return;
 try{
  const rows=await api('staffList',creds());
  if(!Array.isArray(rows))return;
  masterStaff=new Map(rows.map(x=>[String(x.staff_id||'').trim().toUpperCase().replace(/~/g,''),x]).filter(([k])=>k));
  if($('a-id').value.trim())autofill();
 }catch(e){console.warn('Staff list could not be loaded',e)}
}
function staffDirectory(){
 const m=new Map();
 records.forEach(r=>{const b=baseOf(r.staffId),o=m.get(b);if(!o||seqOf(r)>o.seq)m.set(b,{seq:seqOf(r),r:{...r}})});
 masterStaff.forEach((s,id)=>{
  const o=m.get(id);
  m.set(id,{seq:o?o.seq:0,r:{name:s.name,reportUnder:o?o.r.reportUnder:'',department:s.department||'',category:o?o.r.category:''}});
 });
 return m;
}
function autofill(){
 const id=$('a-id').value.trim().toUpperCase().replace(/~/g,''),hint=$('a-hint'),
  clear=()=>{if(autoFilled){['a-name','a-rep','a-dept'].forEach(i=>$(i).value='');autoFilled=false}};
 if(!id){clear();hint.textContent='';return}
 const hit=staffDirectory().get(id);
 if(!hit){clear();hint.textContent='New staff: please fill in the details manually.';return}
 const r=hit.r;
 $('a-name').value=r.name;$('a-rep').value=r.reportUnder;$('a-dept').value=r.department||'';
 if(r.category)$('a-cat').value=r.category;
 autoFilled=true;hint.textContent='';
}
(function(){
 const inp=$('a-id');
 inp.insertAdjacentHTML('afterend','<p id="a-hint" class="text-[11px] mt-1 text-slate-500"></p>');
 let last=0;
 const reload=force=>{const t=Date.now();if(!force&&t-last<5000)return;last=t;loadStaff()};
 inp.addEventListener('focus',()=>reload(true));
 inp.addEventListener('input',()=>{
  autofill();
  const id=inp.value.trim().toUpperCase().replace(/~/g,'');
  if(id&&!masterStaff.has(id))reload(false);
 });
})();
/* ============ AUTOFILL: RECIPIENT (Physical Dispatch) ============ */
(function(){
 const idEl=$('ho-pic-id'),nameEl=$('ho-pic-name');
 idEl.insertAdjacentHTML('afterend','<p id="ho-hint" class="text-[11px] mt-1 text-slate-500"></p>');
 let auto=false;
 const run=()=>{
  if(idEl.disabled)return;
  const id=idEl.value.trim().toUpperCase().replace(/~/g,''),hint=$('ho-hint');
  const clear=()=>{if(auto){nameEl.value='';auto=false}};
  if(!id){clear();hint.textContent='';hoCheck();return}
  const hit=staffDirectory().get(id);
  if(hit&&hit.r.name){nameEl.value=hit.r.name;auto=true;hint.textContent=''}
  else{clear();hint.textContent='Not in staff directory: please enter the name manually.'}
  hoCheck();
 };
 idEl.addEventListener('input',run);
 nameEl.addEventListener('input',()=>{auto=false});
})();
/* ============ AUTOFILL: REPRESENTATIVE ============ */
(function(){
 const idEl=$('wk-rid'),nameEl=$('wk-rname');
 idEl.insertAdjacentHTML('afterend','<p id="wk-hint" class="text-[11px] mt-1 text-slate-500"></p>');
 let auto=false;
 idEl.addEventListener('input',()=>{
  if(idEl.disabled)return;
  const id=idEl.value.trim().toUpperCase().replace(/~/g,''),hint=$('wk-hint');
  const clear=()=>{if(auto){nameEl.value='';auto=false}};
  if(!id){clear();hint.textContent='';return}
  const hit=staffDirectory().get(id);
  if(hit&&hit.r.name){nameEl.value=hit.r.name;auto=true;hint.textContent=''}
  else{clear();hint.textContent='Not in staff directory: please enter the name manually.'}
 });
 nameEl.addEventListener('input',()=>{auto=false});
})();
/* ============ AUTO UPPERCASE (semua input teks) ============ */
(function(){
 const skip=new Set(['l-user','l-pass','n-user','n-pass']);
 document.addEventListener('input',e=>{
  const el=e.target;
  if(!el.matches||!el.matches('input')||skip.has(el.id))return;
  if(!['text','search',''].includes(el.type))return;
  const up=el.value.toUpperCase();
  if(el.value!==up){
   const s=el.selectionStart,n=el.selectionEnd;
   el.value=up;
   try{el.setSelectionRange(s,n)}catch(_){}
  }
 },true);
})();
/* ============ REPORT TO NAME ============ */
const repName=id=>{const h=staffDirectory().get(String(id||'').toUpperCase().replace(/~/g,''));return h&&h.r.name?String(h.r.name).toUpperCase():''};
(function(){
 const rep=$('a-rep'),out=$('a-repname');
 const run=()=>{
  const id=rep.value.trim().toUpperCase().replace(/~/g,'');
  out.value=id?(repName(id)||'NOT FOUND'):'';
 };
 rep.addEventListener('input',run);
 const orig=autofill;
 autofill=function(){orig();run()};
})();
async function backfillRepNames(){
 await loadStaff();
 let n=0;
 records.forEach(r=>{if(!r.reportUnderName){const x=repName(r.reportUnder);if(x){r.reportUnderName=x;n++}}});
 await saveRecords();toast(`${n} records updated.`);
}
loadStaff();
</script>
</body>
</html>