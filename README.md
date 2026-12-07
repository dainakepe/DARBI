# DARBI

„Dainas darbi” ir vienkāršs saskarnes prototips. Tas ir viens HTML fails, kas darbojas pārlūkā bez servera un bez instalēšanas. Prototipā izmanto tikai izdomātus testa datus.

## Kā atvērt

1. Lejupielādē vai noklonē šo repozitoriju.
2. Atver failu `index.html` jebkurā mūsdienīgā pārlūkā (piemēram, ar dubultklikšķi).

Serveris nav vajadzīgs.

Tiešsaistē (ja ieslēgts GitHub Pages): https://dainakepe.github.io/DARBI/

## Pašreizējais stāvoklis

- Galvenē pa vidu ir virsraksts „Dainas darbi” un piezīme par izdomātiem testa datiem.
- Navigācijā ir trīs sadaļas: Sākums, Saraksts, Iestatījumi. Sadaļas pārslēdzas pēc adreses fragmenta (piemēram, `index.html#saraksts`).
- Sadaļā **Sākums** ir „Darbu tāfele”. Sadaļas „Saraksts” un „Iestatījumi” pagaidām ir tukšas.
- Kājenē ir teksts „Dainas darbi · prototips”.

### Darbu tāfele

- Ir trīs kolonnas: **Jādara** (pelēkzils), **Procesā** (dzintara) un **Gatavs** (zaļš). Katras kolonnas virsrakstā redzams kartīšu skaits.
- Kartītē ir nosaukums, neobligāts apraksts un atbildīgā persona (izdomāti vārdi).
- **Vilkšana ar peli:** kartīti var vilkt uz citu kolonnu vai mainīt secību kolonnā. Vilkšanas laikā kartīte „paceļas” un seko pelei, tās vieta kļūst caurspīdīga, un mērķa kolonna tiek izcelta. Ar `Escape` vilkšanu var atcelt.
- **Skārienekrānā:** kartīti var vilkt aiz roktura (punktiņi pa kreisi no nosaukuma) vai, mirkli paturot pirkstu uz kartītes. Ātrs pirksta vilciens ritina lapu. Ja kartīti velk pie ekrāna malas, lapa ritinās pati. Vilkšana izmanto Pointer Events.
- **Tastatūra:** kartītes var fokusēt ar `Tab`. `Alt + ←/→` pārvieto kartīti uz blakus kolonnu, `Alt + ↑/↓` maina secību, un `Delete` izdzēš kartīti.
- Katrā kolonnā ir poga „+ Pievienot kartīti”, kas atver ievades formu (nosaukums, apraksts, atbildīgā persona).
- Kartīti izdzēš ar mazo „×” pogu. Pēc dzēšanas parādās paziņojums ar pogu „Atsaukt”.
- Stāvoklis glabājas pārlūka `localStorage` (atslēga `dainas-darbi-tafele-v1`), tāpēc izmaiņas paliek arī pēc lapas pārlādes.
- Poga „Atjaunot demo datus” pēc apstiprinājuma atgriež 7 sākotnējās testa kartītes. Tas noder prezentācijas atkārtošanai.
- Uz šauriem ekrāniem (līdz 800 px) kolonnas izkārtojas viena zem otras.
- Pogām ir saprotami `aria-label`. Kartīšu pārvietošanu ekrāna lasītājs paziņo ar `aria-live` reģionu.

## Faili

- `index.html` – viss prototips (HTML, CSS un JavaScript vienā failā).
- `README.md` – šis apraksts.
- `CLAUDE.md` – noteikumi turpmākam darbam ar prototipu.
