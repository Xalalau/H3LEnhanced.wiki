<!-- !!! FORMATAÇÃO!!! -->

<!-- ################# -->
<!--
<details>
<summary></summary><p>
<br/><i></i>

modificações:
- .

Arquivos:
- []();
- []().
</p></details>
-->

# ![lupa](http://i.imgur.com/rzWQeHm.png) Modificações do Hu3-Life
<div style="padding-left:10px">
Bem-vindo ao arquivo de commits do H3LEnhanced! Essa é uma segunda forma de observar esses, o que ajuda muito na compreensão do projeto e navegação pelo código.<br/>
<br/>
Aqui nós estamos agrupando nossas alterações sob títulos como "NPCs", "Comandos", "Armas", etc. Algumas alterações mais simples estão conectadas a commits e outras mais complexas estão precedidas do caractere "▶", que é clicável e esconde ou mostra informações. Estas costumam ser uma breve descrição e uma lista com os arquivos alterados, mas de acordo com a necessidade nós inserimos mais seções e detalhamento.<br/>
<br/>
Fique à vontade para ler e explorar essa hu3ragem!
</div>

<!-- ############################################################ -->
<!-- ############################################################ -->
<!-- ############################################################ -->
# Mudanças de base

*Alterações que funcionam no plano de fundo, sem mudar experiência de jogo.*

<!-- ############################################################ -->
<!-- ############################################################ -->
## Gerais

