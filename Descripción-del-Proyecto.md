**1.	Certificación Académica**

**1.1.	Definición**

La certificación académica se utiliza para verificar el aprendizaje de una persona, sirviendo como una evidencia, como se representa en la figura 1.
 

**1.2.	Ontología de una Certificación**

En esta sección se describe algunos componentes de una certificación, así como el proceso que se realizar para que una certificación se cumpla.

**1.2.1.	Componentes**

El proceso de certificación, independientemente de su motivo, hace referencia a la validación de cierto hecho por lo que se necesitan dos partes, quién recibe el certificado y quien lo emite, además, una parte muy importante del certificado es la firma de quién lo valida. También existe una descripción pequeña que define que motivo tiene el certificado. Estos elementos de certificación son detallados en la tabla 1.
| Elemento | Descripción |
| ------------- | ------------- |
|Emisor|	Es la persona u organización que respalda el trabajo realizado, por lo que lo verifica y lo valida.|
|Receptor|	Es la persona que recibe la certificación por haber cumplido con cierto procedimiento.|
|Evidencia|	Respalda el trabajo realizado para obtener ese certificado.|
|Certificado|	un documento que certifica la identidad del emisor, la identidad del destinatario, una descripción y se refiere a la evidencia según sea necesario.|
|Firma|	Es un símbolo único que añade el emisor al certificado para confirmar su identidad.|

**1.2.2.	Procesos**

A breves rasgos, el proceso de certificación tiene tres fases importantes: la emisión, verificación y la difusión. La figura 2. Se presenta la descripción de cada uno de estos procesos
 
**1.3.	Limitaciones de un Certificado**

**1.3.1.	Certificados físicos**

Los certificados físicos han sido utilizados desde tiempos inmemorables, siendo una prueba que valida cierta situación. Este método es poco práctico, inseguro, y para nada amigable con el medio ambiente. Algunas situaciones comunes son la pérdida de certificados, papeles desgastados que ya no se pueden visualizar, pérdida de tiempo en búsquedas interminables, sólo por describir algunas. En casos más extremos, pueden existir incendios, inundaciones y otras situaciones que pueden eliminar toda esta evidencia. Con el fin de reducir estas amenazas, se aprovechó el auge de la tecnología para crear certificados digitales.

**1.3.2.	Certificados digitales**

Como una solución a los certificados físicos, aparecen los certificados digitales. Estos cumplen con la misma función de un certificado, pero ahorran una gran cantidad de recursos tanto económicos como financieros. Al utilizar programas informáticos y algoritmos de automatización el trabajo se reduce considerablemente, y el ahorro será notable, otro punto importante es que la verificación ya no necesitará de un tercero, ya que esta información esta información se encuentra almacenada. Esta es una solución que en la actualidad está muy de moda especialmente por el aumento de educación informal, cursos masivos en línea (MOOCs), y un mundo globalizado.

|Elemento | Descripción|
| ------------- | ------------- |
|Identidad del titular|	Es un identificador único que tiene el receptor de un certificado.|
|Clave pública del titular|	Es una clave que se asigna al receptor con el fin de enviar el certificado (crea una conexión entre nodos).|
|Datos del certificado|	Es el documento que certifica alguna situación. Contiene una descripción del motivo y una referencia a la evidencia. En los certificados digitales, se utiliza un número de serie del certificado y una fecha de caducidad.|
|Identidad del emisor|	Identificador único que tiene el emisor de un certificado.|
|Firma del emisor|	Firma digital del emisor que valida el certificado.|

**1.3.2.1.	 Sin tecnología blockchain**

Los certificados digitales son una gran apuesta para las empresas, además de para todos los profesionales, estudiantes e instituciones que buscan obtener un certificado en otros países y lo pueden hacer desde la comodidad de su hogar, aprendiendo online en instituciones prestigiosas por una menor cantidad de dinero. A pesar de todas estas ventajas, existen algunos inconvenientes, especialmente la seguridad. Las soluciones de certificación digital actuales tienen una arquitectura robusta que trata el tema de seguridad utilizando algoritmos de encriptación para que no exista una fuga de información que podría ser peligrosa. A pesar de lo mencionado, hoy en día el fraude de certificaciones es muy común, debido a que mediante herramientas de diseño se pueden lograr certificados bastantes creíbles por lo que la certificación cada vez más pierde su credibilidad.

**1.3.2.2.	Con tecnología blockchain**

Con la aparición de la tecnología blockchain, y las famosas D-apps, los investigadores se vieron fascinados por las características que esta tecnología ofrece y como podría hacer sus procesos más robustos. En el área de la educación, se enfocaron en cómo podría mejorar varias situaciones – descritas anteriormente en la sección de Casos de uso de la Educación – y una de las más fuertes fue la certificación y el fraude académico.
La mayor ventaja de un certificado utilizando la tecnología blockchain es su estructura descentralizada que hace imposible la manipulación de la información. Por lo tanto, el uso de una Blockchain crea la mayor seguridad y confianza posibles, a la vez que es independiente de un organismo de control central (intermediario).

**2.	D-app: Etherum**

**MERN Stack**

Toda aplicación web es construida con un conjunto de tecnologías que permitan tener un servidor, un cliente, una base de datos y, en fin, todas las herramientas necesarias; esta combinación es conocida como stack (Subramanian, 2019). Para este trabajo de titulación se ha decidido utilizar una stack, utilizada actualmente en un sinnúmero de proyectos, conocida como MERN. Sus siglas hacen referencia a las tecnologías utilizadas: mongoDB, express, react y node.js. Cada una de estas tecnologías tiene un rol importante para la ejecución de una aplicación web. Subramanian en su libro Pro MERN Stack describe cada una de estas tecnologías.

