Para instalar o script você deve ter os seguintes pacote instalados em sua máquina, lembrando que o script funciona apenas em derivados Debian.

```
pv - Comando usado para criar barras de progresso.
wget - Comando usado para realizar download de arquivos.
curl - ferramenta para transferência de dados com sintaxe URL.
nmap - Um porscan completo.
pgp - Sistema de criptografia avançado.
Zenity - Usado para criar interfaces gráficas no shell.
```

Veja abaixo como instalar cada um deles:

### Instalando o PV
Abra o seu terminal e digite:

```sudo apt-get install pv```

### Instalando o WGET
Este deve vir por padrão em sua máquina, mas caso no venha para instala-lo basta digitar no terminal:

```sudo apt-get install wget```

### Instalando o CURL
Este também deverá vir por padrão, mas cao não venha abra seu terminal e digite:

```sudo apt-get install curl```

### Instalando o NMap
Basta digitar no terminal:

```sudo apt-get install nmap```

### Instalando o PGP
Para isso rode os seguintes comandos:

```
sudo apt-get install gnupg
sudo apt-get install rng-tools
sudo sed -i -e 's|#HRNGDEVICE=/dev/hwrng|HRNGDEVICE=/dev/urandom|' /etc/default/rng-tools
sudo service rng-tools start
```

Estes comandos estão descritos na [documentação do NSRC](https://nsrc.org/workshops/2014/btnog/raw-attachment/wiki/Track3Agenda/2-1-1.pgp-lab.html#installation-and-use).

### Instalando o Zenity
Este também é simples de instalar basta digitar:

```sudo apt-get install zenity```

### Instalando o Knife System

Depois de [fazer o download](https://github.com/anony000/knife_system/releases/download/KSv3.5-beta/knifesystem.deb) do mesmo, abra o terminal e acesse a pasta onde o script se encontra. Logo após isto digite:

```
sudo dpkg -i knifesystem.deb
```

Este comando irá instalar o KS com sucesso caso todas as dependências descritas acima estiverem resolvidas.

### Como usa-lo?

Para abrir o Knife System, basta você ir no menu > acessórios > Knife System, ou se preferir pode abrir via linha de comando, digitando `knife`.