Esse arquivo está sendo atualizado... Faltam instruções do Xerces, rever a parte de Debug e dar merge da branch ultimate na master para que o texto reflita a realidade (no momento na branch Ultimate existe um bug no HUD que causa um crash). Esse é um mau momento para tentar compilar o Hu3.

# Compilando no Windows com Visual Studio Community Edition 2015 ou 2017

Aprenda a compilar e depurar as bibliotecas para fazer suas próprias modificações.

## Instruções originais

Nós seguimos e recomendamos as instruções do repositório original: [https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

Mas siga as nossas aqui.

## Requerimentos e disposições

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam;
- [Hu3-Life_GitHub](https://github.com/xalalau/H3LEnhanced/wiki/Downloads-~--Testes) extraído e posicionado dentro do HL1;
- [CMake](https://cmake.org/) 3.11.4 ou superior instalado;
- [Xerces-c](http://archive.apache.org/dist/xerces/c/3/sources/xerces-c-3.2.0.zip) versão 3.2.0;
- [Nosso repositório](https://github.com/xalalau/H3LEnhanced) em uma pasta clonado ou extraído do zip.

1) Acerca do último item logo acima, criamos uma pasta "H3LEnhanced" para armazenar o código fonte e as subpasta "...\H3LEnhanced\projects_windows" para guardar os projetos. Esta última é importante porque o Git está configurado para ignorá-la por padrão. Sugerimos que você se utilize dessa mesma estrutura.

2) Usar versões diferentes do HL ou da GoldSource (como WON, Xash3D, NGHL, "pre-SteamPipe 2013 update" ou LAN/pirata/"Non-Steam") provavelmente resultará em crashs e bugs.

## Compilando

1) Baixe e instale [Visual Studio Community Edition](https://www.visualstudio.com/downloads/). Se for o 2015, vá no modo avançado e marque a opção "Visual C++", mas se for o 2017, ative "Desenvolvimento para desktop com C++" e tenha certeza que a opção "Ferramentas do Visual C++ para CMake" está selecionada;


<details>
<summary>TESTE</summary>
<details>

<summary>2015</summary>
<a href="http://i.imgur.com/0ClYwb0.jpg"><img src="http://i.imgur.com/0ClYwb0.jpg"/></a>
</details>

</details>

<details>
<summary>2017</summary>
<a href="http://i.imgur.com/FtLcIlu.jpg"><img src="http://i.imgur.com/FtLcIlu.jpg"/></a>
</details>
.

2) Vamos usar o CMake.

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
.

3) Acesse a pasta do projeto e abra o arquivo de extensão ".sln";

<details>
<summary>Pasta</summary>
<a href="http://i.imgur.com/pCbFKbz.jpg"><img src="http://i.imgur.com/pCbFKbz.jpg"/></a>
</details>
.

4) Agora a programação e o domínio da IDE são com você.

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

## Depurando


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













Nota: não siga esse tutorial agora. Ele precisa ser revisado.

# Compilando e depurando o client.so e o hl.so

Aprenda a compilar e depurar as bibliotecas para fazer suas próprias modificações.

## Aviso 27/11/2017

A compilação no Linux está quebrada por hora (meu sistema é o Linux Mint 18, baseado no Ubuntu 16.04).

Além disso também há a necessidade de refazer esse tutorial para o uso da IDE VS Code, que providencia bem mais produtividade e conforto.

Assim que estiver tudo OK eu reescrevo o texto com essas melhorias.

Atenciosamente,
Xalalau

## Instruções originais

