# Laiko skaičiavimas

Šis puslapis paaiškina, kaip programėlė nustato, kada galima duoti kitą dozę.

## Dvi sąlygos

Programėlė apskaičiuoja dvi datas ir rodo **vėlesnę**:

1. **Pagal intervalą:** paskutinės dozės laikas + minimalus intervalas.
2. **Pagal paros ribą:** jei per paskutines 24 val. jau duotas didžiausias leistinas dozių skaičius, laukiama, kol seniausia iš jų iškris iš 24 val. lango (jos laikas + 24 val.).

Todėl rodomas laukimo laikas gali būti ilgesnis už nustatytą intervalą. Eilutė **„galima nuo …“** rodo tikslų laiką, kada mygtukas taps mėlynas.

## Pavyzdys

Intervalas: 6 val. Riba: 3 dozės per 24 val.

Duotos dozės: vakar 18:17, šiandien 02:36, 12:23 ir 18:57.

- Pagal intervalą kitą dozę galima duoti 00:57 (18:57 + 6 val.).
- Į pastarųjų 24 val. langą patenka trys dozės: 02:36, 12:23 ir 18:57. Vakar 18:17 dozė jau į langą nepatenka.
- Riba pasiekta, todėl laukiama, kol iškris seniausia dozė (02:36): kitos paros 02:36.
- Rodoma vėlesnė data, t. y. 02:36.

Jei riba būtų didesnė (pvz., 4) arba nenustatyta, kortelė rodytų tik intervalo laiką, 00:57.

## Svarbu žinoti

- Intervalas ir riba skaitomi iš **dabartinių nustatymų**, o ne iš to, kas galiojo duodant dozę. Pakeitus intervalą, laikas iškart perskaičiuojamas pagal visas dozes.
- Slenkančios 24 val. skaičiuojamos nuo dabartinio momento, ne nuo 00:00.
- Jei intervalas ir riba nenustatyti, programėlė nežino, kada galima duoti kitą dozę: mygtukas lieka mėlynas, o laukimo laiko nerodo.
**- Reikšmes nustatykite pagal vaisto lapelį ar gydytojo nurodymus.**
