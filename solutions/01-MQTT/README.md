# Broker MQTT

Kamera ESP32 i panel sterowania muszą łączyć się z tym samym brokerem MQTT. Możesz użyć zewnętrznej usługi, np. HiveMQ Cloud, albo uruchomić własny broker Mosquitto na Orange Pi. Własny broker działa w Dockerze i nie wymaga konta u zewnętrznego dostawcy.

## Własny broker Mosquitto na Orange Pi

Wymagany jest Docker Engine z wtyczką Docker Compose. Zainstaluj i uruchom Tailscale na hoście, nie w kontenerze

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Pliki konfiguracyjne są w katalogu `solutions/01-MQTT/docker/`. Skopiuj je do katalogu Dockera na Orange Pi:

```bash
# generuje strukture plików

mkdir -p ~/docker/mqtt/{config,data,log}
cp solutions/01-MQTT/docker/compose.yaml ~/docker/mqtt/
cp solutions/01-MQTT/docker/config/mosquitto.conf ~/docker/mqtt/config/
cd ~/docker/mqtt
```

Utwórz pusty plik haseł i nadaj uprawnienia użytkownikowi Mosquitto w kontenerze (1883):

```bash
touch config/passwd
sudo chown -R 1883:1883 config data log
sudo chmod 0700 config/passwd
```

Sprawdź konfigurację i uruchom brokera:

```bash
docker compose config
docker compose up -d
docker compose ps
```

Broker nasłuchuje na porcie `1883` dla MQTT przez TCP oraz `9001` dla WebSockets. Porty hosta są przypisane do `127.0.0.1`.

Utwórz użytkownika i hasło brokera. To dane logowania dla ESP32 i panelu:

```bash
docker exec -it mosquitto mosquitto_passwd /mosquitto/config/passwd TWOJ_LOGIN
docker compose restart mosquitto
docker compose logs --tail=20
```

## Zdalny dostęp przez Tailscale Funnel

Tailscale działa na hoście Orange Pi. Upewnij się w panelu administracyjnym, że masz włączone MagicDNS, certyfikaty HTTPS i Funnel.

Wystaw oba porty MQTT na zewnątrz przez Tailscale Funnel:

```bash
sudo tailscale funnel --bg --tls-terminated-tcp=443 tcp://127.0.0.1:1883
sudo tailscale funnel --bg --https=8443 http://127.0.0.1:9001
sudo tailscale funnel status
```

Powinno wyglądać mniej więcej tak:

```text
# Funnel on:
#     - tcp://moj_sekretny_adres.ts.net:443
#     - https://moj_sekretny_adres.ts.net:8443

|-- tcp://moj_sekretny_adres.ts.net:443 (TLS-terminated TCP, Funnel on)
|-- tcp://tajne:443
|-- tcp://[tajne]:443
|--> tcp://localhost:1883

https://moj_sekretny_adres.ts.net:8443 (Funnel on)
|-- / proxy http://localhost:9001
```

Funnel udostępnia te porty w Internecie. Ustaw mocne hasło brokera i nie używaj tych danych do innych usług.

## Konfiguracja ESP32 i panelu

Jeśli nie masz lokalnego `core/config.h`, utwórz go z przykładu (nie nadpisuj istniejącego pliku):

```bash
cp core/config.example.h core/config.h
```

W `core/config.h` ustaw dane Wi-Fi, host brokera, port, login i hasło oraz tematy kamery. Przy połączeniu przez powyższy Tailscale Funnel ustaw host na adres Tailscale i port `443`. Przy zewnętrznym brokerze wpisz dane i port podane przez jego dostawcę.

```cpp
constexpr char mqtt_server[] = "moj_sekretny_adres.ts.net"; // lub zewnętrzny broker wtedy masz od niego
constexpr int mqtt_port = 443;
```


Panel WWW znajduje się w `solutions/01-MQTT/mqtt-camera-web-client/`. Jeśli nie masz lokalnego `config.js`, utwórz go z `config.example.js`, a następnie ustaw adres brokera WebSockets, dane logowania i te same tematy co w `core/config.h`:

```bash
cp solutions/01-MQTT/mqtt-camera-web-client/config.example.js solutions/01-MQTT/mqtt-camera-web-client/config.js
```

Wgraj firmware z katalogu głównego repozytorium:

```bash
pio run -e seeed_xiao_esp32s3 -t upload
```

## Struktura plików

Na Orange Pi:

```text
~/docker/mqtt/
├── compose.yaml
├── config/
│   ├── mosquitto.conf
│   └── passwd
├── data/
└── log/
    └── mosquitto.log
```

## Zatrzymywanie i uruchamianie

Usunięcie/stworzenie kontenera i sieci Compose:

```bash
docker compose down
docker compose up -d
```

Zatrzymanie/uruchomienie kontenera:

```bash
docker compose stop
docker compose start
```

Przydatne aliasy:

```bash
alias mqtt_logs='docker logs -f --tail=50 mosquitto'
alias mqtt_status='docker compose -f ~/docker/mqtt/compose.yaml ps && tailscale funnel status'
```
