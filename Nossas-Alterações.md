# ![Hu3-Life Teaser Trailer 3](http://i.imgur.com/rzWQeHm.png) Modificações do Hu3-Life


Este documento visa manter o projeto o mais transparente possível para garantir a sua interpretação.

Organizamos as modificações dessa forma:
- classificações como grande, média ou pequena de acordo com quitério pessoal de cada desenvolvedor;
- blocos de commits estão ordenados a partir dos mais antigos em cima para as mais novos embaixo;
- cada bloco de modificações poderá conter subblocos explicativos dependendo da necessidade.

Boa leitura:

## Grandes

<details style="background:#fafafa; padding: 5px 5px 5px 5px;">
<summary>Sistema de câmeras e miras da terceira pessoa</summary><p>
<i>Torna a terceira pessoa utilizável e divertida</i>

Arquivos:
- game/client/input/input.cpp;
- game/client/renderer/in_camera.cpp;
- game/client/ui/hud/CHudAmmo.cpp;
- game/client/ui/hud/CHudAmmo.h;
- game/shared/entities/weapons/CMP5.cpp;
- game/shared/entities/weapons/CMP5.h;
- e demais arquivos de armas da como esse do MP5 logo acima.

Comandos necessários:
- cam_idealyaw 0
- cam_idealpitch 13

Comandos adicionados:
- cam_hu3 = altern entre primeira pessoa (0) e modos de terceira pessoa (1, 2 e 3);
- cam_hu3_alternar = incrementa o valor do comando cam_hu3. Ao passar de 3, volta para 0.

Commits:
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/168d1d0dbbf454d16d7087a9f7dbe2e5452338f0);
- [Mira de terceira pessoa da AR47](https://github.com/xalalau/H3LEnhanced/commit/934c0d5db7e896370350a842182c7c87a0f2171b);
- [Fortes atualizações](https://github.com/xalalau/H3LEnhanced/commit/91b01842539cc49a90fce80bac420df22313c0a0).
</p></details>

## Médias

<details style="background:#fafafa; padding: 5px 5px 5px 5px;">
<summary>Wall jumping</summary><p>
<i>Ao pular em paredes o player pode apertar os botões movimentação para direções diferente e tornar a pular para mais alto ainda. É possível escalar becos e pontos altos assim.</i>

Arquivos:
- pm_shared/pm_shared.cpp.

Commits:
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/75e087e3d290b917a54ee1415f0db318bd9ed3a8)
</p></details>

<details style="background:#fafafa; padding: 5px 5px 5px 5px;">
<summary>Função para printar mensagens</summary><p>
<i>*Pequena função que facilita a impressão de mensagens de console, chat ou tela.*</i>

Arquivos:
- game/client/ui/hud/CHudTextMessage.cpp;
- game/client/ui/hud/CHudTextMessage.h;

Commits:
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/af116de782c88cff27d914843b70ae8cf23de4f4);
- [Consertos](https://github.com/xalalau/H3LEnhanced/commit/39277bbf41107cbc29d56cd87167e489f54b36ed).
</p></details>

<details style="background:#fafafa; padding: 5px 5px 5px 5px;">
<summary>Conserto de um bug na movimentação do jogador</summary><p>
<i>Esse é um problema que perturba modders da goldsource desde sempre... Os jogadores ficam com a visão (controlada pelo mouse) limitada a um tipo de cone de 45º fixo para frente.</i>

Arquivos:
- game/client/input/inputw32.cpp.

Commits:
- [Implementação](https://github.com/xalalau/H3LEnhanced/commit/6216c84d4603a03bfb4ad02114a701414fa8710f)
</p></details>

<!--
<details style="background:#fafafa; padding: 5px 5px 5px 5px;">
<summary></summary><p>
<i></i>

</p></details>
-->

## Pequenas

- ["sv_maxspeed 0" agora também impede o jogador de pular](https://github.com/xalalau/H3LEnhanced/commit/5f3876eded8f20b791a6cec2dd86538b52f5a7a7);