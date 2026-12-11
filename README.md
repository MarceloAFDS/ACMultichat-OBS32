<div align="center">

<img src="docs/logo.png" alt="AC Multichat" width="128">

# AC Multichat para OBS 32

**O plugin [AC Multichat](https://github.com/alejox/multi-chat), de Alejandro (Alejoxgaming), recompilado para funcionar no OBS Studio 32.2.2 no Windows.**

![OBS](https://img.shields.io/badge/OBS-32.2.2-302E31?logo=obsstudio&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?logo=windows&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--2.0-blue)](LICENSE)

[**⬇️ Baixar**](../../releases/latest) &nbsp;·&nbsp; [Instalar](#-instalação) &nbsp;·&nbsp; [O que mudou](#-o-que-mudou-em-relação-ao-original) &nbsp;·&nbsp; [Créditos](#-créditos)

</div>

---

> [!IMPORTANT]
> **Esta é uma versão não oficial.** O AC Multichat é criado e mantido por **Alejandro (Alejoxgaming)**:
> **https://github.com/alejox/multi-chat**. Este repositório só adapta a versão **2.5.9** para quem ainda usa
> o **OBS 32.2.2**. Se você já usa o OBS 33 ou mais novo, baixe a [versão oficial](https://github.com/alejox/multi-chat/releases/latest).

## ❓ Por que esta versão existe

A versão oficial 2.5.9 é compilada para o **OBS 33** e usa uma função que só existe nele
(`obs_source_set_monitoring_enabled`), além de outra versão do Qt. Por isso o OBS 32.2.2 nem carrega o plugin.

O código do autor já tem suporte a versões mais antigas do libobs. Esta versão só **recompila o mesmo código**
com o libobs, o Qt e o obs-deps do OBS 32.2.2 e faz alguns ajustes pequenos.

## ✨ O plugin

Junta os chats da **Twitch, YouTube, Kick, TikTok e Starvios** num painel (dock) do OBS e numa fonte de cena.
Também mostra os espectadores de cada canal, detecta multistream, pode ler o chat em voz alta e tem
estilos, presets e mensagem em destaque.

Todos os recursos são os do original. A documentação completa (em inglês) está em
[README.original.md](README.original.md) e no [repositório do autor](https://github.com/alejox/multi-chat).

## 🔧 O que mudou em relação ao original

| Mudança | Por quê |
|---|---|
| Compilado contra o **OBS 32.2.2**, com obs-deps e Qt 6 de `2026-07-15` (`buildspec.json`) | Para a DLL carregar no OBS 32 |
| **Atualização automática desativada** (`src/updater.cpp`) | Ela baixaria a versão oficial, que exige o OBS 33, e o plugin pararia de funcionar. O menu "buscar atualizações" mostra um aviso explicando isso |
| A faixa de **mensagem fixada, enquetes e modos do chat** no painel segue as cores do tema (`src/ui/chat-dock.cpp`) | Em alguns temas escuros o fundo ficava claro com o texto claro, e ficava ilegível |
| Nome no OBS: **AC Multichat (OBS 32)** (`data/manifest.json`) | Para diferenciar da versão oficial |
| Pacotes no formato do OBS 32 (portátil e `ProgramData`) | O OBS 32 não usa o mesmo formato de pastas do OBS 33 |

O resto do código é o do autor, sem alterações. O histórico de commits original foi mantido.

## 📥 Instalação

Baixe o zip em **[Releases](../../releases/latest)** e **feche o OBS** antes de copiar.

### OBS portátil ou instalado em `C:\Program Files\obs-studio` (recomendado)

1. Baixe `obs-multichat-2.5.9-OBS32-portable-windows.zip`.
2. Extraia **dentro da pasta do OBS**, a que tem `bin`, `data` e `obs-plugins`. Se o Windows perguntar, aceite mesclar as pastas. Ficará assim:
   ```
   <pasta do OBS>\obs-plugins\64bit\obs-multichat.dll
   <pasta do OBS>\data\obs-plugins\obs-multichat\   (manifest, locale, icons, overlay)
   ```
3. Abra o OBS.

> O **OBS portátil** (com `obs_portable_mode.txt`) **não lê** `C:\ProgramData\obs-studio\plugins`.
> Nele, use sempre este zip.

### OBS instalado, usando a pasta de plugins do sistema

1. Baixe `obs-multichat-2.5.9-OBS32-programdata-windows.zip`.
2. Extraia em `C:\ProgramData\obs-studio\plugins\` (pede permissão de administrador). Ficará assim:
   ```
   C:\ProgramData\obs-studio\plugins\obs-multichat\bin\64bit\obs-multichat.dll
   C:\ProgramData\obs-studio\plugins\obs-multichat\data\...
   ```
3. Abra o OBS.

Depois de abrir, o painel fica em **Painéis (Docks) → Multichat**.

### Remover

Apague os arquivos `obs-multichat` que você copiou e reabra o OBS.

## 🛠️ Compilar você mesmo

O workflow [`.github/workflows/build-obs32.yml`](.github/workflows/build-obs32.yml) compila tudo no GitHub Actions
(`windows-2022`), sem precisar instalar nada no PC:

```
cmake --preset windows-x64
cmake --build --preset windows-x64
```

Cada push gera os dois zips como artefato. Uma tag `v*` também publica uma Release.
Para compilar localmente, use Visual Studio 2022 com C++ e CMake 3.28 ou mais novo.

## ⚠️ Limitações

- Feito e conferido para o **OBS 32.2.2 no Windows x64**. Pode funcionar em outras versões 32.x, mas não foi testado.
- Não recebe as atualizações do autor sozinho. Quando sair uma versão nova do original, ela precisa ser trazida e recompilada aqui.
- **Problemas desta versão:** abra uma issue **aqui**, não no repositório do autor, porque ele não dá suporte a esta adaptação.

## 💜 Créditos

- **Plugin original:** [AC Multichat](https://github.com/alejox/multi-chat), criado por **Alejandro (Alejoxgaming)**, que tem todo o crédito pelo plugin.
- **Apoie o autor:** [ko-fi.com/alejoxcode](https://ko-fi.com/alejoxcode)
- **Adaptação para o OBS 32.2.2:** [MarceloAFDS](https://github.com/MarceloAFDS), com a ajuda do **Claude Code** (Anthropic).

## 🤖 Como esta adaptação foi feita

Assim como o original, esta adaptação foi feita com a ajuda de um assistente de programação com IA,
o **[Claude Code](https://claude.com/claude-code)** (Anthropic). Ele encontrou o motivo de o plugin não carregar
no OBS 32, mudou o `buildspec.json` para as dependências do OBS 32.2.2, desativou o atualizador, corrigiu as
cores da faixa de mensagem fixada, montou os pacotes e escreveu o workflow de compilação.
MarceloAFDS decide o que muda, testa cada versão no próprio OBS 32.2.2 e cuida do projeto.

No histórico, os commits feitos com IA trazem a linha
`Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`, o mesmo padrão usado pelo autor original.

Se achar um problema nesta versão, [abra uma issue](../../issues): quem lê e responde é uma pessoa.

## 📄 Licença

**GPL-2.0 ou posterior**, igual ao projeto original. Veja [LICENSE](LICENSE). O código-fonte completo,
com as alterações, está neste repositório.

Projeto independente, sem afiliação nem endosso do OBS Project, Twitch, YouTube, Kick, TikTok ou Starvios.
