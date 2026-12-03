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
