<div align="center">
  <img src="OptiFNF-icon.svg" alt="Logo do Projeto" width="180" />
</div>


<div align="center">

# ⚡ OptiFNF

**Otimizador de mods de Friday Night Funkin' para Psych Engine e V-Slice**

Abra o mod, escolha o que otimizar e baixe uma versão mais leve. Direto no navegador, em um único arquivo HTML.

`Psych Engine` · `V-Slice` · `HTML + JavaScript` · `Open source`

</div>

---

## 📖 Sobre o projeto

Mods de FNF crescem rápido: imagens pesadas, charts com JSON cheio de espaços, scripts cheios de comentários e arquivos de lixo esquecidos dentro do ZIP. Em celulares e PCs modestos, isso significa download lento, mais memória usada e carregamento demorado.

O **OptiFNF** analisa o mod, aplica otimizações que você escolhe e gera um novo ZIP menor, sem você precisar de programa extra, linha de comando ou conta em nenhum site. A interface foi pensada para funcionar bem no celular.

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

1. Abra o `https://optifnf.edgeone.dev/` no navegador (celular ou PC).
2. Toque em **Abrir mod** e escolha um `.zip`, ou use **Escolher uma pasta**.
3. Confira o tipo detectado, o número de arquivos e o tamanho.
4. Escolha um perfil ou ajuste as opções nas abas **Imagens**, **Charts**, **Scripts** e **Arquivos**.
5. Toque em **Otimizar** e depois em **Baixar mod otimizado**.

Na aba **Analisador** você vê, antes de otimizar, o que mais pesa no mod. Isso ajuda a decidir se vale reduzir imagens ou se o peso está no áudio.

## 🔧 O que cada otimização faz

### 🖼️ Imagens
- **Comprimir PNG:** cada PNG é redesenhado e recodificado pelo navegador. O novo arquivo só é usado se ficar menor que o original.
- **Reduzir imagens grandes:** limita o lado maior da imagem. **Spritesheets com `.xml`/`.txt` de mesmo nome, ícones e atlas são sempre pulados**, porque reduzir o tamanho desalinharia as coordenadas das animações.
- A recodificação não guarda metadados e pode alterar levemente pixels semitransparentes. Se algo ficar estranho, desligue a opção e compare.

### 🎵 Charts
- **Minificar JSON:** remove espaços e quebras de linha de qualquer `.json` do mod (charts, personagens, semanas, metadados).
- **Remover notas empilhadas:** em charts do Psych (`sectionNotes`) e do V-Slice (`notes` por dificuldade), apaga notas repetidas no mesmo tempo e lane. Notas empilhadas só ocupam espaço e podem contar hits dobrados.

### 📜 Scripts
- Remove linhas em branco e comentários de linha inteira (`--` e `//`).
- No Psych limpa Lua e HScript, no V-Slice limpa `.hxc` e HScript. Se o tipo for desconhecido, limpa todos.
- Comentários no meio da linha ficam intactos. Um bloco de texto que comece uma linha com `--` ou `//` também seria removido, então desligue a opção em scripts delicados.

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

## 🔒 Privacidade e funcionamento

Tudo roda no seu navegador. O mod **não é enviado** para nenhum servidor. A página só baixa a biblioteca [JSZip](https://stuk.github.io/jszip/) (cdnjs) e as fontes do Google Fonts, então precisa de internet para abrir.

**Tecnologias:** HTML, CSS e JavaScript puro, Canvas API (imagens), Web Crypto (SHA-1) e JSZip (ZIP).

## ⚠️ Limitações

- Só abre `.zip` e pastas. `.rar` e `.7z` não são suportados.
- Áudio (`.ogg`, `.mp3`, `.wav`) e vídeo são copiados sem alteração.
- Mods muito grandes podem exigir bastante memória do navegador, principalmente no celular.
- A ferramenta não converte mods entre engines. Ela só otimiza o mod que você já tem.
- **Sempre teste o mod otimizado no jogo antes de apagar o original.**

## 📁 Estrutura

| Arquivo | Descrição |
| --- | --- |
| `OptiFNF.html` | A ferramenta completa, em um único arquivo. |
| `android/res/` | Ícones do app Android (clássico e adaptativo, todas as densidades). |
| `OptiFNF-icon.svg` | Ícone em vetor. |

## 🗺️ Ideias para o futuro

Nada disso está pronto, são apenas ideias em aberto:
- 📱 App Android que empacota a ferramenta.
- 📦 Suporte a `.rar` e `.7z`.
- 🔊 Aviso de áudios muito pesados.
- 🌐 Mais idiomas.

## 🤝 Contribuindo

Contribuições são bem-vindas! Abra uma **issue** para relatar um problema ou sugerir uma ideia, ou envie um **pull request**. Para adicionar um idioma, copie uma das traduções no bloco `LS` do `OptiFNF.html`, mantendo as 59 entradas na mesma ordem, e adicione a opção no seletor de idiomas.

## 🙏 Créditos

- Interface inspirada no projeto [V-Converter](https://github.com/VConverterCrew/V-Converter).
- [JSZip](https://stuk.github.io/jszip/) para ler e criar ZIPs.
- Fontes [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) e [JetBrains Mono](https://www.jetbrains.com/lp/mono/).

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo `LICENSE`.

---

## 🇬🇧 English

**OptiFNF** is a browser-based optimizer for **Friday Night Funkin'** mods (**Psych Engine** and **V-Slice**). Open a mod as a `.zip` or a folder, pick what to optimize, and download a lighter version. No install, no server, one HTML file, and a mobile-friendly interface.

**Features:** engine detector, PNG recompression with optional downsizing (spritesheets, icons and atlases are skipped), JSON minification, stacked-note removal for Psych and V-Slice charts, comment and blank-line stripping for Lua, HScript and `.hxc`, junk-file removal, duplicate warnings (report only, never deletes), three presets, a size analyzer, and 5 languages.

**Limitations:** only `.zip` and folders (no `.rar`/`.7z`), audio and video are copied untouched, and the tool does not convert between engines. Always test the optimized mod before deleting the original.
