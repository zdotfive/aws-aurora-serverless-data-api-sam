# Stima dei Costi AWS e Databricks

## Scenario di Utilizzo Assunto
- **Traffico**: Basso volume di query
- **Utenti**: Pochi utenti concorrenti
- **Pattern di utilizzo**: Sporadico (non continuativo)
- **Regione AWS**: us-east-1 (North Virginia)

---

## 1. Amazon Aurora Serverless v2 PostgreSQL

### Caratteristiche
- Auto-scaling basato sul carico
- Addebito per ACU (Aurora Capacity Units) al secondo
- Minimo configurabile: 0.5 ACU
- Massimo configurabile: fino a 128 ACU

### Costi Stimati (Regione us-east-1)

**Configurazione Minima per Basso Traffico:**
- **Capacità minima**: 0.5 ACU
- **Capacità massima**: 2-4 ACU
- **Costo per ACU-ora**: ~$0.12

**Scenario 1: Utilizzo Molto Sporadico (con auto-pause)**
```
- ACU-ore al mese: ~50 ore a 0.5 ACU = 25 ACU-ore
- Costo mensile: 25 × $0.12 = $3.00
- Storage (10 GB): $0.10/GB = $1.00
- Backup storage: Gratuito fino a dimensione del database
- I/O: ~1M richieste = ~$0.20
---
Totale stimato: ~$4.20/mese
```

**Scenario 2: Utilizzo Leggero Continuo**
```
- ACU-ore al mese: 24h × 30 giorni × 0.5 ACU = 360 ACU-ore
- Costo mensile: 360 × $0.12 = $43.20
- Storage (10 GB): $1.00
- I/O: ~5M richieste = ~$1.00
---
Totale stimato: ~$45.20/mese
```

**Scenario 3: Utilizzo Moderato con Picchi**
```
- ACU-ore al mese: 720h × media 1 ACU = 720 ACU-ore
- Costo mensile: 720 × $0.12 = $86.40
- Storage (50 GB): $5.00
- I/O: ~20M richieste = ~$4.00
---
Totale stimato: ~$95.40/mese
```

### Pro e Contro

**Vantaggi:**
- ✅ Pay-per-use granulare (al secondo)
- ✅ Scaling automatico in base al carico
- ✅ Nessuna gestione di connessioni con Data API
- ✅ Ideale per carichi di lavoro variabili/sporadici
- ✅ Alta disponibilità built-in

**Svantaggi:**
- ❌ Costi possono aumentare rapidamente con scaling
- ❌ Cold start se auto-pause è attivato (fino a 30 secondi)
- ❌ Costo minimo anche con basso utilizzo

---

## 2. Amazon RDS PostgreSQL Standard

### Caratteristiche
- Istanza dedicata sempre attiva
- Dimensione fissa (vCPU + RAM)
- Necessita gestione connessioni

### Costi Stimati (Regione us-east-1)

**Configurazione 1: db.t4g.micro (2 vCPU, 1 GB RAM)**
```
- Istanza: ~$0.016/ora × 730h = $11.68/mese
- Storage (20 GB GP3): $0.138/GB = $2.76
- Backup storage (20 GB oltre retention): ~$2.00
- I/O incluso con GP3
---
Totale stimato: ~$16.44/mese
```

**Configurazione 2: db.t4g.small (2 vCPU, 2 GB RAM)**
```
- Istanza: ~$0.032/ora × 730h = $23.36/mese
- Storage (50 GB GP3): $6.90
- Backup storage: ~$5.00
---
Totale stimato: ~$35.26/mese
```

**Configurazione 3: db.t4g.medium (2 vCPU, 4 GB RAM)**
```
- Istanza: ~$0.064/ora × 730h = $46.72/mese
- Storage (100 GB GP3): $13.80
- Backup storage: ~$10.00
---
Totale stimato: ~$70.52/mese
```

### Pro e Contro

**Vantaggi:**
- ✅ Costo fisso prevedibile
- ✅ Nessun cold start
- ✅ Più economico per utilizzo continuativo a basso carico
- ✅ Configurazione più semplice
- ✅ Supporto completo PostgreSQL standard

**Svantaggi:**
- ❌ Istanza sempre attiva = sempre in addebito
- ❌ Scaling manuale (richiede downtime)
- ❌ Necessita gestione pool di connessioni da Lambda
- ❌ Sovradimensionamento per carichi variabili

---

## 3. Databricks Lakebase (Unity Catalog + Delta Lake)

### Caratteristiche
- Governance dei dati unificata
- Supporto per lakehouse architecture
- Basato su DBU (Databricks Units)

### Costi Stimati

**Nota**: I prezzi Databricks variano per regione e piano (Standard/Premium/Enterprise)

