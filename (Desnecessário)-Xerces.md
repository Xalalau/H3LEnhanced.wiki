<h1>Rascunho</h1>
<b>Tiramos essa dependência do mod, não é mais necessário compilar o Xerces!! Porém este guia está mantido para ajudar os outros e para garantir nosso futuro caso voltemos atrás.</b>

<hr/>

Xerces-c é uma biblioteca para leitura de arquivos xml, um requisito do Hu3-Life! Ela precisa ser compilada em modo release quando o H3LEnhanced for release, ou debug para debug.

**Nota**: realizamos a compilação do Xerces-c no Mac através do nosso [sistema de build automático](https://github.com/Xalalau/H3LEnhanced/blob/master/.travis.yml). Não fornecemos tutoriais para esse caso.

[//]: # (# Poupar tempo)

[//]: # (Para poupar tempo, achamos melhor deixar disponíveis para baixar algumas versões já compiladas dessa biblioteca tanto em modo release quanto debug:)

[//]: # (- [Para Windows]---https://www.dropbox.com/s/n7foyxnwti9vdtf/Xerces-c_3.2.0_windows.7z?dl=0---, gerada pelo VS 2017 no Windows 7; e)
[//]: # (- [Para Linux]---#--- ---removida temporariamente devido problemas---.)

[//]: # (Para ser claro, se você fizer o download aqui não será necessário seguir adiante neste guia. É só extrair os arquivos no sistema e usar. Contudo, agora você vai ter que escolher entre as pastas **Debug** ou **Release** ao invés de **install** no guia de compilação do H3LEnhanced, essa é a única diferença.)

[//]: # (----)

# Requerimentos

- [CMake](https://cmake.org/) 3.11.4 ou superior instalado (_Exige que a opção "**Add CMake to the system PATH for all users**" tenha sido marcada durante a instalação em Windows! No Linux é só usar o executável "**cmake**" que vem dentro da pasta **bin**_);
- [Xerces-c](http://archive.apache.org/dist/xerces/c/3/sources/xerces-c-3.2.0.zip) versão 3.2.0;
- Os compiladores usados foram o padrão do [Visual Studio Community Edition 2017](https://www.visualstudio.com/downloads/) no Windows e o gcc-7 e g++-7 no Linux;
- No Windows, estamos usando o VS 2017. Se você estiver com o VS 2015, faça ajustes no comando de build do passo 3;
- No Linux, não tente compilar o Xerces-c em uma partição NTFS! Faça o procedimento em uma EXT4 ou semelhante;
- No Linux, instale as bibliotecas **libcurl4-openssl-dev**, **libicu-dev** e **libpthread-stubs0-dev** para 32 bits:
```bash
sudo apt install libcurl4-openssl-dev:i386 libicu-dev:i386 libpthread-stubs0-dev:i386 gcc-multilib g++-multilib
```

# Compilação

1. Crie essa pasta com suas subpastas:

- xercesc
  - build
  - src
  - install

2. Extraia o Xerces-c em **src** (todo o conteúdo diretamente);

3. Abra o Prompt de comando ou Terminal, vá até a pasta **build** usando o comando *cd* e configure o projeto com os comandos a seguir mudando as versões de compilador e pastas conforme o que você tem instalado:

- No Windows:
```batch
cd "C:\xercesc\build"
cmake -G"Visual Studio 15 2017" -T"v141" -DCMAKE_INSTALL_PREFIX="C:\xercesc\install" -DBUILD_SHARED_LIBS=ON -DCMAKE_USER_MAKE_RULES_OVERRIDE="C:\H3LEnhanced\cmake\c_flags_overrides.cmake" -DCMAKE_USER_MAKE_RULES_OVERRIDE_CXX="C:\H3LEnhanced\cmake\cxx_flags_overrides.cmake" "C:\xercesc\src"
```

- No Linux:
```bash
cd "/uma_pasta/xercesc/build"
cmake -DCMAKE_INSTALL_PREFIX="/uma_pasta/xercesc/install" -DCMAKE_TOOLCHAIN_FILE="/uma_pasta/H3LEnhanced/cmake/Linux_32bit_toolchain.cmake" -DCMAKE_CXX_COMPILER="/usr/bin/g++-7" -DCMAKE_C_COMPILER="/usr/bin/gcc-7" -DCMAKE_CXX_FLAGS="-w -m32" -DCMAKE_C_FLAGS="-w -m32" -DBUILD_SHARED_LIBS=ON -Dtranscoder=iconv "/uma_pasta/xercesc/src"
```

4. Dê build no projeto com:
```bash
cmake --build . --clean-first --config Release
```
ou
```bash
cmake --build . --clean-first --config Debug
```

5. Mova a biblioteca e seus arquivos para na pasta **install**:
```bash
cmake --build . --target install --config Release
```
ou
```bash
cmake --build . --target install --config Debug
```

[//]: # (6. Na pasta **install**, delete as pastas **bin** e **share**, que são desnecessárias;)

Pronto! Volte para o guia principal de compilação e depuramento do Hu3-Life.
