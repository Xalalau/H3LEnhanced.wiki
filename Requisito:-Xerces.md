Xerces-c é uma biblioteca para leitura de arquivos xml, um requisito do Hu3-Life! Nós já a incluímos prontas nas pastas do mod mas decidimos deixar aqui bem claras as instruções de compilação para que não haja confusões no futuro, no caso de ser necessário refazer o arquivo.

**Nota**: nós realizamos a compilação do Xerces-c no Mac através do nosso [sistema de build automático](https://github.com/Xalalau/H3LEnhanced/blob/master/.travis.yml). Não fornecemos tutoriais para esse caso.

# Requerimentos

- [CMake](https://cmake.org/) 3.11.4 ou superior instalado (_Exige que a opção "**Add CMake to the system PATH for all users**" tenha sido marcada durante a instalação em Windows! No Linux é só usar o executável "**cmake**" que vem dentro da pasta **bin**_);
- [Xerces-c](http://archive.apache.org/dist/xerces/c/3/sources/xerces-c-3.2.0.zip) versão 3.2.0;
- Os compiladores usados foram o [Visual Studio Community Edition 2017](https://www.visualstudio.com/downloads/) no Windows e o gcc-7 e g++-7 no Linux;
- No Linux não tente compilar o Xerces-c em uma partição NTFS! Faça o procedimento em uma EXT4 ou semelhante.

# Compilação

1. Crie essa pasta com suas subpastas:

- xercesc
  - build
  - src
  - install

1. Extraia o Xerces-c em **src** (todo o conteúdo diretamente);

1. Abra o Prompt de comando ou Terminal, vá até a pasta **build** usando o comando *cd* e configure o projeto com os comandos a seguir mudando as versões de compilador e pastas conforme o que você tem instalado:

- No Windows:
```batch
cd "C:/xercesc/build"
cmake -G"Visual Studio 15 2017" -T"v141" -DCMAKE_INSTALL_PREFIX="C:/xercesc/install" -DBUILD_SHARED_LIBS=OFF -DCMAKE_USER_MAKE_RULES_OVERRIDE="C:/H3LEnhanced/cmake/c_flags_overrides.cmake" -DCMAKE_USER_MAKE_RULES_OVERRIDE_CXX="C:/H3LEnhanced/cmake/cxx_flags_overrides.cmake" "C:/xercesc/src"
```

- No Linux:
```bash
cd "/uma_pasta/xercesc/build"
cmake -DCMAKE_INSTALL_PREFIX="/uma_pasta/xercesc/install" -DCMAKE_CXX_COMPILER="/usr/bin/g++-7" -DCMAKE_C_COMPILER="/usr/bin/gcc-7" -DCMAKE_CXX_FLAGS="-w -m32" -DCMAKE_C_FLAGS="-w -m32" -DBUILD_SHARED_LIBS=OFF -Dtranscoder=iconv "/uma_pasta/xercesc/src"
```

1. Dê build no projeto:
```bash
cmake --build . --clean-first --config Release
```

1. Mova a biblioteca e seus arquivos para na pasta **install**:
```bash
cmake --build . --target install --config Release
```

1. Na pasta **install**, delete as pastas **bin** e **share**, que são desnecessárias;

Pronto! Volte para o guia principal de compilação e depuramento do Hu3-Life.


---

# RASCUNHO

Evitar o erro "*XercesCConfig.cmake, version: 3.2.0 (32bit)*" durante CMake no H3LEnhanced:

Abra o XercesCConfigVersion.cmake e mude
```
  set(PACKAGE_VERSION "${PACKAGE_VERSION} (${installedBits}bit)")
  set(PACKAGE_VERSION_UNSUITABLE TRUE)
```
para
```
  set(PACKAGE_VERSION "${PACKAGE_VERSION}")
  set(PACKAGE_VERSION_UNSUITABLE FALSE)
```