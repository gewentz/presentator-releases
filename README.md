<div align="center">

# Presentator

**Central de controle de palco, áudio, vídeo, roteiro e slides em rede local — sem depender de internet.**

[![Site Oficial](https://img.shields.io/badge/Site%20Oficial-presentator.pages.dev-d3f26c?style=for-the-badge&labelColor=1c201b)](https://presentator.pages.dev)
[![Última Release](https://img.shields.io/github/v/release/gewentz/presentator-releases?style=for-the-badge&label=Vers%C3%A3o&color=587d53&labelColor=1c201b)](https://github.com/gewentz/presentator-releases/releases/latest)
[![Plataformas](https://img.shields.io/badge/Plataformas-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-1c201b?style=for-the-badge)](https://presentator.pages.dev/#download)

</div>

---

## Sobre o Presentator

O **Presentator** foi desenvolvido para operar **eventos ao vivo, cerimoniais, formaturas, cultos, palestras e apresentações** com estabilidade total na rede local, sem depender de conexão com a internet no local do evento.

O computador (**Windows** ou **Linux**) atua como servidor local e saída de palco para o projetor/telão, enquanto você controla tudo pelo próprio computador, pelo **app Android** ou diretamente pelo **navegador** de qualquer celular, tablet ou notebook conectado ao mesmo Wi-Fi.

---

## Downloads (Última Versão)

| Plataforma | Arquivo | Como instalar |
| :--- | :--- | :--- |
| **Windows** (10/11 64-bit) | [`Presentator-Setup.exe`](https://github.com/gewentz/presentator-releases/releases/latest/download/Presentator-Setup.exe) | Execute o instalador. Cria atalhos na Área de Trabalho e Menu Iniciar e suporta atualização automática. |
| **Linux Universal** (Ubuntu, Debian, Mint, Fedora, Arch, openSUSE) | [`Presentator-Linux-Setup.sh`](https://github.com/gewentz/presentator-releases/releases/latest/download/Presentator-Linux-Setup.sh) | `chmod +x Presentator-Linux-Setup.sh && ./Presentator-Linux-Setup.sh` |
| **Ubuntu / Debian / Mint** (`.deb`) | [Ver pacote `.deb` na última release](https://github.com/gewentz/presentator-releases/releases/latest) | `sudo apt install ./presentator_*_amd64.deb` |
| **Android / Controle Web** | [Baixar APK no site oficial](https://presentator.pages.dev/#download) | Instale o `.apk` ou escaneie o **QR Code** na aba **Conexão** para abrir o controle web em qualquer navegador. |

> Para baixar diretamente pelo navegador com detecção automática do seu sistema, acesse **[presentator.pages.dev](https://presentator.pages.dev)**.

---

## Principais Recursos

- **Roteiro em Blocos:** monte a ordem exata do evento com blocos de som ambiente, falas (com nome do apresentador), mesa de honra (com marcação de presença e edição), músicas e sequências de vídeos — com reordenação por arrastar e soltar.
- **Tela de Palco (Saída) Dedicada:** janela exclusiva para o projetor ou segunda tela (`F11` para tela cheia) com **vídeo de espera em loop sempre sem som** e retorno automático ao pausar ou encerrar vídeos.
- **Sequência de Vídeos:** reproduza vários vídeos em sequência pelo roteiro; ao terminar o último, o palco retorna automaticamente ao vídeo de espera.
- **Editor de Slides 16:9 Próprio:** crie slides com textos (usando fontes locais do sistema), imagens redimensionáveis e posicionáveis, plano de fundo personalizado (Pro), áudio por slide e vídeos automáticos em tela cheia.
- **PowerPoint, PDF e Canva:** controle apresentações locais do PowerPoint em tela cheia (Windows), arquivos PDF ou links do Canva direto da central ou pelo celular.
- **Controle Android & Web via QR Code:** conecte em segundos escaneando o QR Code exibido na aba **Conexão** usando o app Android ou a câmera de qualquer celular/tablet na mesma rede Wi-Fi.
- **Playlists Separadas (Pro):** crie múltiplas playlists na aba de músicas com reordenação por arrastar e soltar.

---

## Versão Gratuita vs Presentator Pro

| Recurso | Gratuito | Presentator Pro (Vitalício) |
| :--- | :---: | :---: |
| Músicas na biblioteca | Até 20 | **Ilimitado + Playlists separadas** |
| Vídeos na biblioteca | Até 5 | **Ilimitado** |
| Blocos no roteiro | Até 6 | **Ilimitado** |
| Mesa de honra | Adicionar e excluir | **Edição completa e reordenação** |
| Plano de fundo nos slides | Cor sólida | **Imagens personalizadas** |
| Controle Android / Web + Palco | Incluso | **Incluso** |

Adquira sua licença vitalícia em **[presentator.pages.dev/#comprar](https://presentator.pages.dev/#comprar)**.

---

## Requisitos de Rede (Controle Remoto)

- O computador servidor e o celular/tablet precisam estar na **mesma rede local (Wi-Fi / cabo)**.
- O servidor roda na porta **`8765/TCP`**. Caso o firewall do sistema bloqueie conexões externas, libere a porta `8765` (no Windows na primeira execução ou no Linux com `sudo ufw allow 8765/tcp`).

---

<div align="center">

Desenvolvido por **Wentz — Sistemas e Tecnologia** · [presentator.pages.dev](https://presentator.pages.dev)

</div>
