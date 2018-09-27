Xerces-c é uma biblioteca para leitura de arquivos xml, um requisito do Hu3-Life! Nós já a incluímos prontas nas pastas do mod mas decidimos deixar aqui bem claras as instruções de compilação para que não haja confusões no futuro, no caso de ser necessário refazer o arquivo.

# Requerimentos

- [CMake](https://cmake.org/) 3.11.4 ou superior instalado (_Exige que a opção "**Add CMake to the system PATH for all users**" tenha sido marcada durante a instalação em Windows! No Linux é só usar o executável "**cmake**" que vem dentro da pasta **bin**_);
- [Xerces-c](http://archive.apache.org/dist/xerces/c/3/sources/xerces-c-3.2.0.zip) versão 3.2.0;
- No caso do Windows nós vamos usar o compilador do [Visual Studio Community Edition 2017](https://www.visualstudio.com/downloads/);
- No Linux nós vamos usar o gcc-7 e g++-7.

**Nota**: não tente compilar o Xerces-c em uma partição **NTFS**! Faça o procedimento em uma **EXT4** ou semelhante.

# Compilação

1. Crie as pastas:

- xercesc
  - build
  - src
  - install

2. Extraia o Xerces-c em **src** (todo o conteúdo diretamente);
3. Abra o Prompt de comando ou Terminal e vá até a pasta **build** usando o comando *cd*. Nas seções seguintes você vai por mais comandos.

4. Configure o projeto com os comandos a seguir mudando as pastas e versões de compilador conforme o que você tem instalado:

- No Windows:
```batch
cmake -G"Visual Studio 15 2017" -T"v141" -DCMAKE_INSTALL_PREFIX="E:/Jogos/Hu3-Life/xercesc/install" -DBUILD_SHARED_LIBS=OFF -DCMAKE_USER_MAKE_RULES_OVERRIDE="E:/Jogos/Hu3-Life/H3LEnhanced/cmake/c_flags_overrides.cmake" -DCMAKE_USER_MAKE_RULES_OVERRIDE_CXX="E:/Jogos/Hu3-Life/H3LEnhanced/cmake/cxx_flags_overrides.cmake" "E:/Jogos/Hu3-Life/xercesc/src"
```

- No Linux:
```bash
cmake -DCMAKE_INSTALL_PREFIX="/silo_w/Hu3-Life/xercesc/Linux/install" -DCMAKE_CXX_COMPILER="/usr/bin/g++-7" -DCMAKE_C_COMPILER="/usr/bin/gcc-7" -DCMAKE_CXX_FLAGS="-w -m32" -DCMAKE_C_FLAGS="-w -m32" -DBUILD_SHARED_LIBS=OFF -Dtranscoder=iconv "/silo_w/Hu3-Life/xercesc/Linux/src"
```

5. Dê build dos arquivos:
```bash
cmake --build . --clean-first
```

6. Instale na pasta **install**:
```bash
cmake --build . --target install
```

7. Na pasta **install**, delete as pastas **bin** e **share**, pois elas são inúteis para nós e ocupam espaço desnecessário com muitos arquivos;

Pronto! As instruções de como usar essas bibliotecas no mod estão no tutorial principal de compilação e depuramento do Hu3-Life.
