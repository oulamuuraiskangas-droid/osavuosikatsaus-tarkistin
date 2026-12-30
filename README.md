# Osavuosikatsauksen tiivistäjä

Tekoäly tiivistää pankin osavuosikatsauksen verkkosivulle, ja tavallinen koodi tarkistaa luvut ennen julkaisua.

## Ongelma
Tekoäly voi kirjoittaa väärän luvun yhtä sujuvasti kuin oikean. Lukijan on vaikea huomata virhettä.

## Mitä tein
1. **Hae:** skripti etsii uusimman katsauksen ja lataa pdf:n.
2. **Lue:** Claude poimii seitsemän tunnuslukua ja lainaa kohdan, josta kukin löytyi.
3. **Tarkista:** koodi etsii lainaukset pdf:stä ja vertaa tekstin lukuja, yksiköitä ja suuntia niihin.
4. **Päivitä:** hyväksytyt luvut vaihtuvat sivulle.

## Mitä siitä tuli
Jos yksikin tarkistus epäonnistuu, sivu ei päivity. Sivulla voi itse muuttaa lukuja ja kokeilla, huomaako tarkistin virheen. Tarkistin ei tunnista vääriä syitä, joten viimeisen lukukerran tekee ihminen.

Tein projektin yhdessä Clauden kanssa. Esimerkkiaineisto on Aktia Pankin julkinen osavuosikatsaus. Projekti ei ole pankin julkaisu eikä sijoitussuositus.

## Tiedostot
- `index.html`: sivu ja selaimessa toimiva tarkistin
- `data.json`: sivun luvut
- `putki.py`: haku, poiminta ja tarkistus

Oula Muuraiskangas