**MongoDB**

Es una base de datos NoSQL orientada a documentos, con un esquema felxible y un lenguaje de consulta basado en JSON; esta característica permite que sea completamente compatible con cada tecnología basada en Javascript. Esta base de datos es muy popular en las compañías modernas como Facebook y Google.

**Express**

Es un framework que nos facilita todo el trabajo de programar un servidor. Tiene incluido rutas y especificaciones sobre que se debe hacer con las solicitudes HTTP. Express analiza la URL de solicitud, los encabezados y los parámetros. En el lado de la respuesta, tiene toda la funcionalidad requerida por las aplicaciones web.

**React**

Es una librería de Javascript de código abierto creada y mantenida por Facebook. Esta librería no fue utilizada para la creación de Facebook como tal, sin embargo, nació y es de gran importancia en la organización de los anuncios de facebook. A diferencia de algunos frameworks utilizados en aplicaciones web que utilizan un patrón MVC , como Angular, esta es una librería que permite renderizas vistas (la V del MVC), y el resto del proceso queda a decisión del programador.

**Node.js**

En pocas palabras, Node.js es JavaScript fuera de un navegador, es decir, funciona de forma independiente. El tiempo de ejecución de Node.js ejecuta Programas de JavaScript. Netflix, Uber y LinkedIn son algunas compañías que usan Node.js en producción, y por lo que se puede concluir que es entorno robusto y escalable para ejecutar el back-end de cualquier aplicación. Junto con node.js se instala un manejador de paquetes denominado npm. Este permite instalar librería de terceros y manejar las dependencias entre ellas.

**Contratos Inteligentes**

Un contrato inteligente es la forma más simple de automatización descentralizada, y se define de la manera más fácil y precisa de la siguiente manera: “un contrato inteligente es un protocolo de computadora destinado a facilitar, verificar o hacer cumplir digitalmente la negociación o ejecución de un contrato. Los contratos inteligentes permiten la realización de transacciones creíbles sin terceros.” (Rosic, 2016). 

La función de estos contratos inteligentes es servir como intermediarios, como lo haría un notario. En este caso cualquier activo que se esté intercambiando (dinero, certificados, etc.) deben tener una serie de reglas definidas previamente; el contrato inteligente se encarga de que estas reglas se cumplan, caso contrario, la negociación no se llevará a cabo. Esta característica es esencial en la tecnología Blockchain debido a la transparencia que existen en cada transacción (característica conocida como trazabilidad). 

Estos contratos ahorran tiempo y costos a los usuarios, puesto que ya no necesitan de un intermediario, además la seguridad es primordial ya que los contratos se encuentran cifrados y no existe la posibilidad de que exista corrupción ya que la máquina cumplirá todos los términos sin intervención de un humano.

**Aplicación Decentralizada (Dapp)**

A diferencia de una aplicación tradicional, que se ejecuta en un servidor centralizado, estas aplicaciones se ejecutan en redes de servidores punto-a-punto distribuidos por todo el mundo. Una aplicación descentralizada es similar a un contrato inteligente, pero diferente en dos formas clave. En primer lugar, una aplicación descentralizada tiene un número ilimitado de participantes en todos los lados del mercado. Segundo, una aplicación descentralizada no necesita ser necesariamente financiera (Buterin, 2014).

Para considerar una aplicación como descentralizada necesita cumplir con algunas características: debe ser completamente de código abierto, debe funcionar de forma autónoma, sin ninguna entidad que controle la mayoría de sus tokens, y sus datos y registros de operación debe almacenarse criptográficamente en una blockchain pública y descentralizada (Johnston et al., 2014). Estas características han logrado que se las aplicaciones que ya han sido creadas puedan servir como aporte para nuevas investigaciones y aplicaciones, de esta manera existe una transmisión del conocimiento para crear nuevas soluciones.

**Etherum**

Rosic (2017) en su guía básica de Etherum menciona algunos términos importantes que se han tomado como referencia para esta sección.

Al igual que Bitcoin, Ethereum es una red de blockchain pública distribuida. La gran diferencia radica en que Bitcoin tiene un fin netamente financiero mientras que Ethereum se enfoca en ejecutar el código de programación de cualquier aplicación descentralizada. Por esta razón, gran número de las aplicaciones descentralizadas están realizadas con esta BC.
El token criptográfico que alimenta esta red se conoce como Ether, utilizado por los desarrolladores de aplicaciones para pagar las tarifas de transacción y los servicios en la red Ethereum, sin embargo, existe otro token que se usa para pagar las tarifas de los mineros por incluir transacciones en su bloque, se llama gas, y cada ejecución de contrato inteligente requiere que se envíe una cierta cantidad de gas junto con él para atraer a los mineros a colocarlo La cadena de bloques.
Hay muchas formas de conectarse a la red Ethereum, una de las más fáciles es usar su navegador Mist nativo, que proporciona una interfaz fácil de usar y una billetera digital para que los usuarios intercambien y almacenen Ether, así como escribir, administrar, implementar y usar contratos inteligentes. También está la extensión del navegador MetaMask, que convierte a Google Chrome en un navegador Ethereum. MetaMask permite a cualquier persona ejecutar o desarrollar fácilmente aplicaciones descentralizadas desde su navegador.  (Rosic, 2017)

Etherum cuenta con un entorno de tiempo de ejecución conocido como máquina virtual de Etherum (EVM) (Solidity, 2020). Este entorno permite ejecutar los contratos inteligentes. La ventaja de este entorno es que el código que se ejecuta dentro del EVM no tiene acceso a la red, sistema de archivos o procesos, por lo que la seguridad aumenta.
