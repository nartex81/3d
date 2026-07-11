# 3D-prints

Browsergereedschap voor 3D-printprojecten. Draait volledig lokaal — er wordt niks
geüpload; STL-bestanden blijven op je eigen apparaat.

## Tools

### Glas-in-lood basis (`index.html`)

Zet onder een bestaand model een dunne transparante laag die het silhouet volgt —
als het glas achter een glas-in-lood raam. Print de basis in transparant filament,
het model erbovenop in kleur.

**Gebruik**
1. Sleep een `.stl` in de tool (binair of ascii).
2. Stel dikte (standaard 0,4 mm ≈ 2 lagen), detail en eventueel een rand in.
3. Kies je uitvoer en klik **Genereer basis**.
4. Draai het voorbeeld met de muis; download de aangepaste STL.

**Printen** — de basis ligt onderaan en print dus eerst. Snijd het geheel met een
kleurwissel op de laaghoogte van de basis, of laad het bestand in Bambu Studio als
losse onderdelen en geef de basis transparant filament.

**Let op** — de tool gaat ervan uit dat het model plat ligt op de Z-as. Ligt jouw
model anders, wissel dan de projectie-as naar X of Y.

## Techniek

Eén zelfstandig HTML-bestand per tool. 3D-preview via three.js; STL wordt in de
browser ingelezen en weggeschreven. Geen server, geen build-stap.

---

*Zorghond Mollie — short legs, big love.*
