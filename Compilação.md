client.* e hl.*
----------------
Nós seguimos e recomendamos as instruções do repositório original: [https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

No Windows 7 usamos o [Visual Studio 2015 Community Edition](https://www.visualstudio.com/downloads/) para compilar os arquivos client.dll e hl.dll. O projeto foi gerado por [CMake](https://cmake.org/), vejam nossas marcações: 

![CMake windows](http://i.imgur.com/AXYmi8m.png)

Obs: após apertar o primeiro "Configure" marque "Visual Studio 14 2015" em "specify the generator for this project:" caso você esteja seguindo nossas recomendações.

No Linux Mint 18.1 usamos o gcc e o g++ (com os pacotes gcc-multilib e g++-multilib) para compilar os arquivos client.so e hl.so. O projeto também foi gerado por [CMake](https://cmake.org/) (baixe o zip e execute a interface ("gui") que está na pasta bin), vejam nossas marcações: 

![CMake Linux](http://i.imgur.com/uk7H2An.png)

Obs: após apertar o primeiro "Configure" marque "Unix Makefiles" em "specify the generator for this project:".

Notem que:
- os pontos e sublinhados vermelhos nas imagens são os itens importantes a se avaliar;
- os riscos pretos na imagem do Linux são para esconder o nome de um dos devs;
- vocês devem apertar "Configure" até estar tudo no lugar. "Generate" irá criar o projeto.
- o projeto será compilado pelo arquivo "Makefile" no Linux e pelo projeto ".sln" no Windows~;
- as bibliotecas sempre devem ser compiladas em 32 bits;
- as pastas ".../projects_linux" e "...\projects_windows" serão ignoradas pelo Git nesse projeto.

Para mais informações, realmente recomendamos que vocês leiam a wiki original linkada no topo desta página.

Divirtam-se.

