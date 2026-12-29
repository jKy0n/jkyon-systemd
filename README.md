# jkyon-systemd

Systemd units, timers e scripts atrelados, versionados e gerenciados via GNU Stow.
Repositório central único — não um por máquina (ver seção "Por que um repo só").

## Estrutura

Dois eixos ortogonais organizam o repositório:

1. **Abrangência** (pasta de topo): quantas máquinas aquela unit serve
2. **Permissão** (`root/` ou `user/`, dentro de cada escopo): quem roda a unit
3.
```
jkyon-systemd/
  ├── shared/ # funciona em QUALQUER máquina, QUALQUER distro
  │   ├── root/
  │   └── user/
  ├── gentoo/ # específico de distro, qualquer máquina Gentoo
  │   ├── root/
  │   └── user/
  ├── arch/ # específico de distro, qualquer máquina Arch
  │   ├── root/
  │   └── user/
  └── machines/ # específico de UMA máquina só (ainda vazio)
      └── <hostname>/
          ├── root/
          └── user/
```

Cada pasta de pacote (ex: `gentoo/root/portage-auto-sync/`) espelha o caminho de
destino real do filesystem por dentro dela (ex:
`gentoo/root/portage-auto-sync/etc/systemd/system/foo.service` vira
`/etc/systemd/system/foo.service` quando stowado).

Nota: git não versiona diretório vazio. `arch/` e `machines/` só vão aparecer
de verdade num `git status`/clone quando tiverem algum arquivo dentro.

## Onde uma unit nova deve entrar — árvore de decisão

1. Funcionaria em qualquer distro? → `shared/`
2. Não, mas funcionaria em qualquer máquina *dessa* distro? → `gentoo/` ou `arch/`
3. Só faz sentido nessa máquina específica (hardware, hostname, algo físico único)? → `machines/<nome>/`

## Por que um repo só (não um por máquina)

Boa parte da infra (ex: `notify-failure`) não é específica de uma máquina nem
de uma distro — é genérica. Um repo por máquina duplicaria isso 4x sem motivo.
A escolha de arquitetura foi: **repo único, escopo interno explícito**. Cada
máquina, ao aplicar, só roda `stow` nos escopos que fazem sentido pra ela
(uma Arch nunca referencia `gentoo/`, por exemplo).

## Pacotes atuais

