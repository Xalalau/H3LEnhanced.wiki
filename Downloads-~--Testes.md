**Nota**: essa organização precisa ser melhorada! Temos que redistribuir os arquivos, tirar o mod de dentro do SDK (fazer um repositório?), renovar as formas de atualização (recomendar o git?) e melhorar o texto. As explicações estão ruins.

### Introdução

Aqui você encontra separadamente o nosso SDK, que é uma base geral contendo o material necessário para rodar as nossas modificações e criar tudo o que se quiser, e os arquivos de _Client.*_ com _hl.*_, que são as nossas bibliotecas alteradas e normalmente contendo os últimos commits (os asteriscos significam "dll" no caso do Windows e "so" no do Linux).

O objetivo dessa seção é tornar a produção mais leve e democrática.

## Download

### [Hu3-Life SDK](https://www.dropbox.com/sh/3s7h605zd8w2muj/AABEwlGMf3Kn4BJYAnhmg5U0a?dl=0)
[[https://i.imgur.com/SowWnfE.png]]
- É um kit de desenvolvimento para o Half-Life organizado por nós, contendo:
  - Ferramentas para todas as áreas do jogo;
  - Muitos links;
  - Diversos tutoriais que nós mesmos escrevemos;
  - Packs;
  - Padrões;
  - Uma linda imagem de divulgação (essa logo acima);
  - Um arquivo LEIAME.
- Inclui o Hu3-Life_GitHub, que modifica o [HLEnhanced-Game](https://github.com/SamVanheer/HLEnhanced-Game) da seguinte forma:
  - as nossas bibliotecas (atualizadas de vez em quando);
  - as configuração do Hu3-Life;
  - motd ligado;
  - ícones personalizados de desktop e na biblioteca do Steam;
  - um menu com música e fundo diferenciados;
  - adaptações de menus para o modo cooperativo;
  - algumas texturas extras;
  - alguns sprites extras;
  - versões capadas de alguns modelos únicos do Hu3-Life;
  - alguns sons do Hu3-Life;
  - o sample.wad;
  - nosso decals.wad; 
  - todos os nossos mapas de testes;
  - a pasta renomeada para "Hu3-Life_GitHub"; e
  - outros arquivos corretamente renomeados.

### [Client.*](https://www.dropbox.com/sh/b2hytbqn7h4p5aa/AACGXXyLMHJlzEryGOjHEPsJa?dl=0) e [hl.*](https://www.dropbox.com/sh/0a8b4cmslcwk9xk/AACBQFQQUtnZl_UHqKMxFpwfa?dl=0)
- São as bibliotecas do Hu3-life na nossa pasta privada "Conteúdo em Avaliação", onde:
  - normalmente incluímos todas as nossas alterações [listadas aqui](https://github.com/xalalau/H3LEnhanced/wiki/Nossas-Altera%C3%A7%C3%B5es);
  - há a chance de termos dado merge na master do HLEnhanced.

## Instalação

1) Tenha o Half-Life 1 comprado e instalado no Steam;
2) Mova ou copie a pasta "Hu3-Life_GitHub" de dentro do SDK para ".../steamapps/common/Half-Life";
3) Coloque o client.* dentro de ".../Half-Life/Hu3-Life_GitHub/cl_dlls";
4) Coloque o hl.* dentro de ".../Half-Life/Hu3-Life_GitHub/dlls";
5) Reinicie o Steam;
6) O mod estará listado na biblioteca e pronto para uso.

## Atualizando

Os arquivos client.* e hl.* costumam ser atualizados quando terminarmos de enviar uma série de commits que consideramos mais estáveis, portanto mantenha-se alerta às nossas atividades e renove-os no seu PC quando puder. Não deixe de baixar Hu3-Life_GitHub do SDK e trocar o seu de vez em quando também, pois conforme o mod avança novos arquivos passam a ser necessários e por isso adicionados.

## Colabore

Uma das razões de estarmos disponibilizando todo esse material é para que as pessoas possam testar as nossas modificações e nos ajudar a melhorá-las. Sinta-se à vontade para clonar o repositório, fazer edições, compilar, nos enviar mudanças... E lembre-se de que a festa de verdade ainda não é aqui!
