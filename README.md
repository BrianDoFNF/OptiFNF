<div align="center">
  <img src="OptiFNF-icon.svg" alt="Logo do Projeto" width="180" />
</div>

<div align="center">

# ⚡ OptiFNF

**Otimizador de mods de Friday Night Funkin' para Psych Engine e V-Slice**

Abra o mod, escolha o que otimizar e baixe uma versão mais leve.
Disponível para **Navegador**, **Android**, **Windows**, **Linux** e **macOS**.

[![Build desktop](https://github.com/BrianDoFNF/OptiFNF/actions/workflows/build.yml/badge.svg)](https://github.com/BrianDoFNF/OptiFNF/actions/workflows/build.yml)

`Psych Engine` · `V-Slice` · `HTML + JavaScript` · `Electron` · `Open source`

</div>

---

## 📖 Sobre o projeto

Mods de FNF crescem rápido: imagens pesadas, charts com JSON cheio de espaços, scripts cheios de comentários e arquivos de lixo esquecidos dentro do ZIP. Em celulares e PCs modestos, isso significa download lento, mais memória usada e carregamento demorado.

O **OptiFNF** analisa o mod, aplica as otimizações que você escolhe e gera um novo ZIP menor, sem precisar de programa extra, linha de comando ou conta em nenhum site. A interface foi pensada para funcionar bem no celular e se adapta ao PC.

## 📲 Versões

| Plataforma | Formato | Como obter |
| --- | --- | --- |
| 🌐 **Navegador** | `OptiFNF.html` | Abra o arquivo no navegador. |
| 🤖 **Android** | APK (`com.opti.fnf`) | Aba [**Releases**](https://github.com/BrianDoFNF/OptiFNF/releases/tag/v1.0.0_android), tag `v1.0.0_android`. |
| 🪟 **Windows** | Instalador `.exe` e versão portátil | Aba [**Releases**](https://github.com/BrianDoFNF/OptiFNF/releases). |
| 🍎 **macOS** | `.dmg` (Intel e Apple Silicon) | Aba [**Releases**](https://github.com/BrianDoFNF/OptiFNF/releases). |
| 🐧 **Linux** | `.AppImage` e `.deb` | Aba [**Releases**](https://github.com/BrianDoFNF/OptiFNF/releases). |

**Verificar o download do Android (SHA-256):**

```
601b755289786ca947d119edfff8cc1ae46a7108443c7352f219980251762b5e
```

As versões Android e Desktop usam o mesmo HTML como interface e acrescentam sistemas nativos:

- 🔔 **Notificação** quando o mod termina de ser otimizado.
- ⏳ **Otimização em segundo plano**, com o app minimizado.
- 📥 **Salvamento automático** do mod otimizado na pasta **Downloads**.
- 🐙 **Ícone do GitHub** no fim da tela, que leva a esta página.

### Como cada sistema funciona

| Sistema | 🤖 Android | 🖥️ Desktop |
| --- | --- | --- |
| Segundo plano | Serviço em primeiro plano com notificação de progresso | O app continua com a janela minimizada. Fechar a janela durante a otimização esconde o app na bandeja, e ele fecha sozinho depois de avisar. O PC não suspende enquanto otimiza. |
| Progresso | Barra na notificação | Barra no ícone da barra de tarefas ou do dock |
| Ao tocar na notificação | Abre a pasta Downloads | Abre a pasta Downloads com o arquivo selecionado |
| Escolher uma pasta | Não disponível | Disponível |

## ✨ Recursos

| | Recurso | O que faz |
| --- | --- | --- |
| 🔍 | **Detector de engine** | Identifica se o mod é Psych Engine ou V-Slice pela estrutura de arquivos. |
| 🖼️ | **Imagens** | Recomprime PNG e, se você quiser, reduz imagens grandes (2048, 1024 ou 512 px). |
| 🎵 | **Charts** | Minifica JSON e remove notas empilhadas (duplicadas no mesmo tempo e lane). |
| 📜 | **Scripts** | Remove linhas vazias e comentários de Lua, HScript e `.hxc`. |
| 🗂️ | **Arquivos** | Remove lixo, avisa sobre duplicados e pode tirar a pasta-embrulho do ZIP. |
| 🎚️ | **Perfis** | Leve, Equilibrado e Máximo, para ajustar tudo com um toque. |
| 📊 | **Analisador** | Mostra o peso do mod por tipo de arquivo e os arquivos mais pesados. |
| 🌍 | **Idiomas** | Português, English, Español, Русский e Français. |

## 🚀 Como usar

1. Abra o OptiFNF (navegador, Android ou desktop).
2. Toque em **Abrir mod** e escolha um `.zip`. No navegador e no desktop também dá para escolher uma pasta.
3. Confira o tipo detectado, o número de arquivos e o tamanho.
4. Escolha um perfil ou ajuste as opções nas abas **Imagens**, **Charts**, **Scripts** e **Arquivos**.
5. Toque em **Otimizar**. No navegador, baixe o resultado ao final. No Android e no desktop, o mod otimizado já é salvo em **Downloads**.

Na aba **Analisador** você vê, antes de otimizar, o que mais pesa no mod. Isso ajuda a decidir se vale reduzir imagens ou se o peso está no áudio.

## 🔧 O que cada otimização faz

### 🖼️ Imagens
- **Comprimir PNG:** cada PNG é redesenhado e recodificado. O novo arquivo só é usado se ficar menor que o original.
- **Reduzir imagens grandes:** limita o lado maior da imagem. **Spritesheets com `.xml`/`.txt` de mesmo nome, ícones e atlas são sempre pulados**, porque reduzir o tamanho desalinharia as coordenadas das animações.
- A recodificação não guarda metadados e pode alterar levemente pixels semitransparentes. Se algo ficar estranho, desligue a opção e compare.

### 🎵 Charts
- **Minificar JSON:** remove espaços e quebras de linha de qualquer `.json` do mod.
- **Remover notas empilhadas:** em charts do Psych (`sectionNotes`) e do V-Slice (`notes` por dificuldade), apaga notas repetidas no mesmo tempo e lane.

### 📜 Scripts
- Remove linhas em branco e comentários de linha inteira (`--` e `//`).
- No Psych limpa Lua e HScript, no V-Slice limpa `.hxc` e HScript. Se o tipo for desconhecido, limpa todos.
- Um bloco de texto que comece uma linha com `--` ou `//` também seria removido, então desligue a opção em scripts delicados.

### 🗂️ Arquivos
- **Remover lixo:** `.DS_Store`, `Thumbs.db`, `desktop.ini`, `__MACOSX/`, `.bak`, `.tmp` e `.old`.
- **Avisar duplicados:** compara o conteúdo (SHA-1) e só relata. **Nunca apaga**, porque o jogo procura cada arquivo pelo caminho.
- **Tirar pasta-embrulho:** quando o mod veio dentro de pastas extras, sobe a raiz no ZIP final.
- **Compressão do ZIP:** rápida, normal ou máxima.

## 🎚️ Perfis

| Perfil | Ideia |
| --- | --- |
| 🪶 **Leve** | Só o essencial, sem reduzir imagens nem mexer em scripts. |
| ⚖️ **Equilibrado** | Recomendado: comprime, minifica, limpa scripts e reduz imagens acima de 2048 px. |
| 🚀 **Máximo** | Mais agressivo: imagens até 1024 px, avisa duplicados e usa compressão máxima do ZIP. |

## 🛠️ Compilando as versões (opcional)

Você não precisa compilar nada para usar o OptiFNF: baixe pronto na aba **Releases**. As instruções abaixo são para quem quer gerar as versões por conta própria.

### 🤖 Android
Projeto Android em Java, sem dependências externas (Android 8 ou mais novo). Abra a pasta do projeto no **CodeAssist** ou no **Android Studio** e gere o APK. A interface é o próprio `OptiFNF.html`, carregado em um WebView.

### 🖥️ Windows, macOS e Linux
Aplicativo [Electron](https://www.electronjs.org/). O workflow `.github/workflows/build.yml` compila os três sistemas no **GitHub Actions**:

- A cada envio de arquivos, os instaladores ficam em **Actions > Artifacts**.
- Ao criar uma **Release** com uma tag como `v1.0.0` (tags terminadas em `_android` são ignoradas), os instaladores são anexados a ela automaticamente.

Para rodar localmente: `npm install` e `npm start` dentro da pasta `desktop/`.

## 🔒 Privacidade e funcionamento

Tudo roda no seu aparelho. O mod **não é enviado** para nenhum servidor. No navegador, a página baixa a biblioteca [JSZip](https://stuk.github.io/jszip/) (cdnjs) e as fontes do Google Fonts, então precisa de internet para abrir. O app desktop já traz o JSZip dentro dele.

**Tecnologias:** HTML, CSS e JavaScript puro, Canvas API (imagens), Web Crypto (SHA-1), JSZip (ZIP), Electron (desktop) e WebView (Android).

## ⚠️ Limitações e avisos

- Só abre `.zip` e pastas. `.rar` e `.7z` não são suportados.
- Áudio (`.ogg`, `.mp3`, `.wav`) e vídeo são copiados sem alteração.
- Mods muito grandes podem exigir bastante memória, principalmente no celular.
- A ferramenta não converte mods entre engines. Ela só otimiza o mod que você já tem.
- **Windows:** o instalador não é assinado, então o SmartScreen pode avisar "editor desconhecido". Clique em "Mais informações > Executar assim mesmo".
- **macOS:** o app não é assinado nem notarizado. Na primeira vez, clique com o botão direito e escolha "Abrir".
- **Linux:** o ícone da bandeja pode não aparecer no GNOME sem extensão. No Ubuntu 24.04 ou mais novo, se o AppImage não abrir, use o `.deb`.
- **Android:** alguns celulares com economia de bateria agressiva podem interromper a otimização em segundo plano. Se isso acontecer, desative a otimização de bateria do OptiFNF.
- **Sempre teste o mod otimizado no jogo antes de apagar o original.**

## 🤝 Contribuindo

Contribuições são bem-vindas! Abra uma **issue** para relatar um problema ou sugerir uma ideia, ou envie um **pull request**. Para adicionar um idioma, copie uma das traduções no bloco `LS` do `OptiFNF.html`, mantendo todas as entradas na mesma ordem, e adicione a opção no seletor de idiomas.

## 🗺️ Ideias para o futuro

Nada disso está pronto, são apenas ideias em aberto:
- 📦 Suporte a `.rar` e `.7z`.
- 🔊 Aviso de áudios muito pesados.
- 🌐 Mais idiomas.
- ✍️ Assinatura dos instaladores de Windows e macOS.

## 🙏 Créditos

- Interface inspirada no projeto [V-Converter](https://github.com/VConverterCrew/V-Converter).
- [JSZip](https://stuk.github.io/jszip/) para ler e criar ZIPs.
- [Electron](https://www.electronjs.org/) e [electron-builder](https://www.electron.build/) para as versões de PC.
- Fontes [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) e [JetBrains Mono](https://www.jetbrains.com/lp/mono/).

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo `LICENSE`.

---

## 🇬🇧 English

**OptiFNF** is an optimizer for **Friday Night Funkin'** mods (**Psych Engine** and **V-Slice**). Open a mod as a `.zip` or a folder, pick what to optimize, and get a lighter version. Available as a **web page**, an **Android app**, and **Windows, Linux and macOS** desktop apps. No server, mobile-friendly interface.

**Features:** engine detector, PNG recompression with optional downsizing (spritesheets, icons and atlases are skipped), JSON minification, stacked-note removal for Psych and V-Slice charts, comment and blank-line stripping for Lua, HScript and `.hxc`, junk-file removal, duplicate warnings (report only, never deletes), three presets, a size analyzer, and 5 languages.

**Android and desktop extras:** a notification when optimization finishes, optimization in the background, and automatic saving of the optimized mod to the Downloads folder.

**Limitations:** only `.zip` and folders (no `.rar`/`.7z`), audio and video are copied untouched, and the tool does not convert between engines. Desktop installers are unsigned. Always test the optimized mod before deleting the original.
