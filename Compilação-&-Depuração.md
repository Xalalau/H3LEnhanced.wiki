# Guia de manipulação do client.* e do hl.*

Aprenda a compilar e depurar as bibliotecas para fazer suas próprias modificações.

## Aviso 27/11/2017

A compilação no Linux está quebrada por hora. E apesar de correto, também há a necessidade de refazer o tutorial deste para um que providencia mais produtividade e conforto.

## Instruções originais

Nós seguimos e recomendamos as instruções do repositório original: [https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

## Requerimentos e disposições

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam;
- [CMake](https://cmake.org/) 3.16 ou superior instalado;
- [Nosso repositório](https://github.com/xalalau/H3LEnhanced) em uma pasta clonado ou extraído do zip.

1) Acerca do último item logo acima, criamos uma pasta "H3LEnhanced" para armazenar o código fonte e as subpastas ".../H3LEnhanced/projects_linux" e "...\H3LEnhanced\projects_windows" para guardar os projetos. Estas últimas são importantes porque o Git está configurado para ignorá-las por padrão. Sugerimos que você se utilize dessa mesma estrutura.

2) Se você deseja compilar os arquivos no Mac ou utilizar uma engine diferente da GoldSource, terá que esperar. No momento essas ações ainda não são completamente possíveis (15/03/17). Leia mais informações [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling).

3) Notem que como atualmente estamos compilando para Linux e Windows, os ".*" no título deste artigo são, na verdade, as extensões ".so" e ".dll".

## Compilando no Windows

1) Baixe e instale [Visual Studio 2015 Community Edition](https://www.visualstudio.com/downloads/) (ou superior) no modo avançado marcando a opção de C++;

[![VC++](http://i.imgur.com/0ClYwb0.jpg)](http://i.imgur.com/0ClYwb0.jpg)

2) Abra o CMake. Vamos deixá-lo parecido com isso (no final do processo):

[![CMake windows](http://i.imgur.com/UJjFrwF.png)](http://i.imgur.com/UJjFrwF.png)

- Digite o diretório do mod e indique a pasta do projeto. Aperte "Configure". Vai aparecer uma mensagem. Caso você esteja usando o VS 2015, Selecione "Visual Studio 14 2015" em "specify the generator for this project:", se não, marque a opção adequada para você e aperte Finish;

[![Compilers](http://i.imgur.com/zZeIUmV.png)](http://i.imgur.com/zZeIUmV.png)

- Nesse ponto vários campos aparecerão vermelhos, mas não se assuste. Insira em "*STEAM_COMMON*" a sua pasta "common" do Steam onde está localizada a instalação do HL1 e aperte "Configure" novamente;
- Marque "*USE_OPFOR*", "*USE_ANGELSCRIPT*" e "*USE_AS_SQL"* e aperte "Configure" (Obs: para evitar crashs no jogo não ative o USE_AS_SQL); 
- Aperte "Generate".

3) Acesse a pasta do projeto e abra o arquivo de extensão ".sln";

[![Pasta](http://i.imgur.com/pCbFKbz.png)](http://i.imgur.com/pCbFKbz.png)

4) Agora a programação e o domínio da IDE são com você.

[![Projeto aberto](http://i.imgur.com/hdtJw7y.png)](http://i.imgur.com/hdtJw7y.png)

- Lembre-se de utilizar o modo "Release" para compilar e distribuir as bibliotecas.

[![Release](http://i.imgur.com/kPa5nWS.png)](http://i.imgur.com/kPa5nWS.png)


## Depurando no Windows


Para depurar os erros no código através da interface do Visual Studio 2015, siga esses passos:

1) Compile o código em modo "debug":

[![Debug](http://i.imgur.com/Gndk46a.png)](http://i.imgur.com/Gndk46a.png)

2) Configure o projeto corretamente:

- Clique com o botão direito do mouse em "client" no explorador da solução e selecione "Properties";

[![Opções](http://i.imgur.com/naei2VR.png)](http://i.imgur.com/naei2VR.png)

- Na aba "Debugging", acerte "commands", "commands arguments" e "working directory" de forma parecida com a imagem seguinte. "hlenhanced" é o nome da pasta onde estava o mod, atualmente utilize "Hu3-Life";

[![Janela de propriedades](http://i.imgur.com/oFaRh6o.png)](http://i.imgur.com/oFaRh6o.png)

- Repita o procedimento para o "hl" no explorador da solução.

3) Execute o jogo no modo de depuração utilizando o botão "Local Windows Debugger" no topo da IDE

[![Debugger](http://i.imgur.com/ABclaTp.png)](http://i.imgur.com/ABclaTp.png)

- Para manipulações mais elaboradas da depuração a fim de corrigir erros menos trágicos que crashs, procure por tutoriais na internet.

## Compilando no Linux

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

3) Instale os pacotes gcc-multilib e g++-multilib para compatibilidade com 32 bis pacotes gcc-multilib e g++-multilib para compatibilidade com 32 bitsts:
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

As bibliotecas irão direto para a pasta do Hu3-Life.

## Depurando no Linux

- Para que a sua compilação gere arquivos em modo depuração de erros, siga os mesmos passos da seção acima mas escrevendo "*Debug*" em "*CMAKE_BUIL_TYPE*";
- Agora preferimos rodar o jogo dessa forma: abra o Steam e, assumindo que você usa os diretórios padrões, utilize os seguintes comandos em um terminal do sistema:

```sh
$ cd ~/.steam/steam/steamapps/common/Half-Life
$ ~/.steam/bin32/steam-runtime/run.sh gdb --args ~/.steam/steam/steamapps/common/Half-Life/hl_linux -game hlenhanced -dev -console
(gdb) run
(gdb) quit
````

- Se ocorrerem crashs o adb vai informar qual foi o arquivo e a função onde os erros estão presentes. Para manipulações mais elaboradas deste a fim de corrigir erros menos trágicos que travamentos, procure por tutoriais na internet.
