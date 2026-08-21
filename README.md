# Gamdias Boreas M2-51D — Display no Linux

Driver open-source para o display digital do cooler **Gamdias Boreas M2-51D** em Linux. O display mostra temperatura da CPU em tempo real, mas só funciona nativamente no Windows via software proprietário (HERA/ZEUS CAST). Este projeto resolve isso no Linux.

Baseado no driver Rust de [yanfuzhou](https://github.com/yanfuzhou/gamdias-boreas-cpu-air-cooler-linux-driver), com testes e ajustes para Fedora 44.

## Hardware Compatível

| Cooler | USB VID:PID | Display | Status |
|--------|-------------|---------|--------|
| [Boreas M2-51D](https://www.gamdias.com/en/component/cooler/BOREAS_M2-51D) | `1B80:B554` | 4 dígitos 7-segmentos | Funcional |
| [Boreas P2-62D](https://www.gamdias.com/en/component/cooler/BOREAS_P2-62D) | `1B80:B53A` | 4 dígitos 7-segmentos | Funcional |

> **Nota:** Alguns lotes do M2-51D reportam PID `B53A` (idêntico ao P2-62D). O driver suporta ambos.

## Como Funciona

```
┌──────────────┐    USB HID 64-byte     ┌─────────────────┐
│  Linux CPU   │────── packets ─────────▶│  Boreas Display │
│  (k10temp)   │                         │  4 dígitos 7seg │
└──────────────┘                         └─────────────────┘
       │
       │  /sys/class/hwmon/hwmon1/temp1_input
       │  (leitura em milidegrees)
       ▼
  boreas daemon (Rust)
  - lê temperatura a cada 500ms
  - converte para dígitos
  - envia pacote HID de 64 bytes
```

O daemon se comunica com o display via `/dev/hidraw*` usando o protocolo HID reverse-engineered do ZEUS CAST.

## Pré-requisitos

- Fedora 44 (ou outra distro com systemd + hwmon)
- Rust toolchain (rustup)
- Libs de build: `systemd-devel`, `libusb1-devel`

## Instalação Rápida

```bash
# 1. Instalar Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source ~/.cargo/env

# 2. Instalar dependências de build
sudo dnf install -y systemd-devel libusb1-devel gcc make pkgconf

# 3. Clonar e compilar
git clone https://github.com/seu-usuario/cooler-boreas-51d.git
cd cooler-boreas-51d/boreas-driver
cargo build --release

# 4. Instalar binário
sudo cp target/release/boreas /usr/local/lib/boreas
sudo ln -sf /usr/local/lib/boreas /usr/local/bin/boreas

# 5. Instalar regra udev (acesso non-root)
sudo cp install/99-boreas.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger

# 6. Configurar
sudo mkdir -p /etc/boreas
sudo cp config.json /etc/boreas/

# 7. Criar daemon wrapper
sudo tee /usr/local/bin/boreas-daemon > /dev/null << 'SCRIPT'
#!/bin/bash
WAIT=0
while [ ! -e /dev/hidraw3 ] && [ $WAIT -lt 30 ]; do
    sleep 1
    WAIT=$((WAIT + 1))
done
exec /usr/local/bin/boreas /etc/boreas/config.json
SCRIPT
sudo chmod +x /usr/local/bin/boreas-daemon

# 8. Configurar autostart no boot
echo "@reboot root /usr/local/bin/boreas-daemon &" | sudo tee /etc/cron.d/boreas
sudo chmod 644 /etc/cron.d/boreas

# 9. Testar agora
sudo /usr/local/bin/boreas-daemon &
```

Reinicie para confirmar que inicia automaticamente.

## Configuração

Arquivo: `/etc/boreas/config.json`

```json
{
  "UpdateIntervalMs": 500,
  "Sensors": {
    "CpuTempPath": null,
    "CpuFanPath": null
  },
  "Display": [
    {
      "Mode": "CpuTempCelsius",
      "DurationSeconds": 10
    }
  ]
}
```

### Opções

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `UpdateIntervalMs` | int | Intervalo de atualização do display (ms). Padrão: 500 |
| `CpuTempPath` | string/null | Caminho do sensor de temperatura. `null` = auto-detectar |
| `CpuFanPath` | string/null | Caminho do sensor de fan. `null` = auto-detectar |
| `Display` | array | Lista de modos de exibição para rotacionar |

### Modos de Exibição

| Modo | Descrição |
|------|-----------|
| `CpuTempCelsius` | Temperatura da CPU em °C |
| `CpuTempFahrenheit` | Temperatura da CPU em °F |
| `CpuFanSpeed` | Velocidade do fan em RPM |

### Exemplo: Mostrar só temperatura

```json
{
  "UpdateIntervalMs": 500,
  "Sensors": { "CpuTempPath": null, "CpuFanPath": null },
  "Display": [
    { "Mode": "CpuTempCelsius", "DurationSeconds": 10 }
  ]
}
```

### Exemplo: Alternar entre temperatura e fan

```json
{
  "UpdateIntervalMs": 500,
  "Sensors": { "CpuTempPath": null, "CpuFanPath": null },
  "Display": [
    { "Mode": "CpuTempCelsius", "DurationSeconds": 10 },
    { "Mode": "CpuFanSpeed", "DurationSeconds": 6 }
  ]
}
```

## Comandos

```bash
boreas                           # Rodar com config padrão (/etc/boreas/config.json)
boreas /path/to/config.json      # Rodar com config customizado
boreas --list-sensors            # Listar sensores disponíveis
boreas --generate-config         # Gerar config.json de exemplo
boreas --test                    # Testar display (sequência de teste)
```

## Diagnóstico de Sensores

```bash
# Listar todos os sensores disponíveis
boreas --list-sensors

# Verificar sensores de temperatura
ls /sys/class/hwmon/*/name
cat /sys/class/hwmon/hwmon1/temp1_input  # valor em milidegrees

# Verificar se o device HID está acessível
ls -la /dev/hidraw*
lsusb | grep 1b80
```

## Solução de Problemas

### Display não acende

1. Verificar se o cooler está conectado: `lsusb | grep 1b80`
2. Verificar regra udev: `ls /etc/udev/rules.d/99-boreas.rules`
3. Recarregar udev: `sudo udevadm control --reload-rules && sudo udevadm trigger`
4. Testar manualmente: `boreas --test`

### "Device not found" no boot

O daemon wrapper espera até 30 segundos pelo device. Se o USB demora mais que isso para inicializar, aumente o `MAX_WAIT` no script `/usr/local/bin/boreas-daemon`.

### Sensor de fan não detectado

1. Rodar `boreas --list-sensors` para ver sensores disponíveis
2. Muitas placas-mãe precisam de módulo kernel específico para expor sensores de fan
3. Para placas Gigabyte: instalar driver IT87 (ver seção abaixo)
4. Para outras placas: rodar `sudo sensors-detect` do pacote `lm-sensors`

### Placas-mãe Gigabyte (IT87)

```bash
git clone https://github.com/frankcrawford/it87.git
cd it87
sudo ./dkms-install.sh
sudo modprobe it87 ignore_resource_conflict=1

echo "it87" | sudo tee /etc/modules-load.d/it87.conf
echo "options it87 ignore_resource_conflict=1" | sudo tee /etc/modprobe.d/it87.conf
```

## Por que não systemd?

O serviço systemd nativo do projeto falha com "Permission denied" ao abrir `/dev/hidraw3`, mesmo com:
- Permissões `0666` no device
- Regra udev instalada
- Política SELinux criada via `audit2allow`

Testes confirmaram que:
- `open()` C direto via systemd funciona
- `ioctl()` HID via systemd funciona
- `HidApi` enumera devices via systemd funciona
- Mas `hid_open_path()` do backend C do hidapi falha

**Causa provável:** Bug de compatibilidade entre o backend C estático do hidapi e o contexto de execução do systemd no Fedora 44.

**Solução:** cron `@reboot` executa em contexto de processo normal, idêntico ao terminal. Funciona perfeitamente.

## Estrutura do Projeto

```
cooler-boreas-51d/
├── README.md                    # Este arquivo
├── boreas-driver/               # Driver Rust ( upstream: yanfuzhou)
│   ├── src/
│   │   ├── program.rs           # Entry point e daemon loop
│   │   ├── device.rs            # Conexão USB HID com o display
│   │   ├── protocol.rs          # Construção de pacotes de 64 bytes
│   │   ├── sensor.rs            # Leitura de sensores hwmon
│   │   ├── configuration.rs     # Parsing do config.json
│   │   └── data.rs              # Tabelas de PIDs e sensores
│   ├── install/
│   │   ├── 99-boreas.rules      # Regras udev
│   │   └── boreas.service       # Serviço systemd (não funciona no F44)
│   ├── config.json              # Configuração padrão
│   └── Cargo.toml               # Dependências Rust
└── openspec/                    # Planejamento OpenSpec
```

## Protocolo USB HID

Pacote de 64 bytes (só os 13 primeiros são usados):

```
Byte  0: Header     = 0x3A
Byte  1: Header     = 0xB5
Byte  2: Comando    = 0x01 (display) / 0x20 (init)
Byte  3: Dígito 1   (mais significativo, 0x20 = espaço)
Byte  4: Dígito 2
Byte  5: Dígito 3
Byte  6: Dígito 4   (menos significativo)
Byte  7: Decimal    = 0x01 (mostrar ponto)
Byte  8: Unidade    = 0x01 (Celsius) / 0x00 (Fahrenheit)
Byte  9: Ícone CPU  = 0x01
Byte 10: Modo       = 0x00 (temperatura) / 0x01 (fan)
Byte 11: Flash      = 0x01 (piscar)
Byte 12: Checksum   = (soma bytes 0-11) AND 0xFF
```

## Créditos

- [yanfuzhou/gamdias-boreas-cpu-air-cooler-linux-driver](https://github.com/yanfuzhou/gamdias-boreas-cpu-air-cooler-linux-driver) — Driver Rust original
- [RiaanAspeling/gamdias-boreas-P2-62D-linux](https://github.com/RiaanAspeling/gamdias-boreas-P2-62D-linux) — Primeira documentação do protocolo
- Protocolo reverse-engineered do [ZEUS CAST](https://drive.google.com/drive/folders/10FubPWd7OuR8bmZIC5IZPwABQP7xhAXr) (Windows)
- [hidapi-rs](https://docs.rs/hidapi/latest/hidapi/) — Comunicação USB HID

## Licença

GPL-3.0-or-lher — ver `boreas-driver/COPYING`
