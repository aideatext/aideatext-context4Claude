# AIdeaText conText · graph page template

The page that draws the idea graph in the side panel. Copy everything inside the `html` block below, as is, and change only the data block (`<script type="application/json" id="datos">`). See SKILL.md, section 4.

````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AIdeaText conText · Idea graph</title>
<style>
  :root { --papel:#fbf8f3; --panel:#f2eee6; --tinta:#16202b; --suave:#4e5a68; --borde:#e5dfd4;
          --azul:#0b7ec5; --rojo:#ae0025; }
  * { box-sizing: border-box; }
  html, body { margin:0; height:100%; background:var(--papel); color:var(--tinta);
               font-family: "IBM Plex Sans", system-ui, -apple-system, "Segoe UI", sans-serif; }
  .marco { display:flex; flex-direction:column; height:100%; padding:14px; gap:10px; }
  .cabeza { display:flex; align-items:center; justify-content:space-between; gap:8px; flex-wrap:wrap; }
  h1 { margin:0; font-family: Fraunces, Georgia, "Times New Roman", serif; font-weight:600; font-size:18px; }
  .interruptor { display:flex; align-items:center; gap:6px; font-size:12px; background:var(--panel);
                 border:1px solid var(--borde); border-radius:999px; padding:5px 12px; cursor:pointer; }
  .lienzo { position:relative; flex:1; min-height:320px; background:#fff; border:1px solid var(--borde);
            border-radius:12px; overflow:hidden; touch-action:none; }
  svg { width:100%; height:100%; display:block; cursor:grab; user-select:none; -webkit-user-select:none; }
  .vacio { position:absolute; inset:0; display:flex; align-items:center; justify-content:center;
           text-align:center; padding:24px; color:var(--suave); font-size:14px; }
  .vacio[hidden] { display:none; }
  .leyenda { position:absolute; left:8px; bottom:8px; display:flex; gap:6px; flex-wrap:wrap;
             font-size:11px; pointer-events:none; }
  .leyenda > span { display:flex; align-items:center; gap:5px; background:rgba(251,248,243,.92);
                  border:1px solid var(--borde); border-radius:999px; padding:2px 8px; }
  .punto { width:8px; height:8px; border-radius:50%; display:inline-block; }
  .zoom { position:absolute; right:8px; top:8px; display:flex; flex-direction:column; gap:4px; }
  .zoom button { width:28px; height:28px; border-radius:8px; border:1px solid var(--borde);
                 background:var(--papel); font-size:15px; cursor:pointer; color:var(--tinta); }
  .tarjetas { display:grid; grid-template-columns:repeat(4, 1fr); gap:8px; }
  @media (max-width: 560px) { .tarjetas { grid-template-columns:repeat(2, 1fr); } }
  .tarjeta { background:var(--panel); border:1px solid var(--borde); border-radius:8px; padding:8px 10px; }
  .tarjeta b { display:block; font-size:18px; line-height:1.2; font-family: "IBM Plex Mono", ui-monospace, monospace; }
  .tarjeta b.frase { font-size:13px; font-family:inherit; line-height:1.3; }
  .tarjeta small { display:block; font-size:11px; color:var(--suave); margin-top:2px; }
  .etiqueta { font-size:11px; font-weight:600; fill:var(--tinta); paint-order:stroke; stroke:#fff;
              stroke-width:3px; pointer-events:none; }
  .nodo { cursor:grab; }
</style>
</head>
<body>
<div class="marco">
  <div class="cabeza">
    <h1 data-t="title">AIdeaText conText · Idea graph</h1>
    <label class="interruptor"><input type="checkbox" id="mias"> <span data-t="mine">My connections</span></label>
  </div>
  <div class="lienzo" id="lienzo">
    <div class="vacio" id="vacio" hidden data-t="empty">Share your material and talk it through: your ideas will connect here.</div>
    <div class="zoom"><button id="mas">+</button><button id="menos">−</button><button id="centrar">⤢</button></div>
    <div class="leyenda">
      <span><i class="punto" data-o="material"></i><span data-t="material">From the material</span></span>
      <span><i class="punto" data-o="persona"></i><span data-t="persona">My ideas</span></span>
      <span><i class="punto" data-o="tutor"></i><span data-t="tutor">From the tutor</span></span>
    </div>
  </div>
  <div class="tarjetas">
    <div class="tarjeta"><b id="t-mias">0</b><small data-t="tMine">ideas you connected</small></div>
    <div class="tarjeta"><b id="t-enlaces">0</b><small data-t="tLinks">connections between ideas</small></div>
    <div class="tarjeta"><b id="t-central" class="frase">—</b><small data-t="tCentral">the most connected idea</small></div>
    <div class="tarjeta"><b id="t-sueltas">0%</b><small data-t="tLoose">ideas still unconnected</small></div>
  </div>
</div>

<!--
  GRAPH DATA. This is the only thing that changes each turn: the whole block,
  with every node and link of the session (earlier ones and new ones).
  - lang: "en" or "es", the language of the conversation (sets the labels).
  - nodes: key (short, stable, no spaces), label (1 to 5 words),
    type (concept | claim | evidence | example | question),
    origin (material | person | tutor)
  - links: from, to (node keys), relation (supports | contradicts | causes |
    exemplifies | relates_to | answers), origin (who made the connection)
-->
<script type="application/json" id="datos">
{
  "lang": "en",
  "nodes": [],
  "links": []
}
</script>

<script>
(function () {
  var COLOR = { material: "#4e5a68", persona: "#0b7ec5", tutor: "#ae0025" };
  var TXT = {
    en: { title: "AIdeaText conText · Idea graph", mine: "My connections", empty: "Share your material and talk it through: your ideas will connect here.",
          material: "From the material", persona: "My ideas", tutor: "From the tutor",
          tMine: "ideas you connected", tLinks: "connections between ideas", tCentral: "the most connected idea", tLoose: "ideas still unconnected",
          zin: "Zoom in", zout: "Zoom out", fit: "Fit to view",
          tipos: { concepto: "concept", afirmacion: "claim", evidencia: "evidence", ejemplo: "example", pregunta: "question" } },
    es: { title: "AIdeaText conText · Grafo de ideas", mine: "Mis conexiones", empty: "Comparte tu material y conversa: aquí verás tus ideas conectarse.",
          material: "Del material", persona: "Mis ideas", tutor: "Del tutor",
          tMine: "ideas que conectaste tú", tLinks: "conexiones entre ideas", tCentral: "la idea que más conecta", tLoose: "ideas aún sueltas",
          zin: "Acercar", zout: "Alejar", fit: "Encuadrar",
          tipos: { concepto: "concepto", afirmacion: "afirmación", evidencia: "evidencia", ejemplo: "ejemplo", pregunta: "pregunta" } }
  };
  // English and Spanish values are both accepted; inside, everything is kept in one vocabulary.
  var TIPO = { concept: "concepto", claim: "afirmacion", evidence: "evidencia", example: "ejemplo", question: "pregunta" };
  var REL = { supports: "supports", contradicts: "contradicts", causes: "causes", exemplifies: "exemplifies", relates_to: "relates to", answers: "answers",
              apoya: "apoya", contradice: "contradice", causa: "causa", ejemplifica: "ejemplifica", se_relaciona_con: "se relaciona con", responde_a: "responde a" };
  var R = 20;

  function sinAcentos(t) { return String(t || "").normalize("NFD").replace(/[\u0300-\u036f]/g, "").toLowerCase(); }
  function esc(t) { return String(t).replace(/[&<>"]/g, function (c) { return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" }[c]; }); }
  function corta(t) { t = String(t); return t.length > 26 ? t.slice(0, 25) + "…" : t; }

  /** Forma por tipo: círculo, cuadrado, rombo, triángulo y estrella de tres puntas. */
  function forma(tipo) {
    var r = R;
    switch (sinAcentos(tipo)) {
      case "afirmacion": return "M" + (-r * .85) + "," + (-r * .85) + "h" + (r * 1.7) + "v" + (r * 1.7) + "h" + (-r * 1.7) + "Z";
      case "evidencia": return "M0," + (-r * 1.15) + "L" + (r * 1.15) + ",0L0," + (r * 1.15) + "L" + (-r * 1.15) + ",0Z";
      case "ejemplo": return "M0," + (-r * 1.1) + "L" + (r * 1.05) + "," + (r * .8) + "L" + (-r * 1.05) + "," + (r * .8) + "Z";
      case "pregunta":
        // La "Y" de tres brazos, con las mismas proporciones que la app web.
        var c = -0.5, s = Math.sqrt(3) / 2, k = 1 / Math.sqrt(12), ra = Math.sqrt(r * r * 4.2 / ((k / 2 + 1) * 3));
        var x0 = ra / 2, y0 = ra * k, y1 = ra * k + ra, x2 = -x0;
        var q = [[x0, y0], [x0, y1], [x2, y1],
                 [c * x0 - s * y0, s * x0 + c * y0], [c * x0 - s * y1, s * x0 + c * y1], [c * x2 - s * y1, s * x2 + c * y1],
                 [c * x0 + s * y0, c * y0 - s * x0], [c * x0 + s * y1, c * y1 - s * x0], [c * x2 + s * y1, c * y1 - s * x2]];
        return "M" + q.map(function (v) { return v[0].toFixed(1) + "," + (v[1] - ra * k * 0.6).toFixed(1); }).join("L") + "Z";
      default: return "M" + (-r) + ",0a" + r + "," + r + " 0 1,0 " + (2 * r) + ",0a" + r + "," + r + " 0 1,0 " + (-2 * r) + ",0";
    }
  }

  var crudo = {};
  try { crudo = JSON.parse(document.getElementById("datos").textContent || "{}"); } catch (e) { crudo = {}; }
  var L = TXT[crudo["lang"] === "es" ? "es" : "en"];
  document.documentElement.setAttribute("lang", crudo["lang"] === "es" ? "es" : "en");
  Array.prototype.forEach.call(document.querySelectorAll("[data-t]"), function (el) { el.textContent = L[el.getAttribute("data-t")]; });
  document.title = L.title;
  document.getElementById("mas").setAttribute("title", L.zin);
  document.getElementById("menos").setAttribute("title", L.zout);
  document.getElementById("centrar").setAttribute("title", L.fit);
  var origenOk = function (o) { o = sinAcentos(o); return (o === "estudiante" || o === "person") ? "persona" : (COLOR[o] ? o : "material"); };
  var tipoOk = function (t) { t = sinAcentos(t || "concept"); return TIPO[t] || t; };
  var nodos = (crudo["nodes"] || crudo["nodos"] || []).map(function (n, i) {
    var k = n ? (n["key"] != null ? n["key"] : n["k"]) : null;
    return k == null ? null : { k: String(k), etiqueta: String(n["label"] || n["etiqueta"] || k), tipo: tipoOk(n["type"] || n["tipo"]), origen: origenOk(n["origin"] || n["origen"]), i: i };
  }).filter(Boolean);
  var porClave = {};
  nodos.forEach(function (n) { porClave[n.k] = n; });
  var enlaces = (crudo["links"] || crudo["enlaces"] || []).map(function (e) {
    if (!e) return null;
    var de = porClave[e["from"] != null ? e["from"] : e["de"]], a = porClave[e["to"] != null ? e["to"] : e["a"]];
    if (!de || !a || de === a) return null;
    var rel = String(e["relation"] || e["relacion"] || "relates_to");
    return { de: de, a: a, relacion: REL[rel] || rel.replace(/_/g, " "), origen: origenOk(e["origin"] || e["origen"]) };
  }).filter(Boolean);

  // Indicadores, calculados de los datos: no dependen de que nadie los cuente a mano.
  var grado = {};
  nodos.forEach(function (n) { grado[n.k] = 0; });
  enlaces.forEach(function (e) { grado[e.de.k]++; grado[e.a.k]++; });
  var central = null;
  nodos.forEach(function (n) { if (grado[n.k] > 0 && (!central || grado[n.k] > grado[central.k])) central = n; });
  var sueltas = nodos.filter(function (n) { return grado[n.k] === 0; }).length;
  document.getElementById("t-mias").textContent = nodos.filter(function (n) { return n.origen === "persona"; }).length;
  document.getElementById("t-enlaces").textContent = enlaces.length;
  document.getElementById("t-central").textContent = central ? central.etiqueta : "—";
  document.getElementById("t-sueltas").textContent = nodos.length ? Math.round(100 * sueltas / nodos.length) + "%" : "0%";
  Array.prototype.forEach.call(document.querySelectorAll(".punto"), function (el) { el.setAttribute("style", "background:" + COLOR[el.getAttribute("data-o")]); });

  var lienzo = document.getElementById("lienzo");
  if (!nodos.length) { document.getElementById("vacio").hidden = false; return; }

  // Dibujo: el SVG se arma como texto, una sola vez.
  var defs = Object.keys(COLOR).map(function (o) {
    return '<marker id="flecha-' + o + '" viewBox="0 -5 10 10" refX="' + (R + 8) + '" refY="0" orient="auto" markerWidth="6" markerHeight="6"><path d="M0,-5L10,0L0,5" fill="' + COLOR[o] + '"/></marker>';
  }).join("");
  var htmlEnlaces = enlaces.map(function (e, j) {
    return '<line data-e="' + j + '" stroke="' + COLOR[e.origen] + '" stroke-opacity=".6" stroke-width="1.8" marker-end="url(#flecha-' + e.origen + ')"><title>' + esc(e.de.etiqueta + " → " + e.relacion + " → " + e.a.etiqueta) + '</title></line>';
  }).join("");
  var htmlNodos = nodos.map(function (n, j) {
    return '<g class="nodo" data-n="' + j + '"><path d="' + forma(n.tipo) + '" fill="#fff" stroke="' + COLOR[n.origen] + '" stroke-width="2.6"/>' +
      '<text class="etiqueta" text-anchor="middle" dy="' + (R + 15) + '">' + esc(corta(n.etiqueta)) + '</text>' +
      '<title>' + esc(n.etiqueta + "\n" + (L.tipos[n.tipo] || n.tipo) + " · " + L[n.origen]) + '</title></g>';
  }).join("");
  var contenedor = document.createElement("div");
  contenedor.innerHTML = '<svg id="grafo"><defs>' + defs + '</defs><g id="vista">' + htmlEnlaces + htmlNodos + '</g></svg>';
  var svg = contenedor.firstChild;
  lienzo.insertBefore(svg, lienzo.firstChild);
  var vista = svg.querySelector("#vista");
  var lineas = svg.querySelectorAll("line");
  var grupos = svg.querySelectorAll("g.nodo");

  // Disposición por fuerzas: repulsión entre nodos, resortes en los enlaces y un tirón suave al centro.
  var ancho = lienzo.clientWidth || 600, alto = lienzo.clientHeight || 420;
  nodos.forEach(function (n, i) {
    var a = i * 2.39996, r = 40 + 18 * Math.sqrt(i);
    n.x = ancho / 2 + r * Math.cos(a); n.y = alto / 2 + r * Math.sin(a); n.vx = 0; n.vy = 0;
  });
  var calor = 1, arrastrado = null;
  function paso() {
    var i, j, a, b, dx, dy, d2, d, f;
    for (i = 0; i < nodos.length; i++) {
      a = nodos[i];
      for (j = i + 1; j < nodos.length; j++) {
        b = nodos[j]; dx = b.x - a.x; dy = b.y - a.y; d2 = dx * dx + dy * dy || 0.01; d = Math.sqrt(d2);
        f = 9000 / d2; if (d < 95) f += (95 - d) * 0.6;
        a.vx -= f * dx / d; a.vy -= f * dy / d; b.vx += f * dx / d; b.vy += f * dy / d;
      }
    }
    enlaces.forEach(function (e) {
      dx = e.a.x - e.de.x; dy = e.a.y - e.de.y; d = Math.sqrt(dx * dx + dy * dy) || 0.01;
      f = (d - 140) * 0.04;
      e.de.vx += f * dx / d; e.de.vy += f * dy / d; e.a.vx -= f * dx / d; e.a.vy -= f * dy / d;
    });
    nodos.forEach(function (n) {
      n.vx += (ancho / 2 - n.x) * 0.004; n.vy += (alto / 2 - n.y) * 0.004;
      if (n === arrastrado) { n.vx = 0; n.vy = 0; return; }
      var tope = 30 * calor + 2;
      n.vx = Math.max(-tope, Math.min(tope, n.vx * 0.55)); n.vy = Math.max(-tope, Math.min(tope, n.vy * 0.55));
      n.x += n.vx; n.y += n.vy;
    });
    calor *= 0.985;
  }
  function pinta() {
    enlaces.forEach(function (e, j) {
      var l = lineas[j];
      l.setAttribute("x1", e.de.x.toFixed(1)); l.setAttribute("y1", e.de.y.toFixed(1));
      l.setAttribute("x2", e.a.x.toFixed(1)); l.setAttribute("y2", e.a.y.toFixed(1));
    });
    nodos.forEach(function (n, j) { grupos[j].setAttribute("transform", "translate(" + n.x.toFixed(1) + "," + n.y.toFixed(1) + ")"); });
  }

  // Encuadre, zoom y arrastre del lienzo.
  var vx = 0, vy = 0, escala = 1;
  function aplicaVista() { vista.setAttribute("transform", "translate(" + vx + "," + vy + ") scale(" + escala + ")"); }
  function encuadra() {
    var minX = Infinity, minY = Infinity, maxX = -Infinity, maxY = -Infinity;
    nodos.forEach(function (n) { minX = Math.min(minX, n.x); minY = Math.min(minY, n.y); maxX = Math.max(maxX, n.x); maxY = Math.max(maxY, n.y); });
    var m = 60, w = (maxX - minX) + 2 * m, h = (maxY - minY) + 2 * m + 20;
    escala = Math.min(1.4, Math.min(ancho / w, alto / h));
    vx = ancho / 2 - escala * (minX + maxX) / 2; vy = alto / 2 - escala * ((minY + maxY) / 2 + 10);
    aplicaVista();
  }
  function zoomEn(factor, px, py) {
    var nueva = Math.max(0.25, Math.min(4, escala * factor));
    vx = px - (px - vx) * nueva / escala; vy = py - (py - vy) * nueva / escala; escala = nueva; aplicaVista();
  }
  svg.addEventListener("wheel", function (ev) {
    ev.preventDefault(); var c = svg.getBoundingClientRect();
    zoomEn(ev.deltaY < 0 ? 1.12 : 1 / 1.12, ev.clientX - c.x, ev.clientY - c.y);
  }, { passive: false });
  document.getElementById("mas").onclick = function () { zoomEn(1.2, ancho / 2, alto / 2); };
  document.getElementById("menos").onclick = function () { zoomEn(1 / 1.2, ancho / 2, alto / 2); };
  document.getElementById("centrar").onclick = encuadra;

  var paneo = null;
  function aMundo(ev) { var c = svg.getBoundingClientRect(); return { x: (ev.clientX - c.x - vx) / escala, y: (ev.clientY - c.y - vy) / escala }; }
  svg.addEventListener("pointerdown", function (ev) {
    var g = ev.target.closest ? ev.target.closest("g.nodo") : null;
    svg.setPointerCapture(ev.pointerId);
    if (g) { arrastrado = nodos[+g.getAttribute("data-n")]; calor = Math.max(calor, 0.3); animar(); }
    else { paneo = { x: ev.clientX - vx, y: ev.clientY - vy }; }
  });
  svg.addEventListener("pointermove", function (ev) {
    if (arrastrado) { var p = aMundo(ev); arrastrado.x = p.x; arrastrado.y = p.y; }
    else if (paneo) { vx = ev.clientX - paneo.x; vy = ev.clientY - paneo.y; aplicaVista(); }
  });
  function suelta() { arrastrado = null; paneo = null; }
  svg.addEventListener("pointerup", suelta);
  svg.addEventListener("pointercancel", suelta);

  // Mis conexiones: solo lo azul.
  document.getElementById("mias").addEventListener("change", function (ev) {
    var solo = ev.target.checked;
    nodos.forEach(function (n, j) { grupos[j].setAttribute("opacity", !solo || n.origen === "persona" ? "1" : "0.08"); });
    enlaces.forEach(function (e, j) { lineas[j].setAttribute("opacity", !solo || e.origen === "persona" ? "1" : "0.05"); });
  });

  // Se calcula una disposición estable antes del primer dibujo y luego se anima lo que quede.
  for (var t = 0; t < 220; t++) paso();
  pinta(); encuadra();
  var corriendo = false;
  function animar() {
    if (corriendo) return; corriendo = true;
    (function cuadro() {
      paso(); pinta();
      if (calor > 0.02 || arrastrado) requestAnimationFrame(cuadro); else corriendo = false;
    })();
  }
  animar();
  if (typeof ResizeObserver === "function") {
    new ResizeObserver(function () { ancho = lienzo.clientWidth || ancho; alto = lienzo.clientHeight || alto; encuadra(); }).observe(lienzo);
  }
})();
</script>
</body>
</html>
````
