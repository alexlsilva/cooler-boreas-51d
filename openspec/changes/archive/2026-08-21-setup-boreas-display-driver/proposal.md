## Why

O Gamdias Boreas M2-51D possui um display digital integrado que mostra temperatura da CPU, mas só funciona via software proprietário HERA/ZEUS CAST no Windows. No Linux (Fedora 44), o display fica apagado — o cooler resfria normalmente via PWM, mas sem indicação visual. Um projeto open-source em Rust (yanfuzhou/gamdias-boreas-cpu-air-cooler-linux-driver) já implementa o protocolo HID reversamente engenhariado, mas precisa ser instalado e configurado corretamente para o hardware específico (PID `1B80:B53A`).

## What Changes

- Instalação do toolchain Rust (rustup) no Fedora 44
- Clonagem e compilação do driver Rust existente para o Boreas M2-51D
- Correção das regras udev para incluir o PID `B53A` (o projeto original só cobre `B554`)
- Configuração do daemon para exibir temperatura da CPU em Celsius via sensor `k10temp`
- Instalação do serviço systemd para init automático e restart em caso de falha

## Capabilities

### New Capabilities
- `boreas-display-driver`: Daemon que se comunica com o display HID do cooler Boreas M2-51D via USB, lê sensores hwmon do kernel Linux e envia pacotes de 64 bytes para exibir temperatura no display de 4 dígitos.

### Modified Capabilities

(nenhuma — projeto novo)

## Impact

- **Dependências**: Rust 1.97.1+, crate `hidapi` (precisa de `libusb-dev` e `libudev-dev` no Fedora)
- **Hardware**: Acesso a `/dev/hidraw3` (requer regra udev ou root)
- **Sistema**: Serviço systemd `boreas.service` que rota como root no boot
- **Sensor**: Lê `/sys/class/hwmon/hwmon1/temp1_input` (k10temp, AMD)
- **Risco**: Se o cooler for desconectado, o daemon reinicia automaticamente (RestartSec=5)
