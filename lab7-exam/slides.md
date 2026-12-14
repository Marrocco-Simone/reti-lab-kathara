---
marp: true
theme: gaia
_class: lead
paginate: true
author: Reti - Laboratorio 2026/2027
description: Reti - Laboratorio 2026/2027
lang: italian
backgroundColor: #fff
backgroundImage: url('https://marp.app/assets/hero-background.svg')

title: Prima dell'esame
---

# Prima dell'esame

Gli errori più comuni e come trovarli

---

## `lab.conf`: il lab non parte

<style scoped>pre{font-size:28px} p,li{font-size:25px}</style>

```bash
pc1[0] = "A"        # NO: niente spazi attorno a =
DNS[0]="D"          # NO: nome macchina in maiuscolo
pc1[0]="A"          # SI
```

- Il file si chiama `lab.conf`, non `lab.config`
- Una sola riga per ogni coppia macchina/interfaccia: scrivere due volte `pc1[0]` vuol dire collegare due cavi alla stessa porta
- Il nome della macchina in `lab.conf` deve essere uguale al nome del file: `pc1[...]` → `pc1.startup`

Kathara vi dice la riga sbagliata: `CRITICAL (SyntaxError) In lab.conf - Line 1`.

---

## `lab.conf` e `.startup` devono coincidere

<style scoped>pre{font-size:28px} p{font-size:25px}</style>

```bash
# lab.conf
r1[2]="F"
r1[3]="G"
```

```bash
# r1.startup: SBAGLIATO, F è su eth2, non su eth3
ip address add 10.0.6.2/24 dev eth3
ip address add 10.0.7.2/24 dev eth2
```

`r1[N]` in `lab.conf` diventa `ethN` nella macchina

Errore silenzioso: il lab parte, ma due router sullo stesso cavo hanno sottoreti diverse e i ping falliscono

---

## Refusi nei `.startup`

<style scoped>pre{font-size:28px} p{font-size:25px}</style>

```bash
ip adress add 10.0.1.1/24 dev eth0          # adress → nessun IP
ip address add 10.0.1.1 dev eth0            # manca /24 → diventa /32
ip address add 10.0.1.1 dev/24 eth0         # dev e /24 invertiti
ip route 10.0.9.0/24 via 10.0.5.3           # manca add
ip route add default via 10.0.1.2/24        # il gateway NON ha /24
ip route add 10.0.2.0 via 10.0.5.3          # manca /24 → rotta inutile
```

Kathara **non** controlla i comandi: l'errore compare solo nel terminale della macchina

`kathara connect -l pc1` mostra i log di avvio

---

## Indirizzi: niente `.0` per le macchine

<style scoped>pre{font-size:28px} li{font-size:26px}</style>

```bash
ip address add 10.0.1.0/24 dev eth0     # NO: .0 è l'indirizzo della RETE
ip address add 10.0.1.255/24 dev eth0   # NO: .255 è il BROADCAST
ip address add 10.0.1.1/24 dev eth0     # SI
```

- È un **errore concettuale**: pesa più di un refuso
- Due interfacce con lo stesso IP (es. router e DNS entrambi `.1`) → risposte casuali
- Seguite la convenzione del testo: **PC e DNS `.1`**, **router `.2` o `.3`**: la verifica automatica la usa

---

## Rotte mancanti

<style scoped>p,li{font-size:26px}</style>

Non bastano le rotte verso le LAN dei PC e del DNS. Il testo chiede:

> tutte le sottoreti devono essere implementate e raggiungibili, anche se non usate nella comunicazione tra pc

Regola pratica: in **ogni router**, `route -n` deve mostrare **tutte** le sottoreti della topologia

I ping tra PC funzionano, ma il ping a un router lontano no → punti persi

---

## Next hop sbagliati e percorso di ritorno

<style scoped>pre{font-size:28px} p,li{font-size:25px}</style>

Il `via` deve essere l'IP di un **router vicino**, su una sottorete **collegata**

```bash
# r1 ha 10.0.2.1
ip route add 10.0.1.0/24 via 10.0.2.1   # NO: è un IP di r1 stesso
ip route add 10.0.4.0/24 via 10.0.1.2   # NO in pc2: copiato da pc1.startup
```

