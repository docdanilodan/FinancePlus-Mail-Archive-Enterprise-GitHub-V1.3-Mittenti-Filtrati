# FinancePlus Mail Archive Enterprise - V1.3

Web App Google Apps Script per archiviazione automatica Gmail + Drive con filtro mittenti autorizzati, riconoscimento clienti da email/allegati, anti-duplicati MD5, report PDF e cancellazione selettiva delle email salvate.

## Filtro mittenti attivo

La versione V1.3 scarica **solo** email e allegati provenienti da questi indirizzi:

- elibetty731@gmail.com
- Valentinaboratto82@gmail.com
- stefano.faraone@eurofintechsrl.it
- praticheBS@proton.me
- sergio.pedolazzi@katudi.it
- paolo.baldinelli@katudi.it
- pratiche@katudi.it
- niccolo.sovico@ener2crowd.com

Il filtro è definito in `Code.gs` dentro `CONFIG.ALLOWED_SENDERS`.

## Funzioni principali

- Scarico email e allegati da Gmail.
- Esclusione Posta inviata e Bozze.
- Riconoscimento automatico cliente da oggetto, corpo email, nome allegato e testo estratto.
- Creazione anagrafica cliente automatica.
- Cartella temporanea per documenti non abbinati.
- Registro Master Google Sheet.
- Anti-duplicati tramite hash MD5.
- Report PDF cliente e mittente.
- Eliminazione/cestinamento Gmail delle email salvate selezionate.
- Trigger automatico dopo salvataggio impostazioni.

## Installazione rapida

1. Crea un nuovo progetto in Google Apps Script.
2. Copia `Code.gs`.
3. Crea file HTML `Index` e copia `Index.html`.
4. Attiva il manifest e incolla `appsscript.json`.
5. Esegui `setup`.
6. Autorizza Gmail, Drive, Docs e Sheets.
7. Distribuisci come App Web.

