/* Wake Up Theme: 5+1 Konfigurator und Finder */
(function () {
  'use strict';
  if (window.WUTools) return; window.WUTools = true;
  var doc = document, W = window.WU || {};
  var fmt = new Intl.NumberFormat('de-AT', { style: 'currency', currency: W.currency || 'EUR' });
  function money(c) { return fmt.format(c / 100); }
  function esc(s) { return String(s == null ? '' : s).replace(/[&<>"']/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]; }); }
  function json(sel) { var e = doc.querySelector(sel); try { return e ? JSON.parse(e.textContent) : null; } catch (x) { return null; } }
  function addToCart(items, btn) {
    if (btn) btn.disabled = true;
    return fetch((W.routes && W.routes.cartAdd) || '/cart/add.js', { method: 'POST', headers: { 'Content-Type': 'application/json', Accept: 'application/json' }, body: JSON.stringify({ items: items }) })
      .then(function (r) { if (!r.ok) throw new Error('cart'); return r.json(); })
      .then(function () { var o = doc.querySelector('[data-cart-open]'); if (o) o.click(); })
      .catch(function () { window.alert((W.t && W.t.error) || 'Fehler'); })
      .then(function () { if (btn) btn.disabled = false; });
  }

  /* ---------- 5+1 Konfigurator ---------- */
  (function () {
    var root = doc.querySelector('[data-builder]'); if (!root) return;
    var S = json('[data-builder-text]') || {}, need = Number(root.getAttribute('data-need')) || 6, side = doc.getElementById('b-side'), KEY = 'wu_karton';
    var picks = []; try { picks = JSON.parse(localStorage.getItem(KEY) || '[]') || []; } catch (e) {}
    var valid = {}; Array.prototype.forEach.call(root.querySelectorAll('[data-pick]'), function (b) { valid[b.getAttribute('data-pick')] = b; });
    picks = picks.filter(function (p) { return valid[p.id]; }).slice(0, need);
    function save() { try { localStorage.setItem(KEY, JSON.stringify(picks)); } catch (e) {} }
    function render() {
      var n = picks.length, sum = picks.reduce(function (s, p) { return s + p.price; }, 0), free = n === need ? Math.round(sum / need) : 0, h = '';
      for (var i = 0; i < need; i++) {
        var p = picks[i], last = i === need - 1;
        if (p) h += '<button type="button" class="slot filled' + (last ? ' free' : '') + '" data-unpick="' + i + '" aria-label="Entfernen: ' + esc(p.title) + '"><img src="' + esc(p.img) + '" alt=""><span class="x">×</span>' + (last ? '<span class="tag">Gratis</span>' : '') + '</button>';
        else h += '<div class="slot empty' + (last ? ' free' : '') + '">' + (last ? '<span class="plus"><b>+1</b><em>gratis</em></span>' : (i + 1)) + '</div>';
      }
      var status = n === 0 ? S.status_start : n < need - 1 ? String(S.status_more || '').replace('{n}', need - 1 - n) : n === need - 1 ? S.status_free : S.status_done;
      side.innerHTML = '<div class="karton"><div class="karton-top"><span>' + esc(S.box_title) + '</span><em>' + n + ' / ' + need + '</em></div><div class="slots">' + h + '</div></div>' +
        '<p class="b-status">' + esc(status) + '</p><p class="b-sum">' + esc(S.hint) + '</p>' +
        '<div class="b-row"><span>' + esc(S.sum_label) + '</span><span>' + money(sum) + '</span></div>' +
        (free ? '<div class="b-row save"><span>' + esc(S.free_label) + '</span><span>− ' + money(free) + '</span></div><p class="b-note">' + esc(S.free_note) + '</p>' : '') +
        '<button type="button" class="btn light block" data-builder-add' + (n < need ? ' disabled' : '') + '>' + esc(S.add_label) + '</button>';
      var counts = {}; picks.forEach(function (p) { counts[p.id] = (counts[p.id] || 0) + 1; });
      Object.keys(valid).forEach(function (id) {
        var b = valid[id], card = b.closest('.card'), c = counts[id] || 0, badge = card.querySelector('.n');
        b.disabled = n >= need; b.textContent = n === need - 1 ? S.pick_free_label : S.pick_label;
        card.classList.toggle('picked', !!c);
        if (c) { if (!badge) { badge = doc.createElement('span'); badge.className = 'n'; card.insertBefore(badge, card.firstChild); } badge.textContent = c + '×'; } else if (badge) badge.remove();
      });
    }
    root.addEventListener('click', function (ev) {
      var t = ev.target, el;
      if ((el = t.closest('[data-pick]'))) { if (picks.length < need) { picks.push({ id: el.getAttribute('data-pick'), price: Number(el.getAttribute('data-price')), title: el.getAttribute('data-title'), img: el.getAttribute('data-img') }); save(); render(); } }
      else if ((el = t.closest('[data-unpick]'))) { picks.splice(Number(el.getAttribute('data-unpick')), 1); save(); render(); }
      else if ((el = t.closest('[data-b-vendor]'))) {
        var v = el.getAttribute('data-b-vendor');
        Array.prototype.forEach.call(root.querySelectorAll('[data-b-vendor]'), function (b) { b.classList.toggle('on', b === el); });
        Array.prototype.forEach.call(root.querySelectorAll('[data-b-card]'), function (c) { c.hidden = !!v && c.getAttribute('data-vendor') !== v; });
      }
      else if ((el = t.closest('[data-builder-add]'))) {
        var q = {}; picks.forEach(function (p) { q[p.id] = (q[p.id] || 0) + 1; });
        addToCart(Object.keys(q).map(function (id) { return { id: Number(id), quantity: q[id] }; }), el).then(function () { picks = []; save(); render(); });
      }
    });
    render();
  })();

  /* ---------- Finder ---------- */
  (function () {
    var box = doc.querySelector('[data-finder]'); if (!box) return;
    var kind = box.getAttribute('data-finder'), P = json('[data-finder-products]') || [], L = json('[data-finder-text]') || {};
    var Q = kind === 'kaffee' ? [
      { q: 'Wie trinkst du deinen Kaffee am liebsten?', a: [['pur', 'Als Espresso, pur', 'Kurz, dicht, ohne Milch'], ['milch', 'Mit Milch', 'Cappuccino, Latte, Flat White'], ['beides', 'Mal so, mal so', 'Je nach Tageszeit']] },
      { q: 'Welcher Geschmack spricht dich an?', a: [['kraeftig', 'Kräftig und schokoladig', 'Viel Körper, dichte Crema'], ['ausgewogen', 'Ausgewogen und nussig', 'Rund, mit Haselnuss und Mandel'], ['fein', 'Fein und aromatisch', 'Viel Arabica, etwas Frucht']] },
      { q: 'Wie hältst du es mit Koffein?', a: [['normal', 'Ganz normal', 'So wie er kommt'], ['viel', 'Je mehr, desto besser', 'Reine Robusta-Mischungen'], ['ohne', 'Lieber ohne', 'Entkoffeiniert']] }
    ] : [
      { q: 'Wie oft machst du Milchschaum?', a: [['selten', 'Selten bis nie', 'Ich trinke vor allem Espresso'], ['oft', 'Regelmäßig', 'Cappuccino gehört dazu'], ['hebel', 'Egal, ich will das Handwerk', 'Hebel ziehen statt Knopf drücken']] },
      { q: 'Was darf die Maschine kosten?', a: [['1300', 'Bis rund € 1.300', 'Solider Einstieg'], ['2000', 'Bis rund € 2.000', 'Mehr Komfort'], ['max', 'Preis ist zweitrangig', 'Einmal kaufen, lange behalten']] }
    ];
    var st = { step: 0, ans: [] };
    function coffee() {
      var a = st.ans, list = P.slice(), why = [];
      if (a[2] === 'ohne') { list = list.filter(function (c) { return /Dek/i.test(c.title); }); why.push('du entkoffeiniert trinken möchtest'); }
      else if (a[2] === 'viel') { list = list.filter(function (c) { return c.arabica === 0; }); why.push('du viel Koffein möchtest und reine Robusta-Mischungen am meisten davon haben'); }
      else {
        list = list.filter(function (c) { return !/Dek/i.test(c.title); });
        var target = a[1] === 'kraeftig' ? 8 : a[1] === 'ausgewogen' ? 5 : 3;
        if (a[0] === 'milch') { target = Math.min(10, target + 1); why.push('ein Kaffee für Milchgetränke etwas kräftiger sein darf'); }
        why.unshift('du es ' + (a[1] === 'kraeftig' ? 'kräftig und schokoladig' : a[1] === 'ausgewogen' ? 'ausgewogen und nussig' : 'fein und aromatisch') + ' magst');
        list.sort(function (x, y) { return Math.abs(x.intensity - target) - Math.abs(y.intensity - target) || x.price - y.price; });
      }
      return { list: list.slice(0, 3), why: why.join(' und ') };
    }
    function machine() {
      var a = st.ans, key, why;
      if (a[0] === 'hebel') { key = 'hebel'; why = 'du das Handwerk suchst. Bei der Hebelmaschine baust du den Druck selbst auf'; }
      else if (a[0] === 'selten') { key = a[1] === '1300' ? 'einkreiser_budget' : 'einkreiser'; why = 'du vor allem Espresso trinkst. Ein Einkreiser ist dafür kompakt und unkompliziert'; }
      else if (a[1] === 'max') { key = 'dualboiler'; why = 'du regelmäßig Milch schäumst. Ein Dualboiler hält Brühtemperatur und Dampf getrennt stabil'; }
      else { key = 'zweikreiser'; why = 'du regelmäßig Milch schäumst. Mit einem Zweikreiser beziehst du Espresso und schäumst gleichzeitig'; }
      var p = P.filter(function (x) { return x.key === key; })[0] || (key === 'einkreiser_budget' ? P.filter(function (x) { return x.key === 'einkreiser'; })[0] : null) || P[0];
      return { list: p ? [p] : [], why: why };
    }
    function mini(p) { return '<article class="card"><a class="card-media" href="' + esc(p.url) + '" tabindex="-1" aria-hidden="true"><img src="' + esc(p.img) + '" alt="" loading="lazy"></a><div class="card-body"><span class="vendor">' + esc(p.vendor) + '</span><a class="card-title" href="' + esc(p.url) + '">' + esc(p.title) + '</a><div class="card-buy"><span class="price">' + money(p.price) + '</span></div></div></article>'; }
    function render() {
      if (st.step < Q.length) {
        var q = Q[st.step];
        box.innerHTML = '<p class="count">Frage ' + (st.step + 1) + ' von ' + Q.length + '</p><div class="prog"><b style="width:' + Math.round(st.step / Q.length * 100) + '%"></b></div><h2>' + esc(q.q) + '</h2><div class="answers">' +
          q.a.map(function (x) { return '<button type="button" class="answer" data-answer="' + x[0] + '"><b>' + esc(x[1]) + '</b><span>' + esc(x[2]) + '</span></button>'; }).join('') + '</div>' +
          (st.step ? '<p style="margin-top:18px"><button type="button" class="tool" data-f-back>Zurück</button></p>' : '');
        return;
      }
      var r = kind === 'kaffee' ? coffee() : machine(), p = r.list[0];
      if (!p) { box.innerHTML = '<div class="empty">Dazu haben wir gerade nichts Passendes.<br><br><button type="button" class="btn sm" data-f-reset>Neu starten</button></div>'; return; }
      var over = kind !== 'kaffee' && st.ans[1] !== 'max' && p.price > (Number(st.ans[1]) + 300) * 100;
      box.innerHTML = '<div class="prog"><b style="width:100%"></b></div><h2>Unsere Empfehlung</h2><div class="result"><img src="' + esc(p.img) + '" alt="" width="400" height="400"><div><span class="vendor">' + esc(p.vendor) + '</span><h3 style="font-size:1.6rem">' + esc(p.title) + '</h3>' +
        '<p class="why">Weil ' + esc(r.why) + '. ' + esc(p.text) + (over ? ' Sie liegt über deinem Rahmen, ruf uns an, dann suchen wir gemeinsam eine Alternative.' : '') + '</p><p class="price" style="margin-bottom:14px">' + money(p.price) + (kind === 'kaffee' ? ' <small>/ kg</small>' : '') + '</p>' +
        '<div style="display:flex;flex-wrap:wrap;gap:10px">' + (kind === 'kaffee'
          ? '<button type="button" class="btn sm" data-f-add="' + p.id + '">In den Warenkorb</button>' + (L.builder ? '<a class="btn sm ghost" href="' + esc(L.builder) + '">Zum 5+1 Karton</a>' : '') + '<a class="btn sm ghost" href="' + esc(p.url) + '">Details</a>'
          : '<a class="btn sm" href="' + esc(p.url) + '">Maschine ansehen</a>' + (L.contact ? '<a class="btn sm ghost" href="' + esc(L.contact) + '">Beratung anfragen</a>' : '')) + '</div></div></div>' +
        (r.list.length > 1 ? '<h3 style="margin:32px 0 14px">Auch passend</h3><div class="grid" style="grid-template-columns:repeat(2,minmax(0,1fr))">' + r.list.slice(1).map(mini).join('') + '</div>' : '') +
        '<p style="margin-top:24px"><button type="button" class="tool" data-f-reset>Neu starten</button></p>';
      var h = box.querySelector('h2'); if (h) { h.setAttribute('tabindex', '-1'); h.focus(); }
    }
    box.addEventListener('click', function (ev) {
      var t = ev.target, el;
      if ((el = t.closest('[data-answer]'))) { st.ans[st.step] = el.getAttribute('data-answer'); st.step++; render(); }
      else if (t.closest('[data-f-back]')) { st.step = Math.max(0, st.step - 1); render(); }
      else if (t.closest('[data-f-reset]')) { st = { step: 0, ans: [] }; render(); }
      else if ((el = t.closest('[data-f-add]'))) { addToCart([{ id: Number(el.getAttribute('data-f-add')), quantity: 1 }], el); }
    });
    render();
  })();
})();
