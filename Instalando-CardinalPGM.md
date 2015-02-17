##1. Requisitos previos##

Antes de instalar CardinalPGM, se requiere tener una versión reciente de [SportBukkit](https://github.com/OvercastNetwork/SportBukkit). Tu también puedes compilar SportBukkit por ti mismo desde el código o descargarlo [aquí] (https://build.oc.tc/job/SportBukkit/). Solo elige la versión más reciente de sportbukkit-1.7.10*.jar.

**Nota:** SportBukkit es requerido ya que CardinalPGM usa características de la API que no están en Bukkit o Spigot.

##2. Consiguiendo Cardinal##
En el tiempo que estoy escribiendo esto, no hay disponible descargas públicas de CardinalPGM. De todas maneras, construir Cardinal desde el código para propósitos de prueba es recomendado.

###Consiguiendo el código###

CardinalPGM está organizado en GitHub, entonces Cardinal puede ser clonado via git. Para clonar Cardinal via Git, los usuarios de Windows pueden instalar [esto](http://git-scm.com/). Los usuarios de Linux pueden instalar Git desde sus repositorios estándares. Para clonar, en el terminal (GitBash en Windows) escribe git clone https://github.com/twizmwazin/CardinalPGM.git. El codigo sera localizado en una nueva carpeta llamada CardinalPGM.

###Construyendo con Maven###

CardinalPGM es un proyecto Maven, entonces Maven 3.x es requerido para construir CardinalPGM. Información detallada de la instalación de Maven puede ser encontrada [aquí](http://maven.apache.org/). Una vez que Maven esté instalado, corre mvn clean install en el directorio de la raíz del proyecto.
CardinalPGM será automáticamente construído, el archivo finalizado será encontrado en target/, llamado CardinalPGM-1.x-*.jar
No uses la versión con el prefijo original. Pon el jar compilado en la carpeta plugins/ de tu server SportBukkit.

**Nota:** Instalar Maven en Windows tal vez sea encontrado difícil por muchos usuarios. Si tú eres un usuario de Windows, un modo de compilación alternativa sería instalando Maven en un Linux VM.

##3. Consiguiendo Mapas y Configurando una Rotación Default##

Cardinal no puede funcionar correctamente sin un rotation.txt y un repositorio de mapas, localizado en maps/. Un recurso útil para adquirir mapas puede ser encontrado [aquí](https://oc.tc/forums/topics/5394a1fd67d522c6ec004b15). El mapa también requerirá un archivo map.xml. Los archivos XML para todos los mapas de Overcast pueden ser encontrados en [maps.oc.tc](https://maps.oc.tc/) Una vez que el repositorio de mapas tenga al menos un mapa, crea un archivo llamado rotation.txt en el directorio raíz del server. En el archivo de rotación, agrega el nombre del mapa. Cada mapa en el archivo de rotación debería tener su propia línea.

##Videotutorial en español##
Si después de leer este tutorial sigues sin entender algún paso, por favor, mírate [**éste**](https://www.youtube.com/watch?v=zy_ybAN4shM&list=UUMIT1UPiGrre1zA9_vH-eVQ) tutorial en español.