**Il ritorno**: PC1 → PC2 deve funzionare e PC2 → PC1. Ogni router sul percorso deve sapere tornare indietro

---

## Percorsi non ottimi

<style scoped>li{font-size:26px}</style>

- Fate **Dijkstra su carta**, non a occhio
- Il link diretto non è sempre il peggiore, e non è sempre il migliore: calcolate
- L'errore tipico: il **secondo percorso migliore** (costo 4 invece di 3)
- Spesso nasce da una `default` messa per comodità su un router: tutto il traffico va da quella parte, anche dove non dovrebbe
- Rotte esplicite `/24` sui router, `default` solo sui PC e sul DNS

---

## DNS

<style scoped>pre{font-size:28px} li{font-size:24px}</style>

- `dns` manca in `lab.conf`, o è collegato al dominio sbagliato
- Manca la cartella `dns/etc/bind` nella consegna
- Manca `systemctl start named` in `dns.startup`
- `/etc/resolv.conf` manca su **almeno un** PC, o è scritto male:

```bash
echo "nameserver 10.0.4.1" > /etc/resolv.conf   # SI
echo "dns 10.0.4.1" > /etc/resolv.conf          # NO
echo "nameserver 10.0.4.1" > /etc/resolve.conf  # NO
```

- Il DNS è una macchina come le altre: serve la `default` e i router devono sapere come raggiungerlo

---

## Debug: l'ordine da seguire

<style scoped>li{font-size:25px}</style>

1. `kathara lstart`: **leggete l'output**. `CRITICAL` → riga sbagliata in `lab.conf`
2. `kathara list`: ci sono tutte le macchine? Le interfacce tornano?
3. `kathara connect -l rX`: errori nei log di avvio?
4. `route -n`: tutte le sottoreti, con Genmask `255.255.255.0`?
5. `ping` **passo per passo**: gateway → router successivo → destinazione
6. `traceroute -n`: il percorso è quello di Dijkstra?
7. `dig pc2.lab.local`: risponde il DNS?

Il primo passo che fallisce vi dice dove guardare

---

## Leggere `traceroute`

<style scoped>pre{font-size:28px} li{font-size:24px}</style>

```
pc1:~# traceroute -n 192.168.3.1
 1  192.168.1.2    0.1 ms ...      ← R1 (il vostro gateway)
 2  192.168.20.3   0.1 ms ...      ← il router successivo
 3  192.168.3.1    0.2 ms ...      ← arrivato
```

- Ogni riga è un router; l'IP è l'interfaccia da cui il router vi risponde (di norma quella da cui è entrato il pacchetto)
- Confrontate ogni hop con il percorso calcolato e sommate i costi
- `* * *` → il pacchetto **o la risposta** si perdono lì: controllate andata e ritorno

---

## Comandi utili

<style scoped>pre{font-size:24px} p{font-size:24px}</style>

```bash
# sul vostro PC, nella cartella del lab
kathara lstart --noterminals   # avvia senza aprire un terminale per macchina
kathara connect -l pc1         # log di avvio + shell su pc1
kathara list                   # macchine attive e interfacce
kathara lclean                 # ferma il lab: rifatelo dopo ogni modifica
```

```bash
# dentro una macchina
route -n                       # tabella di routing
ping -c 3 10.0.2.1             # raggiungibilità
traceroute -n 10.0.2.1         # percorso hop per hop
dig pc2.lab.local              # risposta del DNS
```

`/tmp` si svuota allo spegnimento: copiatevi i file spesso

---

## Chi ha ripetuto l'esame

<style scoped>.big{font-size:90px;font-weight:700;text-align:center;margin:30px 0 10px} p{font-size:28px}</style>

Studenti che l'anno scorso hanno ripetuto l'esame di laboratorio, voto medio:

<p class="big">3/13 → 11/13</p>

Guardare le registrazioni non basta: rifate a mano `exam-example` e i lab delle lezioni. All'esame scrivete voi i file, senza un LLM

---

<!-- _class: lead -->

# Simulazione d'esame

`exam-example/text/esame_laboratorio_reti.pdf`

1 ora e 30 minuti
