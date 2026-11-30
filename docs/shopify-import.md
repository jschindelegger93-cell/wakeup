# Wake Up: Vorbereitung für den Shopify-Import

Stand: 30.11.2026. Vorschau: https://wakeup.jschindelegger93.workers.dev
Shop geprüft über die Admin-API (nur gelesen): WAKE UP ESPRESSOMASCHINEN, www.wakeup-espresso.com.

## 1. Ausgangslage im Shop

- Live-Theme: „SG [DEV] Progress - Link-Fix (Kopie)“. Der Import läuft in eine neue, unveröffentlichte Kopie, nie ins Live-Theme.
- 102 Produkte, davon 91 aktiv. Die Vorschau zeigt genau diese 91 (Daten am 30.11. neu geladen).
- 31 Kollektionen, 33 Seiten, 47 bestehende URL-Weiterleitungen.
- Apps: Loox Reviews, Kaching Bundles, Subscriptions, Klaviyo, Trusted Shops, Pandectes GDPR, Search & Discovery, Visually, Bundles, Mailchimp, Sendcloud, Flow, Order Printer Pro, Messaging.

## 2. Vorlagen und Sections

| Vorschau | Shopify-Vorlage | Sections |
|---|---|---|
| Startseite | `index.json` | Ankündigungsleiste (Slider), Hero-Slider, Bestseller, USP-Band, Top Marken, Kategorien, 5+1-Erklärung, Probierpakete, Maschinen, FAQ, SEO-Text (zweispaltig), SEO-Platzhalter, Bildstreifen |
| Produktseite Kaffee | `product.json` | Galerie, Kaufbox (Varianten, Kaching, Abo), USP-Band, Details, Rösterei, Loox, Empfehlungen, SEO-Platzhalter, Bildstreifen |
| Produktseite Maschine | `product.maschine.json` | wie oben, ohne Kaching und Abo |
| Kollektion | `collection.json` | Kopf, Filter (Search & Discovery), Raster, SEO-Text aus der Beschreibung, SEO-Platzhalter |
| 5+1 Karton | `page.5plus1.json` | Konfigurator |
| Finder | `page.kaffee-finder.json`, `page.maschinen-finder.json` | Finder |
| Ratgeber, Röstereien | `article.json`, `blog.json` | Artikel mit Inhaltsverzeichnis, Bestseller, Moodbild |
| Seiten | `page.json`, `page.contact.json`, `page.faq.json` | Rich Text, FAQ |

Kopf (Burger, mobiles Menü) und Fuß (Newsletter, Menüs, Zahlungsarten) werden Section Groups.

## 3. SEO-Platzhalter

Im Markup: `<section class="seo-slot" data-shopify-section="seo-text" data-shopify-source="…">`.

| Seitentyp | Quelle in Shopify |
|---|---|
| Produkt | Metafeld `custom.seo_text` (Rich Text) am Produkt |
| Kollektion | Metafeld `custom.seo_text` (Rich Text) an der Kollektion |
| Startseite | Einstellung der Section |

Regel für das Theme: Ist das Metafeld leer, wird die Section nicht ausgegeben. So landet kein Platzhaltertext im Index. Die bestehenden SEO-Texte (Kollektionsbeschreibung, Startseite) bleiben unverändert darüber.

## 4. App-Andockpunkte

Im Markup markiert mit `data-shopify-app` und `data-shopify-block`.

| App | Stelle in der Vorschau | In Shopify |
|---|---|---|
| Loox Reviews | Sterne in der Kaufbox, Section „Bewertungen“ (`#bewertungen`) | App-Blöcke von Loox. Die nachgebauten Bewertungen entfallen. |
| Kaching Bundles | Auswahl „1 kg / Karton mit 6 kg“, Staffeltabelle, 5+1-Konfigurator | Kaching-Block in der Kaufbox. Rabatt: 1 von 6 gratis als Durchschnittspreis (16,67 %), nicht „günstigstes gratis“. |
| Subscriptions | unter der Variantenauswahl (in der Vorschau nicht nachgebaut, kein Marker) | App-Block „Subscriptions“ (Verkaufspläne) |
| Klaviyo | Newsletter im Fuß (`data-form="newsletter"`) | Eingebettetes Klaviyo-Formular oder Shopify-Kundenformular mit Klaviyo-Sync |
| Trusted Shops | Vertrauensband, Fuß | App-Embed |
| Pandectes GDPR | kein Platz nötig | App-Embed im Theme aktivieren |
| Search & Discovery | Filter und Sortierung, „Empfehlungen für dich“ | Filter aus der App, Empfehlungen über `recommendations` |
| Visually | kein Platz nötig | App-Embed |

Wichtig: Mailchimp und Klaviyo sind beide installiert. Vor dem Go-live klären, welches System die Newsletter-Anmeldung bekommt.

## 5. Adressen und Weiterleitungen

- 134 Adressen aus der Shop-Sitemap sind identisch.
- 31 ändern sich und werden per 301 weitergeleitet.
- Die 44 Weiterleitungen, die im Shop schon bestehen, sind in der Vorschau nachgezogen und auf die neue Struktur aufgelöst (keine Ketten).
- Importdatei für Shopify: `docs/shopify-redirects.csv` (Onlineshop → Navigation → URL-Weiterleitungen → Importieren).
- Vollständige Zuordnung: `docs/adressen-shopify-vorschau.csv`.

Vor dem Import zu entscheiden:

1. **Seiten-Handles.** Die Vorschau nutzt deutsche Handles (`/pages/kontakt`, `/pages/ueber-uns`, `/pages/gastro-buero`, `/pages/kaffee-abo`). Entweder Handles in Shopify umbenennen (Shopify legt die Weiterleitung beim Umbenennen an) oder die alten Handles behalten. Empfehlung: alte Handles behalten, das spart 301-Sprünge.
2. **Röstereiseiten.** In der Vorschau liegen sie unter `/blogs/ratgeber/roesterei-…`. Dafür braucht es den Blog `ratgeber` und je Rösterei einen Artikel. Alternative: als Seiten unter den alten Adressen (`/pages/info-guglielmo` usw.) lassen.
3. **`/collections/kaffee`.** Im Shop ist das heute eine Weiterleitung auf `espresso-kaffee-bohnen`. Soll es eine eigene Kollektion werden, muss die alte Weiterleitung gelöscht werden.
4. **`/collections/maschinen` und `/collections/alle`.** Gibt es im Shop nicht. Entweder als Kollektionen anlegen oder auf `alle-espressomaschinen` und `/collections/all` zeigen.
5. **Entwürfe.** Zwei bestehende Weiterleitungen zeigen auf Produkte im Entwurf (`quickmill-carola-evo`, `maschinenset-quickmill-carola-evo`) und laufen heute ins Leere. In der Importdatei zeigen sie auf `/pages/quickmill` und `/collections/espressomaschinensets`.

## 6. Vor dem Go-live

- `noindex` entfernen (in der Vorschau dreifach gesetzt).
- JSON-LD: Theme gibt Product, BreadcrumbList, FAQPage, CollectionPage aus. Bewertungs-Schema nur einmal ausgeben (Loox oder Theme, nicht beides).
- Texte in `TYPE_TEXT` (Maschinentypen) und die Menütexte sind neu geschrieben und brauchen die Freigabe des Kunden.
- Zahlungsarten im Fuß kommen in Shopify als Logos aus `shop.enabled_payment_types`.
