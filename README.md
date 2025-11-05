# szorgalmi
Grafikus szorgalmi feladat – Megvalósítás és tesztelés

1. A program megvalósítása

A program Pythonban készült, a Pygame könyvtár grafikus funkcióira építve.  
A feladat előírása szerint egy 640×480 pixeles ablakot hoz létre, majd minden képpontot átvizsgál, és a megadott matematikai feltételek alapján kiszínez.

A kódban szerepel egy `Pont` osztály, amely a feladat követelményének megfelelően tartalmazza:

- a `__sub__` operátort, amely két pont különbségeként egy vektort ad vissza,
- a `__abs__` operátort, amely a pont (vektor) hosszát adja meg, azaz az origótól mért távolságát.

Az alakzatok matematikai megfelelői:

Szín          Feltétel                                              Alakzat
Piros     200 pont távolságra a (320,240) ponttól-                   Kör
Zöld     Két ponttól mért távolságok összege ≈ 250 -               Ellipszis
Kék     Két ponttól mért távolságok különbsége ≈ 100 -             Hiperbola 
Fehér   Egy ponttól és egy egyenestől vett távolság ≈ egyenlő -    Parabola

A tűréshatár (eps) változóval szabályozható, alapértelmezett értéke: `5`.

A rajzolás `pygame.gfxdraw.pixel` segítségével történik, ahogy a feladat előírta (nincs kör, filled_circle vagy más primitív).

2. Tesztelés

A programot több lépésben teszteltem:

1. Indítási teszt – ellenőriztem, hogy az ablak helyesen megjelenik 640×480 méretben.
2. Pixel-színezés teszt – megnéztem, hogy az alakzatok láthatók-e, és megfelelő színnel jelennek-e meg.
3. Eps változtatási teszt – lefuttattam a programot `eps = 2`, `5` és `10` értékekkel, hogy lássam, szélesedik vagy szűkül-e az alakzat körvonala.
4. Bezárási teszt – ellenőriztem, hogy a program csak a bezáró gomb megnyomására áll le, ahogy az előírt.

A program a fenti tesztek alapján helyesen működik, nincs lefagyás vagy hibakivétel, és a matematikai feltételek szerint rajzolja ki az alakzatokat.

3. Futási követelmények

- Python 3.x
- Pygame telepítve (`pip install pygame`)
- A fájl futtatása:  
  ```bash
  python main.py
