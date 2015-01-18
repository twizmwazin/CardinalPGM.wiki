### 1. Requisitos previos

Antes de instalar CardinalPGM, es requerido tener minecraft corriendo una construccion reciente de [SportBukkit](https://github.com/OvercastNetwork/SportBukkit). Tu tambien puedes construir SportBukkit por ti mismo desde el codigo o descargarlo aqui. Solo elige la version mas reciente de sportnukkit-1.7.10*.jar.

**Nota:** SportBukkit es requerido ya que CardinalPGM usa caracteristicas de la API que no estan en Bukkit o Spigot.

### 2. Consiguiendo Cardinal
En el tiempo que estoy escribiendo esto, no hay disponible descargas publicas de CardinalPGM. de todas maneras, construyendo cardinal desde el codigo para propositos de prueba es recomendado.

### Consiguiendo el codigo

CardinalPGM esta organizado en GitHub, entonces Cardinal puede ser clonado via git. Para clonar Cardinal via Git, los usuarios de Windows pueden instalar [esto](http://git-scm.com/). Los usuarios de Linux pueden instalar Git desde sus repositorios estandares. Para clonal, en el terminal (GitBash en Windows) escribe git clone https://github.com/twizmwazin/CardinalPGM.git. El codigo sera localizado en una nueva carpeta llamada CardinalPGM.

### Construyendo con Maven

CardinalPGM es un projecto Maven, entonces Maven 3.x es requerido para construir CardinalPGM. Informacion detallada de la instalacion de Maven puede ser encontrada [aqui](http://maven.apache.org/). Una vez que Maven esta installado, corre mvn clean install en el directorio de la raiz del projecto.
CardinalPGM sera automaticamente construido, el archivo finalizado sera encontrado en target/, llamado CardinalPGM-1.x-*.jar
No uses la version con el prefijo original. Pone el jar compilado en la carpeta plugins/ de tu SportBukkit server.

**Nota:** Installando Maven en Windows tal vez sea encontrado dificil por muchos usuarios. Si tu eres un usuario de Windows, un modo de compilacion alternativa seria instalando Maven en un Linux VM.

### 3. Consiguiendo Mapas y Configurando una Rotacion Default

Cardinal no puede funcionar correctamente sin una rotation.txt y un repositorio de mapas, localizado en maps/. Un util recurso para adquirir mapas puede ser encontrado [aqui](https://oc.tc/forums/topics/5394a1fd67d522c6ec004b15). El mapa tambien adquirira un archivo mapa.xml. Los archivos XML para todos los mapas de Overcast pueden ser encontrados en [maps.oc.tc](https://maps.oc.tc/) Una vez que el repositorio de mapas tiene al menos un mapa, crea un archivo llamado rotation.txt en el directorio raiz del server. En el archivo de rotacion, agrega el nombre del mapa. Cada mapa en el archivo de rotacion deberia tener su propia linea.