| Pacote | Escopo | O que faz |
|---|---|---|
| `notify-failure` | `shared/root/` | Infra compartilhada: dispara notificação crítica quando qualquer unit referenciar `OnFailure=notify-failure@%N.service`. Dois canais: desktop (ponte pro DBus de sessão do usuário, pulado sem sessão gráfica) e, desde 2026-10-03, **ntfy** opcional — só liga se existir `/etc/notify-failure/ntfy.conf` (`NTFY_URL="https://ntfy.sh/<tópico>"`, root 0600, **fora do git**: o tópico funciona como credencial). Falha só se um canal foi tentado e nenhum entregou; sem canal nenhum (headless sem `ntfy.conf`) sai 0. **Desde 2026-11-19 nenhuma máquina usa o ntfy daqui**: o celular é avisado pelo alerta do Grafana da TheseusMachine (unit `failed` → ntfy, ver `jkyon-ai-context/machines/theseusmachine/theseusmachine.md`), e o `ntfy.conf` do Builder foi movido pro `theseus-watchdog`. Se voltar a usar, cada falha chega em dobro |
| `portage-auto-sync` | `gentoo/root/` | Timer B: sync diário do Portage + eix-update + cache JSON de pacotes desatualizados, consumido pela waybar via signal |
| `mirrorselect-update` | `gentoo/root/` | Timer C: mirrorselect semanal (quarta 04h), com wake-from-suspend e auto-suspend após sucesso |
| `enable-wol` | `shared/root/` (Viamar-PC, Builder) | Hook `systemd-sleep` que reaplica `ethtool -s enp6s0 wol g` antes de cada suspend: a Realtek (r8169) zera o WOL a cada S3 e o NetworkManager (`br0-slave`, `wake-on-lan magic`) só aplica ao ativar a conexão. Precisa de `sys-apps/ethtool`. Antes vivia solto em `/usr/lib/systemd/system-sleep/` no Arch e se perdeu na migração pro Gentoo (2026-11-10) |
| `pkgcache-cleanup` | `shared/root/` | Limpeza universal de cache de pacotes (pacman `paccache -rk2`/`-ruk0` ou portage `eclean`), semanal (domingo 03:30), com notificação via DBus |
| `borg-ui-autoupdate` | `shared/root/` | Timer semanal (domingo 12:00, ±10 min, `Persistent=true`) que faz `docker compose pull` do borg-ui (`~/Apps/docker/borg-ui-docker`, imagem `:latest`) e só reinicia a `borg-ui.service` se a imagem mudou: guarda a anterior como `:previous` (rollback), espera até 60 min se houver `borg` rodando no container (senão adia pro próximo domingo) e falha (`OnFailure=`) se o container não ficar `healthy` em 3 min. Criado 2026-11-08: o `:latest` sem pull deixou a TheseusMachine na 2.0.6 (abril) com a 2.4.8 publicada. TheseusMachine e Viamar-PC |
| `sccache-server-notify` | `shared/root/` | Drop-in sobre o `sccache-server.service` **package-owned** (Gentoo/Arch já instalam a unit real, USE/feature `dist-server`) — `OnFailure=` + espera o IP do Tailscale existir antes do bind (`public_addr` é um IP do Tailscale; sem isso, um boot pode vencer a corrida e derrubar o server com "Cannot assign requested address" — aconteceu de verdade no Builder em 2026-09-12) + `Restart=on-failure`/`RestartSec=30s` (aconteceu de novo na TheseusMachine em 2026-09-17: o `ExecStartPre` estourou o timeout e o server ficou `failed` sem restart automático até então) — cluster sccache-dist (compilação distribuída de Rust), roda em TheseusMachine, Viamar-PC e Builder, ver `jkyon-ai-context/SCCACHE-DIST.md` |
| `theseus-watchdog` | `machines/builder/root/` | Vigia da TheseusMachine (2026-11-19): timer de 2 min testa o `/api/health` do Grafana (`100.100.10.10:3000`) e, na 3ª falha seguida, manda **um** aviso pro ntfy (e "voltou" quando responde de novo). Cobre o ponto cego dos alertas do parque, que saem do Grafana dela. Só conta a falha se o Builder tiver saída pro ntfy. Tópico em `/etc/theseus-watchdog/ntfy.conf` (root 0600, fora do git). Teste sem derrubar nada: `sudo HEALTH_URL=http://100.100.10.10:1/ theseus-watchdog.sh` (3×) |
| `sccache-scheduler-notify` | `machines/builder/root/` | Drop-in (`OnFailure=`) sobre o `sccache-scheduler.service` **package-owned** — só no Builder (único nó 24/7), despacha jobs pros 3 build servers do cluster sccache-dist. `public_addr` é `127.0.0.1`, não sofre a mesma corrida de boot do server/nginx |
| `nginx-tailscale-wait` | `machines/theseusmachine/root/` | Drop-in sobre o `nginx.service` **package-owned**: o nginx escuta num IP do Tailscale (binhost da incubadora em `100.100.10.10:8080`), então espera o IP existir antes de subir (mesma corrida de boot do `sccache-server-notify`) + `OnFailure=`. Até 2026-11-14 existia uma cópia no Builder (binhost em `100.100.10.50:8080`; no Arch, TLS na frente do `sccache-scheduler` em `:8443`), apagada junto com o nginx de lá |
| `nut-sms-device` | `machines/theseusmachine/root/` | Amarra o driver do nobreak à porta USB-serial: drop-in no template `nut-driver@.service` **package-owned** (`BindsTo=`/`After=dev-ups\x2dsms.device`) + regra udev `62-nut-sms-pl2303.rules` (grupo `nut`, symlink `/dev/ups-sms`, `SYSTEMD_WANTS=nut-driver@sms.service`). O `sms_ser` não reabre a porta: em 2026-12-29 o PL2303 voltou da suspensão como `ttyUSB1` e o nobreak ficou 4h30 sem leitura (sem Grafana e sem desligamento automático). O drop-in fica no template porque a pasta `nut-driver@sms.service.d/` é gerada pelo `nut-driver-enumerator` |
| `snapper-timeline-6h` | `machines/builder/root/` | Drop-in sobre o `snapper-timeline.timer` **package-owned**: troca o `OnCalendar=hourly` padrão por 4 disparos/dia (00h, 06h, 12h, 18h). Retenção no `/etc/snapper/configs/root` do Builder (`TIMELINE_LIMIT_HOURLY=4`, `DAILY=7`, `WEEKLY=4`, `MONTHLY=3`). Criado 2026-10-23, na reinstalação do Builder em Gentoo |
| `distccd-allow-tailscale` | `machines/builder/root/` | Drop-in sobre o `distccd.service` **package-owned** do Gentoo: aceita só 127.0.0.1 + os 3 nós do Tailscale (`100.100.10.10/20/30`), `--jobs 6`, `--log-level warning`. Encadeia opções na variável `ALLOWED_SERVERS` (sem chaves, o systemd divide em palavras) pra não sobrescrever o `ExecStart`. Sem `--allow` de LAN (no Arch havia `192.168.5.0/24`, contra a regra do AGENTS.md). Criado 2026-10-23 |
| `docker-tailscale-wait` | `machines/theseusmachine/root/` | Drop-in sobre o `docker.service` **package-owned** — mesma classe de corrida de boot dos dois pacotes acima, mas pro `dockerd`: a stack `loki-stack` (Grafana+Loki) roda em `network_mode: host` com bind explícito em `100.100.10.10`, então um boot frio pode vencer a corrida contra o `tailscaled` igual aconteceu no Builder em 2026-09-12. Mesmo fix (espera `tailscale ip -4` responder, até 60s desde 2026-09-17) + `OnFailure=` |
| `alloy` | `shared/root/` | Agente Grafana Alloy (journald local → push HTTP pro Loki central, `100.100.10.10:3100`) — roda idêntico nas 4 máquinas via `%H` do systemd pro hostname, por isso `shared/` e não `machines/<nome>/`. **Binário fora do stow**: instalado manualmente em `/usr/local/bin/alloy` a partir do GitHub Releases (checksum verificado antes de instalar), versionado externamente pelo próprio GitHub — só a unit, o `sysusers.d` (usuário dedicado `alloy`, grupo `systemd-journal`, sem shell/root) e o `config.alloy` (River) vivem aqui. Ver `jkyon-ai-context/machines/theseusmachine/theseusmachine.md`, seção "Logging centralizado" |
| `networkmanager-tailscale-dns` | `machines/theseusmachine/root/` | `dns=none` em `conf.d/` pro NetworkManager parar de escrever `/etc/resolv.conf` — ele brigava com o `tailscaled` (que já tenta gerenciar sozinho em modo `direct`) e vencia, deixando `*.tail2aecab.ts.net` sem resolver. Descoberto 2026-09-18: `sccache-server` da TheseusMachine não registrava no scheduler por não resolver `builder.tail2aecab.ts.net` |
| `sccache-server-cpu-limit` | `machines/<host>/root/` (Viamar-PC, Builder, TheseusMachine — 3 instâncias, mesmo pacote) | Segundo drop-in sobre `sccache-server.service.d/` (não mexe no `override.conf` do `sccache-server-notify`) — `CPUQuota=` por máquina pra reservar CPU fora do cluster (decisão 2026-09-18): 1000% na Viamar-PC e no Builder (10 de 12 núcleos cada), 3000% na TheseusMachine (30 de 32). Afeta o `num_cpus` que o server reporta no heartbeat pro scheduler — a crate `num_cpus` usada pelo sccache-dist respeita quota de cgroup (`cpu.cfs_quota_us`/`cpu.cfs_period_us`/`cgroup.controllers`, confirmado via `strings` no binário), não só afinidade |
| `ollama-override` | `machines/theseusmachine/root/` | Drop-in sobre o `ollama.service` **package-owned** (`sci-ml/ollama`): roda como `jkyon:jkyon` com `Nice=-10`, `CPUQuota=2800%` (28 das 30 threads online), `MemoryHigh=56G` e as variáveis `OLLAMA_*` (modelos em `/mnt/fast/ollama`, subvolume próprio desde 2026-11-13). Substitui (2026-10-03) uma cópia completa da unit em `/etc/systemd/system/` que tinha comentário inline nos limites — o systemd descartava `CPUQuota`/`MemoryHigh` e o ollama rodava sem limite |
| `snapper-incubadora` | `machines/theseusmachine/root/` | Timer próprio (00h, 06h, 12h, 18h, `Persistent=true`) + oneshot que cria um snapshot `timeline` em cada `/etc/snapper/configs/incubadora-*` (volume `incubatorium`, `/mnt/incubadora`). As configs têm `TIMELINE_CREATE=no`, porque o `snapper-timeline.timer` do pacote é global e de hora em hora (vale pro `root`, `home` e `backup`); a limpeza segue no `snapper-cleanup.timer` do pacote, com os `TIMELINE_LIMIT_*` das configs (28/7/4/1). Criado em 2026-11-13 |
| `portage-sync-schedule` | `machines/theseusmachine/root/` | Drop-in sobre o `portage-sync-cache.timer` (do `portage-auto-sync`): sync às 17:00, 30 min antes do resto do parque (17:30). A TheseusMachine é o mirror do repo `gentoo` (rsyncd, desde 2026-11-14; antes era o Builder, que tinha o mesmo pacote com 15:30/09:00) |
| `incubadora-eclean` | `machines/theseusmachine/root/` | Timer mensal (dia 1, 04:00) + oneshot que limpa cada chroot de `/mnt/incubadora` via `incubadora.sh`: `eclean-pkg --deep --time-limit=60d`, `eclean-dist` sem `--deep` (distfiles compartilhados) e `emaint binhost --fix`. Veio do Builder em 2026-11-14 |
| `mce-offline-core5` | `machines/theseusmachine/root/` | Oneshot que desliga as threads 5 e 21 (core físico 5 do 5950X) a cada boot — defeito físico com MCE recorrente no Bank 0, 0 eventos com o core desligado e ~1.500/h com ele ligado (semana 20–27/09/2026). Substitui o `echo 0` manual, esquecido 3× após reboot. Temporário: desabilitar após RMA/troca de CPU. Ver `jkyon-ai-context/machines/theseusmachine/mce.md` |
| `mneme-autocommit` | `machines/theseusmachine/user/` | Timer de hora em hora (`Persistent=true`) que commita o vault Mneme (`~/Documents/Obsidian/mneme`, segundo cérebro pessoal sincronizado via Syncthing com o celular) só se `git status --porcelain` tiver mudança — mensagem `auto: AAAA-MM-DD HH:MM`. Repo do vault é **local, sem remote**: o script nunca faz push e nenhum conteúdo do vault passa por aqui. Rodada com `index.lock` presente (commit da Mneme em andamento) é pulada sem falha. Criado 2026-10-15 |