Nós seguimos e recomendamos as instruções do repositório original: [https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

Mas siga as nossas aqui.

## Requerimentos e disposições

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam;
- [Hu3-Life_GitHub](https://github.com/xalalau/H3LEnhanced/wiki/Downloads-~--Testes) extraído e posicionado dentro do HL1;
- [CMake](https://cmake.org/) 3.16 ou superior instalado;
- [Nosso repositório](https://github.com/xalalau/H3LEnhanced) em uma pasta clonado ou extraído do zip.

1) Acerca do último item logo acima, criamos uma pasta "H3LEnhanced" para armazenar o código fonte e a subpasta ".../H3LEnhanced/projects_linux" para guardar os projetos. Esta última é importante porque o Git está configurado para ignorá-la por padrão. Sugerimos que você se utilize dessa mesma estrutura.

2) Se você deseja compilar os arquivos no Mac ou utilizar uma engine diferente da GoldSource, terá que esperar. No momento essas ações ainda não são completamente possíveis (15/03/17). Leia mais informações [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling).

## Compilando

Nesses passos nós começamos utilizando o Linux Mint 18.1 x86_64 e depois fomos para o Lubuntu 17.04 x86_64, que são derivados do Ubuntu. Iremos usar terminal, CMake e CodeBlocks.

1) Primeiramente, você poderá baixar o projeto de forma rápida com esse comando:
```sh
$ git clone https://github.com/xalalau/H3LEnhanced.git
````

2) Agora certifique-se que as versões do gcc e do g++  são 5 ou superior:
```sh
$ gcc --version
$ g++ --version
````
Caso eles estejam antigos, você terá que atualizá-los.

3) Instale os pacotes gcc-multilib e g++-multilib para compatibilidade com 32 bis:
```sh
$ sudo apt install gcc-multilib g++-multilib
````

4) Instale o [CodeBlocks](http://www.codeblocks.org/downloads/26):
```sh
$ sudo add-apt-repository ppa:damien-moore/codeblocks-stable
$ sudo apt-get update
$ sudo apt-get install codeblocks codeblocks-contrib
````

5) Assim como no Windows, esse projeto também é gerado por CMake. Apesar de poder estar desatualizada, você pode instalar a sua versão com interface pelo terminal. Rode esses comandos:
```sh
$ sudo apt install cmake-qt-gui
$ cmake-qt-gui --version
````
O output do segundo comando não pode ser inferior a 3.1.6, como especificado no início desta página. Caso isso ocorra, baixe e use a versão atualizada [daqui](https://cmake.org/) (Basta extrair o zip em qualquer pasta. A interface fica em "bin", é o arquivo com "gui" no nome).

6) Agora, com o CMake aberto, vamos fazer cada passo seguinte apertando "Configure" ao terminá-los:
- Digite as pastas do mod e do projeto;
- Marque "*CodeBlocks - Unix Makefiles*" em "*specify the generator for this project:*";
- Nesse ponto várias opções aparecerão vermelhas para você, não se assuste. Insira em "*STEAM_COMMON*" a pasta "*common*" do Steam contendo o HL1;
- Selecione "*USE_OPFOR*", "*USE_ANGELSCRIPT*" e "*USE_AS_SQL"* (Obs: para evitar crashs no jogo não ative o USE_AS_SQL);
- Em "*SDL2*" aponte o arquivo "*libSDL2-2.0.so.0*" do H3LEnhanced;
- Marque "*Advanced*" e escreva "*Release*" em "*CMAKE_BUIL_TYPE*" e "*-m32*" em "*CMAKE_CXX_FLAGS*" e "*CMAKE_C_FLAGS*".

Sua janela deve estar parecida com essa: 

[![CMake Linux](http://i.imgur.com/vzvVhfL.png)](http://i.imgur.com/vzvVhfL.png)

Aperte "Generate".

7) Por fim, abra o CodeBlocks para editar os arquivos e depois de um Build no projeto.

[![IDE](http://i.imgur.com/CLF9gGA.png)](http://i.imgur.com/CLF9gGA.png)

As bibliotecas irão direto para a pasta do Hu3-Life_GitHub.

## Depurando

- Para que a sua compilação gere arquivos em modo depuração de erros, siga os mesmos passos da seção acima mas escrevendo "*Debug*" em "*CMAKE_BUIL_TYPE*";
- Agora preferimos rodar o jogo dessa forma: abra o Steam e, assumindo que você usa os diretórios padrões, utilize os seguintes comandos em um terminal do sistema:

```sh
$ cd ~/.steam/steam/steamapps/common/Half-Life
$ ~/.steam/bin32/steam-runtime/run.sh gdb --args ~/.steam/steam/steamapps/common/Half-Life/hl_linux -game hlenhanced -dev -console
(gdb) run
(gdb) quit
````

- Se ocorrerem crashs o adb vai informar qual foi o arquivo e a função onde os erros estão presentes. Para manipulações mais elaboradas deste a fim de corrigir erros menos trágicos que travamentos, procure por tutoriais na internet.
