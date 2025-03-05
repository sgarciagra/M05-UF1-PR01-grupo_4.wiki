Autor: Grupo 4 
* Eva Fioen (usuario: EvaFioen)
* Martina del Pino (usuario: Martina-dP)
* Sandra Garcia Grancha (usuario: sgarciagra)
_________________________________________________________


## **1. HISTORIA DEL LENGUAJE** 
| Desarrolla: **Eva Fioen**

Hoy en día Java es uno de los lenguajes de programación mas populares y solicitados del mundo, el motivo es que es un lenguaje robusto, que aporta seguridad, portabilidad. Un gran ecosistema de bibliotecas y frameworks, es orientado a frameworks.

James Gosling que es conocido como el creador del lenguaje de programación Java empezó a trabajar en Sun Microsystems en 1984. Sun Microsystems estaba intentando desarrollar un entorno o un lenguaje que permitiera el desarrollo de electrodomésticos inteligentes de nueva generación. El equipo the Green Project que fue liderado por James Gosling considero utilizar C++ pero lo descartaron por una serie de problemas. Gosling intentó solventar las problemas pero no logró y se dispuso crear un lenguaje completamente nuevo al que llamó Oak y este lenguaje con el tiempo acabaría evolucionado en Java, en 1995 cambiaron de Oak a Java porque el nombre ya se había registrado.

A principios de 1996 Sun Microsystems lanzó la primer implementación publica de Java 1.0. Ese mismo año, Sun y Netscape firmaron un acuerdo que permitió ejecutar applets de Java en Netscape Navigator, popularizándolo en la web. En el acuerdo incluyo el uso de Java  como una de las tecnologías principales en el desarrollo web en la plataforma de Netscape. Esto ayudo a establece Java como una tecnología clave para la web, promoviendo su adopción entre los desarrolladores y contribuyendo al crecimiento de la plataforma de Java. El 20 de abril 2009 se inicia el proceso de compra de Sun Microsystems por parte de Oracle.

**Algunas características** que hicieron a Java atractivo para los programadores de la época y que incluso a día de hoy siguen siendo fundamentales serian:

- La utilización del paradigma de programación orientado a objetos.
- El poder ejecutar con el mismo código todos nuestros programas en diferentes plataformas y sistemas operativos que esto   en aquella época era algo impensable.
- El hecho de tener soporte de red informática integrado.
- Fácil de aprender y utilizar que en aquella época que los programadores usaban C y C++.

### **Versiones de Java mas importantes:**

* Java 1.0  - 1996: Primera versión. Introdujo JVM y inclusión del estándar de JavaBeans y el API de JDBC.
* Java 1.2 - 1998: Llegada del framework de Collections y el API de Swing.
* Java 5  -  2004: Incorporó genericos y las anotaciones. Implementa una forma de agregar metadatos al código fuente.
* Java 8  -  2014: Se implementan las expresiones lamba y la API de Streams. 
* Java 17  -  2021: Trajo clases selladas, que limitan la herencia y permiten mayor control sobre la estructura de clases.
* Java 21  -  2023: llegó con template strings, que permiten la creación de cadenas con plantillas.

### **Visión de futuro**
Java mejora la concurrencia, optimiza el Garbage Collection y expande la programación funcional. Su modularización y compatibilidad con Docker y Kubernetes lo adaptan a entornos cloud-native. Mantiene actualizaciones frecuentes y versiones LTS para estabilidad e innovación.

***


## **2. CAMPO DE APLICACIÓN** 
| Desarrolla: **Eva Fioen**

Java es un lenguaje universal utilizado por cientos de miles de empresas. Este lenguaje funciona en todas las plataformas. Algunos sectores donde Java tiene un papel crucial a día de hoy seria banca y finanzas, aplicaciones empresariales, desarrollo móvil en sistemas Android, desarrollo web, sistemas embebidos y cloud computing, telecomunicaciones, e-commerce, IOT.

### **Ejemplos reales:**

