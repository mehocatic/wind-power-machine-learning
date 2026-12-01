# Pregled projekta: predviđanje proizvodnje vjetroturbina

## 1. O čemu se radi

- predmet: Mašinsko učenje, FIT Mostar, 2026/2027
- tema seminarskog rada: predviđanje proizvodnje električne energije vjetroturbina
- projekat se radi u fazama (zadaćama):
  - Z1: eksploratorna analiza podataka (EDA), urađeno
  - Z2: definiranje mogućih problema mašinskog učenja, urađeno
  - Z3: odabir i oblikovanje ulaznih varijabli (feature engineering), slijedi
- u Z1, Z2 i Z3 nema treniranja modela, samo analiza i prijedlozi
- profesorica je tražila "prljav" dataset, odnosno podatke koji imaju greške, praznine i neobične vrijednosti, da bi se vidjelo kako ih prepoznajemo i kako bismo s njima postupali

## 2. Dataset

- naziv: SDWPF (Spatial Dynamic Wind Power Forecasting), skup podataka kineske kompanije Baidu, korišten na takmičenju KDD Cup 2022
- preuzet s figshare.com (figshare.com/articles/dataset/SDWPF_dataset/24798654)
- u folderu SDWPF_dataset postoje dva dijela:
  - sdwpf_kddcup: ovo koristimo
    - sdwpf_245days_v1.csv: glavni fajl, 245 dana
    - sdwpf_baidukddcup2022_turb_location.csv: položaj (x, y) svake turbine
  - sdwpf_full: veći skup (2 godine, dodatni vremenski podaci i datumi), ovo NE koristimo jer bi se Z2 i Z3 razlikovali od Z1
- veličina: 4.727.520 redova i 13 kolona
- 134 turbine, 245 dana, mjerenje svakih 10 minuta
- jedan red = jedna turbina u jednom terminu od 10 minuta
- 245 dana x 144 termina dnevno = 35.280 redova po turbini
- nema dupliranih redova (kombinacija turbina, dan, vrijeme je jedinstvena)

### Kolone

| Kolona | Značenje |
|---|---|
| TurbID | oznaka turbine (1-134) |
| Day | redni dan praćenja (1-245) |
| Tmstamp | vrijeme u danu, npr. "14:30" (tekst) |
| Wspd | brzina vjetra (m/s) |
| Wdir | smjer vjetra u odnosu na gondolu (°) |
| Etmp | vanjska temperatura (°C) |
| Itmp | temperatura unutar gondole (°C) |
| Ndir | smjer gondole (°), ovo je 8. kolona |
| Pab1, Pab2, Pab3 | ugao svake od tri lopatice (°) |
| Prtv | reaktivna snaga |
| Patv | aktivna snaga (kW), ovo je stvarna proizvodnja |

- gondola = kućica na vrhu stuba u kojoj je generator, okreće se prema vjetru
- ugao lopatica: kad je blizu 0°, lopatice "hvataju" vjetar; kad je oko 90°, lopatice su okrenute tako da ne hvataju vjetar (turbina stoji ili se štiti)
- datum ne postoji, samo redni dan, pa nema godišnjih doba ni dana u sedmici

## 3. Z1: EDA (šta sam našao)

- nedostajući podaci:
  - 49.518 redova (1,05 %) nema nijedno mjerenje, samo turbinu, dan i vrijeme
  - turbina 126 ima 9 % praznih redova, s prekidom od skoro 20 dana
- nelogične vrijednosti (ovo je "prljavština" dataseta):
  - vanjska temperatura iznad 300 °C u 258.611 redova, kod 12 turbina (npr. turbina 121 skoro uvijek)
  - temperatura u gondoli do -273 °C (apsolutna nula, sigurno greška senzora)
  - Wdir do -3.030° (smjer ne može biti takav)
  - Ndir od -885° do 701°
  - negativna aktivna snaga (do -9,33 kW), u 1.263.062 reda; najčešće -0,3 kW, to je turbina u mirovanju koja troši malo struje
  - 299.094 reda s vjetrom iznad 2,5 m/s, a snagom 0 ili manjom (turbina stoji iako ima vjetra)
- raspodjele:
  - brzina vjetra: prosjek 5,03 m/s, medijan 4,34 m/s, asimetrična udesno
  - aktivna snaga: prosjek 350,45 kW, medijan 179,08 kW, puno vrijednosti oko 0 i grupa oko 1.500 kW (maksimum turbine)
