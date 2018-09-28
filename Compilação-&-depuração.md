**IMPORTANTE** - Este arquivo está sendo atualizado para o código na branch Ultimate!! Faltam as instruções de compilação do Xerces, rever a parte de debug, detalhar e escrever várias partes e, no código em si, consertar um bug no HUD, o qual causa crash. Esse é um momento muito ruim para tentar compilar o Hu3, principalmente por causa do Xerces.

Após cumprir os requisitos, escolha a sua forma preferida para lidar com o projeto. Todos os símbolos de seta (⯈) são clicáveis e mostram ou escondem conteúdo.

# Instruções originais

Para mais detalhes, veja as instruções no repositório upstream:
[https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

Contudo, recomendamos fortemente que você siga as nossas explicações, pois elas são muito mais passo-a-passo.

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
<summary>Digite o diretório do mod, indique a pasta do projeto e aperte "Configure";</summary>
<a href="http://i.imgur.com/XUxmneJ.jpg"><img src="http://i.imgur.com/XUxmneJ.jpg"/></a>
</details>

<details>
<summary>Vai aparecer uma janela de erro;</summary>
<a href="http://i.imgur.com/hDU332s.jpg"><img src="http://i.imgur.com/hDU332s.jpg"/></a>
</details>

<details>
<summary>Coloque a pasta common do seu Steam no campo "STEAM_COMMON" e aperte "Configure";</summary>
<a href="http://i.imgur.com/JaR4VC6.jpg"><img src="http://i.imgur.com/JaR4VC6.jpg"/></a>
</details>

<details>
<summary>Vai aparecer outra janela de erro;</summary>
<a href="http://i.imgur.com/b7yWft5.jpg"><img src="http://i.imgur.com/b7yWft5.jpg"/></a>
</details>

<details>
<summary>Coloque a pasta "[...]\xercesc\install\cmake" em "XercesC_DIR", marque "USE_OPFOR" e aperte "Configure". Se quiser habilitar mais funcionalidades além das utilizadas no Hu3-Life, também selecione "USE_ANGELSCRIPT" (=suporte a addons), "USE_AS_SQL" (=banco de dados // causa crashs aleatórios no início) e "USE_VGUI2" (=HUD pode ser animado);</summary>
<a href="http://i.imgur.com/eQL1XAO.jpg"><img src="http://i.imgur.com/eQL1XAO.jpg"/></a>
</details>

<details>
<summary>No estado atual do mod, o CMake não encontra o caminho dos arquivos. Conserte manualmente, de forma semelhante ao que foi feito;</summary>

Ruim:

<a href="http://i.imgur.com/4h3e2j3.jpg"><img src="http://i.imgur.com/4h3e2j3.jpg"/></a>

Bom:

<a href="http://i.imgur.com/rPnylJs.jpg"><img src="http://i.imgur.com/rPnylJs.jpg"/></a>

<b>OBS:</b> se você ativou o "USE_VGUI2", no campo "vgui_DIR" coloque o arquivo "[...]\H3LEnhanced\projects_windows\source_sdk\vgui2\controls\Debug\vgui2_controls.lib". Note que ele não estará presente nessa pasta, só aparecendo após o projeto dele ser compilado. Também será necessário baixar o <a href="https://github.com/SamVanheer/HLEnhanced-Game">HLEnhanced-Game</a> e arrastar a pasta "ui" para o nosso mod.

</details>

<details>
<summary>Aperte "Generate".</summary>
<a href="http://i.imgur.com/T1OG1zS.jpg"><img src="http://i.imgur.com/T1OG1zS.jpg"/></a>
</details>

## Linux

Abra a interface do cmake com o comando cmake-qt-gui ou com o executável de mesmo nome na pasta bin do arquivo que você baixou na parte de requisitos.

Faça o seguinte:
- Digite as pastas do mod e do projeto;
- Marque "*CodeBlocks - Unix Makefiles*" em "*specify the generator for this project:*";
- Nesse ponto várias opções aparecerão vermelhas para você, não se assuste. Insira em "*STEAM_COMMON*" a pasta "*common*" do Steam contendo o HL1;
- Selecione "*USE_OPFOR*", "*USE_ANGELSCRIPT*" e "*USE_AS_SQL"* (Obs: para evitar crashs no jogo não ative o USE_AS_SQL);
- Em "*SDL2*" aponte o arquivo "*libSDL2-2.0.so.0*" do H3LEnhanced;
- Marque "*Advanced*" e escreva "*Release*" em "*CMAKE_BUIL_TYPE*" e "*-m32*" em "*CMAKE_CXX_FLAGS*" e "*CMAKE_C_FLAGS*".

<details>
<summary>Sua janela deve estar parecida com essa, aperte "Generate".</summary>
<a href="http://i.imgur.com/vzvVhfL.png"><img src="http://i.imgur.com/vzvVhfL.png"/></a>
</details>






# 5. Compilando e depurando

## [Windows ou Linux] Visual Studio Code

Por escrever.

## [Linux] CodeBlocks

### Compilando

1) Abra o CodeBlocks para editar os arquivos e depois de um Build no projeto.

[![IDE](http://i.imgur.com/CLF9gGA.png)](http://i.imgur.com/CLF9gGA.png)

As bibliotecas irão direto para a pasta do Hu3-Life_GitHub.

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

1) Acesse a pasta do projeto e abra o arquivo de extensão ".sln";

<details>
<summary>Pasta</summary>
<a href="http://i.imgur.com/pCbFKbz.jpg"><img src="http://i.imgur.com/pCbFKbz.jpg"/></a>
</details>
.

2) Agora a programação e o domínio da IDE são com você.

<details>
<summary>Interface</summary>
<a href="http://i.imgur.com/hdtJw7y.jpg"><img src="http://i.imgur.com/hdtJw7y.jpg"/></a>
</details>

<details>
<summary>Se você ativou o "USE_VGUI2", compile-o antes de tudo</summary>
<a href="http://i.imgur.com/XWF0gTE.jpg"><img src="http://i.imgur.com/XWF0gTE.jpg"/></a>
</details>

<details>
<summary>Lembre-se de utilizar o modo "Release" para compilar e distribuir as bibliotecas.</summary>
<a href="http://i.imgur.com/kPa5nWS.jpg"><img src="http://i.imgur.com/kPa5nWS.jpg"/></a>
</details>

### Depurando

Para depurar os erros no código através da interface do Visual Studio 2015, siga esses passos:

1) Compile o código em modo "debug":

[![Debug](http://i.imgur.com/Gndk46a.png)](http://i.imgur.com/Gndk46a.png)

2) Configure o projeto corretamente:

- Clique com o botão direito do mouse em "client" no explorador da solução e selecione "Properties";

[![Opções](http://i.imgur.com/naei2VR.png)](http://i.imgur.com/naei2VR.png)

- Na aba "Debugging", acerte "commands", "commands arguments" e "working directory" de forma parecida com a imagem seguinte. "hlenhanced" é o nome da pasta onde estava o mod, atualmente utilize "Hu3-Life_GitHub";

[![Janela de propriedades](http://i.imgur.com/oFaRh6o.png)](http://i.imgur.com/oFaRh6o.png)

- Repita o procedimento para o "hl" no explorador da solução.

3) Execute o jogo no modo de depuração utilizando o botão "Local Windows Debugger" no topo da IDE

[![Debugger](http://i.imgur.com/ABclaTp.png)](http://i.imgur.com/ABclaTp.png)

- Para manipulações mais elaboradas da depuração a fim de corrigir erros menos trágicos que crashs, procure por tutoriais na internet.