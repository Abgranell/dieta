# Dieta · menús i llista de la compra

App d'una sola pàgina (`index.html`) per planificar dues setmanes d'àpats de l'Arnau i l'Aleix a partir dels seus plans d'alimentació, i generar la llista de la compra i el PDF del menú de cadascú.

- Obre `index.html` en qualsevol navegador; no cal instal·lar res.
- El botó de PDF genera i descarrega el fitxer directament (jsPDF incrustat).
- Les tries es guarden al navegador (`localStorage`), per tant cada dispositiu té les seves.
- Els plats i quantitats són a l'inici del `<script>` (`DISHES`, `SNACKS`).