## Convenções

- **Signal da waybar**: `portage-auto-sync` (TheseusMachine) usa `pkill -RTMIN+8 waybar`.
  O módulo `custom/updates` da Viamar-PC (contador de updates pacman/AUR, polling
  direto no `interval` do módulo, sem timer systemd — script em
  `viamar-pc-dotfiles/config/waybar/scripts/updates-monitor.sh`, hook em
  `ShellScript/Viamar-PC/upgradeParu.sh`) usa `pkill -RTMIN+9 waybar`. O módulo
  `custom/ephedrine` da Viamar-PC (toggle de bloqueio de suspensão via
  `systemd-inhibit`, script em
  `viamar-pc-dotfiles/config/waybar/scripts/ephedrine.sh`) usa
  `pkill -RTMIN+10 waybar`. Qualquer timer/hook futuro que precise sinalizar
  a waybar deve usar um número **diferente** de 8, 9 e 10, pra não colidir.
- **Notificação de falha**: toda `.service` que rode desatendido (via timer)
  deve ter `OnFailure=notify-failure@%N.service`.
- **Cache em `/var/cache/`**: dados regeneráveis (JSON de status, etc.) usam
  `CacheDirectory=` na unit, nunca caminho hardcoded — evita problema de
  permissão e centraliza a limpeza.
