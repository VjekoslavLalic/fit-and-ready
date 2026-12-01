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
