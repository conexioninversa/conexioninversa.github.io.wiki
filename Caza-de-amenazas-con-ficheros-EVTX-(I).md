Cuando se produce una intrusión, el actor malicioso utiliza distintas técnicas (Lolbins, scripts, exploits, etc.) con objeto de persistir y ampliar el alcance dentro de los equipos de la victima así como de intentar los siguientes movimientos de forma lateral.

Cada movimiento que hace se registra de forma inequívoca sobre el visor de eventos y en distintos artefactos del sistema operativo (salvo que su ejecución sea exclusivamente en memoria ram) como el propio visor de eventos, shellbags, claves del registro etc.

En esta publicación de blog, exploraremos y aprenderemos sobre varios tipos de inicio de sesión de Windows y comprenderemos cómo se generan estos eventos y que herramientas podemos utilizar para la detección y caza de amenazas en una red.

## **LO PRIMERO.**

**¿Qué es el inicio de sesión?**

En palabras simples, el inicio de sesión es un proceso de obtener acceso a sistemas locales o remotos utilizando credenciales válidas. La información del usuario es validada el LSA (La Autoridad de seguridad local), en el caso de una cuenta local, verificará la información de la base de datos del Administrador de cuentas de seguridad (SAM) y, en el caso de una cuenta de dominio, verificará la información del Controlador de dominio.  

## **SEGUNDO**

Para capturar los eventos de inicio de sesión, debemos habilitar la configuración "Auditoría de inicio de sesión" en la directiva de grupo. Siga los pasos a continuación para habilitar los registros a través de la Política de grupo.

Entorno de dominio

1) Iniciar sesión en el controlador de dominio

2) Consola de administración de directivas de grupo abierta

3) Expanda el Objeto de Dominio

4) Expanda los objetos de política de grupo

5) Haga clic derecho en la Política de dominio predeterminada y haga clic en Editar (La política que se aplica a todas las computadoras del dominio)

6) Siga la ruta a continuación para habilitar los eventos de inicio de sesión de auditoría.

`_Configuración del equipo --> Configuración de Windows --> Configuración de seguridad --> Configuración de política de auditoría avanzada --> Políticas de auditoría --> Inicio/Cierre de sesión --> Inicio de sesión de auditoría_`

7) Seleccione la casilla de verificación "Configurar los siguientes eventos de auditoría:", "Éxito" y "Fracaso".

Máquina local

1) Editor de políticas de grupo local

2) Siga la ruta a continuación para habilitar los eventos de inicio de sesión de auditoría.

`_Configuración del equipo --> Configuración de Windows --> Configuración de seguridad --> Configuración de política de auditoría avanzada --> Políticas de auditoría del sistema - Objeto de política de grupo local --> Inicio/Cierre de sesión --> Inicio de sesión de auditoría_`

3) Seleccione la casilla de verificación "Configurar los siguientes eventos de auditoría:", "Éxito" y "Fracaso".

También en Windows, podemos usar el Visor de eventos para ver los eventos generados por varias aplicaciones/procesos, etc. Los eventos de inicio de sesión se consideran eventos de seguridad, por lo que se almacenan en el archivo

`_ "%SystemRoot%\System32\Winevt\Logs\Security.evtx"_`


## **TERCERO**

¿Qué tipo de inicios hay?

Esta tabla incluye orientación sobre las herramientas administrativas y los métodos de conexión más comunes:

