# JARVIS Mobile Beta — iPhone senza Mac

Questa è una PWA/Web App offline-first pensata per essere provata direttamente da un iPhone.

## Installazione sul tuo iPhone

1. Devi avere una copia dei file ospitata su un normale sito HTTPS.
2. Apri `index.html` tramite il sito con Safari.
3. Tocca Condividi.
4. Seleziona **Aggiungi alla schermata Home**.
5. Avvia JARVIS dalla nuova icona.

## Funzioni della beta mobile

- Chat JARVIS
- modalità offline
- memoria locale tramite localStorage
- input vocale quando Safari lo supporta
- output/interazione pronta per voce
- accesso alla fotocamera tramite selettore immagini
- modulo Visione/OCR predisposto
- modulo 3D beta
- PWA installabile sulla Home
- service worker per cache offline

## Importante

Il file ZIP da solo non può essere "installato" su iPhone come una app iOS nativa.
Per una PWA, i file devono essere serviti da un sito HTTPS. Se non hai un hosting,
puoi usare temporaneamente un servizio di hosting statico.

Questa PWA non può sostituire tutti i privilegi di un'app nativa iOS: accesso a
modelli on-device avanzati, background execution, controllo di altre app e alcune
API hardware richiedono le API native e le autorizzazioni Apple.
