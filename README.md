# Dieta · menús i llista de la compra

App web (`index.html`) per planificar dues setmanes d'àpats de l'Arnau i l'Aleix, generar la llista de la compra i descarregar el PDF del menú de cadascú.

Publicada a https://abgranell.github.io/dieta/ (GitHub Pages, branca `main`).

## Estructura
- `index.html` — l'app (HTML, CSS i JS sense dependències de compilació).
- `data/apats.json` — **base de dades d'àpats**: plats, ingredients, quantitats per persona i secció del súper de cada ingredient.
- `lib/` — jsPDF i jspdf-autotable per generar el PDF.

## Editar àpats
A la pestanya **Plats** pots crear, editar i esborrar àpats.
- Amb un token de GitHub (fine-grained, només aquest repo, *Contents: Read and write*) configurat a l'app, cada canvi es desa com un commit a `data/apats.json` i es veu a tots els dispositius.
- Sense token, els canvis es guarden només al navegador.

Quantitats: un número (igual per a tots) o `[aleix, arnauSenseEsport, arnauAmbEsport]`; `null` vol dir que no hi ha quantitat.

La planificació (què es menja cada dia) es guarda al navegador de cada dispositiu.
