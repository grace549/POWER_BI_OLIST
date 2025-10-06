# 📊 Power BI Project – Olist E-commerce Analysis  

## 🧾 Descrizione del progetto  
Questo progetto Power BI è stato realizzato come esercitazione finale sul dataset pubblico di **Olist**, una piattaforma di e-commerce brasiliana che collega venditori e clienti in tutto il paese.  
L’obiettivo è analizzare le performance di vendita e la soddisfazione dei clienti nel periodo **2016–2018**, attraverso un modello dati ottimizzato e visualizzazioni interattive.  

---

## 🎯 Obiettivi di analisi  
Il report consente di analizzare:  
- L’**andamento degli ordini nel tempo** per status e area geografica.  
- L’**andamento dei ricavi** nel tempo e per stato dell’ordine.  
- La **distribuzione del rating** delle recensioni dei clienti.  
- Approfondimenti tramite **drill-through** e **tooltip interattivo**.  

---

## 🧱 Modellazione dei dati  
Durante la fase di preparazione in **Power Query** è stata eseguita un’accurata **pulizia e selezione dei dati**, mantenendo solo le **tabelle e le colonne strettamente necessarie** all’analisi.  
Sono state eliminate le informazioni non utili e uniformati i campi per consentire relazioni coerenti e una modellazione efficiente.  

Il modello dati finale strutturato come **star schema**, è composto da:  
- **Sales** (tabella dei fatti) – contiene i dati di vendita, inclusi prezzo, ricavo, valore di spedizione e quantità.  
- **Customer** (dimensione cliente) – dati ID e geografici del cliente.  
- **Product** (dimensione prodotto) – dettagli sui prodotti venduti.  
- **Calendar** (dimensione calendario) – tabella temporale per analisi su base mensile e annuale.  

---

## 🧮 Misure principali

### Core Sales & Orders
- **Total Orders**  
  *Perché:* conteggia le righe di vendita (granularità di ordine/dettaglio) per analisi temporali, filtri per status, confronti geografici.  
- **Total Revenue**  
  *Perché:* ricavo totale come somma di **price + freight_value**.

### Time Intelligence (con Calendar)
- **Total Revenue PY** (Previous Year)  
  *Perché:* confronto anno su anno per il periodo selezionato (coerente con filtri/status).  
- **Revenue YoY %**  
  *Perché:* variazione % anno su anno per una lettura immediata del trend.  
- **Total Orders PY**  
  *Perché:* confronto YoY anche lato volumi.  
  
### Rating & Reviews
- **Average Rating**  
  *Perché:* KPI diretto di soddisfazione cliente; si collega naturalmente alla pagina *Rating Analysis*.  
- **Total Reviews**  
  *Perché:* volume di recensioni per dare robustezza alla media. 
- **Rating Distribution %**  
  *Perché:* percentuale di ciascun punteggio (1–5) sul totale, base del grafico a torta e del **tooltip dedicato**.  

---

### Collegamenti con UX
- **Order Analysis**  
  - *Total Orders, Total Revenue, Revenue YoY %, Orders %, Revenue PY*: supportano trend, confronti temporali e indicatori di sintesi.  
- **Rating Analysis**  
  - *Average Rating, Review Count, Rating Distribution %*: abilitano il grafico a torta e il **tooltip personalizzato** (distribuzione %, robustezza della media e dettagli per filtro attivo).  
- **Drill-through: Order Detail (dt_orderdetail)**  
  - *Order id, order purchase, customer state, product category name, total orders, revenue, revenue py*.
  

---

## 💡 Tooltip personalizzato  
È stato creato un **tooltip dedicato** e collegato al **grafico a torta** della pagina *Rating Analysis*.  
Quando l’utente passa il cursore su un mese del grafico a linee, il tooltip mostra in modo dinamico la distribuzione percentuale del rating suddivisa su voti passivi, detrattori o promotori. 


---

## 🔍 Drill-through  
Dalla pagina **Order Analysis** è disponibile un **drill-through** che collega alla pagina **Order Detail (dt_orderdetail)**.  
Questa funzionalità permette all’utente di approfondire i dati relativi a un singolo ordine, visualizzando:  
- I prodotti acquistati mostrando l'ID e il nome del prodotto. 
- I dettagli di prezzo totale, ricavo e ricavo sull'anno precedente.
- Lo stato da cui sono state acquistate e numero totale di ordini.

 
---

## 🧭 Esperienza utente (UX)  
- Navigazione chiara e intuitiva tramite pulsanti interattivi.  
- Filtri dinamici per anno, stato dell’ordine e area geografica.  
- Grafici collegati e interattivi.  
- Layout coerente e leggibile, ottimizzato per l’analisi e la presentazione.  

---

## 🧰 Come utilizzare il report  
1. Aprire il file `.pbix` in **Power BI Desktop**.  
2. Navigare tra le pagine principali del report con i relativi pulsanti:  
   - *Order Analysis*  
   - *Rating Analysis*  
   - *Order Analysis (con relativo drill-through a dt_orderdetail cliccando sul mese selezionato dal grafico)*  
3. Utilizzare i filtri e le interazioni tra grafici per esplorare i dati in modo dinamico.  
4. Passare il cursore sul grafico per visualizzare tooltip con approfondimenti interattivi.  

---

## 📁 File inclusi  
- `ESAME_FINALE_1.pbix` → File Power BI completo.  

---

## 👤 Autore  
**Doriana Grace Gallino**  
*Data Analyst – Power BI & Data Visualization Enthusiast*  
