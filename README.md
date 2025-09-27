# react-native-camera-extended

Applicazione Expo/React Native dimostrativa pensata per essere facilmente riusabile in progetti futuri (anche come base per un eventuale package npm). Fornisce una galleria locale volatile, una fotocamera full-screen con registrazione video e selezione immagini, oltre a una preview con filtri basici.

## Requisiti

- Node.js 18+
- Expo CLI (`npm install -g expo-cli`) opzionale ma consigliato

## Installazione

```bash
npm install
npm run start
```

Avvia il progetto sul tuo dispositivo o simulatore con le classiche scorciatoie di Expo (`i` per iOS, `a` per Android, `w` per web – quest'ultimo solo per debugging base, la fotocamera richiede un dispositivo reale o emulatori con supporto camera).

## Funzionalità principali

- **Galleria immediata**: Foto singola a tutto schermo, foto multiple aggregate in stile chat con anteprima 1+2 e badge `+X` per le restanti; i video restano sempre separati.
- **Visualizzatore full-screen**: Foto con carosello swipe; video con player nativo.
- **Camera riusabile**: Cattura foto e video, toggle flash, chiusura rapida, selezione immagini da libreria.
- **Preview con filtri**: Originale, Mono, Caldo e Vivido tramite overlay leggeri; possibilità di scartare o confermare prima del salvataggio.
- **Libreria compatibile**: le immagini scelte dalla galleria vengono normalizzate con `expo-media-library` per funzionare anche con gli URI `ph://` di iOS.
- **Storage volatile**: I media approvati restano disponibili finché l’app resta aperta; niente persistenza su disco.

## Struttura sorgente

- `App.tsx`: Schermata principale condivisa, importata dalla route `app/index.tsx`.
- `app/_layout.tsx`: Configurazione Expo Router (header disabilitato).
- `app/index.tsx`: Route unica che re-esporta la schermata principale.
- `src/components/CameraModal.tsx`: Fotocamera full-screen riusabile con preview.
- `src/components/PhotoPreview.tsx`: Gestione filtri e approvazione foto.
- `src/components/MediaGallery.tsx`: Renderizza galleria aggregata + lista video.
- `src/components/MediaViewerModal.tsx`: Visualizzatore full-screen per foto/video.
- `src/types/media.ts`: Tipi condivisi per elementi multimediali.

## Personalizzazioni

- Aggiungi nuovi filtri aggiornando le configurazioni in `src/constants/filters.ts`.
- Integra storage persistente sostituendo lo stato in memoria con AsyncStorage o soluzioni lato server.
- La `CameraModal` è pensata per essere estratta e pubblicata come componente riusabile: accetta `onMediaCaptured` con un singolo `MediaItem` e gestisce internamente l’intero flusso di acquisizione.

## Limitazioni note

- L’aggregazione delle foto utilizza le prime tre immagini ordinate per data di creazione (nuove in cima).
- Gli effetti dei filtri sono puramente visivi: le immagini originali restano invariate e l'effetto viene applicato in fase di rendering.
- La durata dei video restituita dipende da quanto fornito da `expo-camera`; su piattaforme Web potrebbe non essere disponibile.