- **Escrita atômica em `/etc`**: qualquer script que sobrescreva um arquivo de
  config do sistema (ex: `mirrors.list`) escreve num temp file no mesmo
  diretório primeiro, valida o conteúdo, só então usa `mv` pra trocar.
  Lembrar de restaurar a permissão certa depois do `mv` (`mktemp` cria `0600`
  por padrão, config normalmente precisa de `0644`).
- **Escopo de `jkyon-smart-cache-cleanup` (`shared/user/`)**: revisado após a
  decisão de "cache universal" ser fechada (BtrFS + `chattr +C` pra
  `~/.cache` e `~/.builds`, ver `AGENTS.md` do `jkyon-ai-context`). `~/.builds`
  fica **deliberadamente** fora do escopo desse script — a limpeza de
  distfiles/binpkgs já é feita por `eclean-dist`/`eclean-pkg`
  (`app-portage/gentoolkit`), que tem lógica própria de retenção contra a
  árvore de ebuilds atual. Um `find -atime -delete` genérico não deve mexer
  lá.

## Aplicando um pacote

Sempre testar com `-n` (dry-run) antes:

```bash
sudo stow -n -v --dir=<escopo>/root --target=/ <pacote>
```

Se o output bater com o esperado, aplica de verdade (sem `-n`):

```bash
sudo stow --dir=<escopo>/root --target=/ <pacote>
sudo systemctl daemon-reload
```

