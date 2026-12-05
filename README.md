<div align="center">
  <img src="OptiFNF-icon.svg" alt="Logo do Projeto" width="180" />
</div>

<div align="center">

# ⚡ OptiFNF

**Otimizador e analisador de mods de Friday Night Funkin' para Psych Engine e V-Slice**

Abra o mod, veja o que pesa, escolha o que otimizar e baixe uma versão mais leve, sem mexer em pixels, tamanhos de imagem nem formatos de áudio.
Disponível para **Navegador**, **Android**, **Windows**, **Linux** e **macOS**.

[![Build desktop](https://github.com/BrianDoFNF/OptiFNF/actions/workflows/build.yml/badge.svg)](https://github.com/BrianDoFNF/OptiFNF/actions/workflows/build.yml)

`Psych Engine` · `V-Slice` · `HTML + JavaScript` · `Electron` · `Open source`

</div>

---

## 📖 Sobre o projeto

Mods de FNF crescem rápido: imagens pesadas, charts com JSON cheio de espaços, scripts cheios de comentários, áudios com metadados e arquivos de lixo esquecidos dentro do ZIP. Em celulares e PCs modestos, isso significa download lento, mais memória usada e carregamento demorado.

O **OptiFNF** analisa o mod, aplica só as otimizações que você escolher e gera um novo ZIP menor. Tudo roda no seu aparelho, sem programa extra, linha de comando ou conta em nenhum site. A interface funciona bem no celular e se adapta ao PC.

> O OptiFNF **não redimensiona imagens** e **não converte formatos de áudio**. O jogo usa o tamanho em pixels de cada imagem (cenários, menus, telas de pausa), então mudar isso quebra o visual do mod. As otimizações de imagem não alteram nenhum pixel nem nenhuma dimensão.

## 📲 Versões

| Plataforma | Formato | Como obter |
| --- | --- | --- |
| 🌐 **Navegador** | `OptiFNF.html` | Abra o arquivo no navegador. |
| 🤖 **Android** | APK (`com.opti.fnf`, Android 8.0 ou mais novo) | Aba [**Releases**](https://github.com/BrianDoFNF/OptiFNF/releases) (tags terminadas em `_android`). |
| 🪟 **Windows** | Instalador `.exe` e versão portátil | Aba [**Releases**](https://github.com/BrianDoFNF/OptiFNF/releases). |
| 🍎 **macOS** | `.dmg` (Intel e Apple Silicon) | Aba [**Releases**](https://github.com/BrianDoFNF/OptiFNF/releases). |
| 🐧 **Linux** | `.AppImage` e `.deb` | Aba [**Releases**](https://github.com/BrianDoFNF/OptiFNF/releases). |

**Verificar o download do Android (SHA-256):**

| Versão | SHA-256 |
| --- | --- |
| v1.1.0 | `94a5a92f10c1455b56a7a7f6e3c8543fd06ad74cc26103b486a70303eb38b615` |
| v1.0.0 | `601b755289786ca947d119edfff8cc1ae46a7108443c7352f219980251762b5e` |

Para os demais arquivos, compare o SHA-256 mostrado pelo GitHub em cada arquivo da Release.

As versões Android e Desktop usam o mesmo HTML como interface e acrescentam sistemas nativos:

- 🔔 **Notificação** quando o mod termina de ser otimizado.
- ⏳ **Otimização em segundo plano:** continua com o app minimizado e, no Android, até com o app fechado nos recentes.
- 📥 **Salvamento automático** do mod otimizado na pasta **Downloads**, gravado aos poucos (sem ocupar memória).
- 🐙 **Ícone do GitHub** no fim da tela, que leva a esta página.

### Como cada sistema funciona

| Sistema | 🤖 Android | 🖥️ Desktop |
| --- | --- | --- |
| Segundo plano | O WebView fica guardado fora da tela e um serviço em primeiro plano mantém o app vivo | O Electron é configurado para não frear a página minimizada, coberta ou escondida. Fechar a janela durante a otimização esconde o app na bandeja, e ele fecha sozinho depois de avisar. O PC não suspende enquanto otimiza. |
| Progresso | Barra na notificação | Barra no ícone da barra de tarefas ou do dock |
| Ao tocar na notificação | Abre a pasta Downloads | Abre a pasta Downloads com o arquivo selecionado |
| Escolher uma pasta | Não disponível | Disponível |

## ✨ Recursos

| | Recurso | O que faz |
| --- | --- | --- |
| 🔍 | **Detector de engine e de versão** | Identifica Psych Engine ou V-Slice e, no Psych, estima a versão (0.6.3, 0.7.x ou 1.0.4). |
| 🖼️ | **PNG sem perda** | Recomprime PNG sem mudar nenhum pixel nem a dimensão. |
| 🎵 | **Charts** | Minifica JSON e remove notas empilhadas (duplicadas no mesmo tempo e lane). |
| 🔊 | **Áudio sem converter** | Remove metadados de MP3 (ID3) e blocos extras de WAV. OGG não é alterado. |
| 📜 | **Scripts** | Remove linhas vazias e comentários de Lua, HScript e `.hxc`. |
| 🗂️ | **Arquivos** | Remove lixo, avisa sobre duplicados e pode tirar a pasta-embrulho do ZIP. |
| 🎚️ | **Perfis** | Potato, Balanced, Performance e Custom. |
| 📊 | **Analisador** | Diagnóstico de desempenho com recomendações e relatório `.txt`. |
| ↩️ | **Desfazer** | Desligue qualquer alteração antes de salvar e gere o ZIP de novo. |
| 📦 | **Mods enormes** | Lê e grava o ZIP por partes, com opção de salvar direto no disco. |
| 🌍 | **Idiomas** | Português, English, Español, Русский e Français. |

## 🚀 Como usar

1. Abra o OptiFNF (navegador, Android ou desktop).
2. Toque em **Abrir mod** e escolha um `.zip`. No navegador e no desktop também dá para escolher uma pasta.
3. Confira o tipo detectado (e a versão do Psych), o número de arquivos e o tamanho.
4. Na aba **Analisador**, toque em **Analisar a fundo** para ver problemas e recomendações antes de otimizar.
5. Escolha um perfil ou ajuste as opções nas abas **Imagens**, **Charts**, **Áudio**, **Scripts** e **Arquivos**.
6. Toque em **Otimizar**. No navegador, baixe o resultado ao final. No Android e no desktop, o mod otimizado já é salvo em **Downloads**.
7. Revise a lista de **Alterações**: desligue o que quiser desfazer e toque em **Aplicar seleção**.

## 🔧 O que cada otimização faz

### 🖼️ Imagens
- **Comprimir PNG (sem perda):** o PNG é reconstruído com uma compressão melhor, mantendo exatamente os mesmos pixels e o mesmo tamanho. Metadados de texto (`tEXt`, `tIME`, `pHYs` e semelhantes) são removidos. O novo arquivo só é usado se ficar menor, e PNGs animados (APNG) são mantidos como estão.
- Nenhuma imagem é redimensionada, nenhum atlas (`.xml`) é alterado.

### 🎵 Charts
- **Minificar JSON:** remove espaços e quebras de linha de qualquer `.json` do mod.
- **Remover notas empilhadas:** em charts do Psych (`sectionNotes`) e do V-Slice (`notes` por dificuldade), apaga notas repetidas no mesmo tempo e lane.

### 🔊 Áudio
- **MP3:** remove as tags ID3 do início e do fim do arquivo. O áudio em si não muda.
- **WAV:** mantém só os blocos `fmt`, `fact` e `data`, removendo blocos de metadados.
- **OGG:** não é alterado.
- Nenhum formato é convertido e a qualidade e a sincronia ficam intactas.

### 📜 Scripts
- Remove linhas em branco e comentários de linha inteira (`--` em Lua, `//` em HScript e Haxe). Textos longos entre `[[ ]]` no Lua não são tocados.
- No Psych limpa Lua e HScript, no V-Slice limpa `.hxc` e HScript. Se o tipo for desconhecido, limpa todos.

### 🗂️ Arquivos
- **Remover lixo:** `.DS_Store`, `Thumbs.db`, `desktop.ini`, `__MACOSX/`, `.bak`, `.tmp` e `.old`. Tudo o que é removido aparece na lista de alterações e pode ser restaurado.
- **Avisar duplicados:** compara o conteúdo e só relata. **Nunca apaga**, porque o jogo procura cada arquivo pelo caminho.
- **Tirar pasta-embrulho:** quando o mod veio dentro de pastas extras, sobe a raiz no ZIP final.
- **Compressão do ZIP:** padrão ou sem compressão (mais rápido, ZIP maior).
- **Salvar direto no disco:** no Chrome e no Edge de PC, o ZIP é gravado no arquivo aos poucos. Vem ligado para mods acima de 150 MB.

## 🎚️ Perfis

| Perfil | O que aplica |
| --- | --- |
| 🥔 **Potato Mode** | Todas as otimizações (máxima economia, para aparelhos fracos). |
| ⚖️ **Balanced Mode** | Recomendado: tudo, menos a limpeza de scripts e o aviso de duplicados. |
| 🚀 **Performance Mode** | Todas as otimizações, incluindo scripts e aviso de duplicados. |
| 🎛️ **Custom Mode** | Liga sozinho quando você muda qualquer opção. |

Hoje o Potato e o Performance aplicam as mesmas otimizações, porque as otimizações que os diferenciariam (como reduzir imagens) mudam o visual do mod e foram removidas.

## 📊 Diagnóstico de desempenho

Em **Analisador > Analisar a fundo**, o OptiFNF lê o mod e lista problemas com a recomendação de cada um:

- **Texturas:** estimativa de memória (largura × altura × 4 bytes) e aviso de texturas acima de 2048 e de 4096 px.
- **Atlas:** quadros do `.xml` que não cabem na imagem.
- **Duplicados:** imagens e áudios idênticos.
- **Scripts (Lua, HScript, Haxe):** criação de sprites e tweens em funções chamadas todo frame ou a cada passo, laços nessas funções, excesso de `getProperty`/`setProperty` e sprites criados sem nunca serem removidos. É uma análise por heurística e pode apontar falsos alertas.
- **Shaders:** laços e muitas leituras de textura por pixel.
- **Áudio:** WAV, MP3 e OGG (taxa, canais, bitrate e duração), arquivos grandes, WAV sem compressão, bitrate e sample rate altos.
- **Arquivos corrompidos ou vazios.**

O relatório pode ser baixado em `.txt`, com o resultado, as alterações e o diagnóstico.

> **FPS, frame time e uso de RAM durante o jogo não são medidos.** Isso exige integração com a engine. O OptiFNF só mostra a textura estimada antes e depois, e não promete ganho de FPS.

## 🔍 Versão do Psych

Para mods de Psych Engine, a etiqueta ao lado do nome do arquivo mostra uma estimativa da versão, e o Analisador lista as evidências e a confiança.

| Resultado | Sinais usados |
| --- | --- |
| **Psych 1.0.4** | Charts com `"format": "psych_v1"`. |
| **Psych 0.7.x** (0.7.0 a 0.7.3) | `disableNoteRGB` nos charts, `_editor_isPlayer` nos personagens, scripts `.hx` e scripts com recursos do 0.7+. |
| **Psych 0.6.3** | Imports sem pacote nos scripts, sem sinais do 0.7. |
| **Psych 0.6/0.7** | Chart no formato antigo, sem marcas que separem as duas versões. |

É uma estimativa pelos arquivos do mod: só distingue 0.6.3, 0.7.x e 1.0.4, e não separa 0.7.0, 0.7.1, 0.7.2 e 0.7.3. Se encontrar um mod com versão errada, abra uma issue.

## 🛡️ Integridade

- O mod original **nunca é alterado**. O resultado sai como um arquivo novo, com o sufixo `-OptiFNF`.
- Cada arquivo alterado ou removido aparece em uma lista, e você pode desfazer qualquer um antes de salvar.
- Arquivos corrompidos (falha de CRC32) são detectados e **não são copiados**; o relatório avisa quais foram.
- No navegador, o ZIP gerado é conferido arquivo por arquivo. Nas versões Android e Desktop o ZIP é gravado direto em Downloads e não é reverificado.

## 📦 Mods muito grandes

O OptiFNF lê só o índice do ZIP e busca cada arquivo quando precisa, copia sem descompactar o que não vai ser alterado e grava o resultado por partes. Com **Salvar direto no disco** (Chrome e Edge de PC) ou nas versões Android e Desktop, o resultado não ocupa memória. Nos testes, mods de teste de cerca de 650 MB e 1,6 GB foram processados sem travar.

## 🛠️ Compilando as versões (opcional)

Você não precisa compilar nada para usar o OptiFNF: baixe pronto na aba **Releases**. As instruções abaixo são para quem quer gerar as versões por conta própria.

### 🤖 Android
Projeto Android em Java, sem dependências externas (Android 8 ou mais novo). Abra a pasta do projeto no **CodeAssist** ou no **Android Studio** e gere o APK. A interface é o próprio `OptiFNF.html`, carregado em um WebView.

### 🖥️ Windows, macOS e Linux
Aplicativo [Electron](https://www.electronjs.org/). O workflow `.github/workflows/build.yml` compila os três sistemas no **GitHub Actions**:

- A cada envio de arquivos, os instaladores ficam em **Actions > Artifacts**.
- Ao criar uma **Release** com uma tag como `v1.1.0` (tags terminadas em `_android` são ignoradas), os instaladores são anexados a ela automaticamente.

Para rodar localmente: `npm install` e `npm start` dentro da pasta `desktop/`.

## 🔒 Privacidade

Tudo roda no seu aparelho. O mod **não é enviado** para nenhum servidor. A única coisa carregada da internet são as fontes do Google Fonts (opcionais: sem internet, a interface usa fontes do sistema).

**Tecnologias:** HTML, CSS e JavaScript puro, `DecompressionStream`/`CompressionStream` (ZIP), Web Crypto (SHA-1), File System Access API (salvar direto no disco), Electron (desktop) e WebView (Android).

## ⚠️ Limitações e avisos

- Só abre `.zip` e pastas. `.rar` e `.7z` não são suportados.
- O ZIP gerado pode ter até 4 GB e 65.534 arquivos. Acima disso a ferramenta avisa em vez de gerar um arquivo quebrado.
- É preciso um navegador atual (Chrome 80, Firefox 113 ou Safari 16.4 em diante).
- Firefox, Safari e Chrome de celular não têm gravação direta no disco e guardam o resultado na memória. Mods muito grandes devem ser feitos no PC ou nos apps.
- Os textos novos da interface existem em português e inglês; nos outros idiomas aparecem em inglês.
- A ferramenta não converte mods entre engines. Ela só otimiza o mod que você já tem.
- **Windows:** o instalador não é assinado, então o SmartScreen pode avisar "editor desconhecido". Clique em "Mais informações > Executar assim mesmo".
- **macOS:** o app não é assinado nem notarizado. Na primeira vez, clique com o botão direito e escolha "Abrir".
- **Linux:** o ícone da bandeja pode não aparecer no GNOME sem extensão. No Ubuntu 24.04 ou mais novo, se o AppImage não abrir, use o `.deb`.
- **Android:** alguns celulares com economia de bateria agressiva podem interromper a otimização em segundo plano. Se isso acontecer, desative a otimização de bateria do OptiFNF.
- **Sempre teste o mod otimizado no jogo antes de apagar o original.**

## 🤝 Contribuindo

Contribuições são bem-vindas! Abra uma **issue** para relatar um problema ou sugerir uma ideia, ou envie um **pull request**. Para adicionar um idioma, copie uma das traduções no bloco `LS` do `OptiFNF.html`, mantendo todas as entradas na mesma ordem, e adicione a opção no seletor de idiomas. Textos novos usam o atributo `data-tx="português|english"`.

## 🗺️ Ideias para o futuro

Nada disso está pronto, são apenas ideias em aberto:
- 📦 Suporte a `.rar` e `.7z`.
- 📈 Benchmark real, com integração às engines.
- 🌐 Mais idiomas e as traduções que faltam.
- ✍️ Assinatura dos instaladores de Windows e macOS.

## 📝 Novidades da v1.1.0

- Diagnóstico de desempenho, relatório `.txt` e lista de alterações com desfazer.
- Limpeza de metadados de áudio, sem converter formatos.
- PNG recomprimido sem perda; a redução de tamanho de imagens foi removida porque quebrava cenários, menus e telas de pausa.
- Perfis Potato, Balanced, Performance e Custom.
- Detecção da versão do Psych (0.6.3, 0.7.x e 1.0.4).
- Leitura e gravação do ZIP por partes, para mods muito grandes.
- Android e Desktop: a otimização continua em segundo plano ao sair do app.
- Limpeza de scripts não remove mais linhas de código Haxe que começam com `--`.

## 🙏 Créditos

- Interface inspirada no projeto [V-Converter](https://github.com/VConverterCrew/V-Converter).
- [Electron](https://www.electronjs.org/) e [electron-builder](https://www.electron.build/) para as versões de PC.
- Fontes [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) e [JetBrains Mono](https://www.jetbrains.com/lp/mono/).

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo `LICENSE`.

---

## 🇬🇧 English

**OptiFNF** is an optimizer and analyzer for **Friday Night Funkin'** mods (**Psych Engine** and **V-Slice**). Open a mod as a `.zip` or a folder, see what weighs it down, pick what to optimize, and get a lighter version. Available as a **web page**, an **Android app**, and **Windows, Linux and macOS** desktop apps. Everything runs locally.

It never resizes images and never converts audio formats: PNGs are recompressed losslessly (identical pixels, same dimensions), MP3 and WAV metadata is stripped, and OGG is untouched. It also minifies JSON, removes stacked duplicate notes from charts, cleans Lua, HScript and `.hxc` scripts, and removes junk files.

**Analyzer:** performance diagnostics with recommendations (textures, atlases, duplicates, scripts, shaders, audio, corrupted files), a downloadable `.txt` report, and an estimate of the Psych Engine version (0.6.3, 0.7.x or 1.0.4). In-game FPS, frame time and RAM are **not** measured.

**Safety:** the original mod is never modified, every change can be undone before saving, and corrupted entries are detected and not copied. **Large mods:** the ZIP is read and written in pieces, with an option to save straight to disk.

**Android and desktop extras:** a notification when optimization finishes, optimization in the background, and automatic saving of the optimized mod to the Downloads folder.

**Limitations:** only `.zip` and folders (no `.rar`/`.7z`), output ZIPs up to 4 GB and 65,534 files, new interface text only in Portuguese and English, and desktop installers are unsigned. Always test the optimized mod before deleting the original.
