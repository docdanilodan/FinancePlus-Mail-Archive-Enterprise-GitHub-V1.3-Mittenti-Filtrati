# FinancePlus Mail Archive Enterprise - Web App Google Apps Script
## Versione 1.2 - Auto clienti/mittenti, impostazioni salvate, eliminazione email salvate

Questa versione aggiunge le funzioni richieste:

- riconoscimento automatico dei clienti da email e allegati;
- creazione automatica dell'anagrafica cliente nel foglio `Clienti`;
- rilevazione automatica dei mittenti da Gmail;
- cartella temporanea per documenti non abbinati;
- impostazioni salvate una sola volta nel foglio `Configurazione`;
- scarico automatico tramite trigger orario;
- gestione di piu email per ogni scarico;
- eliminazione da Gmail delle email selezionate gia salvate;
- opzionale cestinamento automatico Gmail dopo archiviazione senza errori;
- report PDF cliente e mittente;
- controllo duplicati tramite hash MD5.

---

## File inclusi

- `Code.gs` - backend Gmail, Drive, Sheet, PDF, trigger automatici ed eliminazione email.
- `Index.html` - dashboard web FinancePlus.
- `appsscript.json` - manifest con autorizzazioni Gmail, Drive, Documenti, Fogli e trigger.
- `ISTRUZIONI_RAPIDE.txt` - passaggi sintetici.

---

## Installazione

1. Apri Google Apps Script.
2. Apri il progetto gia creato oppure crea un nuovo progetto.
3. Incolla tutto il contenuto di `Code.gs` nel file `Code.gs`.
4. Crea o sostituisci il file HTML `Index.html` con il contenuto del file incluso.
5. Attiva la visualizzazione del manifest da **Impostazioni progetto**.
6. Sostituisci `appsscript.json` con quello incluso.
7. Salva tutto.
8. Esegui la funzione `setup`.
9. Autorizza Gmail, Drive, Documenti, Fogli e Trigger.
10. Vai su **Esegui il deployment > Gestisci deployment > Matita > Nuova versione**.
11. Distribuisci e riapri il link della Web App.

---

## Primo utilizzo

1. Apri la Web App.
2. Premi **Inizializza struttura**.
3. Vai su **Scarica Mail**.
4. Imposta una sola volta:
   - data inizio;
   - data fine oppure spunta `Fino a oggi automaticamente`;
   - massimo thread da elaborare;
   - report automatici;
   - eventuale cestinamento Gmail dopo archiviazione senza errori.
5. Premi **Salva impostazioni**.
6. Premi **Scarica adesso**.

Le impostazioni restano salvate nel Registro Master, foglio `Configurazione`.

---

## Scarico automatico

Dalla Web App puoi premere:

- **Attiva automatico**: crea un trigger orario che esegue lo scarico usando le impostazioni salvate.
- **Disattiva automatico**: rimuove il trigger automatico.

La frequenza minima in Apps Script e una volta ogni ora.

---

## Clienti automatici

Il cliente viene riconosciuto da:

- oggetto email;
- corpo email;
- nome allegato;
- testo OCR del PDF o immagine;
- visura camerale;
- bilancio;
- centrale rischi;
- partita IVA;
- codice fiscale;
- PEC.

Se il cliente viene riconosciuto, viene creata automaticamente la relativa anagrafica nel foglio `Clienti`.

Se il cliente non viene riconosciuto, i file vengono salvati nella cartella:

`Temporanea - Da abbinare / DA VERIFICARE`

Se viene trovata solo una partita IVA o un codice fiscale, il sistema crea una cartella provvisoria tipo:

- `PIVA_12345678901`
- `CF_DNGDNL80T27B963A`

---

## Mittenti automatici

I mittenti sono presi automaticamente da Gmail dal campo `From` e aggiornati nel foglio `Mittenti`.

Non devi inserirli manualmente.

---

## Eliminazione mail salvate

Nella sezione **Elimina Mail Salvate** puoi:

1. caricare l'elenco delle email gia presenti nel registro;
2. selezionare una o piu email;
3. premere **Elimina selezionate da Gmail**.

Le email vengono spostate nel **Cestino Gmail**, non eliminate definitivamente.

---

## Alias

Il foglio `Alias` e facoltativo.

Serve solo per aiutare il riconoscimento quando un cliente e scritto in modo abbreviato o ambiguo.

Esempio:

| Cliente ufficiale | Alias |
|---|---|
| ROSSI COSTRUZIONI S.R.L. | ROSSI |
| ROSSI COSTRUZIONI S.R.L. | ROSSI COSTRUZIONI |
| ROSSI COSTRUZIONI S.R.L. | 01234567890 |

---

## Note importanti

- Gli allegati duplicati non vengono risalvati grazie all'hash MD5.
- Le email non riconosciute non si perdono: finiscono nella cartella temporanea.
- Le impostazioni si salvano una volta e vengono riutilizzate.
- Per vedere le modifiche dopo aver aggiornato il codice, devi pubblicare una **Nuova versione** del deployment.


## Filtro mittenti autorizzati - V1.3

Questa versione scarica e archivia esclusivamente email e allegati provenienti dai seguenti indirizzi:

- elibetty731@gmail.com
- Valentinaboratto82@gmail.com
- stefano.faraone@eurofintechsrl.it
- praticheBS@proton.me
- sergio.pedolazzi@katudi.it
- paolo.baldinelli@katudi.it
- pratiche@katudi.it
- niccolo.sovico@ener2crowd.com

Il filtro è impostato nel file `Code.gs`, dentro `CONFIG.ALLOWED_SENDERS`. Tutte le altre email vengono ignorate anche se contengono allegati.