## Migrando unit já existente e solta em /etc

Se o arquivo já existe de verdade em `/etc/systemd/system/` (não é symlink),
o stow recusa sobrescrever. Usar `--adopt` pra puxar o arquivo real existente
pra dentro do repo (ele vira o "source of truth", e o stow cria o symlink):

```bash
sudo stow --adopt --dir=<escopo>/root --target=/ <pacote>
git status   # conferir o que --adopt trouxe antes de commitar
git diff     # se der diff, o arquivo real divergia do que estava documentado
```

## Testando antes de confiar

Unit com `OnSuccess=`/`OnFailure=` encadeando outra ação (ex: suspend) deve
ser testada em duas etapas, nessa ordem:

1. Rodar o **script** isolado, direto (`sudo /caminho/script.sh`) — zero
   efeito colateral do systemd envolvido.
2. Só depois, rodar a **unit completa** (`systemctl start`) — sabendo de
   antemão qualquer efeito encadeado (`mirrorselect-update.service`, por
   exemplo, suspende a máquina de verdade em caso de sucesso).

## TODOs conhecidos (não bloqueantes)

- `write-portage-cache.py`: o exit code do `eix -cu` quando não há NENHUMA
  atualização pendente (0 matches) não foi confirmado em execução real ainda.
  O script trata 0 e 1 como "execução válida" — validar isso da próxima vez
  que o sistema estiver 100% atualizado.

## Setup após clonar

```bash
git config core.hooksPath .githooks
```

Ativa o hook de pre-commit (`gitleaks`) que bloqueia commit se detectar segredo
no staged diff. Requer `gitleaks` instalado (`eix -S gitleaks`).

### Setup do systemd-failsafe-monitor (primeira vez em cada máquina)

```bash
mkdir -p ~/.logs/systemd-failsafe-monitor ~/.cache/systemd-failsafe-monitor
```

Necessário porque `ReadWritePaths=` no sandbox exige que o diretório já
exista no disco antes do processo iniciar — o `mkdir -p` interno do script
roda tarde demais (depois do mount namespace já montado).

## Cuidado ao mover/renomear pacote já habilitado

`stow` só gerencia os symlinks dentro do próprio pacote (`etc/systemd/system/*.service`,
etc). Os symlinks de **habilitação** (`*.target.wants/`, criados por `systemctl enable`)
são gerenciados pelo systemd, separadamente — `stow -D`/restow NUNCA toca neles.

Se mover/renomear um pacote que já tinha unit **enabled**, sempre `disable` antes de
mexer na estrutura, e `enable --now` de novo depois — nunca confiar que restow +
daemon-reload sozinho restaura a habilitação. Sintoma do bug: `systemctl status
<unit>` acusa "could not be found" mesmo com o arquivo existindo e correto em
`/etc/systemd/system/`.

## systemctl disable é destrutivo em unit stow-linked - NUNCA usar como primeiro passo

Unit gerenciada via stow aparece como `UnitFileState=linked` no `systemctl status`
(não `static`/`enabled`/`disabled` normal) - porque o symlink em
`/etc/systemd/system/` aponta pra fora do caminho de busca padrão. Nessa condição,
`systemctl disable` remove o symlink **inteiro**, não só a entrada em
`*.target.wants/`.

Se a habilitação (`*.target.wants/`) quebrar (ex: depois de mover/renomear pacote,
ver seção acima), o conserto certo é: `stow` recria o link base -> `daemon-reload`
-> `enable --now`. NUNCA rodar `disable` como parte do conserto - ele apaga o
próprio link que você está tentando consertar.

## Exceção: /etc/sudoers.d não é gerenciado via stow

`sudoers.d` exige arquivo real, dono `root`, permissão `0440` — um symlink
do stow (dono `jkyon`) nunca serve, independente de suporte a symlink do
sudo. Esse é o único tipo de arquivo do projeto tratado fora do repo.
Vale também pro `sudo-rs` (TheseusMachine desde 2026-11-06), que lê o mesmo
diretório. Ver "Referência — sudo-rs" no `AGENTS.md` do `jkyon-ai-context`.

**Setup manual, uma vez por máquina** (necessário pro hook pós-upgrade
em `upgrade-portage.sh` não pedir senha de novo se o merge demorar mais
que o cache do sudo):

```bash
sudo visudo -f /etc/sudoers.d/portage-cache-refresh
```

Conteúdo:
```
jkyon ALL=(root) NOPASSWD: /usr/local/bin/refresh-portage-cache.sh
```
