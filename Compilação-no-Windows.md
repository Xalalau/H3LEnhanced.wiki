Esse arquivo está sendo atualizado... Faltam instruções do Xerces, rever a parte de Debug e dar merge da branch ultimate na master para que o texto reflita a realidade (no momento na branch Ultimate existe um bug no HUD que causa um crash). Esse é um mau momento para tentar compilar o Hu3.

# Compilando e depurando o client.dll e o hl.dll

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
<summary>2015</summary>
<a href="http://i.imgur.com/0ClYwb0.jpg"><img src="http://i.imgur.com/0ClYwb0.jpg"/></a>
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
;