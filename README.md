<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Calculator</title>
<meta name="description" content="A simple, fast online calculator with history and keyboard support.">
<style>
  :root{
    --bg:#eef0f6; --card:#ffffff; --text:#1f2430; --muted:#7a8191;
    --key:#f1f3f9; --key-hover:#e4e7f1; --op:#e0e7ff; --op-text:#4338ca;
    --accent:#4f46e5; --accent-text:#fff; --danger:#fee2e2; --danger-text:#b91c1c; --line:#e5e7eb;
  }
  @media (prefers-color-scheme: dark){
    :root{
      --bg:#0f1115; --card:#181b22; --text:#e8eaf0; --muted:#9aa1b0;
      --key:#222633; --key-hover:#2c3142; --op:#262a52; --op-text:#a5b4fc;
      --accent:#6366f1; --danger:#3b1d1f; --danger-text:#fca5a5; --line:#2a2f3a;
    }
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  body{margin:0;min-height:100vh;display:flex;align-items:center;justify-content:center;
    background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;padding:16px}
  .wrap{display:flex;gap:16px;flex-wrap:wrap;justify-content:center;width:100%;max-width:760px}
  .calc,.hist{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:16px;box-shadow:0 10px 30px rgba(0,0,0,.08)}
  .calc{width:100%;max-width:360px}
  .hist{width:100%;max-width:360px;display:flex;flex-direction:column;max-height:560px}
  .screen{background:var(--key);border-radius:14px;padding:14px 16px;margin-bottom:14px;text-align:right;min-height:96px;
    display:flex;flex-direction:column;justify-content:flex-end;overflow:hidden}
  .expr{color:var(--muted);font-size:1.05rem;min-height:1.4em;word-break:break-all}
  .result{font-size:2.4rem;font-weight:700;min-height:1.2em;word-break:break-all;line-height:1.15}
  .result.err{color:var(--danger-text);font-size:1.5rem}
  .keys{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
  button{font:inherit;font-size:1.25rem;font-weight:600;border:none;border-radius:14px;padding:16px 0;cursor:pointer;
    background:var(--key);color:var(--text);transition:transform .05s, background .15s}
  button:hover{background:var(--key-hover)}
  button:active{transform:scale(.95)}
  button.op{background:var(--op);color:var(--op-text)}
  button.eq{background:var(--accent);color:var(--accent-text);grid-row:span 2}
  button.clr{background:var(--danger);color:var(--danger-text)}
  button.zero{grid-column:span 2}
  .hist h2{margin:0 0 10px;font-size:1rem;display:flex;justify-content:space-between;align-items:center}
  .hist h2 button{font-size:.75rem;padding:5px 10px;border-radius:8px}
  .list{overflow:auto;flex:1}
  .item{padding:10px;border-radius:10px;cursor:pointer;text-align:right}
  .item:hover{background:var(--key)}
  .item .e{color:var(--muted);font-size:.85rem;word-break:break-all}
  .item .r{font-size:1.2rem;font-weight:700}
  .none{color:var(--muted);font-size:.9rem;text-align:center;padding:20px 0}
</style>
</head>
<body>
<div class="wrap">
  <div class="calc">
    <div class="screen">
      <div class="expr" id="expr"></div>
      <div class="result" id="result">0</div>
    </div>
    <div class="keys" id="keys">
      <button class="clr" data-k="C">C</button>
      <button class="op" data-k="(">(</button>
      <button class="op" data-k=")">)</button>
      <button class="op" data-k="÷">÷</button>

      <button data-k="7">7</button>
      <button data-k="8">8</button>
      <button data-k="9">9</button>
      <button class="op" data-k="×">×</button>

      <button data-k="4">4</button>
      <button data-k="5">5</button>
      <button data-k="6">6</button>
      <button class="op" data-k="-">−</button>

      <button data-k="1">1</button>
      <button data-k="2">2</button>
      <button data-k="3">3</button>
      <button class="op" data-k="+">+</button>

      <button data-k="%" class="op">%</button>
      <button data-k="0">0</button>
      <button data-k=".">.</button>
      <button data-k="⌫" class="op">⌫</button>

      <button class="eq" data-k="=" style="grid-column:1 / -1;grid-row:auto">=</button>
    </div>
  </div>

  <div class="hist">
    <h2>History <button id="clearHist">Clear</button></h2>
    <div class="list" id="list"></div>
  </div>
</div>

<script>
const $ = id => document.getElementById(id);
let expr = "";
let justEvaluated = false;
let history = [];
try{ history = JSON.parse(localStorage.getItem("calc-history")||"[]"); }catch(e){}

/* ---------- Safe expression parser (no eval) ---------- */
function evaluate(src){
  const tokens = src.match(/\d+\.?\d*|\.\d+|[+\-×÷()%]/g) || [];
  if(tokens.join("") !== src.replace(/\s+/g,"")) throw new Error("Invalid");
  let i = 0;
  const peek = () => tokens[i];
  const next = () => tokens[i++];

  function parseExpr(){
    let v = parseTerm();
    while(peek()==="+" || peek()==="-"){
      const op = next(); const r = parseTerm();
      v = op==="+" ? v + r : v - r;
    }
    return v;
  }
  function parseTerm(){
    let v = parseUnary();
    while(peek()==="×" || peek()==="÷"){
      const op = next(); const r = parseUnary();
      if(op==="÷"){ if(r===0) throw new Error("Can't divide by 0"); v = v / r; }
      else v = v * r;
    }
    return v;
  }
  function parseUnary(){
    if(peek()==="-"){ next(); return -parseUnary(); }
    if(peek()==="+"){ next(); return parseUnary(); }
    return parsePostfix();
  }
  function parsePostfix(){
    let v = parseAtom();
    while(peek()==="%"){ next(); v = v/100; }
    return v;
  }
  function parseAtom(){
    const t = next();
    if(t===undefined) throw new Error("Incomplete");
    if(t==="("){
      const v = parseExpr();
      if(next()!==")") throw new Error("Missing )");
      return v;
    }
    const n = parseFloat(t);
    if(isNaN(n)) throw new Error("Invalid");
    return n;
  }
  const out = parseExpr();
  if(i < tokens.length) throw new Error("Invalid");
  return out;
}
function clean(n){
  if(!isFinite(n)) throw new Error("Too large");
  const r = parseFloat(n.toPrecision(12));
  return Math.abs(r) >= 1e15 || (Math.abs(r) < 1e-9 && r !== 0) ? r.toExponential(6) : String(r);
}
function balanced(s){
  let o=(s.match(/\(/g)||[]).length, c=(s.match(/\)/g)||[]).length;
  return s + ")".repeat(Math.max(0,o-c));
}

/* ---------- UI ---------- */
function show(){
  $("expr").textContent = expr;
  const res = $("result"); res.classList.remove("err");
  if(!expr){ res.textContent = "0"; return; }
  try{ res.textContent = clean(evaluate(balanced(expr))); }
  catch(e){ /* keep last good preview while typing */ if(/^[\d.]+$/.test(expr)) res.textContent = expr; }
}
function press(k){
  const last = expr.slice(-1);
  const isOp = c => "+-×÷".includes(c);
  if(k==="C"){ expr=""; justEvaluated=false; return show(); }
  if(k==="⌫"){ expr = expr.slice(0,-1); justEvaluated=false; return show(); }
  if(k==="="){
    if(!expr) return;
    try{
      const full = balanced(expr);
      const r = clean(evaluate(full));
      history.unshift({e:full, r}); history = history.slice(0,50);
      try{ localStorage.setItem("calc-history", JSON.stringify(history)); }catch(e){}
      $("expr").textContent = full + " =";
      $("result").textContent = r;
      expr = r; justEvaluated = true; renderHist();
    }catch(e){
      $("result").textContent = e.message; $("result").classList.add("err");
    }
    return;
  }
  if(/\d/.test(k) || k==="."){
    if(justEvaluated){ expr=""; justEvaluated=false; }
    if(k==="."){
      const cur = expr.split(/[+\-×÷()%]/).pop();
      if(cur.includes(".")) return;
      if(cur==="") expr += "0";
    }
    if(last===")" || last==="%") expr += "×";
    expr += k;
  } else if(isOp(k)){
    justEvaluated = false;
    if(!expr){ if(k==="-") expr="-"; return show(); }
    if(isOp(last)){
      if(k==="-" && (last==="×"||last==="÷")) expr += k;
      else expr = expr.slice(0,-1) + k;
    } else if(last==="("){ if(k==="-") expr += k; }
    else expr += k;
  } else if(k==="%"){
    justEvaluated = false;
    if(/[\d)%]/.test(last)) expr += "%";
  } else if(k==="("){
    if(justEvaluated){ expr=""; justEvaluated=false; }
    if(/[\d)%]/.test(last)) expr += "×";
    expr += "(";
  } else if(k===")"){
    const o=(expr.match(/\(/g)||[]).length, c=(expr.match(/\)/g)||[]).length;
    if(o>c && /[\d)%]/.test(last)) expr += ")";
  }
  show();
}
function renderHist(){
  $("list").innerHTML = history.length ? history.map((h,idx)=>
    `<div class="item" data-i="${idx}"><div class="e">${h.e.replace(/</g,"&lt;")} =</div><div class="r">${h.r}</div></div>`
  ).join("") : '<div class="none">No calculations yet</div>';
}

$("keys").addEventListener("click", e=>{ const b=e.target.closest("button"); if(b) press(b.dataset.k); });
$("list").addEventListener("click", e=>{
  const it=e.target.closest(".item"); if(!it) return;
  expr = history[+it.dataset.i].r; justEvaluated = true; show();
});
$("clearHist").onclick = ()=>{ history=[]; try{localStorage.removeItem("calc-history");}catch(e){} renderHist(); };

document.addEventListener("keydown", e=>{
  if(e.ctrlKey || e.metaKey || e.altKey) return;
  const k = e.key;
  if(/^[0-9.]$/.test(k)) press(k);
  else if(k==="+"||k==="-"||k==="("||k===")"||k==="%") press(k);
  else if(k==="*"||k==="x"||k==="X") press("×");
  else if(k==="/"){ e.preventDefault(); press("÷"); }
  else if(k==="Enter"||k==="="){ e.preventDefault(); press("="); }
  else if(k==="Backspace") press("⌫");
  else if(k==="Escape"||k==="Delete") press("C");
});

renderHist(); show();
</script>
</body>
</html>
