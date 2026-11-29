# Productie En Test

## Gecontroleerde Situatie

Op 29 november 2026 is de werkende testserverversie overgenomen naar productie,
inclusief een consistente SQLite-kopie van profielen, vriendschappen en tijden.
Test en productie gebruiken daarna onafhankelijke databases. Latere wijzigingen
op test worden niet automatisch naar productie gekopieerd.

| Onderdeel | Productie | Test |
| --- | --- | --- |
| Domein | `https://wattze.com` | `https://test.wattze.com` |
| Backend | `127.0.0.1:8081` | `127.0.0.1:8082` |
| Proces | Docker `deploy-kickr-mp-1` | systemd `wattze-test` |
| Code | `/opt/wattze-production-bk7Mg38M/code` | `/root/wattze-test` |
| Data | `/opt/wattze-production-bk7Mg38M/data` | `/root/wattze-test-data` |
| Servercommit bij overname | `ae0ffaeba0f1e93b3ed61c4c5867c59f507661c8` | dezelfde commit |

De productiecode is in een vastgelegd Docker-image gebouwd; de codemap wijzigen
wijzigt het draaiende image niet. De productiedatamap is als `/data` gekoppeld.
De voorbereidingsmap is daarmee onderdeel van de actieve installatie: niet
verwijderen of als tijdelijke bestanden opruimen.

De systemd-service `cloudflared` verzorgt de routes naar beide backendpoorten.
De bestaande Docker-container `deploy-tunnel-1` zat tijdens de controle in een
herstartlus en is niet gewijzigd. Deze is niet de werkende publieke tunnel.
Eventuele opruiming hiervan moet apart worden beoordeeld.

## Compose Configuratie

Productie gebruikt drie bestanden. Gebruik het oorspronkelijke Compose-bestand
**niet zelfstandig**: daarmee kan de oude backend zonder blijvende KOM-opslag
worden teruggezet.

```bash
docker compose \
  --project-directory /opt/Wattze-server/deploy \
  -p deploy \
  -f /opt/Wattze-server/deploy/docker-compose.yml \
  -f /opt/wattze-production-bk7Mg38M/production-override.json \
  -f /opt/wattze-production-bk7Mg38M/loopback-ports.yml \
  ps
```

De productie-override kiest het vastgelegde image en de aparte datamap. De
poort-override vervangt de oorspronkelijke externe poortbinding door loopback.
De vertrouwde proxy is beperkt tot de gecontroleerde Docker-bridgegateway van
de hosttunnel. Bij wijzigingen aan het Docker-netwerk moet dit opnieuw worden
beoordeeld. De override is getest met Docker Compose `2.26.1-4`; de gebruikte
`!override`-tag vereist Compose 2.24.4 of nieuwer.

Voor latere updates eerst nieuwe code, tests, backup en herstel voorbereiden.
Het lokale `wattze-update`-gereedschap voor de directe systemd-testinstallatie
is niet geschikt voor deze Docker-productieinstallatie.

## Backup En Herstel

De backup van de oorspronkelijke productie staat in:

```text
/root/wattze-productie-backup-e1ohsEur
```

Die bevat de oude installatiebestanden, containerinstellingen en een export van
het containerbestandssysteem. De actieve voorbereidingsmap bevat tevens
`rollback-image-id` en `rollback-override.json` voor het bewaarde herstelimage.
Deze bestanden en backups kunnen geheimen bevatten; niet delen of publiceren.

Automatisch herstel gold tijdens de omschakeling. Later terugzetten vereist
opnieuw een bewuste onderhoudsactie, met eerst een backup van de nieuwe
productiedata. Het oude pre-KOM-image biedt de overgenomen profielen en tijden
niet aan. Voer het eenmalige activatiescript niet opnieuw uit.

## Verificatie En App

Na de omschakeling reageerden `/api/rooms` en `/api/kom/v1/capabilities` lokaal
en via `https://wattze.com`. Test en de systemd-tunnel bleven actief. Dit bewijst
bereikbaarheid, niet dat profielherstel, uploads of twee multiplayerclients al
handmatig zijn getest. Het nieuwe overview-endpoint hoort niet bij deze release.

De appwijziging naar productie is apart voorbereid op `release/productie-host`,
gebaseerd op app-main, voor publicatie naar `main`. Een nieuwe Windows-build is
een aparte stap; een bestaande exe verandert niet door de serverovername of
door publicatie van de broncode.

De app bewaart test- en productieprofieltoegang in aparte lokale bestanden.
Herstel op productie het overgenomen profiel met de bestaande geheime herstelcode.
Maak niet onbedoeld een nieuw profiel aan en overschrijf geen bestaand lokaal
profielbestand. Deel de herstelcode niet in logs of chat.
