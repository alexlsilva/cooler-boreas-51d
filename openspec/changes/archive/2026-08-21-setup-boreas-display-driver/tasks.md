## 1. Instalar toolchain Rust e dependências de build

- [x] 1.1 Instalar rustup via curl (https://sh.rustup.rs) e configurar stable toolchain
- [x] 1.2 Instalar pacotes de build: `sudo dnf install systemd-devel libusb1-devel gcc make pkgconf`

## 2. Clonar e compilar o projeto

- [x] 2.1 Clonar `yanfuzhou/gamdias-boreas-cpu-air-cooler-linux-driver` em `/home/alex/Projetos/cooler-boreas-51d/boreas-driver`
- [x] 2.2 Executar `cargo build --release` e verificar que o binário `target/release/boreas` foi gerado

## 3. Testar comunicação com o display

- [x] 3.1 Copiar binário para `/usr/local/lib/boreas` e criar symlink em `/usr/local/bin/boreas`
- [x] 3.2 Executar `boreas --test` e verificar se o display acende com sequência de teste
- [x] 3.3 Executar `boreas --list-sensors` e confirmar que `k10temp` é detectado

## 4. Configurar regras udev

- [x] 4.1 Criar regra udev em `/etc/udev/rules.d/99-boreas.rules` com PID `b53a` e `b554` (MODE="0666")
- [x] 4.2 Recarregar regras: `sudo udevadm control --reload-rules && sudo udevadm trigger`
- [x] 4.3 Testar acesso non-root: `boreas --test` (sem sudo)

## 5. Configurar daemon

- [x] 5.1 Criar diretório `/etc/boreas/` e copiar `config.json` com modo CpuTempCelsius e intervalo 500ms
- [x] 5.2 Testar daemon manualmente: `boreas /etc/boreas/config.json` e verificar display com temperatura real

## 6. Configurar autostart no boot

- [x] 6.1 Criar script wrapper `/usr/local/bin/boreas-daemon` (espera device + exec boreas)
- [x] 6.2 Criar regra cron `@reboot` em `/etc/cron.d/boreas`
- [x] 6.3 Testar execução manual: `sudo /usr/local/bin/boreas-daemon &`
- [x] 6.4 Verificar display mostrando temperatura atual da CPU

## Notas

- O serviço systemd falhou com "Permission denied" ao abrir `/dev/hidraw3` mesmo com permissões 0666 e SELinux policy instalada. O bug parece ser no backend C do hidapi dentro do contexto de execução do systemd. Investigação pendente.
- Solução alternativa: cron `@reboot` funciona perfeitamente pois executa em contexto de processo normal.
