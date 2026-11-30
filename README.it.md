[English](README.md) | [Deutsch](README.de.md) | **Italiano** | [Français](README.fr.md)

# Daikin/Rotex HPSU Dashboard

> [!CAUTION]
> ### Questa dashboard non è più sviluppata
>
> Il suo successore è l'integrazione per Home Assistant **[Daikin Heat Pump Control](https://github.com/wrfz/daikin-heat-pump-control)**. Fornisce
> la dashboard come pannello e come card e legge e scrive da sola la pompa di calore tramite CAN e UART;
> sull'ESP32 gira solo un piccolo firmware bridge al posto dei precedenti componenti ESPHome. La
> [guida alla migrazione](https://github.com/wrfz/daikin-heat-pump-control/blob/main/docs/migration.it.md) mantiene lo storico delle entità.
> Questa dashboard continua a funzionare così com'è, ma non riceve più aggiornamenti né correzioni.

<br>

Una card per le dashboard di Home Assistant che mostra una pompa di calore Daikin/Rotex HPSU come schema in
tempo reale: circuito frigorifero, acqua di riscaldamento, accumulo dell'acqua calda e dati di
funzionamento a colpo d'occhio. I valori provengono dai componenti ESPHome per il bus CAN e l'interfaccia
UART della HPSU.

<img src="images/hpsu-dashboard.png" alt="HPSU Dashboard" width="800" />

## Funzionalità

- Circuito frigorifero con compressore, ventilatori, valvola di espansione, valvola a 4 vie,
  sottoraffreddamento e surriscaldamento
- Circuito di riscaldamento con pompa di circolazione, portata, temperature di mandata e ritorno, bypass
  e pressione dell'acqua
- Accumulo dell'acqua calda con temperatura, setpoint, miscelatore e resistenza elettrica
- Riquadro info con codice errore, modalità, potenza termica ed elettrica, COP e temperature ambiente
  (righe ordinabili)
- Tre layout, colori personalizzabili, animazioni disattivabili
- Editor grafico che assegna automaticamente i sensori dai dispositivi CAN e UART

## Requisiti

- Home Assistant 2026.11 o successivo
- Una Daikin/Rotex HPSU collegata tramite ESPHome:
  - CAN: [Daikin-Rotex-HPSU-CAN](https://github.com/Trunks1982/Daikin-Rotex-HPSU-CAN)
  - UART (facoltativo, per i valori del circuito frigorifero): [esphome-components](https://github.com/wrfz/esphome-components)

## Installazione

1. Aprire il Marketplace in Home Assistant.
2. Aprire il menu con i tre puntini in alto a destra e scegliere **Repository personalizzati**.
3. Inserire `https://github.com/wrfz/daikin-rotex-hpsu-dashboard` e scegliere il tipo **Dashboard**.
4. Fare clic su **Aggiungi** e installare la card.
5. Ricaricare il browser (se la card non compare, svuotare la cache).

## Configurazione iniziale

La card rende al meglio in una vista di tipo **Pannello**, dove occupa tutto lo schermo:

1. Creare una nuova vista nella dashboard e scegliere il tipo **Pannello (card singola)**.
2. Aggiungere la card **HPSU Dashboard**.
3. Nell'editor, scheda **Devices**, fare clic su **Load entities from devices** (vedi sotto).
4. Nella scheda **Sensors** controllare l'assegnazione e aggiungere sensori da altre fonti (COP, potenza
   elettrica, temperatura ambiente, …).

L'editor è disponibile in tedesco e inglese; con le altre lingue appare in inglese.

### Editor

| Scheda | Contenuto |
|--------|-----------|
| Appearance | Layout, animazioni, colori di sfondo, riquadri e testo |
| Devices | Dispositivo CAN e UART, caricamento dei sensori dai dispositivi |
| Sensors | Assegnazione di ogni valore a un'entità, raggruppata per funzione o per bus, con ricerca. Le righe del riquadro info si ordinano trascinandole. |

### Caricare i sensori dai dispositivi

Nella scheda **Devices**, il pulsante **Load entities from devices** imposta i sensori della card sulle
entità dei dispositivi CAN e UART. La card legge i manifest dei componenti ESPHome (firmware compilato con
ESPHome 2026.1 o successivo) tramite le azioni `esphome.<nodo>_rotex_can_manifest` e
`esphome.<nodo>_rotex_uart_manifest`. Il manifest indica per ogni valore del componente il nome usato nel
YAML; tramite il registro delle entità la card trova l'entità corrispondente, anche se il suo entity_id è
stato rinominato in Home Assistant.

- Se non è selezionato alcun dispositivo, la card lo determina: il dispositivo che possiede tutte le entità
  del manifest (con più dispositivi uguali, quello il cui nome corrisponde al nome del nodo).
- Ogni valore noto al manifest viene sostituito, anche quelli scelti a mano. I valori assenti dal manifest
  del dispositivo (ad es. non configurati nel YAML) e i valori da altre fonti (COP, potenza elettrica,
  setpoint ambiente, …) restano invariati.
- Prima di applicare, l'editor mostra ogni modifica (vecchio → nuovo) per la conferma.

## Opzioni

Tutto si può impostare nell'editor. Le opzioni nella configurazione della card:

| Opzione | Descrizione |
|---------|-------------|
| `layout` | `glass-light` (predefinito), `glass-dark` o `glass-petrol` |
| `language` | `de`, `en` o `it`. Senza questa opzione la card segue la lingua di Home Assistant; con qualsiasi altra lingua mostra il tedesco. |
| `animations` | `false` ferma tutte le animazioni (predefinito: attive) |
| `background` | `show: false` nasconde lo sfondo; `color: [r, g, b]`, `opacity: 0–100` |
| `box` | Riquadri di testo: `fill: [r, g, b]`, `fill_opacity`, `border: [r, g, b]`, `border_opacity` |
| `text` | `value_color: [r, g, b]`, `label_color: [r, g, b]` |
| `can_device`, `uart_device` | ID dei dispositivi CAN e UART (impostati dall'editor) |
| `can_entities`, `uart_entities` | Chiave del valore → entità, vedi la tabella sotto |
| `info_entities` | Righe del riquadro info come lista di `key` ed `entity`; l'ordine della lista è l'ordine delle righe |

Senza `background`, `box` e `text` vale lo stile del layout.

## Valori

| Chiave | Bus | Valore |
|--------|-----|--------|
| `ta` | CAN | Temperatura esterna |
| `ta2` | CAN | Temperatura esterna 2 |
| `umwaelzpumpe` | CAN | Pompa di circolazione (%) |
| `umwaelzpumpe_an_aus` | CAN | Pompa di circolazione on/off |
| `durchfluss` | CAN | Portata (L/h) |
| `ruecklauf` | CAN | Temperatura di ritorno |
| `vorlauf_1` | CAN | Temperatura di mandata TV |
| `vorlauf_bh_1` | CAN | Temperatura di mandata TVBH |
| `vorlauf_soll` | CAN | Setpoint di mandata |
| `spread` | CAN | Differenza mandata/ritorno |
| `wasserdruck` | CAN | Pressione dell'acqua |
| `kompressor_an_aus` | CAN | Compressore on/off |
| `speicher` | CAN | Temperatura acqua calda |
| `speicher_soll` | CAN | Setpoint acqua calda |
| `mischer` | CAN | Miscelatore acqua calda (%) |
| `bypass` | CAN | Valvola di bypass (%) |
| `expansion_valve` | UART | Valvola di espansione (pls) |
| `four_way_valve` | UART | Valvola a 4 vie |
| `pressure_equalization` | UART | Equalizzazione della pressione |
| `kondensat` | UART | Temperatura linea del liquido |
| `subcooling` | UART | Sottoraffreddamento (K) |
| `ruecklauf_2` | UART | Temperatura di ritorno |
| `verdampfer` | UART | Temperatura evaporatore |
| `hot_gas` | UART | Temperatura gas caldo |
| `discharge_superheat` | UART | Surriscaldamento mandata (K) |
| `saturation_temp` | UART | Temperatura di saturazione |
| `refrigerant_pressure` | UART | Pressione refrigerante |
| `vorlauf_2` | UART | Temperatura di mandata TV |
| `vorlauf_bh_2` | UART | Temperatura di mandata TVBH |
| `luefter` | UART | Velocità ventilatore |
| `verdichter` | UART | Velocità compressore |
| `hot_gas_condenser` | – | Gas caldo al condensatore (sensore esterno) |
| `buh_power` | – | Potenza resistenza elettrica |
| `fehlercode` | CAN | Codice errore (riquadro info) |
| `betriebsmodus` | CAN | Modalità (riquadro info) |
| `betriebsart` | CAN | Modo di funzionamento (riquadro info) |
| `thermische_leistung` | CAN | Potenza termica (riquadro info) |
| `el_power` | – | Potenza elettrica (riquadro info) |
| `cop` | – | COP (riquadro info) |
| `t_room_is` | – | Temperatura ambiente (riquadro info) |
| `room_setpoint` | – | Setpoint ambiente (riquadro info) |

I valori con bus «–» provengono da altre fonti (ad es. un contatore di energia o un sensore template).
Dove CAN e UART forniscono lo stesso valore (mandata, ritorno), la card li mostra entrambi.

## Sviluppo

La card (`dist/hpsu-dashboard-card.js`) non viene inclusa nel repository, ma compilata:

    npm ci
    npx parcel build        # oppure: npx parcel watch

I layout (`dist/*.svg`) sono sorgenti e si trovano nel repository.

A ogni push e pull request la pipeline compila la card (`.github/workflows/build.yml`). Il push di un tag
crea una bozza di release con la card e i layout come asset (`.github/workflows/release.yml`).
