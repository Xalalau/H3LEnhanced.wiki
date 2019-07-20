Todos os símbolos de seta (▶) são clicáveis e mostram ou escondem conteúdo.

# Instruções originais

Para mais detalhes, veja as instruções no repositório upstream:
[https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

Contudo, recomendamos fortemente que você siga as nossas explicações, pois elas são *exageradamente* passo-a-passo (e em Português).

# Requisitos

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam;
- [Hu3-Life_GitHub](https://github.com/xalalau/H3LEnhanced/wiki/Downloads-~--Testes) extraído e posicionado dentro do HL1;
- [CMake](https://cmake.org/) 3.11.4 ou superior instalado;
- [Xerces-c](https://github.com/Xalalau/H3LEnhanced/wiki/Requisito:-Xerces) 3.2.0;
- [H3LEnhanced](https://github.com/xalalau/H3LEnhanced) baixado, extraído e renomeado para Hu3-Life.

# Considerações

1. Utilizamos subpastas "...\H3LEnhanced\projects_*" para guardar os nossos projetos; o Git está configurado para ignorá-las. Sugerimos que você também utilize essa estrutura;

1. Usar versões diferentes do HL ou da GoldSource (como WON, Xash3D, NGHL, "pre-SteamPipe 2013 update" ou LAN/"Non-Steam") provavelmente resultará em crashs e bugs. Se você deseja compilar nosso código para uma dessas bases, tirando a pirata, terá que esperar ou se virar. Veja mais detalhes [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling);

1. Recomendamos o Visual Studio Community <b>2015</b> no Windows! Ele funciona bem. Mas também testamos o 2017 com sucesso (até dar pau no meu PC - Xalalau) e aparentemente é possível criar o projeto para o 2019 usando uma versão mais recente do CMake.

----

# Windows

## 1. Vamos usar o Visual Studio Community Edition

<details>
<summary><i># Clique aqui para ver a interface.<i></summary>
<a href="http://i.imgur.com/08dx64P.jpg"><img src="http://i.imgur.com/08dx64P.jpg"/></a>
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

## 2. Configurando o projeto com CMake

<details>
<summary><i># Clique aqui para ver o resultado final.<i></summary>
<a href="https://i.imgur.com/k6XXjLc.png"><img src="https://i.imgur.com/k6XXjLc.png"/></a>
</details>
<br/>
<details>
<summary>1. Digite o diretório do mod, indique a pasta do projeto e aperte "Configure";</summary>
<a href="http://i.imgur.com/ckCXUKV.jpg"><img src="http://i.imgur.com/ckCXUKV.jpg"/></a>
</details>

<details>
<summary>2. Vamos escolher "Visual Studio 15 2017" ou "Visual Studio 14 2015" para gerador do projeto e marcar "Use default native compilers". Vai aparecer uma janela de erro;</summary>
<a href="https://i.imgur.com/2tXGmdZ.png"><img src="https://i.imgur.com/2tXGmdZ.png"/></a>
<a href="http://i.imgur.com/y7uOfVh.jpg"><img src="http://i.imgur.com/y7uOfVh.jpg"/></a>
</details>

<details>
<summary>3. Coloque a pasta common do seu Steam no campo "STEAM_COMMON" e aperte "Configure". Vai aparecer outra janela de erro;</summary>
<a href="http://i.imgur.com/jyhu0nC.jpg"><img src="http://i.imgur.com/jyhu0nC.jpg"/></a>
<a href="http://i.imgur.com/QqcJOiP.jpg"><img src="http://i.imgur.com/QqcJOiP.jpg"/></a>
</details>

<details>
<summary>4. Faça as seguintes alterações e aperte "Configure" 2 vezes:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"XercesC_DIR" ------- "C:\xercesc\install\cmake";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[x] "USE_OPFOR" -------> Libera as entidades do Opposing Force, como armas;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;&nbsp;] "USE_ANGELSCRIPT" -------> Habilita suporte a addons;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;&nbsp;] "USE_AS_SQL" -------> Adiciona um banco de dados. Alerta: causa crashs;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;&nbsp;] "USE_VGUI2" -------> Permite animar o HUD.
</summary>
<a href="https://i.imgur.com/taRdvJm.png"><img src="https://i.imgur.com/taRdvJm.png"/></a>
</details>
<br/>
Aperte "Generate".

## 3. Compilando

<details>
<summary>1. Para abrir o projeto, acesse a pasta dele e clique no arquivo H3LEnhanced.sln;</summary>
<a href="https://i.imgur.com/7HS1Pv4.png"><img src="https://i.imgur.com/7HS1Pv4.png"/></a>
</details>

<details>
<summary>2. Mande compilar em modo "Release" para gerar arquivos de usuário final ou "Debug" para arquivos depuráveis. Você também pode clicar em um item no explorador da solução e mandar compilar só ele.</summary>
<a href="https://i.imgur.com/b6v9Pl9.png"><img src="https://i.imgur.com/b6v9Pl9.png"/></a>
<a href="https://i.imgur.com/kqkWP72.png"><img src="https://i.imgur.com/kqkWP72.png"/></a>
</details>

<details>
<summary><b>Nota:</b> Use a aba "Team Explorer" para gerir o Git, ela fica do lado do explorador da solução;</summary>
<a href="https://i.imgur.com/4J309vy.png"><img src="https://i.imgur.com/4J309vy.png"/></a>
</details>

## 4. Depurando

<details>
<summary>1. Marque o modo "debug";</summary>
<a href="http://i.imgur.com/Gndk46a.png"><img src="http://i.imgur.com/Gndk46a.png"/></a>
</details>

<details>
<summary>2. Clique com o botão direito do mouse em "client" no explorador da solução e selecione "Properties". Na aba "Debugging", acerte:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"commands" ------- "E:\SteamLibrary\steamapps\common\Half-Life\hl.exe";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"commands arguments" ------- "-game Hu3-Life -dev -console";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"working directory" ------- "E:\SteamLibrary\steamapps\common\Half-Life".
</summary>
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

----

# Linux

**Atenção!** Nos últimos testes essa build deu certo no Debian 8 com o R4to0 e errado no Linux Mint 19 com o Xalalau (crash ao carregar mapas).

## Vamos usar o Visual Studio Code

<details>
<summary><i># Clique aqui para ver a interface.<i></summary>
<a href="http://i.imgur.com/odoREPG.jpg"><img src="http://i.imgur.com/odoREPG.jpg"/></a>
</details>
<br/>

Baixe e instale o [Visual Studio Code](https://code.visualstudio.com/). Depois, adicione as extensões [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) e [GitLens — Git supercharged](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens). Tem uma aba para isso dentro da IDE, você não precisa pegar do site.

## 2. Mais requisitos

### gcc e g++

&nbsp;&nbsp;&nbsp;&nbsp;1. Certifique-se de que as versões do gcc e do g++ são 5 ou superior, preferencialmente a 7. Caso elas estejam antigas, atualize-as. O comando a seguir vai te dar essas informações:
```sh
gcc --version && g++ --version
```

&nbsp;&nbsp;&nbsp;&nbsp;2. Instale os pacotes gcc-multilib e g++-multilib para compatibilidade com 32 bis:
```sh
sudo apt install gcc-multilib g++-multilib
```

### gdb

&nbsp;&nbsp;&nbsp;&nbsp;No Linux Mint 19 (que é baseado no Ubuntu 18.04) foi necessário instalar algumas dependênciaps 32 bits para que o HL1 rodasse no gdb:

```bash
sudo apt install libgtk2.0-0:i386 libnss3-dev:i386 -y && mkdir hu3 && cd hu3 && wget http://ftp.us.debian.org/debian/pool/main/libp/libpng/libpng12-0_1.2.50-2+deb8u3_i386.deb && wget http://security.ubuntu.com/ubuntu/pool/main/libg/libgcrypt11/libgcrypt11_1.5.3-2ubuntu4.6_i386.deb && sudo dpkg -i *.deb && rm *.deb && cd .. && rm -R hu3

```

## 3. Configurando o projeto com CMake

<details>
<summary><i># Clique aqui para ver o resultado final.<i></summary>
<a href="https://i.imgur.com/OxQpxId.png"><img src="https://i.imgur.com/OxQpxId.png"/></a>
</details>
<br/>

<details>
<summary>1. Abra a interface do CMake com o comando "cmake-gui" ou com o executável de mesmo nome na pasta "bin" do .zip que você baixou na parte de requisitos;</summary>
<a href="https://i.imgur.com/Z9ltw3w.png"><img src="https://i.imgur.com/Z9ltw3w.png"/></a>
</details>

<details>
<summary>2. Digite o diretório do mod, indique a pasta do projeto e aperte "Configure";</summary>
<a href="https://i.imgur.com/Cj5UrGv.png"><img src="https://i.imgur.com/Cj5UrGv.png"/></a>
</details>

<details>
<summary>3. Vamos escolher "Unix Makefiles" para gerador do projeto e marcar "Use default native compilers". Vai aparecer uma mensagem de erro;</summary>
<a href="https://i.imgur.com/qnJCB6w.png"><img src="https://i.imgur.com/qnJCB6w.png"/></a>
<a href="https://i.imgur.com/JC9A7Ty.png"><img src="https://i.imgur.com/JC9A7Ty.png"/></a>
</details>

<details>
<summary>4. Coloque a pasta common do seu Steam no campo "STEAM_COMMON", escreva "Release" no campo "CMAKE_BUIL_TYPE" (ou "Debug para o modo de depuração; seria até interessante preparar outra pasta de projeto para isso na verdade, já que o make só aceita 1 tipo por vez) e aperte "Configure". Vai aparecer outra janela de erro;</summary>
<a href="https://i.imgur.com/VVs3v5u.png"><img src="https://i.imgur.com/VVs3v5u.png"/></a>
<a href="https://i.imgur.com/cMheRap.png"><img src="https://i.imgur.com/cMheRap.png"/></a>
</details>
   
<details>
<summary>5. Faça as seguintes alterações e aperte "Configure" 2 vezes:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"XercesC_DIR" ------- "/Alguma/Pasta/xercesc/install/lib/cmake/XercesC";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[x] "USE_OPFOR" -------> Libera as entidades do Opposing Force, como armas;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;&nbsp;] "USE_ANGELSCRIPT" -------> Habilita suporte a addons;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;&nbsp;] "USE_AS_SQL" -------> Adiciona um banco de dados. Alerta: causa crashs;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;&nbsp;] "USE_VGUI2" -------> Permite animar o HUD;<br/>
</summary>
<a href="https://i.imgur.com/bcXMrtZ.png"><img src="https://i.imgur.com/bcXMrtZ.png"/></a>
</details>

<details>
<summary>6. marque "Advanced" e escreva:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"CMAKE_CXX_FLAGS" ------- "-m32 -fno-strict-overflow -w";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"CMAKE_C_FLAGS" ------- "-m32 -fno-strict-overflow -w".
</summary>
<a href="https://i.imgur.com/qqMkxVv.png"><img src="https://i.imgur.com/qqMkxVv.png"/></a>
</details>
<br/>
Aperte "Generate".

## 4. Compilando

&nbsp;&nbsp;&nbsp;&nbsp;<b>Nota:</b> Não tente compilar o Hu3-Life em uma partição NTFS! Faça o procedimento em uma EXT4 ou semelhante.

<details>
<summary>1. Para abrir o projeto, clique no ícone do explorer na esquerda, depois em "Open Folder" e selecione a pasta do H3LEnhanced.</summary>
<a href="https://i.imgur.com/JTybmz2.png"><img src="https://i.imgur.com/JTybmz2.png"/></a>
</details>

<details>
<summary>2. Vá em <i>File</i> -> <i>Preferences</i> -> <i>Keyboard shortcuts</i>;</summary>
<a href="https://i.imgur.com/vnxFm1Q.png"><img src="https://i.imgur.com/vnxFm1Q.png"/></a>
</details>

<details>
<summary>3. Clique em <i>keybindis.json</i> (fica em um texto logo abaixo da barra de busca, no topo);</summary>
<a href="https://i.imgur.com/MgqWFnJ.png"><img src="https://i.imgur.com/MgqWFnJ.png"/></a>
</details>

<details>
<summary>4. Coloque isso no painel da <i>direta</i>:</summary>
<a href="https://i.imgur.com/sdgollH.png"><img src="https://i.imgur.com/sdgollH.png"/></a>
</details>

```js
// Place your key bindings in this file to overwrite the defaults
[
    { "key": "f8",          "command": "workbench.action.tasks.build" }
]
```

<details>
<summary>5. Aperte <i>F1</i>, escreva <i>Configure Task</i>, marque <i>Makefile</i> e <i>msbuild</i> (caso essa última opção apareça). Vai abrir o arquivo <i>tasks.json</i>;</summary>
<a href="https://i.imgur.com/IRoETBn.png"><img src="https://i.imgur.com/IRoETBn.png"/></a>
</details>

<details>
<summary>6. Cole o seguinte texto nele apenas substituindo <i>&#60;DIR_WITH_MAKEFILE&#62;</i> por <i>projects_linux</i> ou <i>projects_windows</i> de acordo com o seu sistema. Caso você não esteja usando essas pastas, mude o caminho do campo por completo;</summary>
<a href="https://i.imgur.com/u5gmqtD.png"><img src="https://i.imgur.com/u5gmqtD.png"/></a>
</details>

```js
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Makefile",
            "type": "shell",
            "command": "make",
            // use options.cwd property if the Makefile is not in the project root ${workspaceRoot} dir
            "options": {
                "cwd": "${workspaceRoot}/<DIR_WITH_MAKEFILE>"
            },
            // start the build without prompting for task selection, use "group": "build" otherwise
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared"
            },
            // arg passing example: in this case is executed make QUIET=0
            "args": ["QUIET=0"],
            // Use the standard less compilation problem matcher.
            "problemMatcher": {
                "owner": "cpp",
                "fileLocation": ["absolute"],
                "pattern": {
                    "regexp": "^(.*):(\\d+):(\\d+):\\s+(warning|error):\\s+(.*)$",
                    "file": 1,
                    "line": 2,
                    "column": 3,
                    "severity": 4,
                    "message": 5
                }
            }
        }
    ]
}
```

<details>
<summary>7. Agora é só apertar <i>F8</i> e ver o seu projeto compilar.</summary>
<a href="https://i.imgur.com/4cKsyk9.png"><img src="https://i.imgur.com/4cKsyk9.png"/></a>
</details>

## 5. Depurando

<details>
<summary>1. Clique no símbolo de bug cortado na direita, vá em <i>No Configuration</i>, selecione <i>Add Configuration</i> e marque <i>C++</i> (no meio da tela);</summary>
<a href="https://i.imgur.com/mu4NVtV.png"><img src="https://i.imgur.com/mu4NVtV.png"/></a>
</details>
<br/>

<details>
<summary>2. Cole o seguinte texto apenas mudando <i>&#60;STEAM_COMMON&#62;</i> para a sua <i>pasta common do Steam</i> e </i>Hu3-Life</i> para <i>Hu3-Life_GitHub</i> caso você esteja usando este mod;</summary>
<a href="https://i.imgur.com/7MhVrHa.png"><img src="https://i.imgur.com/7MhVrHa.png"/></a>
</details>

```js
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            "program": "<STEAM_COMMON>/Half-Life/hl_linux",
            "args": ["-game", "Hu3-Life_GitHub", "-dev", "-console", "-windowed"],
            "stopAtEntry": false,
            "cwd": "<STEAM_COMMON>/Half-Life",
            "environment": [
                {
                    "name" : "LD_LIBRARY_PATH",
                    "value" : "<STEAM_COMMON>/Half-Life"
                }
            ],
            "externalConsole": true,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```

<details>
<summary>3. Marque pontos de interrupção nas partes do código que você quiser analisar (Na imagem é o ponto vermelho logo ao lado da linha. Ele aparece quando você clica naquela área dele);</summary>
<a href="https://i.imgur.com/YiSuls6.png"><img src="https://i.imgur.com/YiSuls6.png"/></a>
</details>

<details>
<summary>4. Agora, para depurar, basta clicar no símbolo de seta verde e deixar o gdb abrir o jogo (esteja com o Steam aberto). Fique atento aos controles de execução que vão aparecer no meio da tela no topo.</summary>
<a href="https://i.imgur.com/LnWKNFF.png"><img src="https://i.imgur.com/LnWKNFF.png"/></a>
</details>

----

# Mac

Se você deseja compilar as bibliotecas no Mac, faça isso [se guiando pela nossa configuração do Travis](https://github.com/Xalalau/H3LEnhanced/blob/master/.travis.yml), que gera, com sucesso, arquivos experimentais para esse sistema. Nós não fornecemos tutoriais nesse caso, infelizmente. Leia mais informações [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling).

