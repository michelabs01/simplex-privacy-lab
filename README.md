# 🛡️ SimpleX Chat: Zero-ID Messaging & Self-Hosted Lab

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Security](https://img.shields.io/badge/Cryptography-Post--Quantum-00C853?style=for-the-badge&logo=letsencrypt&logoColor=white) ![Privacy](https://img.shields.io/badge/Identity-Zero--ID-111111?style=for-the-badge&logo=torproject&logoColor=white)
![Security](https://shields.io)
![Privacy](https://shields.io)

Un laboratorio pratico e riproducibile per analizzare **SimpleX Chat**, il primo protocollo di messaggistica istantanea progettato per operare **senza alcun identificativo utente** (nessun numero di telefono, email, username o chiave pubblica statica globale).

In questo progetto ho deployato un'infrastruttura self-hosted completa (**Server SMP + Server XFTP**) tramite Docker e ho simulato una comunicazione End-to-End via terminale per dimostrare:
1. Come avviene lo scambio messaggi senza un registro centrale degli utenti.
2. La separazione architetturale tra messaggistica testuale (**SMP**) e trasferimento file cifrati (**XFTP**).
3. La protezione contro l'analisi dei metadati (*traffic analysis*) tramite padding a dimensione fissa verificato con `tcpdump`.

---

## 📌 Indice
1. [Perché SimpleX? Casi d'uso reali](#-perché-simplex-casi-duso-reali)
2. [Come funziona senza numero di telefono](#-come-funziona-senza-numero-di-telefono)
3. [Architettura dei Server: SMP vs XFTP](#-architettura-dei-server-smp-vs-xftp)
4. [Vantaggi e Svantaggi (Trade-offs)](#-vantaggi-e-svantaggi-trade-offs)
5. [Guida Pratica Step-by-Step (Lab CLI)](#-guida-pratica-step-by-step-lab-cli)
6. [Analisi Tecnica & Verifica sul Campo (`tcpdump`)](#-analisi-tecnica--verifica-sul-campo-tcpdump)

---

## 🌍 Perché SimpleX? Casi d'uso reali

A differenza delle app tradizionali (WhatsApp, Telegram, Signal) che richiedono un numero di telefono o un ID persistente per instradare i messaggi, SimpleX elimina l'identità a livello di rete. Questo risolve scenari concreti ad alto rischio:

* **Giornalismo investigativo e Whistleblowing:** Le fonti inviano soffiate e documenti tramite link monouso senza esporre numeri SIM. Anche in caso di sequestro del server, non esiste alcun registro storico delle relazioni tra fonte e giornalista.
* **Attivismo e difesa dei diritti umani:** L'assenza di un grafo sociale centralizzato impedisce di mappare un'intera rete di contatti partendo dall'analisi di un singolo server o dispositivo compromesso.
* **Incident Response aziendale (Out-of-Band):** Team CSIRT/SOC utilizzano istanze SMP/XFTP self-hosted come canale di comunicazione di emergenza isolato durante attacchi ransomware, quando l'infrastruttura IT/email principale è compromessa.
* **Comunità riservate:** I gruppi non hanno un elenco centralizzato su un server; ogni membro comunica tramite code separate gestite dagli amministratori, impedendo lo *scraping* massivo dei partecipanti.
* **Compartimentazione quotidiana:** Ideale per dispositivi senza SIM o per mantenere profili completamente isolati sullo stesso telefono (lavoro, vita privata, community) senza rischio di correlazione.

---

## 🔐 Come funziona senza numero di telefono

SimpleX sostituisce gli account utente tradizionali con una combinazione di code effimere e crittografia asimmetrica:

```text
[Alice Client] ──(1. Scrive nella Coda A)──> [Server SMP 1] ──(2. Legge Coda A)──> [Bob Client]
[Alice Client] <─(4. Legge Coda B)───────── [Server SMP 2] <─(3. Scrive Coda B)── [Bob Client]
```

1. **Code unidirezionali temporanee (Simplex Queues):** Per ogni singola chat tra Alice e Bob vengono create **due code separate** (una per ricevere, una per inviare), che possono risiedere anche su server diversi.
2. **Identificativi *Pairwise* (a coppie):** L'indirizzo della coda cambia per ogni singolo contatto. Se Alice parla con Bob e Charlie, usa due indirizzi crittografici totalmente scollegati: nemmeno i server possono dimostrare matematicamente che dietro quelle due code ci sia la stessa persona.
3. **Scambio chiavi Out-of-Band:** La connessione iniziale avviene condividendo un link monouso o un QR code fuori dalla rete SimpleX. Questo trasporta l'indirizzo della coda iniziale e le chiavi crittografiche, prevenendo attacchi *Man-in-the-Middle* (MITM).
4. **Crittografia a doppio livello e Post-Quantum:**
   * **Livello End-to-End:** *Double Ratchet* con scambio di chiavi ibrido resistente ai computer quantistici (*Streamlined NTRU Prime*).
   * **Livello Trasporto:** Cifratura *NaCl cryptobox* tra client e server per autorizzare la lettura/scrittura nella coda senza identificare l'utente.
5. **Stato 100% locale:** Rubrica, cronologia e chiavi vivono solo in un database SQLite cifrato sul dispositivo dell'utente.

---

## 🏗️ Architettura dei Server: SMP vs XFTP

SimpleX separa il trasporto dei **messaggi di testo** dal trasferimento dei **file pesanti**, utilizzando due server stateless distinti.

### 1. Server SMP (`simplex-smp`) — *SimpleX Messaging Protocol*
* **Ruolo:** Agisce come un **ufficio postale cieco**. Non gestisce account, ma semplici code di memoria unidirezionali.
* **Ciclo di vita del messaggio:** Il destinatario crea una coda ottenendo due chiavi: una di *lettura* (privata) e una di *scrittura* (condivisa col mittente). Appena il destinatario scarica il messaggio, il server lo **elimina definitivamente** dalla memoria/disco.
* **Anti-Traffic Analysis:** Tutti i pacchetti SMP hanno una **dimensione fissa** (blocchi da 16 KiB tramite padding). Un osservatore di rete non può distinguere un `"a"` da un lungo paragrafo.

### 2. Server XFTP (`simplex-xftp`) — *SimpleX File Transfer Protocol*
* **Ruolo:** Storage temporaneo a frammenti cifrati (*chunked storage*) progettato per trasferire file senza rivelarne metadati.
* **Ciclo di vita del file:**
  1. Il mittente spezza il file in **blocchi cifrati indipendenti** di dimensioni standard.
  2. Carica i blocchi sul server XFTP.
  3. Invia al destinatario, tramite il canale sicuro **SMP**, un piccolo messaggio con la "mappa" (URL dei blocchi + chiavi di decifratura).
  4. Il destinatario scarica e ricompone il file in locale. I blocchi sul server XFTP vengono eliminati dopo il download o alla scadenza configurata.

| Caratteristica | Server SMP (`simplex-smp`) | Server XFTP (`simplex-xftp`) |
| :--- | :--- | :--- |
| **Contenuto** | Testo, inviti, segnali di controllo, puntatori ai file. | Immagini, video, audio e documenti. |
| **Persistenza** | Zero (cancellato subito dopo il download). | Temporanea (eliminato dopo il download / scadenza). |
| **Porta default** | `5223` (TCP/TLS) | `443` (HTTPS/TLS) |
| **Difesa Metadati** | Padding a dimensione fissa (16 KiB). | Frammentazione file + chiavi solo lato client. |

---

## ⚖️ Vantaggi e Svantaggi (Trade-offs)

| Aspetto | ✅ Vantaggi | ❌ Svantaggi / Compromessi |
| :--- | :--- | :--- |
| **Identità e Metadati** | Zero ID globali, zero numeri di telefono, nessuna rubrica caricata su server; protezione forte contro l'analisi del grafo sociale. | Nessuna ricerca globale per username: serve condividere attivamente un link o QR code per ogni nuovo contatto. |
| **Sicurezza** | Crittografia E2E + Post-Quantum attiva di default, padding a dimensione fissa e negabilità crittografica (*deniability*). | Se perdi il dispositivo senza un backup manuale esportato, **perdi per sempre** contatti e chat (nessun recupero cloud/SMS). |
| **Infrastruttura** | Facilmente self-hostabile; supporto nativo al routing via Tor (Orbot). | Senza notifiche push centralizzate tradizionali, su mobile può richiedere maggiore consumo batteria per il polling delle code. |
| **Multi-dispositivo** | Massima compartimentazione (profili multipli isolati sullo stesso device). | Sincronizzazione multi-device complessa: non è pensato per usare lo stesso profilo in tempo reale su PC e smartphone. |

---

## 🚀 Guida Pratica Step-by-Step (Lab CLI)

### Step 1: Deploy dei server SMP & XFTP con Docker Compose

```bash
echo "127.0.0.1 smp.local xftp.local" | sudo tee -a /etc/hosts
docker compose up -d
docker compose ps

SMP_FP=\$(cat data/smp/config/fingerprint)
XFTP_FP=\$(cat data/xftp/config/fingerprint)
echo "smp://\${SMP_FP}:labpassword@smp.local"
echo "xftp://\${XFTP_FP}@xftp.local"
```

![Docker Setup e Fingerprint](assets/01-docker-setup.png)

---

### Step 2: Build del client isolato ed esecuzione di Alice e Bob

```bash
docker build -t simplex-client -f Dockerfile.client .

# Terminale 1 (Alice)
docker run -it --rm --network host -v "\$PWD":/lab simplex-client \
  -d ./alice_db \
  -s "smp://<SMP_FINGERPRINT>:labpassword@smp.local" \
  --xftp-server "xftp://<XFTP_FINGERPRINT>@xftp.local"

# Terminale 2 (Bob)
docker run -it --rm --network host -v "\$PWD":/lab simplex-client \
  -d ./bob_db \
  -s "smp://<SMP_FINGERPRINT>:labpassword@smp.local" \
  --xftp-server "xftp://<XFTP_FINGERPRINT>@xftp.local"
```

---

### Step 3: Handshake Out-of-Band (`/c`) e Scambio Messaggi

1. **Alice** genera un link di invito monouso con `/c`.
2. **Bob** accetta la connessione con `/c <invitation_link>`.
3. Scambio messaggi cifrati End-to-End senza alcun numero di telefono o ID persistente:

![Chat CLI Alice e Bob](assets/02-cli-chat.png)

---

### Step 4: Trasferimento File Cifrato tramite XFTP (`/f` e `/fr`)

Per testare il protocollo **XFTP**, ho generato un file binario da 100 KiB (`archivio_riservato.bin`) e l'ho inviato da Alice a Bob:

```bash
# Creazione file di test da 100 KiB
dd if=/dev/urandom of=archivio_riservato.bin bs=1K count=100

# Su Alice (invio file)
/f @Bob archivio_riservato.bin

# Su Bob (ricezione e decifratura locale)
/fr 1
```

![Trasferimento File XFTP](assets/03-xftp-transfer.png)

---

## 🔬 Analisi Tecnica & Verifica sul Campo (`tcpdump`)

Per validare la resistenza contro l'analisi del traffico (*Traffic Analysis*), ho catturato i pacchetti TCP/TLS sull'interfaccia di loopback sulla porta del server SMP (`5223`) mentre Alice inviava prima un messaggio di **1 singolo carattere** (`@Bob a`) e subito dopo un **paragrafo lungo**:

```bash
sudo tcpdump -i lo port 5223 -nn
```

### Risultato osservato
Come mostrato nella cattura sottostante, indipendentemente dalla lunghezza del testo inserito dall'utente, tutti i payload applicativi trasmessi sul socket TLS hanno una **dimensione identica di `16406` byte** (`16384` byte = blocco SMP standardizzato da 16 KiB + `22` byte di record header TLS):

![Analisi Pacchetti tcpdump](assets/04-tcpdump-padding.png)

Questo impedisce a qualsiasi osservatore passivo sulla rete (ISP, Wi-Fi pubblico, relay) di dedurre la lunghezza dei messaggi scambiati o distinguere messaggi reali da traffico di controllo.

---

## 📚 Riferimenti Ufficiali
* [SimpleX Chat — Sito Ufficiale](https://simplex.chat)
* [SimpleX Messaging Protocol (SMP) — Specifiche Tecniche](https://github.com)
* [SimpleX File Transfer Protocol (XFTP) — Architettura](https://simplex.chatblog/20230301-simplex-file-transfer-protocol.html)
* [Audit di Sicurezza Indipendente — Trail of Bits](https://simplex.chatblog/20221108-simplex-chat-v4.2-security-audit-new-website.html)

## 📱 Demo Mobile Android (RealMi vs Galaxy su Server Self-Hosted)

Oltre ai client CLI su Docker, il laboratorio è stato testato con **due dispositivi Android virtuali affiancati** (`RealMi` e `Galaxy`) configurati per instradare tutto il traffico sul server SMP locale (`10.0.2.2`) senza numero di telefono, email o metadati identificativi:

![Connessione Zero-ID via QR Code](assets/05-mobile-qr-pairing.png)

![Chat E2EE Post-Quantum tra RealMi e Galaxy](assets/06-mobile-e2ee-chat.png)