* Desarrollo Web: Amazon, Netflix, LinkedIn
* Desarrollo Móvil en sistemas Android: WhatsApp, Spotify
* Aplicaciones empresariales: SAP, Salesforce
* Aplicaciones Financieras y Bancarias: Citibank, Visa y Mastercard
* Sistemas embebidos: Tarjetas SIM y tarjetas de crédito con chip
* Proyectos cancelados: Project Kenai, plataforma de desarrollo conjunta hecha por Sun Microsystems en Java. Cerrada en 2010 después de que Oracle comprara Sun, sus funciones se integraron en otros servicios.



***


## **3. TIPADO DE VARIABLES / PARADIGMA / ENTORNO DE EJECUCIÓN** 
| Desarrolla: **Martina del Pino**

Tipado de las variables, paradigmas en los que enmarca, ejecución: compilado/interpretado/híbrido.

En Java, las variables son contenedores que almacenan y manipulan datos dentro de un programa. Cada variable tiene un tipo de dato específico y solo puede almacenar valores de ese tipo, lo que hace que Java sea un lenguaje de tipado estático y fuerte. Esto significa que los tipos de datos se verifican en tiempo de compilación, evitando errores por incompatibilidades y mejorando la seguridad del código.

**Java maneja dos categorías principales de tipos de datos:**
1. Tipos de datos primitivos: incluyen números enteros (int), números decimales (double), valores booleanos (boolean), caracteres (char), entre otros.
2. Tipos de datos complejos (referenciados): incluyen objetos y estructuras más avanzadas como String, arreglos (Array), y clases personalizadas.

Las variables en Java tienen un tamaño definido según su tipo, lo que significa que la cantidad de memoria asignada a ellas no cambia. Sin embargo, el valor almacenado en una variable sí puede modificarse después de su inicialización.

**Declaración e Inicialización de Variables**
Para declarar una variable en Java, se necesita especificar:
1. El tipo de dato que almacenará.
2. El nombre de la variable.

La inicialización, por su parte, consiste en asignarle un valor inicial a la variable. 
La sintaxis básica es:   tipo_de_dato nombre_variable = valor;    
ej : int edad = 25; double precio = 99.99; boolean esMayor = true; String nombre = "Juan";

## Tipos de Variables en Java 
Las variables en Java se clasifican en tres tipos principales:

**Variables locales:**
1. Se declaran dentro de un método.
2. Solo pueden usarse dentro de ese mismo método.
3. No tienen un valor predeterminado y deben inicializarse antes de su uso.

**Variables de instancia:**
1. Se declaran dentro de una clase pero fuera de cualquier método.
2. Son propias de cada instancia (objeto) de la clase.
3. Pueden tener valores predeterminados.

**Variables de clase (estáticas):**
1. Se declaran con la palabra clave static.
2. Son compartidas por todas las instancias de la clase.
3. Se acceden directamente desde la clase sin necesidad de crear un objeto.


## Paradigma

Java sigue un paradigma imperativo basado en la Programación Orientada a Objetos (POO). En este enfoque, el software se modela mediante objetos, que combinan estado y comportamiento.
El estado de un objeto se almacena en campos ( variables ), mientras que su comportamiento se define a través de métodos ( funciones ). Estos métodos operan sobre el estado interno del objeto y permiten la interacción entre distintos objetos, facilitando la modularidad, reutilización y mantenimiento del código.

## Entorno de ejecución 

En Java, el entorno de ejecución es de tipo interpretado y se basa en la Java Virtual Machine (JVM). El código fuente escrito en Java se compila primero en bytecode, un formato intermedio independiente de la plataforma. Luego, la JVM interpreta y ejecuta este bytecode en tiempo de ejecución, lo que permite que las aplicaciones Java son portables y puedan ejecutarse en diferentes sistemas operativos sin necesidad de recopilación.
Para mejorar el rendimiento, la JVM utiliza técnicas como la compilación Just-In-Time (JIT), que traduce partes del bytecode a código máquina nativo en tiempo de ejecución, optimizando la ejecución del programa.


***


## **4. CURIOSIDADES** 
| Desarrolla: **Martina del Pino**


