# MoveQuest (Fit and Ready)

Fitness runner game you play with your whole body. The phone or laptop camera watches you, and you step left and right, jump, squat and raise your arms to run through 7 worlds with 45 levels each.

Igra za vježbanje koju igraš cijelim tijelom. Kamera mobitela ili laptopa prati tvoje pokrete: korakni lijevo ili desno, skoči, čučni i podigni ruke.

## Igranje

1. Otvori link igre u Chromeu (mobitel, tablet ili laptop).
2. Na početnom ekranu odaberi **Kamera**, mapu i stisni **Nastavi**.
3. Dopusti pristup kameri.
4. Nasloni uređaj uspravno u visini struka i odmakni se 2–3 m dok te kamera ne vidi od glave do pete.
5. Stani mirno na trenutak i igra kreće sama.

## Igrači

Pri prvom otvaranju igra pita za ime. Gumb s imenom na početnom ekranu otvara popis igrača: tu se dodaje novi igrač, prebacuje između igrača ili briše igrač. Svaki igrač ima svoj avatar, otključane nivoe, zvjezdice i najbolje rezultate, a popis je poredan po zvjezdicama. Sve se zasad sprema samo na tom uređaju i u tom pregledniku. Prijava i zajednička ljestvica dolaze kasnije.

Za veliki ekran: Smart View ili kabel USB-C na HDMI s mobitela, ili laptop spojen na TV.

## Trening

- **Kalorije i aktivne minute:** igra svake sekunde procijeni napor prema pokretima koje vidi (MET vrijednosti iz 2024 Compendium of Physical Activities) i pomnoži s težinom igrača (upisuje se u Avataru). To je procjena, slična pametnom satu.
- **📈 Napredak:** graf zadnjih 7 dana, tjedni cilj od 150 aktivnih minuta (preporuka Svjetske zdravstvene organizacije) i niz dana zaredom.
- **⭐ Dnevni izazov:** isti nivo za sve igrače tog dana, na mapi koja se mijenja svaki dan.
- **🧘 Zagrijavanje i istezanje:** zagrijavanje se nudi jednom dnevno prije nivoa, a istezanje nakon nivoa.
- **Stanice s vježbama:** u nivoima lik stane, a kamera broji podizanja koljena, čučnjeve ili jumping jackove. U načinu dodira, svaki dodir ekrana ili Space broji jedno ponavljanje.

## Zabava

- **🛍️ Trgovina:** novčići iz nivoa kupuju tragove, aure i slavlja na cilju.
- **Pojačanja na stazi:** magnet, dupli novčići, usporavanje i štit.
- **🎵 Glazba:** igra je sama sklapa za svaki svijet, a može se isključiti.
- **Boss na nivou 15 svake razine:** svako uspješno izbjegavanje ga slabi. Pobjeda daje ključ 🔑.

## Natjecanje

- **Utrka s rekordom:** dok igraš već prijeđeni nivo, vidiš svoje bodove naspram svog najboljeg prolaza u istoj sekundi.
- **⚔️ Dvoboj:** dva igrača na istom uređaju igraju isti nivo jedan za drugim, a pobjeđuje više bodova.
- **🏆 Ljestvica igrača na ovom uređaju:** zvjezdice, kalorije ovaj tjedan, dnevni izazov i niz dana.
- **🔑 Bonus nivo "Zlatna staza":** po jedan za svaki svijet, otključava se ključem.
- **Online ljestvica i prijava:** sve je pripremljeno, ali treba još besplatna online baza (npr. Firebase), koju će vlasnik projekta napraviti i dati podatke za spajanje.

## Grafika

Gumb **Grafika** nudi Auto, Visoka, Srednja, Niska i TV (Smart View). Auto se sam spušta ako igra zapinje, a TV način crta 30 sličica u sekundi uz zrcaljenje ekrana.

## Kontrole

| Pokret | Što radi |
|---|---|
| Korak lijevo / desno | Promjena trake |
| Skok | Preskakanje debala, rupa, krokodila |
| Čučanj | Ispod greda, ptica, kroz tunele |
| Obje ruke gore | Duhovna vrata (štit), novi nivo bez dodira |

Bez kamere: povlačenje prstom ili strelice na tipkovnici (način **Dodir i tipke**).

## Tehnički

- Sve je u jednoj datoteci `index.html`, bez build koraka.
- Praćenje pokreta: MediaPipe Pose Landmarker (učitava se s CDN-a pri prvom pokretanju).
- Kamera radi samo preko `https://`, zato igra ide na GitHub Pages.
- Napredak, avatar i postavke spremaju se u pregledniku na uređaju.
- `DEV_UNLOCK` u `index.html` trenutno otključava sve nivoe za testiranje.
