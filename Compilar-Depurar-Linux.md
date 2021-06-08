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
&nbsp;&nbsp;&nbsp;&nbsp;[x] "USE_OPFOR" -------> Libera as entidades do Opposing Force, como armas;<br/>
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
