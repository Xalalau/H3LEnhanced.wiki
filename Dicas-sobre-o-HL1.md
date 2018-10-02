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

Essa é a função para imprimir mensagens no console:
```C++
ALERT(at_console, "minha mensagem igual printf: %d, %s\n", inteiro, array);
```

Para ver mais outputs, inicie o HL com o parâmetro:
```
-dev
```
Ou, antes de carregar um mapa, escreva no console:
```
developer 1
```
Se você quiser salvar todo o texto para o arquivo "console.log", na pasta raiz do HL, inicie o mod com o parâmetro:
```
-condebug
```
E para ver o máximo de outputs possível, inicie o jogo pelo modo de depuração.

# Erro "Client.dll was not found" ou "hl.dll was not found"
**(Nas outras plataformas aparece como _.so_ ou _.dylib_)**

RASCUNHO

Lembrete: adicionar a imagem final na seção CMake do Windows

Até agora, na nossa experiência, esse ocorre quando uma dessas bibliotecas não consegue encontrar alguma de suas dependências.


LD_LIBRARY_PATH=".steam/bin32/steam-runtime/i386/usr/lib/i386-linux-gnu" ldd '.steam/steam/steamapps/common/Half-Life/Hu3-Life/cl_dlls/client.so' | grep "not found"

LD_LIBRARY_PATH=".steam/bin32/steam-runtime/i386/usr/lib/i386-linux-gnu" ldd '.steam/steam/steamapps/common/Half-Life/Hu3-Life/dlls/hl.so' | grep "not found"

Conserto rápido:
Criar pasta [...]/common/lib/public, onde public é um symlink para []/common/Half-Life