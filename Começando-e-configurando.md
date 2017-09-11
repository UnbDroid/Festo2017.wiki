#Começando

O Robotino é um robô criado pela [Festo](http://www.festo-didactic.com/int-en/services/robotino/?fbid=aW50LmVuLjU1Ny4xNy4zNC4xMTY4) para ajudar no ensino da robótica. O Robotino do laboratório é a 1 versão e foi produzido em 2007. O [manual](https://github.com/UnbDroid/Festo2016/blob/master/CD/544305_Robotino_DEEN.pdf) se encontra na pasta CD no github. 

Ele pode ser programado através de um software próprio, o [Robotino View](http://www.festo-didactic.com/int-en/services/robotino/programming/robotino-view/?fbid=aW50LmVuLjU1Ny4xNy4zNC4xNDI2), ou então através de uma gama de [outras linguagens](http://www.festo-didactic.com/int-en/services/robotino/programming/?fbid=aW50LmVuLjU1Ny4xNy4zNC4xNDI1). 

A linguagem escolhida para programação foi [c++](http://wiki.openrobotino.org/index.php?title=Cpp). Para poder usá-la existe uma API. Versões mais novas utilizam a [RobotinoAPI2](http://wiki.openrobotino.org/index.php?title=API2), porém o Robotino versão antiga e é compatível apenas com a [OpenRobotinoAPI](http://wiki.openrobotino.org/index.php?title=OpenRobotinoAPI). A documentação dessa API pode ser encontrada [aqui](http://doc.openrobotino.org/documentation/OpenRobotinoAPI/1/doc/).

Além disso, existe um [simulador](http://www.festo-didactic.com/int-en/learning-systems/software-e-learning/robotino-sim-view/robotino-sim.htm?fbid=aW50LmVuLjU1Ny4xNy4xOC4xMjE5LjczMjg) que funciona com o Robotino View, e com a OpenRobotinoAPI. Agora será ensinado algumas maneiras de instalar a API, como configurar corretamente e como rodar o código tanto no robô como no simulador.

#Instalando a API
Serão ensinadas 2 maneiras de instalar a API, uma simplesmente usando uma maquina virtual já pronta, e outra instalando do zero. Uma recomendação é utilizar o [Ubuntu 12.04 LTS](http://www.ubuntu.com/download/alternative-downloads). Mas é necessário, **independente da versão do Ubuntu**, que ele seja de **32 bits**.

*A API também pode ser instalada no Windows, mas esse tipo de instalação não será abordada aqui (talvez algo para se fazer no futuro)*

##Método 1
1. Primeiramente deve-se instalar uma máquina virtual de sua preferência. Recomenda-se utilizar a da [Oracle Virtual Box](https://www.virtualbox.org/). 
2. Depois basta importar a máquina virtual [aqui](https://drive.google.com/open?id=0B-miZmAunwnvT2hhcGZPSzVyNUk) presente.
Pronto, agora é só importar ela para o Oracle Virtual Box (ou outra de sua preferência). Ela já está toda pronta e configurada para uso.

*A senha da máquina é 123456*

##Método 2
1. Baixar o [OpenRobotinoAPI](http://doc.openrobotino.org/download/packages/OpenRobotino1-1.8.32-Linux.deb), ou versão mais atual [aqui](http://wiki.openrobotino.org/index.php?title=Downloads#openrobotino_api). *Lembre-se que o seu sistema operacional deve ser 32 bits, e que a API2 não funciona nem no simulador e nem no robô do laboratório.*
2. Ir até o arquivo .deb que foi baixado e clicar duas vezes nele
3. Seguir os passos para instalação. Algumas observações:

* 3.1. Ele deve avisar que o pacote é inseguro. Escolha ignorar e instalar.

* 3.2. Em versões posteriores ao 12.04, é possível que após a instalação, pareça que nada aconteceu, portanto, continue tentando instalar até a pasta /usr/local/OpenRobotinoAPI exista. Para verificar isso digite:
`cd /usr/local/OpenRobotinoAPI`

Pronto, agora a API está instalada no seu computador.

#Compilando
Se estiver usando a máquina virtual fornecida, basta rodas make nos exemplos na pasta ~/Documentos/examples/c++.

Para compilar, basta utilizar o comando make e o compilador g++. Se eles não tiverem instalados no computador digite:

`sudo apt-get install g++ make`

Como exemplo, será utilizado os exemplos que vem com a API. Copie os exemplos para uma pasta que você possa editar.

`cp /usr/local/OpenRobotinoAPI/1/examples/ /seu/novo/destino/examples/`

Dentro da pasta examples, que você criou, vá para o exemplo c++ circle

`cd c++/circle/`

O Makefile presente no exemplo necessita de uma variável do sistema chamada OPENROBOTINOAPI_DIR, ela provavelmente não existe no seu sistema, portanto, é necessário criá-la. Isso se faz da seguinte maneira:

`export OPENROBOTINOAPI_DIR=/usr/local/OpenRobotinoAPI`

Para não ter que digitar isso toda vez que abrir o terminal, va para `cd ~`(Não esteja logado como su), e adicione no final do arquivo .bashrc `gedit .bashrc`(Ou editor da sua escolhe) o comando acima.

Pronto, agora é só voltar para a pasta do exemplo do círculo e digitar `make`.

# Código para examinar

Nesse [link](http://svn.openrobotino.org/trunk/openrobotino1/lib/rec/robotino/) tem os código da API