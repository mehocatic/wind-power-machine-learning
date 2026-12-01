# bilješke uz eda analizu

za temu sam odabrao predviđanje proizvodnje električne energije vjetroturbina.
koristio sam sdwpf skup podataka koji sadrži mjerenja sa 134 turbine tokom 245 dana

do sada sam pregledao strukturu podataka, nedostajuće vrijednosti, raspodjele i odnose među varijablama
rezultate i postupak sam zapisao u izvještaju, a analizu radio u pythonu.

neke stvari koje sam primijetio:

- u 49.518 zapisa nedostaju sva mjerenja, što je 1,05 % cijelog skupa, a kod turbine 126 postoji prekid od skoro 20 dana
- u 258.611 zapisa vanjska temperatura je iznad 300 °c, a takva očitanja pojavljuju se kod 12 turbina pa nisam siguran kako su te vrijednosti nastale ni kako je najbolje postupiti s njima...
- brzina vjetra i aktivna snaga pokazuju jaku pozitivnu povezanost, ali se pri jačem vjetru pojavljuju i mjerenja snage blizu nule
- uglovi tri lopatice su jako povezani i nisam siguran koliko će svaka od tih varijabli biti korisna u daljem radu

očekivao sam da će biti više praznih ili neobičnih vrijednosti...ipak mi je zanimljivo što se i pri sličnoj brzini vjetra mogu vidjeti dosta različite vrijednosti snage
zbog toga bih volio nastaviti s ovim podacima i vidjeti šta još mogu zaključiti.

mislite li da u ovom skupu ima dovoljno materijala za ostatak projekta? značilo bi mi vaše mišljenje o tome da li da nastavim s njim i šta biste mi savjetovali za dalje.
