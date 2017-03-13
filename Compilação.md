client.* e hl.*
----------------
Nós seguimos e recomendamos as instruções do repositório original: [https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

No Windows 7 usamos o [Visual Studio 2015 Community Edition](https://www.visualstudio.com/downloads/) para compilar os arquivos client.dll e hl.dll. O projeto foi gerado por [CMake](https://cmake.org/), vejam nossas marcações: 

![CMake windows](http://i.imgur.com/3HvmxIV.png)

No Linux Mint 18.1 usamos o gcc e o g++ (com os pacotes gcc-multilib e g++-multilib) para compilar os arquivos client.so e hl.so. O projeto também foi gerado por [CMake](https://cmake.org/), vejam nossas marcações: 

![CMake Linux](http://i.imgur.com/k6Hynn3.png)

Observações:
- as bibliotecas sempre devem ser compiladas em 32 bits;
- As pastas ".../projects_linux" e "...\projects_windows" caso vocês queiram usar o Git. Elas são ignoradas por padrão;
- Os pontos e sublinhados vermelhos nas imagens são os itens importantes a se avaliar;
- Os riscos pretos na imagem do Linux são para esconder o nome de um dos devs.

Divirtam-se.
