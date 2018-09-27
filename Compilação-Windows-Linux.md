Nota: CÓPIA/RASCUNHO! Será escrito para uso do Visual Studio Code.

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
