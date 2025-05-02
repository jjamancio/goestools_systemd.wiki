Pré-requisito: 

Para instalar o goestools é necessário um sistema Linux.

**Etapas**

1. Instalação das dependências do sistema

A linha de comando a seguir deve funcionar em sistemas Ubuntu, Raspbian e Debian.

> 

`sudo apt-get install -y \  
  build-essential \  
  cmake \  
  git-core \  
  libopencv-dev \  
  libproj-dev \  
  zlib1g-dev`

2. Instalação do goestools

`git clone --recursive https://github.com/pietern/goestools
 cd goestools
 mkdir build
 cd build
 cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
 make
 make install`

Os binários do goestools estão disponíveis em /usr/local/bin .

Referência das etapas 1 e 2 [Doc oficial Goestools](https://pietern.github.io/goestools/installation.html)

3. Arquivos de configurações do Goestools

Para receber as imagens dos satélites Goes, serão utilizados dois arquivos de configuração:

* goesrecv.conf
* goesproc-goesr.conf

Não há um path obrigatório para manter esses arquivos de configuração.
Os procedimentos a seguir sugerem a instalação desses arquivos no diretório /etc/goestools .

4. Instalação dos arquivos de configurações

`cd ~ \
 git clone https://github.com/jjamancio/goestools_systemd.git \
 cd goestools_systemd \
 sudo mkdir /etc/goestools \
 sudo cp *.conf /etc/goestools`

