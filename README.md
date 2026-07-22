# watchdog_sentinela

Watchdog de hardware (`/dev/watchdog`) via daemon `watchdog` do Debian, com
monitoramento de conectividade e escalonamento: recupera a rede primeiro,
reinicia a placa só se a queda persistir.

## O que faz

- Alimenta o `/dev/watchdog` a cada 10s; se o sistema travar por 15s, a placa
  reinicia por hardware.
- `check-internet`: pinga `8.8.8.8`/`1.1.1.1`. Na queda, `nmcli device
  reconnect wlan0` (fallback `systemctl restart NetworkManager`). Reboot após
  **3 min** de queda contínua.
- `check-vpn`: pinga `10.8.0.1`. Na queda, `systemctl restart
  openvpn@client.service` **só se a internet estiver de pé**. Reboot após
  **10 min**.

## Pré-requisitos

- Raspberry Pi (Debian/Raspberry Pi OS) com `/dev/watchdog` disponível.
- Acesso `root` (rode os scripts com `sudo`).
- `NetworkManager` gerenciando a `wlan0` (a remediação de internet usa
  `nmcli`).
- `openvpn@client.service` como unidade do túnel (a remediação de VPN a
  reinicia). Ajuste o nome no `check-vpn` se a sua unidade for outra.
- O `install.sh` instala o pacote `watchdog` via `apt-get` — precisa de
  internet na primeira instalação.

## Instalação

Rode **no próprio Raspberry Pi alvo** (o `install.sh` copia arquivos para
caminhos do sistema local — não instala remotamente).

**1. Coloque este repositório no dispositivo.** Ex.:

```sh
# via git (se o Pi tiver acesso ao repositório)
git clone <url-do-repo> watchdog_sentinela
cd watchdog_sentinela

# ou via scp, a partir da sua máquina
scp -r watchdog_sentinela/ pi@<ip-do-pi>:~/
# depois, no Pi:
cd ~/watchdog_sentinela
```

**2. Execute o instalador como root:**

```sh
sudo ./install.sh
```

O `install.sh` faz, nesta ordem:

1. `apt-get install -y watchdog`.
2. Copia a biblioteca e os scripts para os caminhos do sistema (ver mapa
   abaixo).
3. Instala o `watchdog.conf`.
4. Cria `/var/log/watchdog`.
5. `systemctl enable --now watchdog` e falha se o serviço não ficar ativo.

### Mapa de arquivos instalados

| Origem (repo)                | Destino (sistema)                            | Modo |
|------------------------------|----------------------------------------------|------|
| `lib/connectivity.sh`        | `/usr/local/lib/watchdog-connectivity.sh`    | 0644 |
| `watchdog.d/check-internet`  | `/etc/watchdog.d/check-internet`             | 0755 |
| `watchdog.d/check-vpn`       | `/etc/watchdog.d/check-vpn`                   | 0755 |
| `watchdog.conf`              | `/etc/watchdog.conf`                          | 0644 |

Estado de runtime (efêmero, tmpfs): `/run/watchdog/<track>.state`.
Logs: `/var/log/watchdog/`.

### Verificar depois de instalar

```sh
systemctl status watchdog          # deve estar active (running)
journalctl -u watchdog -f          # acompanhar em tempo real
wdctl                              # confirmar o timeout do chip
```

O `install.sh` já avisa se o serviço não subir; se falhar, olhe
`journalctl -u watchdog`.

## Remoção

```sh
sudo ./uninstall.sh
```

Desabilita o serviço e remove os arquivos instalados. **O pacote apt
`watchdog` é mantido** — para removê-lo também:

```sh
sudo apt-get remove --purge watchdog
```

## Ajustar os tempos

Edite o topo de `/etc/watchdog.d/check-internet` e `check-vpn`:
`REBOOT_AFTER` (segundos até o reboot) e `REPAIR_EVERY` (intervalo entre
remediações). Depois: `sudo systemctl restart watchdog`.

## Testar sem quebrar nada

- Simular queda de internet: `nmcli radio wifi off` (ou regra iptables
  bloqueando os alvos). Acompanhe `journalctl -u watchdog -f`. Reative antes
  dos 3 min para ver a recuperação **sem** reboot.
- Testar o reboot é disruptivo: faça em janela controlada, mantendo a queda
  além da janela.
- Requisitos: daemon `watchdog` com suporte à convenção `test`/`repair` do
  `test-directory` (v5.14+); validar `watchdog-timeout=15` contra o chip com
  `wdctl`.

## Segurança

Watchdog mal configurado reinicia a placa. Como o acesso é remoto via VPN,
teste em momento em que um reboot acidental não seja problema e garanta um
caminho de recuperação (ex.: acesso físico ou alternativo).

Uma queda de upstream genuinamente persistente faz a placa reiniciar a cada
~3 min, indefinidamente: o estado fica em tmpfs (`/run/watchdog`) e é perdido
a cada boot, então o ciclo de "queda → repara → reboot" recomeça do zero.
É um "keep trying" intencional, mas pesado para o cartão SD — fique de olho
durante uma queda de upstream prolongada.
