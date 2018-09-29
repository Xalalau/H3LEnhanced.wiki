**IMPORTANTE** - Este documento está sendo atualizado. ▇((MEXER AQUI))

Todos os símbolos de seta (▶) são clicáveis e mostram ou escondem conteúdo.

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

3. Não tente compilar o Hu3-Life em uma partição NTFS! Faça o procedimento em uma EXT4 ou semelhante.

# 2. Considerações

1. Utilizamos as subpastas "...\H3LEnhanced\projects_windows" e ".../H3LEnhanced/projects_linux" para guardar os nossos projetos; o Git está configurado para ignorá-las. Sugerimos que você também utilize essa estrutura;

1. Usar versões diferentes do HL ou da GoldSource (como WON, Xash3D, NGHL, "pre-SteamPipe 2013 update" ou LAN/"Non-Steam") provavelmente resultará em crashs e bugs. Se você deseja compilar nosso código para uma dessas bases, tirando a pirata, terá que esperar ou se virar. Veja mais detalhes [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling);

1. Se você deseja compilar as bibliotecas no Mac, faça isso [se guiando pela nossa configuração do Travis](https://github.com/Xalalau/H3LEnhanced/blob/master/.travis.yml), que gera, com sucesso, arquivos experimentais para esse sistema. Nós não fornecemos tutoriais nesse caso, infelizmente. Leia mais informações [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling);

1. Ao nos referirmos a Windows e Linux, estamos falando do Windows 7 e 10 ou do Ubuntu 18.04 e seus derivados, como o Linux Mint 19.

# 3. Instalação da IDE

Escolha o ambiente de desenvolvimento que você quiser desde que ele suporte projetos gerados pelo CMake e que tenha um compilador decente. Nós recomendamos o Visual Studio Code devido a sua leveza, quantidade de ferramentas e portabilidade, mas é interessante usar o VS Community porque ele é completo e seus menus são mais bonitos e fáceis de navegar. Este só perde mesmo é no quesito peso, demorando para instalar e para abrir.

Se você está no Linux, há a possibilidade de ignorar nossas recomendações e contar com os arquivos makefile e a forte integração do terminal para ter a liberdade de escolher o que quiser. O [Atom](https://atom.io/) e o [Code::Blocks](http://www.codeblocks.org/) são boas opções.

## Visual Studio Code

▇((MEXER AQUI))

## Visual Studio Community Edition (Windows apenas)

<details>
<summary>Clique aqui para ver a interface.</summary>
<a href="https://i.imgur.com/08dx64P.png"><img src="https://i.imgur.com/08dx64P.png"/></a>
</details>
<br/>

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

[![GeralW](https://i.imgur.com/FTRhGmf.png)](https://i.imgur.com/FTRhGmf.png)

<details>
<summary>1. Digite o diretório do mod, indique a pasta do projeto e aperte "Configure";</summary>
<a href="http://i.imgur.com/XUxmneJ.jpg"><img src="http://i.imgur.com/XUxmneJ.jpg"/></a>
</details>

<details>
<summary>2. Vamos escolher "Visual Studio 15 2017" ou "Visual Studio 14 2015" para gerador do projeto e marcar "Use default native compilers". Vai aparecer uma janela de erro;</summary>
<a href="https://i.imgur.com/Jc8njOU.png"><img src="https://i.imgur.com/Jc8njOU.png"/></a>
<a href="http://i.imgur.com/hDU332s.jpg"><img src="http://i.imgur.com/hDU332s.jpg"/></a>
</details>

<details>
<summary>3. Coloque a pasta common do seu Steam no campo "STEAM_COMMON" e aperte "Configure". Vai aparecer outra janela de erro;</summary>
<a href="http://i.imgur.com/JaR4VC6.jpg"><img src="http://i.imgur.com/JaR4VC6.jpg"/></a>
<a href="http://i.imgur.com/b7yWft5.jpg"><img src="http://i.imgur.com/b7yWft5.jpg"/></a>
</details>

<details>
<summary>4. Faça as seguintes alterações e aperte "Configure":<br/>
&nbsp;&nbsp;&nbsp;&nbsp;1. "XercesC_DIR" ------- "C:\xercesc\install\cmake";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;2. [x] "USE_OPFOR" -------> Libera as entidades do Opposing Force, como armas;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;3. [&nbsp;&nbsp;] "USE_ANGELSCRIPT" -------> Habilita suporte a addons;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;4. [&nbsp;&nbsp;] "USE_AS_SQL" -------> Adiciona um banco de dados. Alerta: causa crashs;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;5. [&nbsp;&nbsp;] "USE_VGUI2" -------> Permite animar o HUD.
</summary>
<a href="http://i.imgur.com/eQL1XAO.jpg"><img src="http://i.imgur.com/eQL1XAO.jpg"/></a>
</details>

<details>
<summary>5. No estado atual do Hu3-Life, o CMake não encontra o caminho dos arquivos (a não ser no nosso sistema de compilação automático). É um problema upstream... Conserte manualmente:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;1. "SDL2_DIR" ------- "C:/H3LEnhanced/external/SDL2/lib/SDL2.lib";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;2. "tier0_DIR" ------- "C:/H3LEnhanced/lib/public/tier0.lib";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;3. "vgui_DIR": ------- "C:/H3LEnhanced/[...]" :<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1 Com "USE_VGUI2" desativado: "[...]utils/vgui/lib/win32_vc6/vgui.lib";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1 Com "USE_VGUI2" ativado: "[...]utils/vgui2/lib/vgui2_controls.lib".<br/>
&nbsp;&nbsp;&nbsp;&nbsp;4. "vtslib_DIR" ------- "C:/H3LEnhanced/lib/public/vstdlib.lib".<br/>
</summary>
<br/>
<b>Ruim:</b>

<a href="http://i.imgur.com/4h3e2j3.jpg"><img src="http://i.imgur.com/4h3e2j3.jpg"/></a>

<b>Bom:</b>

<a href="http://i.imgur.com/rPnylJs.jpg"><img src="http://i.imgur.com/rPnylJs.jpg"/></a>
</details>
<br/>
Aperte "Generate".

## Linux

[![Geral](https://i.imgur.com/skBpuX7.png)](https://i.imgur.com/skBpuX7.png)

Abra a interface do CMake com o comando "cmake-qt-gui" ou com o executável de mesmo nome na pasta "bin" do .zip que você baixou na parte de requisitos.

▇((MEXER AQUI)) Adicionar as imagens!

<details>
<summary>1. Digite o diretório do mod, indique a pasta do projeto e aperte "Configure";</summary>
<a href=""><img src=""/></a>
</details>

<details>
<summary>2. Vamos escolher "Unix Makefiles" para gerador do projeto, marcar "Use default native compilers" e escrever "Release" no campo "CMAKE_BUIL_TYPE" (ou escreva "Debug para o modo de depuração);</summary>
<a href=""><img src=""/></a>
<a href=""><img src=""/></a>
</details>

<details>
<summary>3. Coloque a pasta common do seu Steam no campo "STEAM_COMMON" e aperte "Configure". Vai aparecer outra janela de erro;</summary>
<a href=""><img src=""/></a>
<a href=""><img src=""/></a>
</details>
   
<details>
<summary>4. Faça as seguintes alterações e aperte "Configure":<br/>
&nbsp;&nbsp;&nbsp;&nbsp;1. "XercesC_DIR" ------- "/Alguma/Pasta/xercesc/install/lib/cmake/XercesC";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;2. [x] "USE_OPFOR" -------> Libera as entidades do Opposing Force, como armas;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;3. [&nbsp;&nbsp;] "USE_ANGELSCRIPT" -------> Habilita suporte a addons;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;4. [&nbsp;&nbsp;] "USE_AS_SQL" -------> Adiciona um banco de dados. Alerta: causa crashs;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;5. [&nbsp;&nbsp;] "USE_VGUI2" -------> Permite animar o HUD;<br/>
</summary>
<a href=""><img src=""/></a>
</details>

<details>
<summary>5. No estado atual do Hu3-Life, o CMake não encontra o caminho dos arquivos (a não ser no nosso sistema de compilação automático). É um problema upstream... Conserte manualmente:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;1. "SDL2_DIR" ------- "/Alguma/Pasta/H3LEnhanced/external/SDL2/lib/libSDL2-2.0.so.0";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;2. "tier0_DIR" ------- "/Alguma/Pasta/H3LEnhanced/lib/public/libtier0.so";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;3. "vgui_DIR": ------- "/Alguma/Pasta/H3LEnhanced/[...]" :<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1 Com "USE_VGUI2" desativado: "[...]/lib/public/vgui.so";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1 Com "USE_VGUI2" ativado: "[...]/utils/vgui2 ▇((MEXER AQUI))".<br/>
&nbsp;&nbsp;&nbsp;&nbsp;4. "vtslib_DIR" ------- "/Alguma/Pasta/H3LEnhanced/lib/public/libvstdlib.so".<br/>
&nbsp;&nbsp;&nbsp;&nbsp;5. **Nota**: se ficar aparecendo um erro em um campo "VGUI1", coloque o valor "/Alguma/Pasta/H3LEnhanced/lib/public/vgui.so" nele e mande configurar;
</summary>
<br/>
<b>Ruim:</b>

<a href=""><img src=""/></a>

<b>Bom:</b>

<a href=""><img src=""/></a>

</details>

<details>
<summary>6. marque "Advanced" e escreva:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;1. "CMAKE_C_FLAGS" ------- "-m32 -fno-strict-overflow -w";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;2. "CMAKE_C_FLAGS" ------- "-m32 -fno-strict-overflow -w".<br/>
&nbsp;&nbsp;&nbsp;&nbsp;3. **Nota**: ignore os campos "XercesC_INCLUDE_DIR", "XercesC_LIBRARY_DEBUG" e "XercesC_LIBRARY_RELEASE".
</summary>
<a href=""><img src=""/></a>
<a href=""><img src=""/></a>
</details>
<br/>
Aperte "Generate".

# 5. Compilando e depurando

<b>OBS:</b> Se você ativou o "USE_VGUI2" na configuração do CMake, será necessário baixar o <a href="https://github.com/SamVanheer/HLEnhanced-Game">HLEnhanced-Game</a> e arrastar a pasta "ui" para o nosso mod. Além disso, o código dessa biblioteca vai aparecer na navegador da solução e também será compilado. Se você quiser fazer mudanças nela ou atualizar os arquivos distribuídos pelo Hu3-Life, após reconstruí-la pegue-a em "C:\H3LEnhanced\projects_windows\source_sdk\vgui2\controls\Release".

## Dicas sobre o HL1

No explorador da solução não são todos os itens que nos interessam. A seguir está uma lista de locais importantes e algumas coisas que vocês podem encontrar dentro deles.

- Cliente: client/game/client
   - HUD;
   - Câmera;
   - Input
   - ...
- Compartilhado: client/game/shared ou hl/game/shared (são a mesma pasta)
   - Armas;
   - Importantes definições de jogador;
   - ...
- Servidor: hl/game/server
   - Regras de jogo;
   - Save/Load;
   - Quase todas as entidades usadas em mapas (como NPCs);
   - Decalques;
   - Controles de física;
   - Sprites;
   - Definições de danos/amizade/cheiro/física;
   - ...




## Visual Studio Code

▇((MEXER AQUI))

### Compilando

### Depurando

## Visual Studio Community Edition (Windows apenas)

Usamos a versão 2017 mas para a 2015 é basicamente a mesma coisa.

### Compilando

<details>
<summary>1. Acesse a pasta do projeto e abra o arquivo H3LEnhanced.sln;</summary>
<a href="https://i.imgur.com/7HS1Pv4.png"><img src="https://i.imgur.com/7HS1Pv4.png"/></a>
</details>

<details>
<summary>2. Use a aba "Team Explorer" para gerir o Git, ela fica no explorador da solução;</summary>
<a href="https://i.imgur.com/4J309vy.png"><img src="https://i.imgur.com/4J309vy.png"/></a>
</details>

<details>
<summary>3. Mande compilar em modo "Release" para gerar arquivos de usuário final ou "Debug" para arquivos depuráveis. Cada opção vai compilar o projeto desde o início.</summary>
<a href="https://i.imgur.com/b6v9Pl9.png"><img src="https://i.imgur.com/b6v9Pl9.png"/></a>
<a href="https://i.imgur.com/kqkWP72.png"><img src="https://i.imgur.com/kqkWP72.png"/></a>
</details>

### Depurando

<details>
<summary>1. Marque o modo "debug";</summary>
<a href="http://i.imgur.com/Gndk46a.png"><img src="http://i.imgur.com/Gndk46a.png"/></a>
</details>

<details>
<summary>2. Clique com o botão direito do mouse em "client" no explorador da solução e selecione "Properties". Na aba "Debugging", acerte "commands", "commands arguments" e "working directory" de forma parecida com a imagem seguinte;</summary>
<a href="http://i.imgur.com/naei2VR.png"><img src="http://i.imgur.com/naei2VR.png"/></a>

<a href="http://i.imgur.com/oFaRh6o.png"><img src="http://i.imgur.com/oFaRh6o.png"/></a>
</details>
&nbsp;&nbsp;&nbsp;&nbsp;3. Repita o passo anterior para o "hl", no explorador da solução;
<details>
<summary>4. Crie pontos de interrupção para pausar a execução e checar a memória. Visualmente eles são pontos vermelhos que marcamos logo ao lado das linhas. Clique aqui e veja a imagem;</summary>
<a href="https://i.imgur.com/fesId6a.png"><img src="https://i.imgur.com/fesId6a.png"/></a>
</details>

<details>
<summary>5. Execute o jogo no modo de depuração utilizando o botão "Local Windows Debugger";</summary>
<a href="http://i.imgur.com/ABclaTp.png"><img src="http://i.imgur.com/ABclaTp.png"/></a>
</details>

<details>
<summary>6. Avalie os estados do jogo na memória utilizando a IDE;</summary>
<a href="https://i.imgur.com/XaTP9Ht.png"><img src="https://i.imgur.com/XaTP9Ht.png"/></a>
</details>

<details>
<summary>7. Se o jogo crashar durante o modo de depuração você vai receber uma pilha de chamadas e poderá checar uma a uma para entender e resolver o problema.</summary>
<a href="https://i.imgur.com/ppOrYxD.png"><img src="https://i.imgur.com/ppOrYxD.png"/></a>
</details>