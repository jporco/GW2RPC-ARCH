![GW2RPC · ARCH — Sua jornada em Tyria, visível no Discord.](docs/portfolio/banner.svg)

# GW2RPC · ARCH

Fork voltado ao Linux/Proton do GW2RPC para manter a atividade de Guild Wars 2 no Discord. O projeto lê o MumbleLink do jogo e usa IPC para comunicar a presença ao cliente do Discord.

**MumbleLink · integração Proton/Wine · ícone na bandeja X11 · sessão em segundo plano**

## Demonstração

<p align="center"><img src="docs/portfolio/presenca-demo.svg" alt="Demonstração de GW2RPC · ARCH, sem dados reais" width="1000"></p>

Ilustração demonstrativa do estado de presença, com personagem inventado. Não é print do Discord nem de uma conta real.

## Requisitos e uso

- Distribuição baseada em Arch Linux (Arch, CachyOS, EndeavourOS etc.)
- Guild Wars 2 via Steam/Proton ou Wine/Lutris
- Python 3; o instalador configura o ambiente virtual e dependências da bandeja
- Cliente Discord disponível na sessão; suporte à bandeja voltado a X11

### Instalação

```bash
git clone https://github.com/jporco/GW2RPC-ARCH.git
cd GW2RPC-ARCH
chmod +x install.sh
./install.sh
```

O instalador utiliza o `pacman` para instalar as dependências nativas. Abra **GW2 RPC** no menu de aplicativos após iniciar o jogo. Também é possível iniciar no terminal, na pasta clonada:

```bash
./venv/bin/python run.py
```

### Recursos
- Leitura das informações do jogo via `/dev/shm/MumbleLink`.
- Atualização de Rich Presence por IPC local com o Discord.
- Presença em segundo plano mesmo quando o jogo está minimizado.
- Ícone de bandeja no Linux/X11 e apresentação sem botões redundantes.

Na Steam, quando necessário, configure as opções de inicialização para compartilhar o arquivo MumbleLink com o Linux:

```text
MUMBLE_LINK_FILE=/dev/shm/MumbleLink %command%
```

Use o atalho do menu para o RPC. Os scripts legados `run_rpc.sh` e `start_gw2rpc.sh` contêm um diretório fixo e exigem adaptação manual ao local da instalação caso sejam usados diretamente.

## English

GW2RPC for Arch Linux/CachyOS is a Linux/Proton-focused fork of the Guild Wars 2 Discord Rich Presence client. It reads MumbleLink game data, communicates via Discord IPC and supports X11 tray integration.

Clone the repository on an Arch-based distribution, run `./install.sh` and launch **GW2 RPC** from the application menu, or execute `./venv/bin/python run.py` from the cloned directory. If needed, pass `MUMBLE_LINK_FILE=/dev/shm/MumbleLink %command%` in Steam's launch options. Legacy launcher scripts contain a fixed directory and need manual adaptation.

See [LICENSE](LICENSE) for the original license terms and credits.