### El misterio detrás del nombre y logo de Java 
Antes de llamarse Java, este lenguaje se conocía como Oak (roble), pero tuvo que cambiar de nombre. Existen varias teorías sobre el origen de "Java", aunque ninguna ha sido confirmada oficialmente:
* Podría derivar de las iniciales de sus creadores: James Gosling, Arthur Van Hoff y Andy Bechtolsheim (JAVA).
* Se dice que proviene de un tipo de café que los desarrolladores solían beber.
* Algunos creen que es un acrónimo de "Just Another Vague Acronym" (Solo Otro Acrónimo Vago).

El famoso logo de la taza de café también tiene su historia. Se dice que la idea surgió porque los creadores del lenguaje solían reunirse en una cafetería local, donde posiblemente también nació el concepto de su diseño multiplataforma.

### El objetivo original de Java: "Escríbelo una vez, ejecútalo en cualquier sitio" 
El principal objetivo de Java al ser creado era diseñar un lenguaje de programación similar a C++ en estructura y sintaxis, pero con una gran diferencia: ser fuertemente orientado a objetos y contar con una máquina virtual propia. Esto permitió que, bajo el principio "Write Once, Run Anywhere" (Escríbelo una vez, ejecútalo en cualquier sitio), el código pudiera ejecutarse en cualquier plataforma sin modificaciones, independientemente de la arquitectura del sistema. ¡Una verdadera revolución en su momento! 

### Java: un lenguaje universal con diversas plataformas y distribuciones
Java, al ser un lenguaje universal, se divide en varias plataformas según las necesidades de los usuarios y desarrolladores. Estas plataformas son:
* Java SE: para aplicaciones de escritorio y applets.
* Java EE: para aplicaciones web y empresariales.
* Java ME: para dispositivos embebidos, como Blu-ray players y teléfonos básicos.
Además, para utilizar Java existen tres distribuciones básicas:
* Java Developer Kit (JDK): dirigido a programadores, incluye todo lo necesario para desarrollar y desplegar aplicaciones de servidor (compiladores, documentación y ejemplos).
* Java Runtime Environment (JRE): para usuarios finales, contiene lo mínimo para ejecutar programas Java.
* Server JRE: optimizado para servidores, incluye compiladores y documentación, pero elimina ejemplos y el plugin de applets Web.

### Java y JavaScript: ¿primos lejanos? 
A pesar de su nombre similar, Java y JavaScript son lenguajes totalmente diferentes. JavaScript recibió su nombre por razones de marketing, aprovechando la popularidad de Java en ese momento. Sin embargo, difieren en su creador, sintaxis y propósito:
* Java es un lenguaje de programación orientado a objetos, usado en aplicaciones empresariales, móviles y servidores.
* JavaScript es un lenguaje interpretado y basado en scripts, esencial para el desarrollo web y la interacción en navegadores.

***

## **5. IDEs** 
| Desarrolla: **Sandra García**

📌 <strong data-start="217" data-end="235">Resumen IDEs</strong></h3>


![IDEs JAVA](https://github.com/user-attachments/assets/4a13a92b-9e2e-4cf0-a505-4dfe416d3e35)


✅ ¿Cuál elegir?

* Para desarrollo profesional: IntelliJ IDEA (Ultimate)

* Para código abierto y empresas: Eclipse

* Para proyectos educativos y livianos: NetBeans

* Para desarrollo rápido y ligero: VS Code



***


## **6. FRAMEWORKS** 
| Desarrolla: **Sandra García**

📌 <strong data-start="217" data-end="235">Resumen Frameworks</strong></h3>

![Frameworks JAVA](https://github.com/user-attachments/assets/215de694-8c1d-4065-9cea-cd58f1a284d5)


✅ ¿Cuál elegir?

* Para microservicios: Spring Boot, Quarkus, Micronaut

* Para aplicaciones empresariales: Jakarta EE, Hibernate

* Para desarrollo web rápido: Play Framework, JHipster

* Para aplicaciones asincrónicas: Vert.x


***



***
> 