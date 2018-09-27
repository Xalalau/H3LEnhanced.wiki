Xerces-c é um requisito para o Hu3-Life! Ele já está nas nossas pastas do mod mas precisamos deixar aqui bem claras as instruções de compilação - principalmente para os usuários de Linux que vierem a ter algum problema de compatibilidade, pois utilizamos o Ubuntu 16.04 e 18.04 como base.

# Requerimentos

- [CMake](https://cmake.org/) 3.11.4 ou superior instalado (_Marque "**Add CMake to the system PATH for all users**" durante a instalação!_);
- [Xerces-c](http://archive.apache.org/dist/xerces/c/3/sources/xerces-c-3.2.0.zip) versão 3.2.0;
- No caso do Windows nós vamos usar o compilador do [Visual Studio Community Edition 2017](https://www.visualstudio.com/downloads/);
- No Linux nós vamos usar o gcc-7 e g++-7.

**Nota**: não tente compilar o Xerces-c em uma partição NTFS! Faça o procedimento em uma EXT4 ou semelhante.

# Procedimentos e compilação

1. Crie as pastas:

- xercesc
  - build
  - src
  - install

2. Extraia o Xerces-c em **src** (todo o conteúdo diretamente);
3. Abra o Prompt de comando ou Terminal e vá até a pasta **build** usando o comando *cd*. Nas seções seguintes você vai por mais comandos.

4. Configure o projeto: leia os comandos a seguir e mude as pastas conforme elas existirem no seu computador:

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

6. Instale na pasta install:
```bash
cmake --build . --target install
```

7. Na pasta **install** delete as pastas **bin** e **share**, pois elas são inúteis para nós e ocupam espaço desnecessário com muitos arquivos;

Pronto! As instruções de como usar essas bibliotecas no mod estão no tutorial principal de compilação e depuramento.
