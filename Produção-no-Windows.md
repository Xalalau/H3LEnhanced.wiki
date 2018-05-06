# Compilando e depurando o client.dll e o hl.dll

Aprenda a compilar e depurar as bibliotecas para fazer suas próprias modificações.

## Instruções originais

Nós seguimos e recomendamos as instruções do repositório original: [https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

Mas siga as nossas aqui.

## Requerimentos e disposições

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam;
- [Hu3-Life_GitHub](https://github.com/xalalau/H3LEnhanced/wiki/Downloads-~--Testes) extraído e posicionado dentro do HL1;
- [CMake](https://cmake.org/) 3.16 ou superior instalado;
- [Nosso repositório](https://github.com/xalalau/H3LEnhanced) em uma pasta clonado ou extraído do zip.

1) Acerca do último item logo acima, criamos uma pasta "H3LEnhanced" para armazenar o código fonte e as subpasta "...\H3LEnhanced\projects_windows" para guardar os projetos. Esta última é importante porque o Git está configurado para ignorá-la por padrão. Sugerimos que você se utilize dessa mesma estrutura.

2) Se você deseja compilar os arquivos no Mac ou utilizar uma engine diferente da GoldSource, terá que esperar. No momento essas ações ainda não são completamente possíveis (15/03/17). Leia mais informações [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling).

## Compilando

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
;