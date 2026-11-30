[English](README.md) | [Deutsch](README.de.md) | [Italiano](README.it.md) | **Français**

# Daikin/Rotex HPSU Dashboard

> [!CAUTION]
> ### Ce tableau de bord n'est plus développé
>
> Son successeur est l'intégration Home Assistant **[Daikin Heat Pump Control](https://github.com/wrfz/daikin-heat-pump-control)**. Elle fournit
> le tableau de bord sous forme de panneau et de carte et lit et écrit elle-même la pompe à chaleur par
> CAN et UART ; l'ESP32 n'exécute plus qu'un petit firmware bridge à la place des anciens composants
> ESPHome. Le [guide de migration](https://github.com/wrfz/daikin-heat-pump-control/blob/main/docs/migration.fr.md) conserve l'historique des
> entités. Ce tableau de bord continue de fonctionner tel quel, mais ne reçoit plus de mises à jour ni
> de corrections.

<br>

Une carte de tableau de bord pour Home Assistant qui affiche une pompe à chaleur Daikin/Rotex HPSU sous
forme de schéma en temps réel : circuit frigorifique, eau de chauffage, ballon d'eau chaude et données de
fonctionnement d'un coup d'œil. Les valeurs proviennent des composants ESPHome pour le bus CAN et
l'interface UART de la HPSU.

<img src="images/hpsu-dashboard.png" alt="HPSU Dashboard" width="800" />

## Fonctionnalités

- Circuit frigorifique avec compresseur, ventilateurs, détendeur, vanne 4 voies, sous-refroidissement et
  surchauffe
- Circuit de chauffage avec circulateur, débit, températures de départ et de retour, bypass et pression
  d'eau
- Ballon d'eau chaude avec température, consigne, mélangeur et résistance d'appoint
- Encadré d'informations avec code d'erreur, mode, puissance thermique et électrique, COP et températures
  ambiantes (lignes réorganisables)
- Trois mises en page, couleurs personnalisables, animations désactivables
- Éditeur graphique qui attribue automatiquement les capteurs à partir des appareils CAN et UART

## Prérequis

- Home Assistant 2026.11 ou plus récent
- Une Daikin/Rotex HPSU connectée via ESPHome :
  - CAN : [Daikin-Rotex-HPSU-CAN](https://github.com/Trunks1982/Daikin-Rotex-HPSU-CAN)
  - UART (facultatif, pour les valeurs du circuit frigorifique) : [esphome-components](https://github.com/wrfz/esphome-components)

## Installation

1. Ouvrir le Marketplace dans Home Assistant.
2. Ouvrir le menu aux trois points en haut à droite et choisir **Dépôts personnalisés**.
3. Saisir `https://github.com/wrfz/daikin-rotex-hpsu-dashboard` et choisir le type **Dashboard**.
4. Cliquer sur **Ajouter**, puis installer la carte.
5. Recharger le navigateur (si la carte n'apparaît pas, vider le cache).

## Mise en place

La carte s'affiche au mieux dans une vue de type **Panneau**, où elle occupe tout l'écran :

1. Créer une nouvelle vue dans le tableau de bord et choisir le type **Panneau (carte unique)**.
2. Ajouter la carte **HPSU Dashboard**.
3. Dans l'éditeur, onglet **Devices**, cliquer sur **Load entities from devices** (voir ci-dessous).
4. Dans l'onglet **Sensors**, vérifier l'attribution et ajouter les capteurs d'autres sources (COP,
   puissance électrique, température ambiante, …).

La carte n'existe pas en français : réglez `language: en` (ou `de`, `it`), sinon elle s'affiche en
allemand. L'éditeur est disponible en allemand et en anglais ; dans les autres langues, il s'affiche en
anglais.

### Éditeur

| Onglet | Contenu |
|--------|---------|
| Appearance | Mise en page, animations, couleurs du fond, des encadrés et du texte |
| Devices | Appareil CAN et UART, chargement des capteurs depuis les appareils |
| Sensors | Attribution de chaque valeur à une entité, regroupée par fonction ou par bus, avec recherche. Les lignes de l'encadré d'informations se réorganisent par glisser-déposer. |

### Charger les capteurs depuis les appareils

Dans l'onglet **Devices**, le bouton **Load entities from devices** règle les capteurs de la carte sur les
entités des appareils CAN et UART. La carte lit les manifestes des composants ESPHome (micrologiciel
compilé avec ESPHome 2026.1 ou plus récent) via les actions `esphome.<nœud>_rotex_can_manifest` et
`esphome.<nœud>_rotex_uart_manifest`. Le manifeste indique pour chaque valeur du composant le nom utilisé
dans le YAML ; grâce au registre des entités, la carte trouve l'entité correspondante, même si son
entity_id a été renommé dans Home Assistant.

- Si aucun appareil n'est sélectionné, la carte le détermine : l'appareil qui possède toutes les entités
  du manifeste (avec plusieurs appareils identiques, celui dont le nom correspond au nom du nœud).
- Chaque valeur connue du manifeste est remplacée, y compris celles choisies à la main. Les valeurs
  absentes du manifeste de l'appareil (par ex. non configurées dans le YAML) et les valeurs d'autres
  sources (COP, puissance électrique, consigne ambiante, …) restent inchangées.
- Avant l'application, l'éditeur affiche chaque modification (ancien → nouveau) pour confirmation.

## Options

Tout se règle dans l'éditeur. Les options dans la configuration de la carte :

| Option | Description |
|--------|-------------|
| `layout` | `glass-light` (par défaut), `glass-dark` ou `glass-petrol` |
| `language` | `de`, `en` ou `it`. Sans cette option, la carte suit la langue de Home Assistant ; pour toute autre langue, elle affiche l'allemand. |
| `animations` | `false` arrête toutes les animations (par défaut : actives) |
| `background` | `show: false` masque le fond ; `color: [r, g, b]`, `opacity: 0–100` |
| `box` | Encadrés de texte : `fill: [r, g, b]`, `fill_opacity`, `border: [r, g, b]`, `border_opacity` |
| `text` | `value_color: [r, g, b]`, `label_color: [r, g, b]` |
| `can_device`, `uart_device` | ID des appareils CAN et UART (réglés par l'éditeur) |
| `can_entities`, `uart_entities` | Clé de la valeur → entité, voir le tableau ci-dessous |
| `info_entities` | Lignes de l'encadré d'informations sous forme de liste de `key` et `entity` ; l'ordre de la liste est l'ordre des lignes |

Sans `background`, `box` et `text`, le style de la mise en page s'applique.

## Valeurs

| Clé | Bus | Valeur |
|-----|-----|--------|
| `ta` | CAN | Température extérieure |
| `ta2` | CAN | Température extérieure 2 |
| `umwaelzpumpe` | CAN | Circulateur (%) |
| `umwaelzpumpe_an_aus` | CAN | Circulateur marche/arrêt |
| `durchfluss` | CAN | Débit (L/h) |
| `ruecklauf` | CAN | Température de retour |
| `vorlauf_1` | CAN | Température de départ TV |
| `vorlauf_bh_1` | CAN | Température de départ TVBH |
| `vorlauf_soll` | CAN | Consigne de départ |
| `spread` | CAN | Écart départ/retour |
| `wasserdruck` | CAN | Pression d'eau |
| `kompressor_an_aus` | CAN | Compresseur marche/arrêt |
| `speicher` | CAN | Température de l'eau chaude |
| `speicher_soll` | CAN | Consigne d'eau chaude |
| `mischer` | CAN | Mélangeur d'eau chaude (%) |
| `bypass` | CAN | Vanne de bypass (%) |
| `expansion_valve` | UART | Détendeur (pls) |
| `four_way_valve` | UART | Vanne 4 voies |
| `pressure_equalization` | UART | Égalisation de pression |
| `kondensat` | UART | Température de la ligne liquide |
| `subcooling` | UART | Sous-refroidissement (K) |
| `ruecklauf_2` | UART | Température de retour |
| `verdampfer` | UART | Température de l'évaporateur |
| `hot_gas` | UART | Température des gaz chauds |
| `discharge_superheat` | UART | Surchauffe au refoulement (K) |
| `saturation_temp` | UART | Température de saturation |
| `refrigerant_pressure` | UART | Pression du fluide frigorigène |
| `vorlauf_2` | UART | Température de départ TV |
| `vorlauf_bh_2` | UART | Température de départ TVBH |
| `luefter` | UART | Vitesse du ventilateur |
| `verdichter` | UART | Vitesse du compresseur |
| `hot_gas_condenser` | – | Gaz chauds au condenseur (capteur externe) |
| `buh_power` | – | Puissance de la résistance d'appoint |
| `fehlercode` | CAN | Code d'erreur (encadré d'informations) |
| `betriebsmodus` | CAN | Mode (encadré d'informations) |
| `betriebsart` | CAN | Mode de fonctionnement (encadré d'informations) |
| `thermische_leistung` | CAN | Puissance thermique (encadré d'informations) |
| `el_power` | – | Puissance électrique (encadré d'informations) |
| `cop` | – | COP (encadré d'informations) |
| `t_room_is` | – | Température ambiante (encadré d'informations) |
| `room_setpoint` | – | Consigne ambiante (encadré d'informations) |

Les valeurs avec le bus « – » proviennent d'autres sources (par ex. un compteur d'énergie ou un capteur
template). Lorsque CAN et UART fournissent la même valeur (départ, retour), la carte affiche les deux.

## Développement

La carte (`dist/hpsu-dashboard-card.js`) n'est pas versionnée, mais compilée :

    npm ci
    npx parcel build        # ou : npx parcel watch

Les mises en page (`dist/*.svg`) sont des sources et se trouvent dans le dépôt.

À chaque push et pull request, la pipeline compile la carte (`.github/workflows/build.yml`). Le push d'un
tag crée un brouillon de release avec la carte et les mises en page comme assets
(`.github/workflows/release.yml`).
