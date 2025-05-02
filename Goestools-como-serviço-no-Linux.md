# Pré-requisito: 

Para instalar o goestools é necessário um sistema Linux.

Se o goestools estiver instalado conforme a documentação oficial (etapas 1 e 2 desta Wiki), você pode seguir diretamente para a etapa 3.

# Etapas

**1. Instalação das dependências do sistema**

A linha de comando a seguir deve funcionar em sistemas Ubuntu, Raspbian e Debian. 

```
sudo apt-get install -y \
  build-essential \
  cmake \
  git-core \
  libopencv-dev \
  libproj-dev \
  zlib1g-dev
```  

**2. Instalação do goestools**

```
  git clone --recursive https://github.com/pietern/goestools
  cd goestools
  mkdir build
  cd build
  cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
  make
  make install
```  

Os binários do goestools estão disponíveis em /usr/local/bin .

Referência das etapas 1 e 2 estão disponíveis na [Documentação oficial do Goestools](https://pietern.github.io/goestools/installation.html)

**3. Arquivos de configurações do Goestools**

Para receber as imagens dos satélites Goes, serão utilizados dois arquivos de configuração:

* goesrecv.conf
* goesproc-goesr.conf

Não há um path obrigatório para manter esses arquivos de configuração.
Os procedimentos a seguir sugerem a instalação desses arquivos no diretório /etc/goestools .

**4. Instalação dos arquivos de configurações**

```
 cd ~
 git clone https://github.com/jjamancio/goestools_systemd.git
 cd goestools_systemd
 mkdir -p /home/pi/dados/goesdata
 sudo mkdir /etc/goestools
 sudo cp *.conf /etc/goestools
```
**4.1 Ajustes no arquivo goesrecv.conf**

O arquivo goesrecv.conf disponibilizado está configurado para utilizar o dongle USB RTL-SDR V3. 
Caso seja utilizado um dongle diferente, deverá ser alterado neste arquivo **todas** as entradas rtlsdr para airspy (por exemplo).

Exemplo:

**De: rtlsdr**
```
[demodulator]
mode = "hrit"
source = "rtlsdr"
```
**Para: airspy**

```
[demodulator]
mode = "hrit"
source = "airspy"
```

**4.2 Ajustes no arquivo goesproc-goesr.conf**

O arquivo goesproc-goesr.conf não precisa de ajustes.


**5. Instalando os arquivos de serviço systemd (unit files)**

```
 cd ~
 cd goestools_systemd
 sudo cp *.service /etc/systemd/system
 sudo chmod 644 /etc/systemd/system/goesrecv.service
 sudo chmod 644 /etc/systemd/system/goesproc.service
 sudo systemctl daemon-reload
 sudo systemctl enable --now goesrecv.service
 sudo systemctl enable --now goesproc.service
```

**6. Verificando o status dos serviços**

Goesrec:

```
 sudo systemctl status goesrecv.service
```
Goesproc:

```
 sudo systemctl status goesproc.service
```