![](https://blogger.googleusercontent.com/img/a/AVvXsEhvVVJ1kn5qSSAwT8gIzlM_ZU2TOaAik5Cy75v6ugzx82xfQKxpV785QNOsihSGJ8TcHMlQ6Jls72d3Tx2WakhwqHYBzHUrxG_Ca9LfjcoaN-bOVv1KoNl38vbeOBHDPzfVI8Oc0F3YmC1xgC1GLQpMUQbx2Jq1NN3dHvAuChfW1jPrR0W6n3jIHYOX=s16000)

Esta tabla incluye los tipos de inicio de sesión más comunes y sus atributos relacionados con el robo de credenciales:

![](https://blogger.googleusercontent.com/img/a/AVvXsEicxglY86Z5U1BBLClWy4Lay6ECnTm9GWCgu_n80219sJUx6HscfzaliBswFhzEXwX3YAPgjmdCmqTeEJosbSBnghtYdtNzLy3aRYFz013yrbA2ph5e5FbL-dGVNgYTkr3o3ZSVgeiQErB6yxsiyQMJt3K6cxIHCOx04QH9NGFNOOVTN1jpQFqGU-Qq=s16000)


Tipos de inicio de sesión interesantes desde el punto de vista de un análisis:

Tipo de inicio de **sesión 3: Network**

El evento de tipo 3 de inicio de sesión se genera cuando un usuario inicia sesión en la máquina a través de la red. Normalmente se utiliza para acceder a recursos compartidos. Por ejemplo, cuando accedemos a una carpeta compartida por SMB,o bien se conecta a la máquina a través de WinRM (protocolo de administración remota de Windows), PSRemoting (PowerShell Remoting) o usando WMI (Instrumentación de administración de Windows), etc.


Tipo de inicio de **sesión 4: Batch**

El evento Logon Type 4 se genera cuando se ejecuta una tarea programada con un usuario específico. Por ejemplo, un usuario "andrea" programa una copia de seguridad y la ejecuta como usuario "admin". Para programar una tarea, utilizaremos el Programador de tareas de Windows incorporado y esta en su ejecución se registrara como inicio de sesión 4

Tipo de inicio de **sesión 5: Service**

El evento Logon Type 5 se genera cuando se inicia un servicio con un usuario específico. Podemos configurar un servicio para que se ejecute como un usuario específico en el que Windows creará una nueva sesión de inicio de sesión para el servicio. La nueva sesión de inicio de sesión no se crea si se ejecuta con usuarios de "Sistema local", "NT AUTHORITY|LocalService" o "NT AUTHORITY\NetworkService"

Tipo de inicio de **sesión 7: Unlock**

El evento Logon Type 7 se genera cuando un usuario intenta desbloquear una máquina bloqueada. Por ejemplo, supongamos que necesitamos ir a algún lugar durante unos minutos, por lo que, como práctica recomendada, siempre bloquearemos nuestra máquina. Una vez volvamos desbloquearemos nuestra máquina y empezaremos a utilizarla de nuevo. Esto generará un evento Logon Type 7.

Tipo de inicio de **sesión 8: NetworkClearText**

El evento de tipo 8 de inicio de sesión se genera cuando las credenciales de usuario se pasan en texto no cifrado al paquete de autenticación. Hay varios casos de uso en los que podemos ver que se genera el evento Logon Type 8, como al usar la autenticación básica de IIS (Servicios de información de Internet), al usar SSH (Protocolo de shell seguro) o al usar FTP (Protocolo de transferencia de archivos) para la autenticación.

Tipo de inicio de **sesión 9: Newcredentials**

El evento Logon Type 9 se genera cuando un usuario aprovecha el comando RunAs con la opción /netonly para iniciar un programa. Creará una nueva sesión de inicio de sesión con la misma identidad local pero con credenciales diferentes. Esto se usa idealmente para acceder a los recursos de la red con un usuario diferente.

Tipo de inicio de **sesión 10: RemoteInteractive**

Según los documentos de Microsoft, "el Protocolo de escritorio remoto (RDP) de Microsoft proporciona capacidades de visualización y entrada remotas a través de conexiones de red para aplicaciones basadas en Windows que se ejecutan en un servidor. RDP está diseñado para admitir diferentes tipos de topologías de red y múltiples protocolos LAN".

Tipo de inicio de **sesión 11: CachedInteractive**

El evento de inicio de sesión tipo 11 se genera cuando un usuario inicia sesión en la máquina a través de la consola y las credenciales se validan a través de las credenciales almacenadas en caché, lo que significa que el usuario no está conectado a la red de la organización o que no se puede acceder al controlador de dominio. Inicio de sesión de soporte de Windows usando credenciales almacenadas en caché para usuarios móviles para facilitarles la vida cuando están desconectados de la red organizacional.

Tipo de inicio de **sesión 12: CachedRemoteInteractive**

El evento de inicio de sesión tipo 12 se genera cuando un usuario inicia sesión en la máquina de forma remota a través de RDP (usando Escritorio remoto o Servicio de terminal o Asistencia remota) y las credenciales se validan a través de credenciales almacenadas en caché, lo que significa que el usuario no está conectado a la red de la organización o el controlador de dominio no es accesible.

Tipo de inicio de **sesión 13: CachedUnlocked**

El evento de inicio de sesión tipo 13 se genera cuando un usuario intenta desbloquear una máquina bloqueada y las credenciales se validan a través de las credenciales almacenadas en caché, lo que significa que el usuario no está conectado a la red de la organización o que no se puede acceder al controlador de dominio.

**¿Cómo movernos entre los EVTX?**

Existen ciertas formas de manejarnos con los ficheros y los propios registros de los ficheros del sistema operativo EVTX, para ello podemos emplear los comandos propios como WEVTUTIL

WEVTUTIL según indica Microsoft, recupera información sobre registros de eventos y editores de eventos. También puede utilizar este comando para instalar y desinstalar manifiestos de eventos, ejecutar consultas y exportar, archivar y eliminar registros.

Veamos algunos comandos de cierta utilidad

`wevtutil el`

Muestra el nombre de todos los registros.

![](https://blogger.googleusercontent.com/img/a/AVvXsEhd_oSBktQZ7whm6IdUkf1W7-dVUnweCzqbHKxSQZItPxRJW2xsY1eng9rGdWCQ-yoQMUnFKOum4IAuYgBC9q8fTLU0IycxibVSPOm91CnRvuKboMqvxcA9R1QKkv-aXZPLYKu5QQChQm6gyZZaC3oalFDH4FwiI6NcfiHagBf24riHn55jfF9wn6K1=w400-h329)

`wevtutil gli security`

Muestra el status y timestamp de los registros (en este caso del fichero de eventos "Security")
![](https://blogger.googleusercontent.com/img/a/AVvXsEhpBYwwcyO0twQMxisas1NJINS1F9NGs3Sh009YmO_gjKNWqd7rr42qZrXFS5jPORlqlvzY87cIbmGwLFvYP6UH7bhiBVM1SQI3OvRe6uP7Dq7BqYT2sUJ9BOunK2WxnBOrp5nzzpdGLdH9ZN0_iYZ0SRVMmUlPrQPDKRPpTUFDMiivp1w3ZcqIoU0Q=w400-h181)

¡¡Alto!! espere un momento y piense...

Con este comando y con un poco de imaginación podemos hacer un script que ante una adquisición de evidencias podamos "firmar" un sello de fechas de tiempo. (no desespere en otra ocasión se lo puedo enseñar)


`wevtutil qe Security /c:3 /rd:true /f:text`

Muestra el contenido de los tres primeros registros (eventos) del fichero Security de forma ascendente en formato texto.

![](https://blogger.googleusercontent.com/img/a/AVvXsEg5vGPNmhKGIwz9lrnXc2sTkeDrUufYvRR2Js4Ux3ZzxXSjfRES6jSG5NMYuUJtKtaaTVTIIl7hIhBZDpJin43KHNhHRh6VENl0CeR1q88GCBmU2s5rBLuvbIRCPlg7HyxuJ9jHpQYEV19F8PFCmMldFEoozDvaGq-41JgZlaa6jiqqmAJTxmIxtsU8=w365-h400)


**¿Cómo adquirimos los ficheros de eventos?**

Aunque en este post no quiero cubrir la adquisición (hay mucha documentación sobre ello) le daré alguna pauta de interés:

* Utilizando Powershell
* Utilizando FTK u otras utilidades de adquisición
* Parseando con las magnificas herramientas de Zimmerman cómo EVTXCmd
* Cómo no, también puede hacerlo con wevtutil.

![](https://blogger.googleusercontent.com/img/a/AVvXsEg_gC0y5b1WEUN_V35tq3jYNVN-6LZP9yjHqqGb8LLZGBEp8H3Ru6jKRT24GIWnQVg1cXRp2qZH6KKG748m8ixh_snJ1lNSDMfDRpuLsOu4YeJ9ZAYCYVNveYFyiZlzzTsiHyVi-XfYLlGjBuxpGpkFLKrguNMyhCFBqEunJ4wpgKAF-cmEZqkAPkrP=w640-h74)

y otras muchas herramientas más.

Después de esta pequeña introducción pasaremos en el siguiente post a revisar que técnicas utilizan los atacantes y como podemos ver como se reflejan en los ficheros EVTX.