- odnosi:
  - brzina vjetra i snaga: Spearman 0,850 (jaka veza, ali zakrivljena)
  - tri ugla lopatica međusobno: oko 0,99 (gotovo ista informacija)
  - vanjska i unutrašnja temperatura: 0,766
  - ugao lopatica i snaga: -0,519 (veći ugao, manja snaga)
- fajlovi: EDA_vjetroturbine.ipynb i "Eksploratorna analiza podataka o radu vjetroturbina.docx"

## 4. Z2: mogući problemi (šta je traženo)

- dio 1: uzeti 8. kolonu i ocijeniti može li biti ciljna varijabla (ono što model predviđa)
- dio 2: sam osmisliti 3 problema mašinskog učenja
  - moraju biti iz najmanje 2 različite vrste (regresija, klasifikacija, klasteriranje...)
  - najviše jedan smije biti binarna klasifikacija
  - za svaki: cilj, ciljna varijabla, ulazne varijable, dodatna EDA, povezanost, 3 algoritma, ograničenja
- popuniti 2 tablice iz predloška (Tablica 1 za 8. kolonu, Tablica 2 za usporedbu tri problema)
- dokument se zove Catic_Meho_IB220292_Z2.docx, notebook Z2_moguci_problemi.ipynb

## 5. Z2 dio 1: 8. kolona je Ndir (smjer gondole)

- zaključak: Ndir NIJE prikladan kao ciljna varijabla
- razlozi:
  - vrijednosti idu od -885° do 701°, a 29,04 % ih je izvan 0-360°
    - Ndir je "akumulirani ugao": brojač okreta gondole, pa 400° znači isto što i 40°
    - zato sam vrijednosti sveo na 0-360° (ostatak dijeljenja s 360)
  - smjer je kružna varijabla: 359° i 1° su skoro isti smjer, a kao brojevi su daleko
    - zato se ugao opisuje sinusom i kosinusom, a ne direktno brojem
  - svaka turbina ima drugačiju "nulu"
    - npr. turbine 1 i 3 se u prosjeku razlikuju za 150,6°, a ta razlika je stalna (R = 0,83)
    - R (stalnost razlike): od 0 do 1; blizu 1 znači da je razlika između dvije turbine skoro uvijek ista
    - kad je razlika velika i stalna, turbine nisu okrenute različito, nego im je senzor drugačije podešen
  - gondola samo prati vjetar: u 85,38 % mjerenja Wdir je unutar ±30°
    - predvidjeti Ndir = predvidjeti smjer vjetra, a za to nemamo nijedan ulaz
  - nema veze s ostalim varijablama: najveći Spearman je 0,13
  - jedini dobar "prediktor" je prethodna vrijednost iste kolone (medijan promjene 0,26° za 10 minuta), što je trivijalno
  - položaj gondole se ionako mjeri uživo, pa njegovo predviđanje nema praktičnu svrhu
- profesorica u uputama kaže da je i "nije prikladna" uz dobro obrazloženje valjan rezultat
- u Tablici 1 problem, ulazne varijable i algoritmi su "Nije primjenjivo"
- Ndir može biti koristan kao ULAZ u drugim problemima (sinus i kosinus, po turbini)

## 6. Z2 dio 2: tri problema

### Problem 1: predviđanje snage za narednih 10 minuta (regresija)

- šta: na osnovu trenutnih mjerenja predvidjeti Patv iste turbine 10 minuta kasnije
- zašto: planiranje isporuke struje u mrežu; ako turbina daje manje od očekivanog, možda ima problem
- ciljna varijabla: Patv_sljedeci (Patv pomjeren za jedan termin unaprijed, unutar svake turbine)
- vrsta: nadzirano učenje, regresija (kratkoročna prognoza vremenske serije)
- nalazi:
  - 29,49 % vrijednosti je 0 ili manje, 3,76 % je iznad 1.400 kW
  - trenutna snaga i snaga za 10 minuta: 0,95
  - brzina vjetra: 0,84
  - prosjek uglova lopatica: -0,48
  - temperature, sat, Wdir, Prtv: slabe veze (do 0,12)
  - autokorelacija (snaga sama sa sobom ranije): 0,96 za 10 min, 0,83 za 1 h, 0,44 za 6 h, 0,17 za 24 h
  - kriva snage ima oblik slova S: do 2,5 m/s skoro 0, onda raste, iznad 10 m/s se izravnava; pri jakom vjetru dio turbina stoji
  - dnevni obrazac: medijan najmanji oko 10 h (134 kW), najveći oko 20 h (235 kW)
