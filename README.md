# Scalda — Controllo BLE

PWA per il dispositivo BLE `scalda`: temperatura NTC/TEMP e 3 LED esterni.

## File
- `index.html` — interfaccia e logica Web Bluetooth
- `manifest.webmanifest` — manifest PWA (mancava)
- `sw.js` — service worker per l'uso offline (mancava)
- `icons/icon.svg` — icona (mancava)
- `index-originale.html` — il file originale caricato, intatto

## Pagina pubblicata
https://christiandalvit80.github.io/scalda-ble/

## Come provarla
Web Bluetooth funziona solo in un contesto sicuro: **HTTPS** oppure **localhost**,
e su Chrome/Edge (Android, Windows, macOS, Linux). Non funziona su iPhone/iPad
e non funziona aprendo il file con `file://`.

Prova locale dal computer:
```
cd scalda-ble
python3 -m http.server 8000
```
poi apri `http://localhost:8000` in Chrome/Edge.

Per usarla dal telefono serve pubblicarla su HTTPS (es. GitHub Pages, Netlify,
o un server di casa con certificato) e aprirla da Chrome Android.

## Protocollo (invariato rispetto all'originale)
- Nome dispositivo: `scalda`
- Servizio: `a7c10000-5d3e-4a8b-9c11-2f6b0e7d1000`
- TEMP: `a7c10001-...`, NTC: `a7c10007-...` (valori testuali)
- LED 1/2/3: `a7c10004/05/06-...` (scrittura di un byte 0/1)

## Correzioni rispetto all'originale
1. NTC e TEMP non si sovrascrivono più sullo stesso numero: la NTC è il valore
   grande, la TEMP è mostrata sotto. Prima vinceva l'ultima arrivata.
2. Aggiunti manifest, service worker e icona: prima erano referenziati ma
   assenti, quindi installazione e offline non potevano funzionare.
3. Riconnessione allo stesso dispositivo senza riaprire il selettore BLE.
4. Pulsanti disabilitati durante connessione e scritture (niente doppi tocchi).
5. Scrittura LED con risposta quando supportata, con fallback.
6. Alla disconnessione gli stati LED vengono azzerati.
7. Temperatura formattata a un decimale; log limitato a 200 righe.
