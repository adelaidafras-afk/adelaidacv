# Adelaida Fras — Marketing portfolio

Statična spletna stran (HTML, CSS, JS), pripravljena za GitHub Pages. Ne potrebuje gradnje, strežnika, paketov ali ključa API.

## Lokalni ogled

Razširi ZIP in odpri index.html v brskalniku. Za vremenske podatke in predoglede zunanjih spletnih strani je potrebna internetna povezava.

## Objava na GitHub Pages

1. Ustvari repozitorij na GitHubu (ali odpri obstoječega).
2. V koren repozitorija naloži vse razširjene datoteke in celotno mapo assets, vključno z index.html.
3. V Settings > Pages pri Build and deployment izberi Deploy from a branch, main, /(root) in Save.
4. Odpri URL, ki ga GitHub izpiše pri Pages.

**Zasebnost:** CV vsebuje e-pošto in telefonsko številko. Pred javno objavo preveri, ali želiš objaviti vse podatke in osebno fotografijo. Po potrebi zamenjaj assets/adelaida-fras-cv.pdf ali spremeni kontakt v index.html. Na javnem GitHub Pages bo vsebina dostopna tudi drugim.

## Galerija

Galerija že vsebuje osem izbranih fotografij (01.webp–08.webp). Za dokončanje albuma v assets/gallery dodaj še 09.webp in 10.webp. Galerija samodejno prikaže dodane fotografije; prazna mesta ostanejo označena. Klik na fotografijo jo odpre v večji velikosti.

## Urejanje

- index.html: besedilo, projekti in kontakti.
- style.css: vizualni slog in odzivnost; wallpaper.jpg je ozadje.
- app.js: spletni projekti, sejemski označevalci, galerija, ura in vreme.
- assets/adelaida-fras-cv.pdf: življenjepis.
- assets/avatar.webp: profilna fotografija.
- assets/icons/: oblikovalske ikone iz potrjenega mockupa.
- assets/sejem-koncept.webp in biofach-2024.webp: originalni sejemski fotografiji.

Vremenska kartica uporablja javni Open-Meteo API (https://open-meteo.com/en/docs) za Štanjel v Sloveniji in se osveži na 15 minut. Ob neuspešni povezavi prikaže opozorilo. Spletni predogledi uporabljajo iframe; če oddaljeno spletno mesto to prepreči, uporabi gumb Odpri stran.
