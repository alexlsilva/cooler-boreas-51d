## Context

O Boreas M2-51D é um cooler de CPU com display de 4 dígitos 7-segmentos que se comunica via USB HID (64-byte output reports). O dispositivo já é detectado pelo kernel Linux como `/dev/hidraw3` (VID:PID `1B80:B53A`), mas nenhum software envia pacotes para controlar o display. O projeto yanfuzhou/gamdias-boreas-cpu-air-cooler-linux-driver já implementa o protocolo em Rust, incluindo detecção automática de sensores e suporte a systemd.

**Estado atual:**
- Cooler conectado via hub USB 2.0 (Genesys Logic), bus 001, device 005
- Sensor `k10temp` funcional em `/sys/class/hwmon/hwmon1/temp1_input` (leitura: 45.250°C)
- Rust não instalado no sistema
- Projeto Rust na GitHub com suporte ao PID `B53A`

## Goals / Non-Goals

**Goals:**
- Instalar e compilar o driver Rust para o Boreas M2-51D
- Configurar o daemon para mostrar temperatura da CPU em Celsius
- Garantir acesso non-root via regra udev correta
- Serviço systemd auto-init no boot com restart automático

**Non-Goals:**
- Modificar o código fonte do projeto upstream
- Suporte a display de fan RPM (pode ser adicionado depois)
- Interface gráfica — daemon CLI/headless apenas
- Suporte a outros coolers Gamdias além do M2-51D

## Decisions

### 1. Usar projeto existente (yanfuzhou) ao invés de criar do zero

**Escolha:** Clonar e compilar o projeto Rust existente.

**Alternativas consideradas:**
- Criar driver em Python (mais simples, mas mais lento e sem binário nativo)
- Criar driver em C (mais controle, mas mais trabalho)
- Usar o projeto C# do RiaanAspeling (requer .NET, mais pesado)

**Razão:** O projeto Rust já implementa todo o protocolo, tem suporte ao PID `B53A`, inclui systemd service e udev rules. Compila para binário nativo sem dependências runtime.

### 2. Correção das udev rules

**Escolha:** Adicionar regras para PID `B53A` (o projeto original só cobre `B554`).

**Alternativas consideradas:**
- Usar apenas `MODE="0666"` genérico para todos os dispositivos Gamdias
- Rodar o daemon como root sem udev rules

**Razão:** Regras específicas por PID são mais seguras. O daemon precisa de acesso non-root para rodar via systemd sem privilégios excessivos.

### 3. Sensor: k10temp (auto-detecção)

**Escolha:** Deixar o daemon auto-detectar o sensor `k10temp`.

**Alternativas consideradas:**
- Especificar path manualmente no config.json
- Usar `zenpower` ou `coretemp`

**Razão:** O daemon já busca `k10temp` automaticamente. Auto-detecção é mais robusta se o hwmon index mudar entre boots.

### 4. Autostart: cron @reboot (não systemd)

**Escolha:** Usar cron `@reboot` em `/etc/cron.d/boreas` ao invés de serviço systemd.

**Alternativas consideradas:**
- Serviço systemd (falhou — bug no hidapi C backend que impede `open()` em `/dev/hidraw3` dentro do contexto systemd, mesmo com permissões 0666 e SELinux policy instalada)
- Serviço systemd user (não inicia antes do login)

**Razão:** O `boreas` funciona perfeitamente do terminal. O cron `@reboot` executa em contexto de processo normal, idêntico ao terminal. O bug do systemd fica para investigação futura.

### 5. Configuração: Celsius, 500ms intervalo

**Escolha:** Display em Celsius com atualização a cada 500ms.

**Razão:** 500ms é suficiente para leitura fluida sem sobrecarga USB. Celsius é padrão no Brasil.

## Risks / Trade-offs

- **PID mismatch** → O projeto lista `B554` como M2-51D, mas nosso dispositivo é `B53A`. O código já inclui ambos na tabela `PRODUCTS`, então deve funcionar. Se não funcionar, pode ser necessário sniffar o tráfego USB para confirmar se o protocolo é idêntico.

- **Permissões udev** → Se a regra udev não funcionar corretamente, o daemon não consegue acessar `/dev/hidraw3`. Mitigação: testar com `sudo boreas --test` primeiro.

- **hwmon index instável** → Se o índice do hwmon mudar entre boots (ex: `hwmon1` vira `hwmon2`), a auto-detecção continua funcionando porque busca pelo nome do chip (`k10temp`), não pelo índice.

- **Dependências de build** → `hidapi` precisa de `libusb-devel` e `libudev-devel` no Fedora. Mitigação: instalar antes do `cargo build`.
