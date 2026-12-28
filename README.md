# Generator Variante 5 din 50

Aplicatie web pentru generarea variantelor de 5 numere din intervalul 1–50, cu reguli avansate pentru cifrele zecilor si unitatilor.

## Caracteristici

- Selectarea cifrelor zecilor (C1) si a cifrelor unitatilor (C2)
- Generarea automata a numerelor dupa formula `Numar = C1 x 10 + C2`
- Filtrarea stricta a numerelor din intervalul 1–50
- Reguli exacte pentru aparitia cifrelor in fiecare varianta
- Excluderea cifrelor si obligarea cifrelor fara repetare
- Moduri de interpretare: cifre reale sau format 2 cifre (C1+C2)
- Generarea unui numar ales de variante sau a tuturor variantelor eligibile, pana la 5.000
- Sortare crescatoare, eliminarea variantelor duplicate si amestecare aleatorie
- Cautare rapida in variantele generate
- Copiere in clipboard si export in fisiere TXT sau CSV
- Interfata responsive pentru desktop si dispozitive mobile

## Utilizare

Deschide aplicatia pe GitHub Pages:

https://vasilacheionut.github.io/eurojackpot-generator-variante/

Sau ruleaza local:

```bash
git clone https://github.com/vasilacheionut/eurojackpot-generator-variante.git
cd eurojackpot-generator-variante
python3 -m http.server 8000
```

Apoi deschide `http://localhost:8000` in browser.

## Cum functioneaza

1. Selecteaza cifrele permise pentru C1 (zeci) si C2 (unitati).
2. Configureaza regulile de aparitie ale cifrelor.
3. Stabileste numarul de variante dorit si optiunile de sortare, unicitate si amestecare.
4. Apasa **Genereaza Variante** sau **Genereaza TOATE**.
5. Cauta, copiezi sau exporta rezultatele generate.

Motorul de generare foloseste cautare combinatorica DFS completa si tine cont de regulile configureaza inainte de afisarea variantelor.

## Fisiere

- `index.html` — aplicatia completa, incluzand structura, stilurile si JavaScript-ul

## Tehnologii

- HTML5
- CSS / Tailwind CSS
- JavaScript

## Licenta

Licenta nu este specificata pentru acest proiect.
