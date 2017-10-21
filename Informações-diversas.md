Esta função exibe diversas informações do seu sistema, ou de sistemas remotos.

* **Informações de rede**: Como o nome já diz esta função exibe informações sobre a rede na qual você está conectado, se for uma rede WI-FI será exibido o nome e a senha, além de outras informações úteis.

* **Informações do sistema**: Exibe informações que vão desde sua placa de vídeo até a sua memória RAM, e claro exibe informações do HD também.

* **Informações do kernel**: Exibe algumas informações sobre o kernel do seu sistema.

* **Arquitetura do processador**: Útil para quem não possuí experiência com sistema Unix, serve para mostrar qual arquitetura se processador possuí, 64bits ou 32bits.

* **Serviços e portas**: Esta função exige que você tenha o `nmap` instalado em sua máquina, caso não tenha ela se encarregará de instala-lo. Serve para exibir informações sobre serviços que estão rodando na sua máquina.

* **Verificar serviço de um host remoto**: Exige que você tenha o `netcat`instalado. Serve para conferir se determinada porta está aberta num host remoto, porém lembrando que ele não faz uma varredura e sim exibe informação se uma porta setada por você está aberta.

* **Verificar vulnerabilidades do sistema**: Exige que você tenha o `debsecan`instalado. Realizará uma busca por malwares presentes na sua máquina.
* **Obter geolocalização de um IP**: Exige que você tenha o `lynx` instalado. Como o nome já diz, esta função irá exibir a latitude e longitude, além de informações extras de on um determinado host se localiza.

* **Exibir o máximo de informações da distro**: Exige que você tenha o `lynis` instalado. Irá exibir diversas informações de suas distro, esta é a função mais completa para isto.

* **Previsão do tempo**: Irá exibir a previsão do tempo para todo o Brasil.

* **Obter IP de um site**: Função que foca em iniciantes na qual serve para exibir o endereços ip de um site, por exemplo e você digitar: http://knifesystem.com.br será impresso o IP desta URL.

Lembrando que este menu também irá mostrar seu endereço IP externo caso esteja conectado a rede. As vezes o script não consegue obter conexão com a internet e exiba a mensagem de não conectado, para corrigir isso basta reiniciar o script.