**IMPORTANTE** - Este arquivo está sendo atualizado para o código na branch Ultimate!! Muitas partes estão incompletas. Alipas, o momento atual é muito ruim para tentar compilar o Hu3, principalmente por causa do Xerces e de um crash que está ocorrendo no HUD. ((MEXER AQUI == Já está na hora de matar esse aviso terminando as mudanças))

Todos os símbolos de seta (⯈) são clicáveis e mostram ou escondem conteúdo.

# Instruções originais

Para mais detalhes, veja as instruções no repositório upstream:
[https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

Contudo, recomendamos fortemente que você siga as nossas explicações, pois elas são *exageradamente* passo-a-passo.

# Índice

Siga a ordem para compilar o Hu3-Life com sucesso.

1. [Requisitos](#1-requisitos)
1. [Considerações](#2-considerações)
1. [Instalação da IDE](#3-instalação-da-ide)
   1. [Visual Studio Code](#visual-studio-code)
   1. [Visual Studio Community Edition (Windows apenas)](#visual-studio-community-edition-windows-apenas)
1. [Configurando com CMake](#4-configurando-com-cmake)
   1. [Windows](#windows)
   1. [Linux](#linux)
1. [Compilando e depurando](#5-compilando-e-depurando)
   1. [Visual Studio Code](#visual-studio-code-1)
   1. [Visual Studio Community Edition (Windows apenas)](#visual-studio-community-edition-windows-apenas-1)

# 1. Requisitos

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam;
- [Hu3-Life_GitHub](https://github.com/xalalau/H3LEnhanced/wiki/Downloads-~--Testes) extraído e posicionado dentro do HL1;
- [CMake](https://cmake.org/) 3.11.4 ou superior instalado;
- Xerces-c 3.2.0 (Incluído no mod. [Clique aqui](https://github.com/Xalalau/H3LEnhanced/wiki/Requisito:-Xerces) caso precise recompilar);
- [H3LEnhanced](https://github.com/xalalau/H3LEnhanced) clonado ou extraído do zip.

Se você estiver no *Linux*:

1. Certifique-se de que as versões do gcc e do g++ são 5 ou superior, preferencialmente a 7. Caso elas estejam antigas, atualize-as. O comando a seguir vai te dar essas informações:
```sh
gcc --version && g++ --version
```

2. Instale os pacotes gcc-multilib e g++-multilib para compatibilidade com 32 bis:
```sh
sudo apt install gcc-multilib g++-multilib
```

# 2. Considerações

1. Utilizamos as subpastas "...\H3LEnhanced\projects_windows" e ".../H3LEnhanced/projects_linux" para guardar os nossos projetos; o Git está configurado para ignorá-las. Sugerimos que você também utilize essa estrutura;

1. Usar versões diferentes do HL ou da GoldSource (como WON, Xash3D, NGHL, "pre-SteamPipe 2013 update" ou LAN/"Non-Steam") provavelmente resultará em crashs e bugs. Se você deseja compilar nosso código para uma dessas bases, tirando a pirata, terá que esperar ou se virar. Veja mais detalhes [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling);

1. Se você deseja compilar as bibliotecas no Mac, faça isso [se guiando pela nossa configuração do Travis](https://github.com/Xalalau/H3LEnhanced/blob/master/.travis.yml), que gera, com sucesso, arquivos experimentais para esse sistema. Nós não fornecemos tutoriais nesse caso, infelizmente. Leia mais informações [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling);

1. Ao nos referirmos a Windows e Linux, estamos falando do Windows 7 e 10 ou do Ubuntu 18.04 e seus derivados, como o Linux Mint 19.

# 3. Instalação da IDE

Escolha o ambiente de desenvolvimento que você quiser desde que ele suporte projetos gerados pelo CMake e que tenha um compilador decente. Nós recomendamos o Visual Studio Code devido a sua leveza, quantidade de ferramentas e portabilidade, mas é interessante usar o VS Community porque ele é completo e seus menus são mais bonitos e fáceis de navegar. Este só perde mesmo é no quesito peso, demorando para instalar e para abrir.

Se você está no Linux, há a possibilidade de ignorar nossas recomendações e contar com os arquivos makefile e a forte integração do terminal para ter a liberdade de escolher o que quiser. Esses comandos bastam para compilar o H3LEnhanced: "*cd pasta_do_projeto*" e "*make*". Dois bons ambientes nessa situação seriam o [Atom](https://atom.io/) e o [Code::Blocks](http://www.codeblocks.org/). Se quiser algo além do terminal para gerir o Git, o [Git Cola](https://git-cola.github.io/) é uma ótima opção. E o debug pode ser feito pelo gdb.

## Visual Studio Code

((MEXER AQUI))

## Visual Studio Community Edition (Windows apenas)

<details>
<summary>Clique aqui para ver a interface. ((MEXER AQUI))</summary>
<a href="http://i.imgur.com/hdtJw7y.jpg"><img src="http://i.imgur.com/hdtJw7y.jpg"/></a>
</details>
.

Baixe e instale o [Visual Studio Community Edition](https://www.visualstudio.com/downloads/) versão 2015 ou 2017, levando em com conta que:

<details>
<summary>Se você escolher a 2015, vá no modo avançado e marque a opção "Visual C++";</summary>
<a href="http://i.imgur.com/0ClYwb0.jpg"><img src="http://i.imgur.com/0ClYwb0.jpg"/></a>
</details>

<details>
<summary>Se for com a 2017, ative "Desenvolvimento para desktop com C++" e tenha certeza de que a opção "Ferramentas do Visual C++ para CMake" está selecionada.</summary>
<a href="http://i.imgur.com/FtLcIlu.jpg"><img src="http://i.imgur.com/FtLcIlu.jpg"/></a>
</details>

# 4. Configurando com CMake

Nesse momento do mod o CMake só está 100% automatizado via sistema de build integrado, e isso é devido a bugs do repositório upstream. Enquanto aguardamos consertos ou não decidimos investigar os problemas, para gerar os projetos só nos resta o modo meio manual a seguir.

## Windows

<details>
<summary>1. Digite o diretório do mod, indique a pasta do projeto e aperte "Configure";</summary>
<a href="http://i.imgur.com/XUxmneJ.jpg"><img src="http://i.imgur.com/XUxmneJ.jpg"/></a>
</details>

<details>
<summary>2. ((MEXER AQUI)). Vai aparecer uma janela de erro;</summary>
<a href=""><img src=""/></a>
<a href="http://i.imgur.com/hDU332s.jpg"><img src="http://i.imgur.com/hDU332s.jpg"/></a>
</details>

<details>
<summary>3. Coloque a pasta common do seu Steam no campo "STEAM_COMMON" e aperte "Configure". Vai aparecer outra janela de erro;</summary>
<a href="http://i.imgur.com/JaR4VC6.jpg"><img src="http://i.imgur.com/JaR4VC6.jpg"/></a>
<a href="http://i.imgur.com/b7yWft5.jpg"><img src="http://i.imgur.com/b7yWft5.jpg"/></a>
</details>

<details>
<summary>4. Coloque a pasta "[...]\xercesc\install\cmake" em "XercesC_DIR", marque "USE_OPFOR" e aperte "Configure". Se quiser habilitar mais funcionalidades além das utilizadas no Hu3-Life, também selecione "USE_ANGELSCRIPT" (suporte a addons), "USE_AS_SQL" (banco de dados. Alerta: causa crashs aleatórios ao abrir o mod) e "USE_VGUI2" (HUD pode ser animado);</summary>
<a href="http://i.imgur.com/eQL1XAO.jpg"><img src="http://i.imgur.com/eQL1XAO.jpg"/></a>
</details>

<details>
<summary>5. No estado atual do mod, o CMake não encontra o caminho dos arquivos (a não ser no nosso sistema de compilação automático). É um problema upstream... Conserte manualmente, de forma semelhante ao que foi feito na screenshot;</summary>
.

<b>Ruim:</b>

<a href="http://i.imgur.com/4h3e2j3.jpg"><img src="http://i.imgur.com/4h3e2j3.jpg"/></a>

<b>Bom:</b>

<a href="http://i.imgur.com/rPnylJs.jpg"><img src="http://i.imgur.com/rPnylJs.jpg"/></a>

<b>OBS:</b> se você ativou o "USE_VGUI2", no campo "vgui_DIR" coloque o arquivo "[...]\H3LEnhanced\projects_windows\source_sdk\vgui2\controls\Debug\vgui2_controls.lib". Note que ele não estará presente nessa pasta, só aparecendo após o projeto dele ser compilado em passos posteriores desse guia. Também será necessário baixar o <a href="https://github.com/SamVanheer/HLEnhanced-Game">HLEnhanced-Game</a> e arrastar a pasta "ui" para o nosso mod.

</details>

<details>
<summary>6. Aperte "Generate":</summary>
<a href="http://i.imgur.com/T1OG1zS.jpg"><img src="http://i.imgur.com/T1OG1zS.jpg"/></a>
</details>

## Linux

Abra a interface do CMake com o comando "cmake-qt-gui" ou com o executável de mesmo nome na pasta "bin" do .zip que você baixou na parte de requisitos.

Faça os mesmos procedimentos do Windows, mas troque:
1. no passo 2:
   1. "specify the generator for this project:" ------- "Unix Makefiles";
   1. "CMAKE_BUIL_TYPE" ------- "Release".
1. no passo 4:
   1. "XercesC_DIR" ------- "/Alguma/Pasta/xercesc/install/lib/cmake/XercesC";
1. No passo 5:
   1. "SDL2_DIR" ------- "/Alguma/Pasta/H3LEnhanced/external/SDL2/lib/libSDL2-2.0.so.0;"
   1. "tier0_DIR" ------- "/Alguma/Pasta/H3LEnhanced/lib/public/libtier0.so;"
   1. "vgui_DIR" ------- "/Alguma/Pasta/H3LEnhanced/lib/public/vgui.so;"
   1. "vtslib_DIR" ------- "/Alguma/Pasta/H3LEnhanced/lib/public/libvstdlib.so."

e, marcando "Advanced", escreva:

1. "CMAKE_C_FLAGS" ------- "-m32 -fno-strict-overflow -w";
1. "CMAKE_C_FLAGS" ------- "-m32 -fno-strict-overflow -w".

<details>
<summary><b>Sua janela deve ficar parecida com essa no final.</b></summary>
<a href="https://i.imgur.com/skBpuX7.png"><img src="https://i.imgur.com/skBpuX7.png"/></a>
</details>
.

**Nota 1**: se ficar aparecendo um erro no campo "VGUI1", coloque o valor "/Alguma/Pasta/H3LEnhanced/lib/public/vgui.so" e mande configurar de novo;

**Nota 2**: quando você quiser compilar para debug, escreva "Debug" no campo "CMAKE_BUIL_TYPE" e gere novos arquivos de projeto;

**Nota 3**: ignore os campos "XercesC_INCLUDE_DIR", "XercesC_LIBRARY_DEBUG" e "XercesC_LIBRARY_RELEASE".

# 5. Compilando e depurando

## Visual Studio Code

((MEXER AQUI))

### Compilando

### Depurando

## Visual Studio Community Edition (Windows apenas)

### Compilando

<details>
<summary>1. Acesse a pasta do projeto e abra o arquivo de extensão ".sln";</summary>
<a href="http://i.imgur.com/pCbFKbz.jpg"><img src="http://i.imgur.com/pCbFKbz.jpg"/></a>
</details>

<details>
<summary>2. Se você ativou o "USE_VGUI2", compile-o antes de tudo;</summary>
<a href="http://i.imgur.com/XWF0gTE.jpg"><img src="http://i.imgur.com/XWF0gTE.jpg"/></a>
</details>

<details>
<summary>3. Coloque o projeto em modo "Release";</summary>
<a href="http://i.imgur.com/kPa5nWS.jpg"><img src="http://i.imgur.com/kPa5nWS.jpg"/></a>
</details>

<details>
<summary>4. Mande compilar. ((MEXER AQUI))</summary>
<a href=""><img src=""/></a>
</details>

### Depurando

Para depurar os erros no código através da interface do Visual Studio 2017, siga esses passos:

<details>
<summary>1. Compile o código em modo "debug"; ((MEXER AQUI == Interface de VS 2017))</summary>
<a href="http://i.imgur.com/Gndk46a.png"><img src="http://i.imgur.com/Gndk46a.png"/></a>
</details>

<details>
<summary>2. Clique com o botão direito do mouse em "client" no explorador da solução e selecione "Properties". Na aba "Debugging", acerte "commands", "commands arguments" e "working directory" de forma parecida com a imagem seguinte. "hlenhanced" é o nome da pasta onde estava o mod, atualmente utilize "Hu3-Life_GitHub"; ((MEXER AQUI == Tirar também o final dessa frase))</summary>
<a href="http://i.imgur.com/naei2VR.png"><img src="http://i.imgur.com/naei2VR.png"/></a>

<a href="http://i.imgur.com/oFaRh6o.png"><img src="http://i.imgur.com/oFaRh6o.png"/></a>
</details>

<details>
<summary>3. Repita o passo anterior para "hl", no explorador da solução; ((MEXER AQUI))</summary>
<a href=""><img src=""/></a>
</details>

<details>
<summary>4. Crie pontos de parada no código; ((MEXER AQUI))</summary>
<a href=""><img src=""/></a>
</details>

<details>
<summary>5. Execute o jogo no modo de depuração utilizando o botão "Local Windows Debugger" no topo da IDE. ((MEXER AQUI))</summary>
<a href="http://i.imgur.com/ABclaTp.png"><img src="http://i.imgur.com/ABclaTp.png"/></a>
</details>

<details>
<summary>6. Avalie os estados do jogo na memória utilizando a IDE. ((MEXER AQUI))</summary>
<a href=""><img src=""/></a>
</details>