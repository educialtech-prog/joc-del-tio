# 🎄 El misteri del Tió de Nadal!

Escape room educativa i interactiva en català, pensada per jugar a casa o a l'escola amb infants. El joc té vuit minijocs diferents sobre les tradicions nadalenques catalanes. Cada repte superat desbloqueja tres cops al tió i un regal sorpresa.

## Juga-hi ara

Obre `index.html` amb Chrome, Edge, Firefox o Safari. No cal instal·lar res ni tenir connexió a internet. Funciona amb ordinador, tauleta, mòbil i pissarra digital.

## Publica'l a GitHub Pages

1. Crea un repositori nou a [GitHub](https://github.com/new). Per exemple, `escape-room-tio`. Si utilitzes el pla gratuït, fes-lo públic.
2. Descomprimeix el ZIP i puja **el contingut** de la carpeta `escape-room-tio` al repositori: `index.html`, `README.md` i la carpeta `assets`.
3. A GitHub, obre **Settings → Pages**.
4. A **Build and deployment**, selecciona **Deploy from a branch**.
5. Tria la branca `main` i la carpeta `/(root)`, i prem **Save**.
6. Quan acabi el desplegament, GitHub Pages et donarà una adreça del tipus `https://EL-TEU-USUARI.github.io/escape-room-tio/`.

Alternativament, si tens Git instal·lat, executa des de la carpeta del projecte:

```bash
git init -b main
git add .
git commit -m "Escape room del Tió de Nadal"
git remote add origin https://github.com/EL-TEU-USUARI/escape-room-tio.git
git push -u origin main
```

## 🎵 Afegeix la teva cançó del Caga Tió

Tens dues opcions:

- **Permanent al repositori:** posa l'enregistrament que tinguis permís de compartir a la carpeta `assets/`, amb el nom exacte `caga-tio.mp3`. Puja aquest fitxer a GitHub. El botó **Música** el reproduirà i permetrà fer pausa.
- **Només per jugar ara:** prem **MP3** i selecciona un fitxer d'àudio del teu dispositiu. Es reprodueix localment i no s'envia a cap servidor.

Per evitar reproducció automàtica inesperada, la música no s'inicia fins que algú prem el botó. El navegador pot necessitar una segona pulsació per iniciar-la després de seleccionar el fitxer.

## 🧩 Els vuit minijocs

1. **El tió té una gana de llop:** selecciona les dues fruites correctes, entre sis opcions absurdes.
2. **Operació tió calentó:** resol una endevinalla visual.
3. **Les lletres s’han escapat:** ordena les lletres de BASTÓ, amb dues lletres intruses.
4. **El gran cuiner de Nadal:** completa la recepta de l’escudella.
5. **La caixa forta de Nadal:** desxifra el dia de Nadal i obre el pany amb un teclat numèric.
6. **El menú s’ha barrejat:** emparella Nadal, Sant Esteve i Reis amb els seus plats tradicionals.
7. **Un pessebre trapella:** obre els nou amagatalls i busca el caganer. La ubicació canvia en cada partida.
8. **La missió dels Reis d’Orient:** troba els tres Reis entre sis personatges.

Pots demanar una pista o tornar a intentar una prova sense límit de temps ni penalitzacions. Després de cada repte, canta la cançó del tió i fes-hi tres cops. Recull el regal sorpresa i passa al repte següent.

## Personalitza el joc

A `index.html`, busca `const questions = [` per modificar els textos, les pistes i els regals. Els minijocs interactius es defineixen a les funcions `renderMulti`, `renderRiddle`, `renderWord`, `renderMenu`, `renderCode`, `renderMatch` i `renderHide`. Si vols més o menys cops, modifica `HITS_REQUIRED` (nombre enter positiu).

## Fitxers

- `index.html`: aplicació web completa, amb HTML, CSS i JavaScript en un únic fitxer.
- `assets/`: carpeta on afegir la cançó.
- `README.md`: aquesta guia.

No hi ha dependències externes ni recopilació de dades.
