**AC Multichat 2.5.9 recompilado para o OBS Studio 32.2.2 (Windows x64).**

Versão não oficial, baseada no projeto original [alejox/multi-chat](https://github.com/alejox/multi-chat) de **Alejandro (Alejoxgaming)**. Todo o crédito do plugin é dele.

### Qual zip baixar

| Seu OBS | Arquivo | Onde extrair |
|---|---|---|
| **Portátil** (tem `obs_portable_mode.txt`) ou **instalado** em `C:\Program Files\obs-studio` | `obs-multichat-2.5.9-OBS32-portable-windows.zip` | Dentro da pasta do OBS (a que tem `bin`, `data` e `obs-plugins`) e aceite mesclar as pastas |
| **Instalado**, se preferir a pasta de plugins do sistema | `obs-multichat-2.5.9-OBS32-programdata-windows.zip` | Em `C:\ProgramData\obs-studio\plugins\` (pede administrador) |

Feche o OBS antes de copiar. No OBS o plugin aparece como **AC Multichat (OBS 32)**.

### O que muda em relação ao original
- Compilado com o libobs, o Qt e o obs-deps do **OBS 32.2.2**. A versão oficial exige o OBS 33 e nem carrega no 32.
- **Atualização automática desativada**, porque ela baixaria a versão oficial do OBS 33.
- Painel: a faixa da mensagem fixada, das enquetes e dos modos do chat agora **segue as cores do tema** e fica legível em temas escuros.

Licença GPL-2.0, igual à do original. O código está neste repositório.
Adaptação feita por MarceloAFDS com a ajuda do Claude Code (Anthropic).
