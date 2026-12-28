# Instalacja na Orange Pi

## 1. Zainstaluj Docker i Tailscale

Wymagany jest Docker Engine z wtyczką Docker Compose. Zainstaluj i uruchom Tailscale na hoście, nie w kontenerze:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

## 2. Przygotuj pliki Dockera

Skopiuj pliki wdrożeniowe z repozytorium do `~/docker/esp_tailscale_go2rtc/` na Orange Pi. Uruchom polecenia z katalogu głównego repozytorium:

```bash
# generuje strukture plików

mkdir -p ~/docker/esp_tailscale_go2rtc/camera-proxy ~/docker/esp_tailscale_go2rtc/go2rtc_web
cp solutions/03-Tailscale_go2rtc/docker/compose.yaml solutions/03-Tailscale_go2rtc/docker/go2rtc.yaml ~/docker/esp_tailscale_go2rtc/
cp solutions/03-Tailscale_go2rtc/docker/camera-proxy/camera_proxy.py ~/docker/esp_tailscale_go2rtc/camera-proxy/
cp solutions/03-Tailscale_go2rtc/docker/go2rtc_web/config.example.js solutions/03-Tailscale_go2rtc/docker/go2rtc_web/index.html solutions/03-Tailscale_go2rtc/docker/go2rtc_web/script.js solutions/03-Tailscale_go2rtc/docker/go2rtc_web/style.css ~/docker/esp_tailscale_go2rtc/go2rtc_web/
cd ~/docker/esp_tailscale_go2rtc
```

Utwórz plik konfiguracji panelu na podstawie przykładu, jeśli jeszcze go nie masz:

```bash
cp go2rtc_web/config.example.js go2rtc_web/config.js
```

Edytuj pliki:

1. W `go2rtc.yaml` ustaw adres IP ESP32 w adresie strumienia oraz własny login i hasło do go2rtc.
2. W `camera-proxy/camera_proxy.py` ustaw `ESP32_URL` na adres IP ESP32.
3. W `go2rtc_web/config.js` możesz zmienić początkowe wartości ustawień kamery.

Orange Pi musi mieć połączenie sieciowe z ESP32. Sam Tailscale Serve udostępnia panel do Tailnetu, ale nie zapewnia trasy z Orange Pi do sieci kamery.

## 3. Uruchom Dockera

Sprawdź konfigurację i uruchom kontenery:

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

Go2rtc nasłuchuje na porcie `1984`, a proxy na `8081`. Porty hosta są przypisane wyłącznie do `127.0.0.1`; do Tailnetu udostępnia je Tailscale Serve w następnym kroku.

## 4. Skonfiguruj Tailscale Serve

Zachowaj trasę `/` do go2rtc na porcie `1984` i dodaj trasę `/control` do proxy na porcie `8081`:

```bash
sudo tailscale serve --bg 1984
sudo tailscale serve --bg --set-path=/control http://127.0.0.1:8081
tailscale serve status
```

Jak to wygląda u mnie:

```text
https://moj_sekretny_adres.ts.net (tailnet only)
|-- /        proxy http://127.0.0.1:1984
|-- /control proxy http://127.0.0.1:8081
```

Serve udostępnia tylko w twoim tailnecie a Funnel na cały Inetrnet.

## 5. Wgraj firmware na ESP32

Ustaw odpowiedni solution do wgrania w `platformio.ini`:

```ini
build_src_filter =
    ;+<solutions/01-MQTT/>

    ;+<solutions/02-Husarnet/>

    +<solutions/03-Tailscale_go2rtc/>

    +<core/>
```

W repozytorium uruchom:

```bash
pio run -e seeed_xiao_esp32s3 -t upload
```

### Dodatkowe info

Struktura plików na Orange Pi:

```text
~/docker/esp_tailscale_go2rtc/
├── compose.yaml
├── go2rtc.yaml
├── camera-proxy/
│   └── camera_proxy.py
└── go2rtc_web/
    ├── config.example.js
    ├── config.js # podmien nazwe example po zmienienu zawartosci
    ├── index.html
    ├── script.js
    └── style.css
```

Panel wysyła ustawienia w formacie `/control/set_camera?setting=brightness&value=3`. Proxy i firmware sprawdzają dozwolone ustawienia i zakresy: jasność, kontrast, nasycenie i ostrość `0–4`, jakość `10–63`.

### Zatrzymywanie i uruchamianie

Usunięcie/Stworzenie kontenerów i sieci Compose:

```bash
docker compose down
docker compose up -d
```

Zatrzymanie/Uruchomienie kontenerów:

```bash
docker compose stop
docker compose start
```

### Przydatne aliasy

```bash
alias kamera_consumers_single='curl -s -u "login:haslo" http://127.0.0.1:1984/api/streams | jq ".[ \"esp_cam\" ].consumers[]? | {id: .id, remote_addr: .remote_addr, bytes_send: .senders[0].bytes, packets: .senders[0].packets}"' # ewentualnie jak nie ustawiałeś logowania to bez -u "login:haslo"

alias kamera_consumers_watch='watch -n 3 "curl -s -u \"login:haslo\" http://127.0.0.1:1984/api/streams | jq \".[ \\\"esp_cam\\\" ].consumers[]? | {id: .id, remote_addr: .remote_addr, bytes_send: .senders[0].bytes, packets: .senders[0].packets}\""'

alias kamera_count='curl -s -u "login:haslo" http://127.0.0.1:1984/api/streams | jq "(.[ \"esp_cam\" ].consumers // []) | length"'

alias polaczenie_esp_opi='ss -tnp | grep "xxx.xxx.xx.xx"' # lokalny adres kamery w sieci
```