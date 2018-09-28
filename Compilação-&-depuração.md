**IMPORTANTE** - Este arquivo está sendo atualizado para o código na branch Ultimate!! Faltam as instruções de compilação do Xerces, rever a parte de debug, detalhar e escrever várias partes e, no código em si, consertar um bug no HUD, o qual causa crash. Esse é um momento muito ruim para tentar compilar o Hu3, principalmente por causa do Xerces.

Após cumprir os requisitos, escolha a sua forma preferida para lidar com o projeto. Todos os símbolos de seta (⯈) são clicáveis e mostram ou escondem conteúdo.

# Instruções originais

Para mais detalhes, veja as instruções no repositório upstream:
[https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

Contudo, recomendamos fortemente que você siga as nossas explicações, pois elas são muito mais passo-a-passo.

# Índice

1. [Requisitos](#1-requisitos)
1. [Considerações](#2-considerações)
1. [IDE](#3-ide)
   1. [[Windows ou Linux] Visual Studio Code](#windows-ou-linux-visual-studio-code)
   1. [[Linux] Code::Blocks](#linux-codeblocks)
   1. [[Windows] Visual Studio Community Edition](#windows-visual-studio-community-edition)
1. [CMake](#4-cmake)
   1. [Windows](#windows)
   1. [Linux](#linux)
1. [Compilando e depurando](#5-compilando-e-depurando)
   1. [[Windows ou Linux] Visual Studio Code](#windows-ou-linux-visual-studio-code-1)
   1. [[Linux] CodeBlocks](#linux-codeblocks-1)
   1. [[Windows] Visual Studio Community Edition](#windows-visual-studio-community-edition-1)

# 1. Requisitos

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam;
- [Hu3-Life_GitHub](https://github.com/xalalau/H3LEnhanced/wiki/Downloads-~--Testes) extraído e posicionado dentro do HL1;
- [CMake](https://cmake.org/) 3.11.4 ou superior instalado;
- Xerces-c 3.2.0 (Incluído no mod. [Clique aqui](https://github.com/Xalalau/H3LEnhanced/wiki/Requisito:-Xerces) caso precise recompilar);
- [H3LEnhanced](https://github.com/xalalau/H3LEnhanced) em uma pasta clonado ou extraído do zip.

# 2. Considerações

1. Acerca do último item logo acima, criamos uma pasta "H3LEnhanced" para armazenar o código fonte e as subpastas "...\H3LEnhanced\projects_windows" e ".../H3LEnhanced/projects_linux" para guardar os projetos. Estas duas são importantes porque o Git está configurado para ignorá-las. Sugerimos que você utilize essa estrutura.

2. Usar versões diferentes do HL ou da GoldSource (como WON, Xash3D, NGHL, "pre-SteamPipe 2013 update" ou LAN/pirata/"Non-Steam") provavelmente resultará em crashs e bugs.

3. Se você deseja compilar os arquivos no Mac ou utilizar uma engine diferente da GoldSource, terá que esperar. No momento essas ações ainda não são completamente possíveis (27/09/18). Leia mais informações [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling);

4. Ao nos referirmos a Windows e Linux, estamos falando do Windows 7 e 10 ou do Ubuntu 16.04 e 18.04 e seus derivados, como o Linux Mint 19.

# 3. IDE

Escolha a que você se sentir mais confortável em usar, mas recomendamos o **Visual Studio Code** devido sua leveza, quantidade de ferramentas e portabilidade.

## [Windows ou Linux] Visual Studio Code

Por escrever.

## [Linux] Code::Blocks

[![IDE](http://i.imgur.com/CLF9gGA.png)](http://i.imgur.com/CLF9gGA.png)

1. Primeiro certifique-se de que as versões do gcc e do g++ são 5 ou superior, preferencialmente a 7. Caso elas estejam antigas, você terá que dar um jeito de atualizá-las:
```sh
$ gcc --version
$ g++ --version
```

2. Instale os pacotes gcc-multilib e g++-multilib para compatibilidade com 32 bis:
```sh
$ sudo apt install gcc-multilib g++-multilib
```

3. Instale o [CodeBlocks](http://www.codeblocks.org/downloads/26):
```sh
$ sudo add-apt-repository ppa:damien-moore/codeblocks-stable
$ sudo apt-get update
$ sudo apt-get install codeblocks codeblocks-contrib
```

## [Windows] Visual Studio Community Edition

[![VS](http://i.imgur.com/hdtJw7y.jpg)](http://i.imgur.com/hdtJw7y.jpg)

Baixe e instale [Visual Studio Community Edition](https://www.visualstudio.com/downloads/) versões 2015 ou 2017.

Se você escolher a 2015, vá no modo avançado e marque a opção "Visual C++", mas se for com a 2017, ative "Desenvolvimento para desktop com C++" e tenha certeza que a opção "Ferramentas do Visual C++ para CMake" está selecionada:

<details>
<summary>2015</summary>
<a href="http://i.imgur.com/0ClYwb0.jpg"><img src="http://i.imgur.com/0ClYwb0.jpg"/></a>
</details>

<details>
<summary>2017</summary>
<a href="http://i.imgur.com/FtLcIlu.jpg"><img src="http://i.imgur.com/FtLcIlu.jpg"/></a>
</details>

# 4. CMake

Vamos configurar o projeto.

## Windows

<details>
<summary>1. Digite o diretório do mod, indique a pasta do projeto e aperte "Configure";</summary>
<a href="http://i.imgur.com/XUxmneJ.jpg"><img src="http://i.imgur.com/XUxmneJ.jpg"/></a>
</details>


<details>
<summary>2. ;</summary>
<a href=""><img src=""/></a>
</details>

<details>
<summary>3. Vai aparecer uma janela de erro;</summary>
<a href="http://i.imgur.com/hDU332s.jpg"><img src="http://i.imgur.com/hDU332s.jpg"/></a>
</details>

<details>
<summary>4. Coloque a pasta common do seu Steam no campo "STEAM_COMMON" e aperte "Configure";</summary>
<a href="http://i.imgur.com/JaR4VC6.jpg"><img src="http://i.imgur.com/JaR4VC6.jpg"/></a>
</details>

<details>
<summary>5. Vai aparecer outra janela de erro;</summary>
<a href="http://i.imgur.com/b7yWft5.jpg"><img src="http://i.imgur.com/b7yWft5.jpg"/></a>
</details>

<details>
<summary>6. Coloque a pasta "[...]\xercesc\install\cmake" em "XercesC_DIR", marque "USE_OPFOR" e aperte "Configure". Se quiser habilitar mais funcionalidades além das utilizadas no Hu3-Life, também selecione "USE_ANGELSCRIPT" (=suporte a addons), "USE_AS_SQL" (=banco de dados // causa crashs aleatórios no início) e "USE_VGUI2" (=HUD pode ser animado);</summary>
<a href="http://i.imgur.com/eQL1XAO.jpg"><img src="http://i.imgur.com/eQL1XAO.jpg"/></a>
</details>

<details>
<summary>7. No estado atual do mod, o CMake não encontra o caminho dos arquivos. Conserte manualmente, de forma semelhante ao que foi feito;</summary>

Ruim:

<a href="http://i.imgur.com/4h3e2j3.jpg"><img src="http://i.imgur.com/4h3e2j3.jpg"/></a>

Bom:

<a href="http://i.imgur.com/rPnylJs.jpg"><img src="http://i.imgur.com/rPnylJs.jpg"/></a>

<b>OBS:</b> se você ativou o "USE_VGUI2", no campo "vgui_DIR" coloque o arquivo "[...]\H3LEnhanced\projects_windows\source_sdk\vgui2\controls\Debug\vgui2_controls.lib". Note que ele não estará presente nessa pasta, só aparecendo após o projeto dele ser compilado. Também será necessário baixar o <a href="https://github.com/SamVanheer/HLEnhanced-Game">HLEnhanced-Game</a> e arrastar a pasta "ui" para o nosso mod.

</details>

8. Aperte "Generate":

[![VS](http://i.imgur.com/T1OG1zS.jpg)](http://i.imgur.com/T1OG1zS.jpg)

## Linux

Abra a interface do cmake com o comando "cmake-qt-gui" ou com o executável de mesmo nome na pasta "bin" do arquivo que você baixou na parte de requisitos.

Faça os mesmos procedimentos do Windows, apenas:
1. acertando as pastas para o formato do Linux;
2. trocando o "specify the generator for this project:" do passo 2 por "CodeBlocks - Unix Makefiles";
3. trocando os ".lib" do passo 7 por ".so.0" nas mesmas localidades; e
4. Marcando "Advanced" e escrevendo "Release" em "CMAKE_BUIL_TYPE" além de "-m32" em "CMAKE_CXX_FLAGS" e "CMAKE_C_FLAGS".

Sua janela deve estar parecida com essa no final:

[![VS](http://i.imgur.com/vzvVhfL.png)](http://i.imgur.com/vzvVhfL.png)


# 5. Compilando e depurando

## [Windows ou Linux] Visual Studio Code

Por escrever.

## [Linux] CodeBlocks

### Compilando

<details>
<summary>Abra o CodeBlocks para editar os arquivos e depois de um Build no projeto.</summary>
<a href=""><img src=""/></a>
</details>

As bibliotecas irão direto para as pastas do Hu3-Life_GitHub.

### Depurando

- Para que a sua compilação gere arquivos em modo depuração de erros, siga os mesmos passos da seção acima mas escrevendo "*Debug*" em "*CMAKE_BUIL_TYPE*";
- Agora preferimos rodar o jogo dessa forma: abra o Steam e, assumindo que você usa os diretórios padrões, utilize os seguintes comandos em um terminal do sistema:

```sh
$ cd ~/.steam/steam/steamapps/common/Half-Life
$ ~/.steam/bin32/steam-runtime/run.sh gdb --args ~/.steam/steam/steamapps/common/Half-Life/hl_linux -game hlenhanced -dev -console
(gdb) run
(gdb) quit
````

- Se ocorrerem crashs o adb vai informar qual foi o arquivo e a função onde os erros estão presentes. Para manipulações mais elaboradas deste a fim de corrigir erros menos trágicos que travamentos, procure por tutoriais na internet.

## [Windows] Visual Studio Community Edition

### Compilando

<details>
<summary>Acesse a pasta do projeto e abra o arquivo de extensão ".sln";</summary>
<a href="http://i.imgur.com/pCbFKbz.jpg"><img src="http://i.imgur.com/pCbFKbz.jpg"/></a>
</details>

<details>
<summary>Se você ativou o "USE_VGUI2", compile-o antes de tudo;</summary>
<a href="http://i.imgur.com/XWF0gTE.jpg"><img src="http://i.imgur.com/XWF0gTE.jpg"/></a>
</details>

<details>
<summary>Lembre-se de utilizar o modo "Release" para compilar e distribuir as bibliotecas.</summary>
<a href="http://i.imgur.com/kPa5nWS.jpg"><img src="http://i.imgur.com/kPa5nWS.jpg"/></a>
</details>

### Depurando

Para depurar os erros no código através da interface do Visual Studio 2015 e de forma semelhante no 2017, siga esses passos:

<details>
<summary><b>1.</b> Compile o código em modo "debug";</summary>
<a href="http://i.imgur.com/Gndk46a.png"><img src="http://i.imgur.com/Gndk46a.png"/></a>
</details>
<b>2.</b> Configure o projeto corretamente:
<details>
<summary><b>2.1</b> Clique com o botão direito do mouse em "client" no explorador da solução e selecione "Properties";</summary>
<a href="http://i.imgur.com/naei2VR.png"><img src="http://i.imgur.com/naei2VR.png"/></a>
</details>
<details>
<summary><b>2.2</b> Na aba "Debugging", acerte "commands", "commands arguments" e "working directory" de forma parecida com a imagem seguinte. "hlenhanced" é o nome da pasta onde estava o mod, atualmente utilize "Hu3-Life_GitHub";</summary>
<a href="http://i.imgur.com/oFaRh6o.png"><img src="http://i.imgur.com/oFaRh6o.png"/></a>
</details>
<b>2.3</b> Repita o procedimento para o "hl" no explorador da solução.
<details>
<summary><b>3.</b> Execute o jogo no modo de depuração utilizando o botão "Local Windows Debugger" no topo da IDE.</summary>
<a href="http://i.imgur.com/ABclaTp.png"><img src="http://i.imgur.com/ABclaTp.png"/></a>
</details>

.

Para manipulações mais elaboradas da depuração a fim de corrigir erros menos trágicos que crashs, procure por tutoriais na internet.