**Piano Standard (us-east-1):**
```
SQL Warehouse (Serverless):
- Costo per DBU: ~$0.22/DBU
- Consumo stimato basso utilizzo: ~50 DBU/mese
- Costo compute: 50 × $0.22 = $11.00

Delta Lake Storage (su S3):
- Storage S3 Standard: $0.023/GB
- 100 GB dati: $2.30
- Richieste API: ~$0.50

Unity Catalog:
- Governance inclusa nel piano
---
Totale stimato: ~$13.80/mese
```

**Piano Premium (us-east-1):**
```
SQL Warehouse (Serverless):
- Costo per DBU: ~$0.44/DBU
- Consumo: ~50 DBU/mese
- Costo compute: 50 × $0.44 = $22.00

Storage + API: ~$2.80
---
Totale stimato: ~$24.80/mese
```

**Piano Enterprise (Utilizzo Moderato):**
```
SQL Warehouse:
- Costo per DBU: ~$0.55/DBU
- Consumo: ~100 DBU/mese
- Costo compute: 100 × $0.55 = $55.00

Storage (500 GB): $11.50
Features avanzate: Incluse
---
Totale stimato: ~$66.50/mese
```

### Pro e Contro

**Vantaggi:**
- ✅ Architettura lakehouse moderna
- ✅ Ottimo per analytics e data science
- ✅ Scalabilità elastic
- ✅ Supporto ACID su data lake
- ✅ Governance e security avanzate

**Svantaggi:**
- ❌ Costi possono crescere con utilizzo intensivo
- ❌ Curva di apprendimento più ripida
- ❌ Overhead per casi d'uso semplici
- ❌ Richiede expertise Databricks/Spark

---

## Confronto e Raccomandazioni

### Per il Tuo Scenario (Basso Traffico, Pochi Utenti)

| Soluzione | Costo Mensile Stimato | Migliore Per |
|-----------|----------------------|--------------|
| **Aurora Serverless v2** | $4-45 | Carichi sporadici con picchi occasionali |
| **RDS PostgreSQL t4g.micro** | $16-20 | Utilizzo leggero continuativo |
| **RDS PostgreSQL t4g.small** | $35-40 | Workload moderato costante |
| **Databricks Standard** | $14-25 | Analytics, reporting, data science |

### Raccomandazione Principale

**Per applicazioni transazionali (come il tuo progetto EC2 Inventory):**

1. **Prima scelta: Aurora Serverless v2 PostgreSQL**
   - Costo iniziale molto basso (~$4-10/mese)
   - Scala automaticamente se necessario
   - Nessuna gestione connessioni con Data API
   - Perfetto per workload sporadici

2. **Seconda scelta: RDS PostgreSQL db.t4g.micro**
   - Se hai bisogno di performance costanti
   - Budget fisso prevedibile (~$16/mese)
   - Nessun cold start

**Per analytics e data warehousing:**

3. **Databricks Lakebase**
   - Solo se hai bisogno di analytics avanzate
   - Data science e ML workloads
   - Governance complessa dei dati
   - Non necessario per semplici query OLTP

### Considerazioni Aggiuntive

**Costi nascosti da considerare:**
- Data transfer (egress): ~$0.09/GB verso internet
- AWS Lambda per l'applicazione: ~$0.20 per 1M richieste
- API Gateway: ~$3.50 per 1M richieste
- CloudWatch Logs: ~$0.50/GB ingerito

**Per minimizzare i costi:**
1. Usa Aurora Serverless v2 con capacità minima di 0.5 ACU
2. Configura auto-pause per ambienti di sviluppo
3. Monitora l'utilizzo con AWS Cost Explorer
4. Considera Reserved Instances per RDS se utilizzo > 70% del tempo

---

## Architettura Consigliata per il Tuo Caso

Basandomi sul tuo repository attuale e requisiti:

```
API Gateway → Lambda → Aurora Serverless v2 PostgreSQL (Data API)
                            ↓
                     (Opzionale) Export to S3 → Databricks per analytics
```

**Costo stimato mensile totale:**
- Aurora Serverless: $5-15/mese
- Lambda (basso traffico): $0.5/mese
- API Gateway: $1/mese
- Secrets Manager: $0.40/mese
- CloudWatch: $1/mese
---
**Totale: ~$8-18/mese per l'intera applicazione**

Se aggiungi Databricks per analytics:
**Totale: ~$22-40/mese**

---

*Nota: Tutti i prezzi sono stime basate sui listini AWS pubblici di Novembre 2024 per la regione us-east-1 e possono variare. Per prezzi esatti, usa il [AWS Pricing Calculator](https://calculator.aws/) e il [Databricks Pricing Calculator](https://www.databricks.com/product/pricing).*
