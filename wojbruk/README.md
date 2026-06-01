# Wojbruk - statyczna strona bez Webflow

To jest lekka, statyczna wersja strony `wojbruk.pl`. Nie wymaga Webflow, Node.js ani bazy danych na hostingu.

## Wdro�enie

1. Wgraj ca�� zawarto�� tego katalogu do katalogu publicznego hostingu, zwykle `public_html`, `www` albo `htdocs`.
2. Upewnij si�, �e domena wskazuje na ten katalog.
3. Po publikacji sprawd�:
   - `https://www.wojbruk.pl/`
   - `https://www.wojbruk.pl/sitemap.xml`
   - `https://www.wojbruk.pl/robots.txt`

## Co zosta�o poprawione pod SEO

- Unikalne tytu�y i opisy meta dla strony g��wnej, us�ug i realizacji.
- Canonicale dla wszystkich podstron.
- Lokalna mapa strony `sitemap.xml`.
- `robots.txt` wskazuj�cy sitemap�.
- Dane strukturalne `LocalBusiness` na stronie g��wnej.
- Lokalne kopie obraz�w zamiast zale�no�ci od Webflow CDN.
- Czyste adresy URL zachowane w formie folder�w z `index.html`.

## Struktura

- `index.html` - strona g��wna.
- `assets/` - style, skrypt menu i obrazy.
- `uslugi-brukarskie/`, `ukladarka-do-kostki/`, `plan-pod-kostke/` - podstrony us�ug.
- `boisko/`, `panattoni/`, `zbiornik-na-wode/` - podstrony realizacji.
- `.htaccess` - ustawienia dla hostingu Apache, w tym cache asset�w i obs�uga adres�w bez ko�cowego uko�nika.
