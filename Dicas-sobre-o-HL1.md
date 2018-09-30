# Estrutura de pastas

No explorador da solução não são todos os itens que nos interessam. A seguir está uma lista de locais importantes e algumas coisas que vocês podem encontrar dentro deles:

- **Cliente**: "*client/game/client*"
   - HUD;
   - Câmera;
   - Input
   - ...
- **Compartilhado**: "*client/game/shared*" ou "*hl/game/shared*" (são a mesma pasta)
   - Armas;
   - Importantes definições de jogador;
   - ...
- **Servidor**: "*hl/game/server*"
   - Regras de jogo;
   - Save, load;
   - Quase todas as entidades usadas em mapas (como NPCs);
   - Controles de física, decalques, sprites...;
   - Definições de danos, amizade, cheiro...;
   - ...

Há muito código distribuído entre os escopos e às vezes passando por todos eles, então fica difícil determinar exatamente o que está aonde. Você vai ter que explorar os arquivos. Aliás, nós da equipe do Hu3 *não sabemos* de boa parte do que tem aí.

# Console outputs

Essa é a função para imprimir mensagens no console pelo código:
```C++
ALERT(at_console, "minha mensagem igual printf: %d, %s, %c\n", inteiro, array, caractere);
```

Para ver mais outputs, inicie o HL com o parâmetro:
```
-dev
```
Ou, antes de carregar um mapa, escreva no console:
```
developer 1
```
Se você quiser salvar todos os outputs do console para o arquivo "console.log" na pasta raiz do HL, inicie o jogo com o parâmetro:
```
-condebug
```
E para ver o máximo de outputs possível, inicie o jogo compilado em modo de depuração.