- algoritmi:
  - Ridge (linearna regresija s regularizacijom): jednostavan polazni model
  - Random Forest: hvata zakrivljene odnose, otporan na ekstreme
  - Gradient Boosting (XGBoost/LightGBM): obično najtačniji na velikim tabelama
- ograničenja:
  - snaga se malo mijenja za 10 minuta, pa model može samo "ponavljati" trenutnu snagu; treba ga uporediti s naivnom prognozom ("snaga ostaje ista")
  - podjela na trening i test mora biti po vremenu, ne nasumična
  - nema vremenske prognoze, pa ima smisla samo kratak horizont
- ovaj problem je ocijenjen kao najbolji i na njemu radimo Z3

### Problem 2: rano upozorenje na zastoj u narednih sat vremena (binarna klasifikacija)

- šta: turbina sada radi; da li će u narednih sat vremena stati iako vjetar puše?
- zašto: održavanje i procjena gubitka proizvodnje
- definicija zastoja: Wspd >= 3,5 m/s i Patv <= 0
  - VAŽNO: u Z1 je prag bio 2,5 m/s, u Z2 je promijenjen na 3,5 m/s
  - razlog (graf 12): između 2,5 i 3 m/s čak 30,7 % mjerenja ima snagu 0, što je normalno pokretanje turbine, a ne zastoj; od 3,5 m/s udio padne na stabilnih oko 5 %
- ciljna varijabla: zastoj_u_satu = 1 ako se zastoj pojavi u nekom od narednih 6 termina, inače 0
- posmatraju se samo redovi gdje turbina trenutno radi (Patv > 0): 3.297.967 redova
- nalazi:
  - klasa 1 (zastoj): samo 3,10 %, jako neuravnoteženo
    - model koji uvijek kaže "nema zastoja" imao bi tačnost 96,9 %, zato se ne gleda samo tačnost nego recall, F1, PR-AUC
  - 32.552 epizode zastoja, polovina traje samo 10 minuta
  - zastoji su češći danju (9-15 h: 4,3-6 %) nego noću (oko 1-2,7 %)
  - sve veze su slabe: najjača je ugao lopatica (0,108), pa trenutna snaga (-0,062)
- algoritmi: logistička regresija (s težinama klasa), Random Forest, Gradient Boosting (LightGBM)
- ograničenja: slabe veze, ne znamo uzrok zastoja (kvar, održavanje, mreža), mnogi zastoji kratki

### Problem 3: grupisanje turbina po načinu rada (klasteriranje)

- šta: bez unaprijed zadanih oznaka naći grupe turbina koje rade slično
- vrsta: nenadzirano učenje, nema ciljne varijable
- jedinica analize: turbina (134 reda), za svaku sam izračunao:
  - Wspd_medijan: tipičan vjetar
  - Patv_prosjek: prosječna proizvodnja
  - udio_pune_snage: % mjerenja iznad 1.400 kW
  - udio_zastoja: % zastoja među mjerenjima s vjetrom >= 3,5 m/s
  - snaga_7_9: medijan snage pri vjetru 7-9 m/s (koliko je turbina "efikasna")
  - udio_nepotpunih: % praznih redova
- nalazi:
  - prosječna snaga od 244 kW (turbina 92) do 462 kW (turbina 1)
  - Patv_prosjek i udio_pune_snage: 0,94, skoro ista informacija, zadržati jedno
  - turbine su u 6 redova; srednji red ima najveću snagu (395 kW), dva krajnja najmanju (322 i 314 kW)
  - turbina 126 se izdvaja po praznim redovima (9 %)
- algoritmi: K-means, hijerarhijsko klasteriranje (Ward), DBSCAN
- ograničenja: samo 134 objekta, nema "tačnih" grupa za provjeru, rezultat zavisi od izbora obilježja

## 7. Pojmovi koje treba znati objasniti

