Todos os símbolos de seta (▶) são clicáveis e mostram ou escondem conteúdo.

# Instruções originais

Para mais detalhes, veja as instruções no repositório upstream:
[https://github.com/SamVanheer/HLEnhanced/wiki/Compiling](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling)

Contudo, recomendamos fortemente que você siga as nossas explicações, pois elas são *exageradamente* passo-a-passo (e em Português).

# Requisitos

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam;
- [Hu3-Life_GitHub](https://github.com/xalalau/H3LEnhanced/wiki/Downloads-~--Testes) extraído e posicionado dentro do HL1;
- [CMake](https://cmake.org/) 3.11.4 ou superior instalado;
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
&nbsp;&nbsp;&nbsp;&nbsp;[x] "USE_OPFOR" -------> Libera as entidades do Opposing Force, como armas;<br/>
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
