# Andrea Bertelli — Fitness AI Platform

Piattaforma web per la generazione di schede di allenamento personalizzate con AI.
**Sito:** https://andrea-bertelli.vercel.app  
**Contatto:** bertelli.andrea10.86@gmail.com

---

## Struttura del Progetto

```
├── index.html          → App completa (SPA monopagina)
├── api/
│   └── chat.js         → Proxy serverless per API Anthropic
├── vercel.json         → Configurazione Vercel + header sicurezza
└── README.md
```

---

## Deploy su Vercel (GitHub)

### 1. Carica i file su GitHub

```bash
# Nella tua repo GitHub (mrandrea2)
git clone https://github.com/mrandrea2/TUO-REPO.git
cd TUO-REPO

# Copia tutti i file del progetto nella cartella
# poi:
git add .
git commit -m "Add Andrea Bertelli Fitness AI MVP"
git push origin main
```

### 2. Configura la variabile d'ambiente su Vercel

Nel pannello Vercel:
1. Vai su **Settings → Environment Variables**
2. Aggiungi: `ANTHROPIC_API_KEY` = la tua chiave API Anthropic
3. Scope: **Production** + **Preview**
4. Clicca **Save**

### 3. Redeploy

Dopo aver aggiunto la variabile, fai un nuovo deploy:
- Dashboard Vercel → **Deployments** → **Redeploy**

---

## Funzionalità Incluse

### Utenti
- Registrazione con email/password + consenso GDPR obbligatorio
- Login utente e login Coach (Andrea) separati
- Ruolo admin: vede pannello gestione atleti

### Anamnesi
- Dati antropometrici (età, peso, altezza, sesso)
- Obiettivi di allenamento (toggle multiplo)
- Sport praticati (12 discipline)
- Condizioni cliniche e farmaci (protetto GDPR Art. 9)
- Massimali e progressi

### Generatore Schede AI
- 7 tipi di scheda (settimanale, singola sessione, programmi, ecc.)
- Focus obiettivo personalizzabile
- Durata, attrezzatura, intensità configurabili
- Note speciali per ogni scheda
- Chiamata a Claude Sonnet via `/api/chat` (proxy sicuro)
- Fallback con scheda di qualità se API non disponibile
- Export PDF con jsPDF

### Abbonamenti
- Piano Free (3 schede/mese)
- Pro Mensile €29/mese
- Pro Annuale €199/anno
- Integrazione Stripe (da completare con Stripe.js)

### Consulenza Diretta
- Modal con form di contatto
- Email diretta: bertelli.andrea10.86@gmail.com
- Link al sito: andrea-bertelli.vercel.app

### Compliance GDPR / Legal
- **Privacy Policy** completa (Art. 13 GDPR)
- **Cookie Policy** (Art. 122 D.Lgs. 196/2003)
- **Termini di Servizio** (D.Lgs. 206/2005 - Codice del Consumo)
- Cookie banner con 3 opzioni (Accetta tutti / Solo necessari / Personalizza)
- Consenso esplicito ai dati sanitari (Art. 9 GDPR)
- Doppio consenso in registrazione (Privacy + Termini)
- Diritto di recesso 14 giorni menzionato
- Informativa trasferimenti extra-UE (Anthropic, Vercel, Stripe)

### Sicurezza
- Header HTTP di sicurezza (vercel.json)
- Chiave API mai esposta al frontend
- Validazione form lato client
- Proxy serverless per tutte le chiamate AI

---

## Prossimi Step Consigliati

### Priorità Alta
1. **Supabase** (auth + database): sostituisce il mock auth con un sistema reale
   - `npm install @supabase/supabase-js`
   - Tabelle: `users`, `anamnesi`, `schede`
2. **Stripe** (pagamenti reali):
   - Aggiungi `stripe` in `api/checkout.js`
   - Usa Stripe.js nel frontend per il form carta
3. **P.IVA** nella Privacy Policy e footer (da inserire)

### Priorità Media
4. **Email transazionale** (Resend o SendGrid): conferma registrazione, invio scheda PDF via mail
5. **Dominio personalizzato**: collegalo a Vercel nelle impostazioni
6. **Logo/favicon** Andrea Bertelli

### Priorità Bassa
7. **Notifiche WhatsApp**: integra Twilio o WhatsApp Business API per utenti Pro Annuale
8. **Dashboard progressi**: grafici con Chart.js per tracking nel tempo
9. **Comunità**: sezione forum/community per utenti Pro Annuale

---

## Credenziali di Test

| Email | Password | Ruolo |
|-------|----------|-------|
| mario@email.it | password123 | Utente normale |
| (pulsante dedicato) | — | Coach Andrea |

---

## Contatti & Supporto

**Andrea Bertelli**  
✉️ bertelli.andrea10.86@gmail.com  
🌐 https://andrea-bertelli.vercel.app