- ciljna varijabla: ono što model predviđa (kao "return value")
- ulazna (nezavisna) varijabla: ono na osnovu čega model predviđa (kao "parametri funkcije")
- regresija: predviđa broj (npr. kW)
- klasifikacija: predviđa kategoriju (binarna = 2 kategorije, da/ne)
- klasteriranje: grupiše podatke bez unaprijed poznatih oznaka
- Spearmanov koeficijent: mjeri da li jedna varijabla raste kad raste druga, ne mora biti po pravoj liniji; od -1 do 1
- Pearsonov koeficijent: mjeri linearnu vezu (po pravoj liniji)
- autokorelacija: koliko je varijabla povezana sa svojim ranijim vrijednostima
- data leakage (curenje podataka): kad model kao ulaz dobije informaciju koju u trenutku predviđanja ne bi imao; tada izgleda tačno na papiru, a u praksi ne radi
- neuravnotežene klase: jedna klasa je puno rjeđa od druge
- vremenska podjela: trening su raniji dani, test kasniji; nasumična podjela bi "pustila" budućnost u trening
- naivna prognoza: najjednostavnija pretpostavka (npr. "za 10 minuta snaga će biti ista kao sada"); dobar model mora biti bolji od nje

## 8. Šta znati odgovoriti ako profesorica pita

- zašto Ndir nije cilj: akumulirani ugao, kružna varijabla, različita nula po turbinama, prati vjetar, nema veza s ostalim varijablama
- zašto prag 3,5 m/s: graf 12, ispod toga je normalno pokretanje turbine
- da li je dataset dovoljno prljav: da; praznih polja je malo (1,05 %), ali ima puno nelogičnih vrijednosti (temperature > 300 °C i -273 °C, Wdir -3.030°, Ndir izvan kruga, negativna snaga, zastoji pri vjetru, prekid od 20 dana)
- slabost dataseta: nema pravih kategorijskih varijabli; kategorije pravimo sami (sektor smjera, sat u danu, zastoj da/ne)
- zašto ne sdwpf_full: Z1 je rađen na kddcup verziji, prelazak bi značio ponavljanje svega

## 9. Z3: šta slijedi (plan)

- radi se na Problemu 1 (predviđanje snage za 10 minuta)
- 3.1 odabir varijabli (zadržati / isključiti):
  - zadržati: Patv (trenutna), Wspd, prosjek Pab, Itmp, sat, turbina, Ndir kao sin/cos
  - isključiti: Day (samo redni broj dana), Tmstamp (koristimo sat iz njega), TurbID kao običan broj, Pab2 i Pab3 (zamijenjeni prosjekom), Prtv (slaba veza)
  - pažnja: ništa iz budućnosti ne smije biti ulaz
- 3.2 grupe varijabli, npr.:
  - G1 vjetar: Wspd, Wdir
  - G2 stanje turbine: trenutna Patv, prosjek Pab
  - G3 temperature: Itmp, Etmp (uz oznaku sumnjivih)
  - G4 vrijeme: sat u danu
  - G5 turbina: oznaka, položaj x, y
- 3.3 scenariji: S1 = G1, S2 = G1 + G2, S3 = G1 + G2 + G3 ... da se vidi doprinos svake grupe
- 3.4 nove značajke (feature engineering):
  - Wspd na treću (snaga vjetra raste s kubom brzine)
  - sat kao sinus i kosinus (23 h i 0 h su blizu)
  - ranije vrijednosti snage i vjetra (prije 10, 20, 30 min)
  - prosjek snage i vjetra u zadnjih sat vremena
  - promjena brzine vjetra u zadnjih sat vremena
  - oznaka za Etmp > 300 °C i za Itmp < -50 °C
- 3.5 odabir značajki: korelacija, Mutual Information, važnost iz Random Forest, LASSO; sve samo na trening podacima
- 3.6 završna tablica scenarija: iste varijable bez i sa novim značajkama
- pažnja (greška iz Adilovog Week8 notebooka): scaler.fit_transform(x_test) je pogrešno; na testu ide samo scaler.transform(x_test), jer se sve što "uči" iz podataka uči samo na treningu

## 10. Fajlovi u folderu

- EDA_vjetroturbine.ipynb: Z1 analiza
- Eksploratorna analiza podataka o radu vjetroturbina.docx: Z1 izvještaj
- info.md: bilješke uz Z1
- Z2_moguci_problemi.ipynb: Z2 analiza (pokreće se iz istog foldera u kojem je SDWPF_dataset)
- Catic_Meho_IB220292_Z2.docx: Z2 izvještaj za predaju
- pregled_projekta.md: ovaj fajl
- potrebni Python paketi: pandas, numpy, matplotlib, seaborn, scipy, scikit-learn, ipykernel
