/* Wake Up Theme: Leisten, Slider, Menü, Warenkorb, Produktseite, Filter */
(function () {
  'use strict';
  var W = window.WU || {}, T = W.t || {}, doc = document, body = doc.body;
  var $ = function (s, r) { return (r || doc).querySelector(s); }, $$ = function (s, r) { return Array.prototype.slice.call((r || doc).querySelectorAll(s)); };
  var fmt = new Intl.NumberFormat('de-AT', { style: 'currency', currency: W.currency || 'EUR' });
  function money(c) { return fmt.format(c / 100); }
  function esc(s) { return String(s == null ? '' : s).replace(/[&<>"']/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]; }); }
  var reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  /* Karussell: Ankündigungsleiste */
  (function () {
    var bar = doc.getElementById('bar'); if (!bar) return;
    var ps = $$('.bar-in p', bar), i = 0, hold = false, timer, x0 = null; if (ps.length < 2) return;
    var ms = Number(bar.getAttribute('data-interval')) || 5000;
    function go(n) { ps[i].classList.remove('on'); i = (n + ps.length) % ps.length; ps[i].classList.add('on'); }
    function run() { clearInterval(timer); timer = setInterval(function () { if (!hold && !doc.hidden) go(i + 1); }, ms); }
    bar.addEventListener('click', function (ev) { var b = ev.target.closest('[data-bar]'); if (!b) return; go(i + (b.getAttribute('data-bar') === 'next' ? 1 : -1)); run(); });
    ['mouseenter', 'focusin'].forEach(function (e) { bar.addEventListener(e, function () { hold = true; }); });
    ['mouseleave', 'focusout'].forEach(function (e) { bar.addEventListener(e, function () { hold = false; }); });
    bar.addEventListener('touchstart', function (ev) { x0 = ev.touches[0].clientX; }, { passive: true });
    bar.addEventListener('touchend', function (ev) { if (x0 === null) return; var dx = ev.changedTouches[0].clientX - x0; x0 = null; if (Math.abs(dx) > 40) { go(i + (dx < 0 ? 1 : -1)); run(); } }, { passive: true });
    run();
  })();

  /* Karussell: Hero */
  (function () {
    var hs = doc.getElementById('hs'); if (!hs) return;
    var slides = $$('.hs-slide', hs), dots = $$('[data-hs-i]'), i = 0, hold = false, timer; if (slides.length < 2) return;
    var ms = Number(hs.getAttribute('data-interval')) || 7000;
    function go(n) { i = (n + slides.length) % slides.length; hs.scrollTo({ left: slides[i].offsetLeft, behavior: reduce ? 'auto' : 'smooth' }); dots.forEach(function (d, k) { d.classList.toggle('on', k === i); }); }
    function run() { clearInterval(timer); if (reduce) return; timer = setInterval(function () { if (!hold && !doc.hidden) go(i + 1); }, ms); }
    doc.addEventListener('click', function (ev) { var a = ev.target.closest('[data-hs]'), d = ev.target.closest('[data-hs-i]'); if (a) { go(i + Number(a.getAttribute('data-hs'))); run(); } else if (d) { go(Number(d.getAttribute('data-hs-i'))); run(); } });
    var sec = hs.closest('.hero');
    ['mouseenter', 'focusin', 'touchstart'].forEach(function (e) { sec.addEventListener(e, function () { hold = true; }, { passive: true }); });
    ['mouseleave', 'focusout'].forEach(function (e) { sec.addEventListener(e, function () { hold = false; }); });
    var st; hs.addEventListener('scroll', function () { clearTimeout(st); st = setTimeout(function () { var k = Math.round(hs.scrollLeft / hs.clientWidth); if (k !== i && slides[k]) { i = k; dots.forEach(function (d, n) { d.classList.toggle('on', n === i); }); } }, 120); }, { passive: true });
    run();
  })();

  /* Mobiles Menü */
  doc.addEventListener('click', function (ev) {
    if (ev.target.closest('[data-menu-open]')) { body.classList.add('menu-open'); var c = $('.mclose'); if (c) c.focus(); }
    else if (ev.target.closest('[data-menu-close]')) { body.classList.remove('menu-open'); var b = $('.burger'); if (b) b.focus(); }
  });
  window.addEventListener('resize', function () { if (window.innerWidth >= 900) body.classList.remove('menu-open'); });

  /* Warenkorb */
  var cartBody = doc.getElementById('cart-body'), cartCount = doc.getElementById('cart-count');
  function openCart() { body.classList.add('cart-open'); }
  function closeCart() { body.classList.remove('cart-open'); }
  function renderCart(cart) {
    if (cartCount) cartCount.textContent = cart.item_count;
    if (!cartBody) return;
    if (!cart.items.length) { cartBody.innerHTML = '<div class="lines"><div class="empty" style="margin-top:20px">' + esc(T.empty) + '<br><br><a class="btn sm" href="/collections/all" data-cart-close>' + esc(T.discover) + '</a></div></div>'; return; }
    var free = W.freeShipping || 8900, rest = free - cart.total_price, pct = Math.min(100, Math.round(cart.total_price / free * 100));
    var ship = rest > 0 ? '<div class="ship">' + esc(T.shipRest).replace('{amount}', money(rest)) + '<i><b style="width:' + pct + '%"></b></i></div>' : '<div class="ship done">' + esc(T.shipDone) + '<i><b style="width:100%"></b></i></div>';
    var lines = cart.items.map(function (l, n) {
      var sub = [];
      if (l.variant_title && l.variant_title !== 'Default Title') sub.push(esc(l.variant_title));
      if (l.selling_plan_allocation) sub.push(esc(l.selling_plan_allocation.selling_plan.name));
      (l.line_level_discount_allocations || []).forEach(function (d) { sub.push(esc(d.discount_application.title)); });
      return '<div class="line">' + (l.image ? '<img src="' + esc(l.image.replace(/(\.[a-z]+)(\?|$)/i, '_200x$1$2')) + '" alt="" loading="lazy">' : '<span></span>') + '<div><b>' + esc(l.product_title) + '</b>' + (sub.length ? '<span>' + sub.join(' · ') + '</span>' : '') +
        '<div class="qty"><button type="button" data-line="' + (n + 1) + '" data-q="' + (l.quantity - 1) + '" aria-label="' + esc(T.less) + '">−</button><output>' + l.quantity + '</output><button type="button" data-line="' + (n + 1) + '" data-q="' + (l.quantity + 1) + '" aria-label="' + esc(T.more) + '">+</button></div></div>' +
        '<strong>' + money(l.final_line_price) + '</strong></div>';
    }).join('');
    var disc = (cart.cart_level_discount_applications || []).map(function (d) { return '<div class="tot save"><span>' + esc(d.title) + '</span><span>− ' + money(d.total_allocated_amount) + '</span></div>'; }).join('');
    cartBody.innerHTML = ship + '<div class="lines">' + lines + '</div><div class="drawer-foot">' +
      (disc ? '<div class="tot"><span>' + esc(T.subtotal) + '</span><span>' + money(cart.items_subtotal_price) + '</span></div>' + disc : '') +
      '<div class="tot big"><span>' + esc(T.total) + '</span><span>' + money(cart.total_price) + '</span></div>' +
      '<p class="fine">' + esc(T.fine) + '</p><a class="btn block" href="/checkout">' + esc(T.checkout) + '</a></div>';
  }
  function getCart() { return fetch('/cart.js', { headers: { Accept: 'application/json' } }).then(function (r) { return r.json(); }).then(function (c) { renderCart(c); return c; }); }
  function post(url, data) { return fetch(url, { method: 'POST', headers: { 'Content-Type': 'application/json', Accept: 'application/json' }, body: JSON.stringify(data) }).then(function (r) { return r.json().then(function (j) { if (!r.ok) throw j; return j; }); }); }
  function addItems(items, btn) {
    if (btn) btn.disabled = true;
    return post((W.routes && W.routes.cartAdd) || '/cart/add.js', { items: items }).then(getCart).then(openCart).catch(function (e) { alertMsg((e && (e.description || e.message)) || T.error); }).then(function () { if (btn) btn.disabled = false; });
  }
  var live = doc.createElement('div'); live.className = 'sr'; live.setAttribute('role', 'status'); live.setAttribute('aria-live', 'polite'); body.appendChild(live);
  function alertMsg(m) { live.textContent = ''; setTimeout(function () { live.textContent = m; }, 50); if (cartBody) { var p = doc.createElement('p'); p.className = 'hint'; p.setAttribute('role', 'alert'); p.textContent = m; cartBody.insertBefore(p, cartBody.firstChild); openCart(); } }

  doc.addEventListener('click', function (ev) {
    var t = ev.target, el;
    if ((el = t.closest('[data-cart-open]'))) { ev.preventDefault(); getCart(); openCart(); }
    else if ((el = t.closest('[data-cart-close]'))) { closeCart(); }
    else if ((el = t.closest('[data-add]'))) { ev.preventDefault(); addItems([{ id: Number(el.getAttribute('data-add')), quantity: 1 }], el); }
    else if ((el = t.closest('[data-line]'))) { post((W.routes && W.routes.cartChange) || '/cart/change.js', { line: Number(el.getAttribute('data-line')), quantity: Number(el.getAttribute('data-q')) }).then(renderCart).catch(function () { alertMsg(T.error); }); }
    else if ((el = t.closest('[data-thumb]'))) { var img = doc.getElementById('pdp-img'); if (img) { img.removeAttribute('srcset'); img.src = el.getAttribute('data-thumb'); } $$('.thumb').forEach(function (b) { b.classList.toggle('on', b === el); }); }
    else if ((el = t.closest('[data-qty]'))) { var box = el.closest('.qty'), inp = $('[data-qty-in]', box), out = $('[data-qty-out]', box); var q = Math.max(1, Number(inp.value) + Number(el.getAttribute('data-qty'))); inp.value = q; out.textContent = q; }
    else if ((el = t.closest('[data-opt]'))) {
      var form = el.closest('form'); $('[data-variant-id]', form).value = el.getAttribute('data-opt');
      $$('[data-opt]', form).forEach(function (b) { var on = b === el; b.classList.toggle('on', on); b.setAttribute('aria-checked', on ? 'true' : 'false'); });
      var price = (el.getAttribute('data-compare') ? '<del>' + esc(el.getAttribute('data-compare')) + '</del>' : '') + esc(el.getAttribute('data-price'));
      $$('[data-price]').forEach(function (p) { p.innerHTML = price; }); $$('[data-price-sticky]').forEach(function (p) { p.textContent = el.getAttribute('data-price'); });
      var im = el.getAttribute('data-image'), pi = doc.getElementById('pdp-img'); if (im && pi) { pi.removeAttribute('srcset'); pi.src = im; }
      var u = new URL(location.href); u.searchParams.set('variant', el.getAttribute('data-opt')); history.replaceState(null, '', u);
      form.dispatchEvent(new Event('change', { bubbles: true }));
    }
    else if ((el = t.closest('[data-seo-more]'))) { var box2 = el.closest('.seo'); var open = el.getAttribute('aria-expanded') !== 'true'; el.setAttribute('aria-expanded', open ? 'true' : 'false'); if (box2) box2.classList.toggle('open', open); el.textContent = el.getAttribute(open ? 'data-less' : 'data-more'); }
  });
  doc.addEventListener('keydown', function (ev) { if (ev.key === 'Escape') { body.classList.remove('menu-open'); closeCart(); } });

  /* Produktformular: per Ajax in den Warenkorb, damit die Lade öffnet */
  doc.addEventListener('submit', function (ev) {
    var f = ev.target; if (!f.matches || !f.matches('form.pdp-form')) return;
    ev.preventDefault();
    var fd = new FormData(f), item = { id: Number(fd.get('id')), quantity: Number(fd.get('quantity')) || 1 };
    if (fd.get('selling_plan')) item.selling_plan = Number(fd.get('selling_plan'));
    var props = {}; fd.forEach(function (v, k) { var m = /^properties\[(.+)\]$/.exec(k); if (m && v) props[m[1]] = v; }); if (Object.keys(props).length) item.properties = props;
    addItems([item], f.querySelector('[data-add-pdp]'));
  });

  /* Filter: Auswahl schickt das Formular ab */
  doc.addEventListener('change', function (ev) { var f = ev.target.closest && ev.target.closest('[data-filters]'); if (!f) return; $$('select', f).forEach(function (s) { if (!s.value) s.disabled = true; }); f.submit(); });

  /* Empfehlungen nachladen */
  (function () { var box = $('[data-recs]'); if (!box) return; if (box.children.length) { box.classList.add('has'); return; } fetch(box.getAttribute('data-url')).then(function (r) { return r.text(); }).then(function (h) { var d = doc.createElement('div'); d.innerHTML = h; var n = d.querySelector('[data-recs]'); if (n && n.children.length) { box.innerHTML = n.innerHTML; box.classList.add('has'); } }).catch(function () {}); })();

  /* Inhaltsverzeichnis im Ratgeber: ab drei Zwischenüberschriften */
  (function () { var nav = $('[data-toc]'), prose = $('[data-prose]'); if (!nav || !prose) return; var hs = $$('h2', prose); if (hs.length < 3) return;
    var h = '<b>' + esc(nav.getAttribute('data-title')) + '</b><ol>';
    hs.forEach(function (x, i) { if (!x.id) x.id = 'abschnitt-' + (i + 1); h += '<li><a href="#' + x.id + '">' + esc(x.textContent) + '</a></li>'; });
    nav.innerHTML = h + '</ol>'; nav.hidden = false; })();

  if (cartCount) getCart().catch(function () {});
})();
