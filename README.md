# Quins jocs ens passen per alt a Steam?

[Obre la visualització](https://lmeloniuoc.github.io/storytelling-steam/)

PEAK i Dino Quake van arribar a Steam amb tres dies de diferència i el mateix preu. Què passa si, a més de mirar el percentatge de ressenyes positives, comparem el nombre d’opinions entre jocs d’antiguitat similar?

Projecte de Visualització de dades de la UOC. El catàleg inclou 8.084 videojocs de pagament publicats el 2024 i el 2025.

## Execució local

Obre `index.html` en un navegador o executa `python -m http.server 8000 --bind 127.0.0.1` des de l’arrel del repositori i visita [la pàgina local](http://127.0.0.1:8000/). El fitxer conté l’HTML, el CSS, el codi JavaScript, les dades, la tipografia i les imatges locals. Les altres imatges i els enllaços a Steam requereixen connexió a Internet.

## Dades i mètode

Els identificadors provenen de [Steam Games Dataset All Games, v96](https://www.kaggle.com/datasets/hubertsidorowicz/steam-games-dataset-daily-updates/versions/96), de Hubert Sidorowicz. Els preus base, les dates de publicació i els [resums de ressenyes](https://partner.steamgames.com/doc/webapi/IUserReviewsService) es van consultar a Steam el novembre de 2026.

La selecció inicial exigeix almenys un 90 % de ressenyes positives i un nombre d’opinions igual o inferior al percentil 25 dels jocs amb una diferència d’antiguitat de fins a 45 dies. El pressupost i els filtres de descoberta s’apliquen després de calcular aquest llindar. L’apartat «Sobre les dades» detalla els criteris d’inclusió i les limitacions.

## Llicència

El codi es distribueix amb la [llicència MIT](LICENSE). Les dades i les imatges promocionals queden fora d’aquesta llicència. Les imatges pertanyen als seus titulars. La llicència de DM Sans s’inclou a `index.html`.