- [Estrutura do cvar_t alterada](https://github.com/xalalau/H3LEnhanced/commit/783a2e03c08bfd0c9b951010eef32559d676f0f1)
- [Jogo preparado para processar sangue negativo](https://github.com/xalalau/H3LEnhanced/commit/4e826eeabea7c3104af6a3a648ebbe5c5a826a63) [[+]](https://github.com/xalalau/H3LEnhanced/commit/ae5c9a2a0949ad6621155c4f6ebe37ff976af27f)
- [Pasta base do mod alterada](https://github.com/xalalau/H3LEnhanced/commit/15049376b54b030f70b9c881fa5a95757559e0ac)

<!-- ################# -->
<details>
<summary>Deploy automático do código fonte</summary><p>
<br/><i>Nada melhor do que ver as nossas alterações sendo compiladas automaticamente para os três grandes sistemas operacionais.</i>

Modificações:
- Adaptamos a automação do repositório upstream para nós mesmos. O Travis compila para Linus e Mac e o AppVeyor para Windows.

Arquivos:
- [appveyor.yml](https://github.com/Xalalau/H3LEnhanced/tree/master/appveyor.yml);
- [appveyor_install_dependencies.ps1](https://github.com/Xalalau/H3LEnhanced/tree/master/appveyor_install_dependencies.ps1);
- [.travis.yml](https://github.com/Xalalau/H3LEnhanced/tree/master/.travis.yml);
- [travis_install_dependencies.sh](https://github.com/Xalalau/H3LEnhanced/tree/master/travis_install_dependencies.sh).
</p></details>

<!-- ################# -->
<details>
<summary>NPCs agora podem ficar imortais com a flag "Godmode"</summary><p>
<br/><i>Alguns NPCs não devem morrer.</i>

Modificações:
- Para fazer um monstro imortal nós usávamos nossa entidade monster_generic_god, mas aí criamos essa flag para expandir a funcionalidade.

Arquivos:
- [game/server/entities/NPCs/CTalkMonster.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/NPCs/CTalkMonster.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>Sincronia de campos do jogador na direção client->server</summary><p>
<br/><i>Usado para gerir nossos campos personalizados.</i>

Modificações:
- A única forma de mandar informações do cliente para o servidor é através de comandos, então fizemos um genérico para usarmos quando for preciso sincronizar algum campo do jogador.

Como usar:
- Por exemplo, em "game/client/renderer/in_camera.cpp" nós temos:

```gEngfuncs.pfnServerCmd(UTIL_VarArgs("hu3_sync_ply_var cam_hu3_crosshair %f\n", cam_hu3->value));```

- onde:
1) ```gEngfuncs.pfnServerCmd``` manda um comando para o servidor;
2) ```UTIL_VarArgs``` junta uma string com valores sem precisar de novas variáveis;
3) ```hu3_sync_ply_var``` é o comando de server que criamos para fazer a sincronia;
4) ```cam_hu3_crosshair``` é o campo do jogador que queremos alterar;
5) ```cam_hu3->value``` é o valor que queremos sincronizar.

Note que no passo 4 deve haver um tratamento desse campo por parte de ```hu3_sync_ply_var```, não basta apenas escrever essa linha de código e achar que os valores serão atualizados.

Arquivos:
- [game/server/CServerGameInterface.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/CServerGameInterface.cpp).
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Consertos no Half-Life 1

- [Arquivo renomeado para poder compilar no Linux](https://github.com/xalalau/H3LEnhanced/commit/bfeaf15f645a291d2bfa6e43ec42cd965423eae3)
- [Problema na impressão dos créditos iniciais](https://github.com/xalalau/H3LEnhanced/commit/4c0e5a737ee6594e8d82a73a71f048268740eb13)
- [DelayedUse não estava passando uma variável corretamente](https://github.com/xalalau/H3LEnhanced/commit/9547db612622b058698ab39cac628ab4c5ed65fd) [[+]](https://github.com/xalalau/H3LEnhanced/commit/9c90fd4b6fe474d292ec21a1c73c5756a4ababec)
- [Conserto na movimentação do jogador](https://github.com/xalalau/H3LEnhanced/commit/6216c84d4603a03bfb4ad02114a701414fa8710f)
- [A recarga de armadura estava hardcoded²](https://github.com/xalalau/H3LEnhanced/commit/119f53f1173a8217b7438e9366edae0068cbba02)
- [O monstermaker não contava corretamente os NPCs mortos](https://github.com/xalalau/H3LEnhanced/commit/acd8c7be04461afe7510d564f4273393912c1460)

<!-- ############################################################ -->
<!-- ############################################################ -->
## Funções

<!-- ################# -->
<details>
<summary>bool CBasePlayer::HasAnyAmmo()</summary><p>
<br/><i>Batida da polícia.</i>

Modificações:
- Verifica se o jogador possui munição em alguma arma.

Retorno:
- true = possui alguma munição;
- false = não possui munição.

Arquivos:
- [game/shared/entities/player/CBasePlayer.shared.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/player/CBasePlayer.shared.cpp);
- [game/shared/entities/player/CBasePlayer.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/player/CBasePlayer.h).
</p></details>

<!-- ################# -->
<details>
<summary>void ExplodeModel( const Vector &vecOrigin, float speed, int model, int count )</summary><p>
<br/><i>Essa função estava escondida no jogo.</i>

Modificações:
- Simplesmente joga pedaços bugados de escombros muito toscamente para todos os lados e depois some com eles.

Arquivos:
- [game/server/Weapons.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/Weapons.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>int UTIL_GetRandomPLayerID()</summary><p>
<br/><i>Uma forma segura e global de pegar jogadores aleatoriamente.</i>

Modificações:
- A descrição já diz tudo.

Arquivos:
- [game/server/util.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/util.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>void hu3_mensagem( char string[], int opcao )</summary><p>
<br/><i>Para imprimir mensagens com comandos menos bizarros.</i>

Modificações:
- Facilita a impressão de mensagens client-side de console, chat ou no meio da tela.

Arquivos:
- [game/client/ui/hud/CHudTextMessage.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/client/ui/hud/CHudTextMessage.cpp);
- [game/client/ui/hud/CHudTextMessage.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/client/ui/hud/CHudTextMessage.h).
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
<!-- ############################################################ -->
# Mudanças no gameplay

*Alterações que impactam diretamente a experiência de jogo.*

<!-- ############################################################ -->
<!-- ############################################################ -->
## Gerais

<!-- ################# -->
<details>
<summary>Aliens espirram sangue amarelo</summary><p>
<br/><i>Defeitos especiais.</i>

Modificações:
- Nós sempre gostamos dos filetes de sangue que saíam do Nihilanth quando o acertávamos, então estendemos isso para todos os inimigos!

Arquivos:
- [game/server/Weapons.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/Weapons.cpp);
</p></details>

<!-- ################# -->
<details>
<summary>Comando para remover armas e itens dos jogadores</summary><p>
<br/><i>Em alguns momentos nós não podemos deixar o jogador ser mortalmente perigoso.</i>

Modificações:
- Remove todas as armas e itens do todos os jogadores.

Arquivos:
- [game/server/Server.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/Server.cpp);
- [game/server/Server.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/Server.h);
- [game/server/entities/player/CBasePlayer.server.game.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/player/CBasePlayer.server.game.cpp).

Como usar:
- ```mp_hu3_strip``` = remove todas as armas e itens de todos os jogadores (1) e automaticamente se desliga (0).
</p></details>

<!-- ################# -->
<details>
<summary>Mira em terceira pessoa</summary><p>
<br/><i>Não estamos nem aí que o HL não foi projetado para a terceira pessoa.</i>

Modificações:
- Torna a terceira pessoa utilizável "consertando" o modo como ela age e adicionando uma mira no ponto exato do mapa em que o jogador está olhando. Para isso, esses são os modos de uso disponíveis:
   - (1) **Terceira pessoa normal**: consta da câmera atrás do jogador o seguindo com suavidade;
   - (2) **Terceira pessoa com câmera solta**: o jogador pode movimentar a câmera ao redor de seu corpo enquanto está parado;
   - (3) **Terceira pessoa com jogador solto**: a câmera permanece presa na posição e jogador pode mover seu corpo, mas ela torna a o seguir assim que ele sai do lugar.

Arquivos:
- [game/client/ui/hud/CHudAmmo.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/client/ui/hud/CHudAmmo.cpp);
- [game/server/entities/CHu3XSpot.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CHu3XSpot.h);
- [game/server/entities/CHu3XSpot.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CHu3XSpot.cpp);
- [game/client/input/input.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/);
- [game/client/renderer/in_camera.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/client/renderer/in_camera.cpp);
- [game/client/ui/hud/CHudAmmo.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/client/ui/hud/CHudAmmo.cpp);
- [game/client/ui/hud/CHudAmmo.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/client/ui/hud/CHudAmmo.h);
- [game/server/CServerGameInterface.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/CServerGameInterface.cpp);
- [game/shared/entities/player/CBasePlayer.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/player/CBasePlayer.h);
- [game/shared/entities/weapons/CBasePlayerWeapon.shared.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CBasePlayerWeapon.shared.cpp);
- [game/shared/entities/weapons/CBarnacleGrapple.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CBarnacleGrapple.cpp);
- [game/shared/entities/weapons/CBarnacleGrapple.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CBarnacleGrapple.h);
- [game/shared/entities/weapons/CCrossbow.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CCrossbow.cpp);
- [game/shared/entities/weapons/CCrossbow.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CCrossbow.h);
- [game/shared/entities/weapons/CDisplacer.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CDisplacer.cpp);
- [game/shared/entities/weapons/CDisplacer.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CDisplacer.h);
- [game/shared/entities/weapons/CEgon.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CEgon.cpp);
- [game/shared/entities/weapons/CEgon.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CEgon.h);
- [game/shared/entities/weapons/CGauss.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CGauss.cpp);
- [game/shared/entities/weapons/CGauss.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CGauss.h);
- [game/shared/entities/weapons/CGlock.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CGlock.cpp);
- [game/shared/entities/weapons/CGlock.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CGlock.h);
- [game/shared/entities/weapons/CHornetGun.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CHornetGun.cpp);
- [game/shared/entities/weapons/CHornetGun.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CHornetGun.h);
- [game/shared/entities/weapons/CM249.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CM249.cpp);
- [game/shared/entities/weapons/CM249.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CM249.h);
- [game/shared/entities/weapons/CMP5.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CMP5.cpp);
- [game/shared/entities/weapons/CMP5.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CMP5.h);
- [game/shared/entities/weapons/CPython.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CPython.cpp);
- [game/shared/entities/weapons/CPython.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CPython.h);
- [game/shared/entities/weapons/CShockRifle.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CShockRifle.cpp);
- [game/shared/entities/weapons/CShockRifle.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CShockRifle.h);
- [game/shared/entities/weapons/CShotgun.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CShotgun.cpp);
- [game/shared/entities/weapons/CShotgun.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CShotgun.h);
- [game/shared/entities/weapons/CSniperRifle.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CSniperRifle.cpp);
- [game/shared/entities/weapons/CSniperRifle.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CSniperRifle.h);
- [game/shared/entities/weapons/CSporeLauncher.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CSporeLauncher.cpp);
- [game/shared/entities/weapons/CSporeLauncher.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CSporeLauncher.h).

Pré-configurações necessárias:
- ```cam_idealyaw 0```
- ```cam_idealpitch 13```

Como usar:
- ```cam_hu3``` = alterna entre primeira pessoa (0) e modos de terceira pessoa (1, 2 e 3);
- ```cam_hu3_alternar``` = incrementa o valor do comando cam_hu3. Ao passar de 3, volta para 0.
</p></details>

<!-- ################# -->
<details>
<summary>Modo Cooperativo</summary><p>
<br/><i>Jogar sozinho não é bom o suficiente e depender do Sven Coop é dor de cabeça, então fomos em frente e programamos o nosso próprio modo cooperativo.</i>

Lista explicada de arquivos modificados:

- Veja-a nos comentários no topo de [CHalfLifeCoop.cpp](https://github.com/xalalau/H3LEnhanced/blob/master/game/server/gamerules/CHalfLifeCoop.cpp).

Comandos (usados nos arquivos .xml dos mapas):

- ```remove_in_coop "entidadeA;EntidadeB;Assimpordiante"``` = Remove entidades no modo cooperativo;
- ```remove_in_sp "entidadeA;EntidadeB;Assimpordiante"``` = Remove entidades no singleplayer;
- ```disable_physics "entidadeA;EntidadeB;Assimpordiante"``` = Deixa as entidades com transparência e efeitos físicos (sem modificar o seu funcionamento);
- ```mp_hu3_trainspawnpoint "nome_de_um_trem"``` = Faz o modo cooperativo procurar pelo dito func_tracktrain e spawnar os jogadores dentro dele.

Ordem de (re)spawn dos jogadores:

1) Tenta dar (re)spawn dentro de um trem configurado com mp_hu3_trainspawnpoint;
2) Tenta dar (re)spawn em um info_player_coop;
3) Tenta dar respawn em relação a um landmark (jogadores que já passaram por changelevel);
4) Usa o info_player_start.

Posicionamento do sprite de changelevel:

-) Normalmente o sprite aparece na origem dos info_landmark do mapa, mas se houver algum info_target de mesmo targetname de um info_landmark então o sprite vai para a origem desse.

Commits:
- [info_target com targetname de info_landmark recebe o sprite de changelevel](https://github.com/Xalalau/H3LEnhanced/commit/e0a5ddd274a6eedd356d6ecaa1616a5c9478d042);
- ["Conserto" na compilação em modo debug](https://github.com/Xalalau/H3LEnhanced/commit/6f66d116666b2c383ce1155c22d39f5465fa8d8f);
- [Pequenos consertos](https://github.com/Xalalau/H3LEnhanced/commit/f7d910874b284918a12385b140f159b89e8e9962);
- [Novas interações com o changelevel](https://github.com/Xalalau/H3LEnhanced/commit/14e091e612266a67a94cc59b75204d92a1f14b85);
- [Consertos nos comandos](https://github.com/xalalau/H3LEnhanced/commit/ef56c4422f03caf33dc3ed2f5690f79458a98c87);
- [Delay de inicialização readicionado no trem](https://github.com/xalalau/H3LEnhanced/commit/dec8f5ba95a55da341c295c8eaeadfa93bb8d7cb);
- [Conserto no changelevel](https://github.com/Xalalau/H3LEnhanced/commit/19e44abad0829a4cdb4d5f115eb55de13c504da7);
- [Terceira grande atualização](https://github.com/xalalau/H3LEnhanced/commit/e8aa385eaf6a708d1753462aba4fb21259f2c286) [[+]](https://github.com/xalalau/H3LEnhanced/commit/19e44abad0829a4cdb4d5f115eb55de13c504da7):
- [Consertos no func_tracktrain foram revertidos por não serem mais necessários](https://github.com/xalalau/H3LEnhanced/commit/bae8916e15412d784fc3e16dbd418343e30c4e5a);
- [only_in_coop consertado, possível crash consertado, keyvalue melhor declarado](https://github.com/Xalalau/H3LEnhanced/commit/602db16f2094513eb7397789229c83d8cd65992c); 
- [Conserto de crash durante loading de saves](https://github.com/xalalau/H3LEnhanced/commit/e8e885b1ca77cc8a0bf67c5d032905faeab6841a);
- [Consertos, (re)spawn, keyvalue coop](https://github.com/xalalau/H3LEnhanced/commit/a2af15a5cb7c3231c41f52bbb99076471b307b4b);
- [keyvalue globalstate desativado](https://github.com/xalalau/H3LEnhanced/commit/627518181721ade6f4a3d4c5111f3078bd50a754);
- [Suporte a func_tracktrain](https://github.com/xalalau/H3LEnhanced/commit/a938a01d96a336e5b65d04d546fe54b61212f1ec);
- [Conserto de regressão no changelevel do SP](https://github.com/xalalau/H3LEnhanced/commit/2d0e6dcea4571c8d7f22ea5e90e61c13efa07519);
- [Avanços no changelevel](https://github.com/xalalau/H3LEnhanced/commit/45b22f61a4aca0eecd25f0e980ed9536f182f238);
- [Crash no c1a2 contornado](https://github.com/xalalau/H3LEnhanced/commit/772d22d70902f82cbbed0b0b7f15a6084c293def);
- [Melhorias e avanços](https://github.com/xalalau/H3LEnhanced/commit/ab05d444be49916099b20bcbad9da5aeb165910c);
- [Limpezas e consertos devido merges](https://github.com/xalalau/H3LEnhanced/commit/ae5c9a2a0949ad6621155c4f6ebe37ff976af27f#diff-0e3949ab507bd9b8b0f67fe5df0e2c10);
- [Melhores nomes](https://github.com/xalalau/H3LEnhanced/commit/11c24f6aa03057dec3aab538517e62fd47a57a40);
- [Segunda grande atualização](https://github.com/xalalau/H3LEnhanced/commit/bde1b2691d61da3c651d82c8eb84b8638ac60c5b);
- [func_friction desativada devido a bugs](https://github.com/xalalau/H3LEnhanced/commit/1799194c13de4945241e41d9772f34d3314c1571);
- [Menos tripas para evitar "Reliable channel overflowed"](https://github.com/xalalau/H3LEnhanced/commit/01aa69d5ce02e02b04aef56947331e19f7b9eb47);
- [Consertos no gerenciamento de nomes](https://github.com/xalalau/H3LEnhanced/commit/bc22d60048c3aa1152ec8b5504fcfc3a814da34d);
- [Suporte inicial](https://github.com/xalalau/H3LEnhanced/commit/07e58c635a52e8aca9d2a5695682b3281adef8d2).
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Física

<!-- ################# -->
<details>
<summary>Física de tripas cagadas e sangrentas</summary><p>
<br/><i>As tripas voam enlouquecidamente pelo mapa cagando tudo de sangue..</i>

Modificações:
- Quantidade de tripas liberadas foi aumentada;
- Quantidade de decalques de sangue posicionados foi aumentado;
- No modo cooperativo a sanguinolência é diminuída para evitar lag;
- Quando as tripas são soltas elas aceleram em vez de desacelerar;
- Quando as tripas atingem a velocidade máxima, elas começam a sumir aos poucos.

Arquivos:
- [game/server/entities/CBaseEntity.combat.cpp](https://github.com/xalalau/H3LEnhanced/blob/master/game/server/entities/CBaseEntity.combat.cpp);
- [game/server/entities/NPCs/CBaseMonster.combat.cpp](https://github.com/xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBaseMonster.combat.cpp);
- [game/server/entities/effects/CGib.cpp](https://github.com/xalalau/H3LEnhanced/blob/master/game/server/entities/effects/CGib.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>NPCs podem ser arremessados ao morrerem</summary><p>
<br/><i>Essa é mais uma tentativa de dar um ar único para o mod.</i>

Modificações:
- Os NPCs podem ser arremessados para o lado oposto a frente do jogador com um ângulo aleatório de 0 até 45º iniciando no nível do chão para cima e com uma força aleatória entre 0 e 800 unidades.

Arquivos:
- [game/server/entities/NPCs/CBaseMonster.combat.cpp](https://github.com/xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBaseMonster.combat.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>Wall jumping</summary><p>
<br/><i>Pegamos isso [daqui](http://articles.thewavelength.net/226/) e portamos para o nosso mod.</i>

Modificações:
- Ao pular contra paredes e começar a escorregar por elas, o player pode, antes de tocar no chão, apertar os botões movimentação para direções diferentes e tornar a pular como se estive se impulsionando nela. Isso é muito interessante pois possibilita escalar becos e locais bizarros nos mapas.

Arquivos:
- [pm_shared/pm_shared.cpp](https://github.com/xalalau/H3LEnhanced/blob/master/pm_shared/pm_shared.cpp).
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Interface

<!-- ################# -->
<details>
<summary>Chat dos jogadores</summary><p>
<br/><i>O local certo para praticar spam!

<pre>
Suporte para impressão com mais cores:

2 modos estão disponíveis:

-- Mensagens de função:
---- Aparecem apenas para o jogador atual e não mostram o nome deste;
---- São geradas por funções dentro do código do jogo.
-- Mensagens de chat:
---- Aparecem para todos os jogadores e exibem o nome do jogador que escreveu a mensagem;
---- Podem se comportar como mensagens de função (isso é útil para uso em certos comandos do Hu3);
---- São geradas pela escrita dos jogadores no chat do jogo ou pelo uso do comando "say" no console.

A cor é controlada pela adição de caracteres especiais no final das mensagens:

-- |b
---- Deixa a mensagem azul (Blue)
-- |r
---- Deixa a mensagem vermelha (Red)
-- |g
---- Deixa a mensagem verde (Green)
-- |y
---- Deixa a mensagem cinza (graY) (foda-se)

** Se esses caracteres forem omitidos, a cor fica amarela;
** Se a letra após o "|" estiver maiúscula, a mensagem de chat sai no modo função.
** Não é possível usar a cor amarela nas mensagens de função.</pre></i>

Arquivos:
- game/server/client.cpp;
- game/client/ui/hud/CHudSayText.h;
- game/client/ui/hud/CHudSayText.cpp.

Commits:
- [Conserto](https://github.com/xalalau/H3LEnhanced/commit/890b1b241c3c18586813eee10de863e165a52d22);
- [Parte de digitação movida para local mais adequado](https://github.com/xalalau/H3LEnhanced/commit/3e36e5ed6e0edd34a643518e09851de6976a8d1e);
- [Suporte para impressões coloridas](https://github.com/xalalau/H3LEnhanced/commit/ff77ff3262b151f2d0fbc602b7ff9f653636b050);
- [Limite de mensagens aumentado de 5 para 8](https://github.com/xalalau/H3LEnhanced/commit/47b00cad43fb36747461e06f7697ae64b7961d73);
- [Reposicionado na tela](https://github.com/xalalau/H3LEnhanced/commit/eff978f86738c6acbb9dd865d70d418311034e98);
- [Removido limite de tempo contra spam](https://github.com/xalalau/H3LEnhanced/commit/eee94f3c3d8b790c40b75e62a339d0bf14f868e4).
</p></details>

<!-- ################# -->
<details>
<summary>HUD do hu3-suit</summary><p>
<br/><i>O visor do hu3-suit jamais poderia ser igual ao do hev-suit!</i>

Arquivos:
- common/Color.h;
- game/client/ui/hud/CHudAmmo.cpp;
- game/client/ui/hud/CHudBattery.cpp;
- game/client/ui/hud/CHudFlashlight.cpp;
- game/client/ui/hud/CHudHealth.cpp;
- game/client/ui/hud/ammohistory.cpp;
- game/client/ui/hud/ammohistory.h.

Commits:
- [Conserto de crash devido a mudanças no HUD](https://github.com/xalalau/H3LEnhanced/commit/1232e6cbaf2a81125666500be44a418b4ee21f81);
- [Menu de armas corretamente posicionado e nova mensagem de reload na terceira pessoa](https://github.com/xalalau/H3LEnhanced/commit/4b2308f19047966cd8ea74c1d6ed4e5af113f4f0);
- [Aviso de arma recarregando durante a terceira pessoa](https://github.com/xalalau/H3LEnhanced/commit/1ec0909a3d2797bfefcc4569733a0c5d4204f905);
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/2e1a5f83f0427501b156d76a5b95ad9f2181411c).
</p></details>

<!-- ################# -->
<details>
<summary>Traduções para Português brasileiro</summary><p>
<br/><i>Infelizmente muitas frases importantes estão escritas em Inglês no meio do código fonte... Nós não vamos conseguir traduzir todas ela, mas com certeza estamos avacalhando aqui também!</i>

Modificações:
- Esse item é um rascunho! A ideia é expor os textos em arquivos XML no futuro.

Arquivos:
- game/server/CServerGameInterface.cpp.

Commits:
- [Nova mensagem idiota quando o jogador desconecta](https://github.com/xalalau/H3LEnhanced/commit/99dce89b4b549ed2f33cf3568203153a819bea3c) [[+](https://github.com/xalalau/H3LEnhanced/commit/632e48cafa4e857a8dadf0a05e1baf855c7cf0b9)].
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Entidades

<!-- ############################################################ -->
### Armas

<!-- ################# -->
<details>
<summary>weapon_crossbow</summary><p>
<br/><i>Arma Relógio 4:20 - Nossos atiradores de elite utilizam esse equipamento.</i>

Modificações:
- Suporte a mira em terceira pessoa;
- Projéteis saem com velocidades aleatórias, que vão de quase parando a instantânea.

Arquivos:
- [game/shared/entities/weapons/CCrossbow.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CCrossbow.cpp)
</p></details>

<!-- ################# -->
<details>
<summary>weapon_crowbar</summary><p>
<br/><i>Dê bananadas nos seus inimigos até que eles morram!</i>

Modificações:
- Foi adicionado o tiro secundário, que é a capacidade do jogador varejar a banana em alguém.

Arquivos:
- [game/shared/entities/weapons/CCrowbar.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CCrowbar.cpp);
- [game/shared/entities/weapons/CCrowbar.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CCrowbar.h)
- [game/server/entities/weapons/CFlyingCrowbar.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/weapons/CFlyingCrowbar.cpp);
- [game/server/entities/weapons/CFlyingCrowbar.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/weapons/CFlyingCrowbar.h).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_eagle</summary><p>
<br/><i>A "Cornus", antiga "Touros" - uma arma extremamente interessante! Ela funciona muito bem (como a gente quer...)!</i>

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- Suporte a mensagens de chat client-side do Hu3-Life;
- Sistema de qualidade de 1 até 9, onde 1 é péssimo. __Todas as porcentagens de mal funcionamento variam em proporção a isso!__;
- Possíveis efeitos de defeitos:
   - Dano físico;
   - Faíscas;
   - Tela piscar vermelha;
   - Tela tremer;
   - Arma ser varejada;
   - Sons de defeitos.
- Tiro secundário:
   - Joga a arma fora pois ela meio que é inútil;
   - Quando a arma cai no chão ela vira um saco de lixo;
   - Armas descartadas mantêm suas qualidades e a munições em cartucho.
- Tiro primário:
   - O primeiro tiro define uma qualidade aleatória;
   - 3% a 17% de chance da arma travar e não atirar mais até que o jogador a recarregue;
   - 1% a 9% de chance da arma quebrar (com efeitos). Fica o modelo dela quebrada no chão;
   - 1% a 8% de chance da arma estragar sozinha toda a munição (com efeitos).
- Chances constantes:
   - Entre 4 e 7 segundos tem entre 10% e 30% de chance da arma atirar sozinha. Leva 12 segundos para isso começar a rodar inicialmente. 30% de chance de levar dano de 1 a 5 por estilhaços (causa efeitos);
- Quantidade de balas atiradas (convertendo a qualidade de 1 a 9 para de 0% e 100%):
   - até 25%, inclusive: 1 bala;
   - entre 25% e 50%, inclusive: 1 ou 2 balas;
   - entre 50% e 75%, inclusive: de 1 a 4 balas;
   - entre 75% e 100%, inclusive: de 2 a 7 balas.
- Qualidades baixas desviam mais o ângulo de tiro do que as altas, portanto erram mais os alvos. É difícil dizer exatamente o quanto a arma é ruim nessa parte porque existem bugs no HL nela, mas tudo funciona bem o suficiente para o Hu3-Life.

Arquivos:
- [game/server/entities/weapons/CFlyingTourosSecondary.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/weapons/CFlyingTourosSecondary.cpp);
- [game/server/entities/weapons/CFlyingTourosSecondary.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/weapons/CFlyingTourosSecondary.h);
- [game/server/entities/weapons/CWeaponBox.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/weapons/CWeaponBox.cpp);
- [game/server/entities/weapons/CFlyingTouros.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/weapons/CFlyingTouros.cpp);
- [game/server/entities/weapons/CFlyingTouros.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/weapons/CFlyingTouros.h);
- [game/shared/entities/weapons/CDesertEagle.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CDesertEagle.cpp);
- [game/shared/entities/weapons/CDesertEagle.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CDesertEagle.h).

Comandos (auxiliares, sem efeitos se usados manualmente):
- ```hu3_touros_qualidade_inicial``` =  Sincronida da qualidade inicial;
- ```hu3_touros_municao_inicial``` = Sincronida da municao primaria inicial;
- ```hu3_touros_municao_sync``` = Sincronida da municao primaria continuamente.
</p></details>

<!-- ################# -->
<details>
<summary>weapon_gauss</summary><p>
<br/><i>Cajado Maçom Supremo - Uma relíquia mágica da maçonaria com grande poder de destruição.</i>

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- O tiro primário continua sendo o laser amarelo, mas agora ele causa explosões nos alvos. Também foi aumentada a máxima quantidade de ricocheteios e o ângulo mínimo para que isso aconteça - caso o jogador acerte o mapa;
- O tiro secundário foi modificado de forma que o jogador, ao segurar o botão direito do mouse, carrega a arma até que ela atire. A composição disso consta de 3 estágios de emissões diferentes de anéis de força (cada um com sua cor, área e dano a NPCs), que terminam em um tiro de laser vermelho com dano altíssimo (o qual fere e vareja para trás o próprio jogador, pisca a tela na cor vermelha e solta um infame som de "BRASIL IL IL IL!").

Arquivos:
- [game/shared/entities/weapons/CGauss.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CGauss.cpp);
- [game/shared/entities/weapons/CGauss.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CGauss.h).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_glock</summary><p>
<br/><i>Arma Pistola Gangster - Objeto digno de um gangster e manipulado por um deus (Gordon). Obviamente ela é sacada e usada na altura da cabeça, pois isso dá estilo às mortes dos inimigos.</i>

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- Tempo de recarga alterado para bater com as novas animações.

Arquivos:
- [game/shared/entities/weapons/CGlock.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CGlock.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_handgrenade</summary><p>
<br/><i>Feijoada - Um produto brasileiro.</i>

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- Tempos de ações ajustados para as novas animações;
- Adicionado o som "AH, QUE DELICIA" no ataque primário.

Arquivos:
- [game/shared/entities/weapons/CHandGrenade.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CHandGrenade.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_knife</summary><p>
<br/><i>A Latinha da Pichação profissional dos vagabundos.</i>

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- Tempos de ações ajustados para as novas animações;
- Ataque primário posiciona decalques no mapa. São bolinhas que em sequência formam linhas, aproximadamente;
- Ataque secundário alterna entre vários decalques para variar as cores e fazer fundos;
- Adicionados novos sons;
- 3% de chance de executar o som "Eu pichava sim e curtia muito..." durante ataque primário ou secundário.

Arquivos:
- [game/client/ui/hud/CHudAmmo.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/client/ui/hud/CHudAmmo.cpp);
- [game/client/ui/hud/CHudAmmo.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/client/ui/hud/CHudAmmo.h);
- [game/server/Decals.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/Decals.cpp);
- [game/shared/entities/weapons/CKnife.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CKnife.cpp);
- [game/shared/entities/weapons/CKnife.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CKnife.h).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_pipewrench</summary><p>
<br/><i>Vassouras nos lembram Feminismo e Exército Brasileiro.</i>

Modificações:
- Tempos de ações ajustados para as novas animações;
- Ataque primário desfere golpes de vassoura;
- 10% de chance de reproduzir o som "Varre varre vassourinha!!";
- Ataque secundário joga o oponente bem longe. Caso o jogador segure o botão do mouse, o ataque se mantém preparado.

Arquivos:
- [game/shared/entities/weapons/CPipewrench.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CPipewrench.cpp);
</p></details>

<!-- ################# -->
<details>
<summary>weapon_satchel</summary><p>
<br/><i>Churrasqueira Controle Remoto.</i>

Modificações:
- Adicionado o som "Aperta o número 1, liga".

Arquivos:
- [game/shared/entities/weapons/CSatchel.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CSatchel.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_tripmine</summary><p>
<br/><i>Mina Pênis de Parede.</i>

Modificações:
- Jato de porra ao invés de laser; (kkkkkkkk)
- Mancha de porra na parede;
- Utilização de modelo um extra para bom suporte ao modo world.

Arquivos:
- [game/shared/entities/weapons/CTripmine.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/entities/weapons/CTripmine.cpp).
</p></details>

<!-- ############################################################ -->
### Gerais

<!-- ################# -->
<details>
<summary>beam</summary><p>
<br/><i>Os lasers do HL no geral.</i>

Mudanças:
- Foram engrossados em 50 unidades. Não tem miserinha com laser nesse mod não!

Arquivos:
- [game/server/entities/effects/CBeam.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/effects/CBeam.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>foodshooter</summary><p>
<br/><i>Espalha comidas brasileiras pelo ambiente.</i>

Modificações:
- É apenas uma cópia do gibshooter mas que carrega os nossos modelos de comida.

Arquivos:
- [game/server/entities/effects/CFoodShooter.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/effects/CFoodShooter.cpp);
- [game/server/entities/effects/CFoodShooter.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/effects/CFoodShooter.h);
</p></details>

<!-- ################# -->
<details>
<summary>func_friction</summary><p>
<br/><i>Altera o atrito do jogador.</i>

Modificações:
- Desativada no modo cooperativo devido a bugs. Não nos interessa consertar isso.

Arquivos:
- [game/server/entities/triggers/CFrictionModifier.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/triggers/CFrictionModifier.cpp);
</p></details>

<!-- ################# -->
<details>
<summary>func_healthcharger</summary><p>
<br/><i>Unidade de Parede do SUS - O governo não cuida de você só na vida real, ele cuida de você no Hu3-Life também!</i>

Modificações:
- Causa 7 pontos de dano no jogador a cada pulso até que o HP chegue a 1 ou não tenha mais carga no aparelho, portanto essa entidade ferra com o jogador mas não mata ele.

Arquivos:
- [game/server/entities/items/CWallHealth.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/items/CWallHealth.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>func_parent</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Ao se mover, essa entidade arrasta consigo até 16 outras entidades. Ex: parede de espinhos mortal, que é composta por várias partes.

Arquivos:
- [game/server/entities/CFuncParent.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CFuncParent.cpp);
- [game/server/entities/CFuncParent.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CFuncParent.h).
</p></details>

<!-- ################# -->
<details>
<summary>info_player_coop</summary><p>
<br/><i>Um dos nossos spawns especiais para o modo cooperativo.</i>

Modificações:
- Essa é uma entidade citada pelo código da Valve porém não implementada. Em ordem para ter um modo cooperativo funcional, nós clonamos o info_player_start e apenas trocamos seu nome.

Arquivos:
- [game/server/entities/spawnpoints/CInfoPlayerCoop.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/spawnpoints/CInfoPlayerCoop.cpp);
- [game/server/entities/spawnpoints/CInfoPlayerCoop.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/spawnpoints/CInfoPlayerCoop.h);
</p></details>

<!-- ################# -->
<details>
<summary>item_sodacan</summary><p>
<br/><i>No Hu3-Life os refrigerantes fazem muito bem!</i>

Mudanças:
- Agora as latinhas recuperam 50 de vida - é pura saúde!

Arquivos:
- [game/server/entities/effects/CItemSoda.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/effects/CItemSoda.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>item_suit</summary><p>
<br/><i>Vulgo Hu3-Suit: o melhor uniforme de futebol interdimensional que existe!</i>

Modificações:
- Armadura máxima alterada para 666;
- Sangue máximo do jogador aumentado para 169.

Arquivos:
- [game/server/entities/items/CRecharge.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/items/CRecharge.cpp);
- [game/shared/WeaponsConst.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/shared/WeaponsConst.h);
- [game/server/entities/player/CBasePlayer.server.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/player/CBasePlayer.server.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>point_cmd</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Mudanças:
- Executa comandos de console de acordo com um target escolhido e depois se destrói. É ativada por outra entidade (via target).

Argumentos:

<pre>
command: comando a ser executado

hu3target: escolher uma das seguintes opções, que faz o comando rodar [...]:
"clients" = em cada jogador;
"server" = no servidor;
"random client" = em um jogador qualquer.
</pre>

Arquivos:
- [game/server/entities/CPointCMD.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CPointCMD.cpp);
- [game/server/entities/CPointCMD.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CPointCMD.h).
</p></details>

<!-- ################# -->
<details>
<summary>point_counter</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Incrementa um número inteiro até que ele atinja certo valor e então ativa outra entidade selecionada;
- A contagem é exibida no HUD.

Arquivos:
- [game/server/entities/CPointCounter.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CPointCounter.cpp);
- [game/server/entities/CPointCounter.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CPointCounter.h).
</p></details>

<!-- ################# -->
<details>
<summary>point_timer</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Ativa entidades após certo tempo;
- A contagem é exibida no HUD.

Arquivos:
- [game/server/entities/CPointTimer.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CPointTimer.cpp);
- [game/server/entities/CPointTimer.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/CPointTimer.h).
</p></details>

<!-- ################# -->
<details>
<summary>trigger_cmd</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Executa comandos de console de acordo com um target escolhido e depois se destrói. É ativada quando o jogador entra em contato com ela.

Argumentos:

<pre>
command: comando a ser executado

hu3target: escolher uma das seguintes opções, que faz o comando rodar [...]:
"clients" = em cada jogador;
"server" = no servidor;
"activator" = no jogador que ativou o trigger;
"random client" = em um jogador qualquer.
</pre>

Arquivos:
- [game/server/entities/triggers/CTriggerCMD.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/triggers/CTriggerCMD.cpp);
- [game/server/entities/triggers/CTriggerCMD.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/triggers/CTriggerCMD.h).
</p></details>

<!-- ################# -->
<details>
<summary>trigger_weapon_condition</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Ao ser tocada ou ativada por target, ela reage às condições de armamento presente:
   - Se qualquer dos jogadores tiver uma arma com munição, ativamos uma primeira entidade apontada;
   - Se no máximo os jogadores tiverem armas mas sem munição, ativamos uma segunda entidade apontada;
   - Se ninguém tiver armas, ativamos uma terceira entidade apontada.

Arquivos:
- [game/server/entities/triggers/CTriggerWeaponCondition.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/triggers/CTriggerWeaponCondition.cpp);
- [game/server/entities/triggers/CTriggerWeaponCondition.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/triggers/CTriggerWeaponCondition.h).
</p></details>

<!-- ############################################################ -->
### Monstros

<!-- ################# -->
<details>
<summary>bope_aereo</summary><p>
<br/><i>O helicóptero do Bope.</i>

Modificações:
- Copiamos outra entidade de avião e mudamos o modelo. Por enquanto esse helicóptero ainda tem o status de rascunho.

Arquivos:
- [game/server/entities/NPCs/CAirBope.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/NPCs/CAirBope.cpp);
- [game/server/entities/NPCs/CAirBope.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/NPCs/CAirBope.h);
</p></details>

<!-- ################# -->
<details>
<summary>monster_barnacle</summary><p>
<br/><i>Samambaia Carnívora do Acre - Muito conhecida por ingerir carne humana.</i>

Modificações:
- Velocidade de puxada aumentada;
- Sangue alterado de 25 para 1;
- Ignora jogadores com godmod.

Arquivos:
- [game/server/entities/NPCs/CBarnacle.cpp](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/NPCs/CBarnacle.cpp);
- [game/server/entities/NPCs/CBarnacle.h](https://github.com/Xalalau/H3LEnhanced/tree/master/game/server/entities/NPCs/CBarnacle.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_bigmomma</summary><p>
<br/><i>Bicho Piruleta - Um rapaz pelado, verde e gigante do Acre. Suas atividades são saltitar e rir. Ele é conhecido pela capacidade de defecar pequenos aliens nativos desse estado e por poder varejar bolas de porra a muitos metros de distância.</i>

Arquivos:
- game/server/entities/NPCs/CBigMomma.cpp;
- game/server/entities/NPCs/CBigMomma.h.

Commits:
- [Posição do ataque Bola de Porra ajustada](https://github.com/xalalau/H3LEnhanced/commit/17f488fddffd848054e36d412a70cd8098a1fd07);
- [Pode soltar até 100 aliens](https://github.com/xalalau/H3LEnhanced/commit/de0c52c72e0ccfbc7f2b166a1e7cf6a39d9557ec);
- [Dano foi adequado ao gameplay](https://github.com/xalalau/H3LEnhanced/commit/a9614dff377d9dc00485c0e94e9d916a4b46c380).
</p></details>

<!-- ################# -->
<details>
<summary>monster_bullchicken</summary><p>
<br/><i>Dinossauro Cidadão Do Acre - Um morador qualquer do Acre.</i>

Arquivos:
- game/server/entities/NPCs/CBullsquid.cpp;
- game/server/entities/NPCs/CSquidSpit.cpp.

Commits:
- [Pancada lança os jogadores bem longe](https://github.com/xalalau/H3LEnhanced/commit/ed0c5dbffff1db3ac0552ee0d190d17ecd006dce);
- [Vômito ficou rápido, grande e nojento](https://github.com/xalalau/H3LEnhanced/commit/0a57a5e2ae24e68991582bb12f55693e1e97eeb0).
</p></details>

<!-- ################# -->
<details>
<summary>monster_butano</summary><p>
<br/><i>Depois de te perseguir nas redes sociais, o homem do gás agora vai te perseguir no Hu3-Life.</i>

Arquivos:
- game/server/entities/NPCs/CMonsterMaker.cpp;
- game/server/entities/NPCs/CButano.cpp;
- game/server/entities/NPCs/CButano.h;

Commits:
- [Conserto na contagem de NPCs mortos](https://github.com/xalalau/H3LEnhanced/commit/acd8c7be04461afe7510d564f4273393912c1460);
- [Limpezas e consertos devido merges](https://github.com/xalalau/H3LEnhanced/commit/ae5c9a2a0949ad6621155c4f6ebe37ff976af27f#diff-0e3949ab507bd9b8b0f67fe5df0e2c10);
- [Readicionada aleatoriedade no spawn](https://github.com/xalalau/H3LEnhanced/commit/df4c247d61419d4f5ae34dc4eb376f3ce4ee5939);
- [Conserto na função de spawn (agora sempre funciona)](https://github.com/xalalau/H3LEnhanced/commit/4222d8b1378d24b098598632cd3f8e2eaa9ff958);
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/4b49ee2881e7b7d63f664ed0c91904bd1699ddbf) [[+](https://github.com/xalalau/H3LEnhanced/commit/1383f0e57bea6bf9f7b36925e7940e7e4dcbf563)] [[+](https://github.com/xalalau/H3LEnhanced/commit/a8e766a73fc10d89ca5245a09b094cded6b297fb)].
</p></details>

<!-- ################# -->
<details>
<summary>monster_cockroach</summary><p>
<br/><i>Ratazanas crocantes.</i>

Arquivos:
- game/server/entities/NPCs/CRoach.cpp.

Commits:
- [Modificada para o modo cooperativo](https://github.com/xalalau/H3LEnhanced/commit/772d22d70902f82cbbed0b0b7f15a6084c293def).
</p></details>

<!-- ################# -->
<details>
<summary>monster_generic_god</summary><p>
<br/><i>Essa função é um atalho fácil para criarmos monstros com sangue estupidamente alto, praticamente imortais.</i>

Arquivos:
- game/server/entities/NPCs/CGenericMonsterGod.cpp;.

Commits:
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/f28aae86e32d3222dd2a8ffb61f8a73c44a87153).
</p></details>

<!-- ################# -->
<details>
<summary>monster_houndeye</summary><p>
<br/><i>Bicho Banana Hu3 - Animal da fauna acreana.</i>

Arquivos:
- game/server/entities/NPCs/CHoundeye.cpp.

Commits:
- [Solta anéis verdes ao invés de azuis](https://github.com/xalalau/H3LEnhanced/commit/919758c4edaea7c29280277d85311e75514369c2).
</p></details>

<!-- ################# -->
<details>
<summary>monster_peacock</summary><p>
<br/><i>Pavões do Acre com sede de sangue. Eles voam.</i>

Arquivos:
- game/server/entities/NPCs/CPeacock.cpp;
- game/server/entities/NPCs/CPeacock.h.

Commits:
- [Limpezas e consertos devido merges](https://github.com/xalalau/H3LEnhanced/commit/ae5c9a2a0949ad6621155c4f6ebe37ff976af27f#diff-0e3949ab507bd9b8b0f67fe5df0e2c10) [[+](https://github.com/xalalau/H3LEnhanced/commit/225737aa656462ef4f6e54d934e4879b21574a41)];
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/494138b48fe7d89f720b9f035ceaa8bed65a0c81).
</p></details>

<!-- ################# -->
<details>
<summary>monster_peitos_gloriosos</summary><p>
<br/><i>Uma moça de peitos muito especiais e digitalmente animados.</i>

Arquivos:
- game/server/entities/NPCs/CGloriousBreasts.cpp;
- game/server/entities/NPCs/CGloriousBreasts.h;

Commits:
- [Conserto nas variáveis](https://github.com/xalalau/H3LEnhanced/commit/1520ba3f7585b99b1110ff49db7dd167af369675);
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/bebd4eb44f6a69dd50abec23485276945e572a8a).
</p></details>

<!-- ################# -->
<details>
<summary>monster_pedestre_*</summary><p>
<br/><i>monster_pedestre_1 ao 3 - Nossos cidadãos do morro.</i>

Arquivos:
- game/server/entities/NPCs/CPedestrian1.cpp;
- game/server/entities/NPCs/CPedestrian1.h;
- game/server/entities/NPCs/CPedestrian2.cpp;
- game/server/entities/NPCs/CPedestrian2.h;
- game/server/entities/NPCs/CPedestrian3.cpp;
- game/server/entities/NPCs/CPedestrian3.h.

Commits:
- [Limpezas e consertos devido merges](https://github.com/xalalau/H3LEnhanced/commit/ae5c9a2a0949ad6621155c4f6ebe37ff976af27f#diff-0e3949ab507bd9b8b0f67fe5df0e2c10) [[+](https://github.com/xalalau/H3LEnhanced/commit/225737aa656462ef4f6e54d934e4879b21574a41)];
- [Conserto: Função StartTask não estava dando override](https://github.com/xalalau/H3LEnhanced/commit/cf079b5127297e5ee53c4c71ddc2b9f7457aaabb);
- [Conserto: flag gag não estava cortando respostas](https://github.com/xalalau/H3LEnhanced/commit/bc7dbfba70b10a2385c31073639b82e2ac338d65);
- [Conserto nas variáveis](https://github.com/xalalau/H3LEnhanced/commit/c0470d3d4dda45f25e95309a47752e20fc2fdfd9);
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/bbdc345e9afd810a2ded1655972eb2d8eba83ab8).
</p></details>

<!-- ################# -->
<details>
<summary>monster_planta</summary><p>
<br/><i>Planta Carnívora da Receita Federal</i>

Arquivos:
- game/server/entities/NPCs/CPlant.cpp;
- game/server/entities/NPCs/CPlant.h.

Commits:
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/9d54d284269e1b67a3bc8853374937761d1b6f2b).
</p></details>

<!-- ################# -->
<details>
<summary>monster_puta_*</summary><p>
<br/><i>Do monster_puta_1 ao monster_puta_4 - Putas que gemem bastante no gameplay.</i>

Arquivos:
- game/server/entities/NPCs/CBitch1.cpp;
- game/server/entities/NPCs/CBitch1.h;
- game/server/entities/NPCs/CBitch2.cpp;
- game/server/entities/NPCs/CBitch2.h;
- game/server/entities/NPCs/CBitch3.cpp;
- game/server/entities/NPCs/CBitch3.h;
- game/server/entities/NPCs/CBitch4.cpp;
- game/server/entities/NPCs/CBitch4.h;

Commits:
- [Limpezas e consertos devido merges](https://github.com/xalalau/H3LEnhanced/commit/ae5c9a2a0949ad6621155c4f6ebe37ff976af27f#diff-0e3949ab507bd9b8b0f67fe5df0e2c10) [[+](https://github.com/xalalau/H3LEnhanced/commit/225737aa656462ef4f6e54d934e4879b21574a41)];
- [Conserto: Função StartTask não estava dando override](https://github.com/xalalau/H3LEnhanced/commit/cf079b5127297e5ee53c4c71ddc2b9f7457aaabb);
- [Conserto: flag gag não estava cortando respostas](https://github.com/xalalau/H3LEnhanced/commit/bc7dbfba70b10a2385c31073639b82e2ac338d65);
- [Conserto nas variáveis](https://github.com/xalalau/H3LEnhanced/commit/c0470d3d4dda45f25e95309a47752e20fc2fdfd9);
- [Adicionados monster_puta_2 até 4](https://github.com/xalalau/H3LEnhanced/commit/7e277bb9ea5be39e8b6c6923477c962d2f34ff69);
- [Adicionado monster_puta_1](https://github.com/xalalau/H3LEnhanced/commit/f703837fa1cf2719514a75dff2babd0535239ee4).
</p></details>

<!-- ################# -->
<details>
<summary>monster_scientist</summary><p>
<br/><i>Cientistas Corinthianos - Porque futebol é ciência.</i>

Arquivos:
- game/server/entities/NPCs/CScientist.cpp.

Commits:
- [Conserto: flag gag não estava cortando respostas](https://github.com/xalalau/H3LEnhanced/commit/bc7dbfba70b10a2385c31073639b82e2ac338d65);
- [Conserto nas variáveis](https://github.com/xalalau/H3LEnhanced/commit/c0470d3d4dda45f25e95309a47752e20fc2fdfd9);
- [Flag gag agora corta respostas](https://github.com/xalalau/H3LEnhanced/commit/9c5a34ede52e56bcc0cf301c867764b369998021).
</p></details>

<!-- ################# -->
<details>
<summary>monster_scientist_falsificado</summary><p>
<br/><i>Quando por alguma razão o nosso cientista faz o jogo dar pau, usamos essa falsificação no lugar.</i>

Arquivos:
- game/server/entities/NPCs/CScientistParaguai.cpp;
- game/server/entities/NPCs/CScientistParaguai.h;

Commits:
- [Conserto nas variáveis](https://github.com/xalalau/H3LEnhanced/commit/1520ba3f7585b99b1110ff49db7dd167af369675);
- [implementação](https://github.com/xalalau/H3LEnhanced/commit/0d7b0ddb4b5991eaafb4099b1733f3e8a41db071).
</p></details>

<!-- ################# -->
<details>
<summary>monster_scientist_giant</summary><p>
<br/><i>Versão gigantesca do nosso cientista normal.</i>

Arquivos:
- game/server/entities/NPCs/CScientistGiant.cpp;
- game/server/entities/NPCs/CScientistGiant.h;

Commits:
- [Conserto nas variáveis](https://github.com/xalalau/H3LEnhanced/commit/1520ba3f7585b99b1110ff49db7dd167af369675);
- [implementação](https://github.com/xalalau/H3LEnhanced/commit/d073d89f3c6e3e2afaac54278c01ff5d974a6710).
</p></details>

<!-- ################# -->
<details>
<summary>monster_snark</summary><p>
<br/><i>Barriguinha Mole - O melhor leite para o consumo é o pasteurizado.</i>

Arquivos:
- game/server/entities/weapons/CSqueakGrenade.cpp.

Commits:
- [Não morre mais por tempo](https://github.com/xalalau/H3LEnhanced/commit/61c74c321fcf844d8454f32db79d24e0d55f4510).
</p></details>

<!-- ################# -->
<details>
<summary>monster_tripmine</summary><p>
<br/><i>Mina Pênis de Parede.</i>

Arquivos:
- game/server/entities/weapons/CTripmineGrenade.cpp.

Commits:
- [Modificações](https://github.com/xalalau/H3LEnhanced/commit/7f4d8f89d7a3e12da554a9abd5e9aa9220e26d10).
</p></details>

<br/>
<br/>