Autor: Eva Fioen

Lenguaje escogido: **C++**

# **1. HISTORIA DEL LENGUAJE**

El lenguaje de programación C++ fue concebido en 1979 por Bjarne Stroustrup, quien se encontraba desempeñando sus funciones en los laboratorios Bell de AT&T. El propósito inicial de su creación era extender el lenguaje de programación C, incorporando mecanismos que permitieran la manipulación de objetos. De esta manera, se buscó combinar la eficiencia de C con las ventajas que ofrece la programación orientada a objetos. Originalmente denominado «C con clases», este lenguaje incorporaba clases y objetos como su principal innovación. En 1983, se renombró como C++, siguiendo la convención de C en la que «++» representa el operador de incremento, sugiriendo así una evolución del lenguaje. 

En 1985, Stroustrup publicó el primer libro sobre C++, lo que ayudó a su popularización. Esta versión inicial incorporaba clases, herencia, sobrecarga de operadores y funciones.A medida que el lenguaje evolucionaba, en 1990 empresas como Borland lanzaron compiladores como Turbo C++, facilitando su adopción. De manera paralela, el comité ANSI inició el proceso de estandarización del lenguaje, lo que resultó en la promulgación del primer estándar oficial en 1998 bajo la norma ISO/IEC 14882:1998.

### **Versiones de C++ mas importantes:**

El lenguaje de programación C++ fue objeto de un proceso de estandarización por primera vez en 1998. Posteriormente, en 2011, se introdujeron mejoras significativas, entre las que cabe mencionar las funciones auto, nullptr, lambdas y unique_ptr. En 2014, se realizaron mejoras en expresiones lambda y std::make_unique. En 2017, se introdujeron std::optional, std::variant y mejoras en estructuras de datos.
En la versión C++20 se agregaron módulos, coroutines y concepts para una programación más eficiente. En la versión C++23 se realizaron mejoras en ranges, std::expected y se proporcionó un mayor soporte de concurrencia.

### **Visión de futuro:**

El futuro de C++ se centra en optimizar su rendimiento, seguridad y facilidad de uso mediante diversas optimizaciones.En primer lugar, se pretende potenciar la modularidad mediante la incorporación de módulos que reemplacen a #include y agilicen el proceso de compilación.Asimismo, se están desarrollando alternativas a los punteros crudos y nuevas herramientas para evitar errores comunes en la gestión de memoria.
Asimismo, se introducirán mejoras en std::async y std::atomic, junto con nuevos modelos de ejecución para optimizar el procesamiento paralelo.Por otro lado, se trabaja en simplificar el lenguaje, eliminando características heredadas y adoptando una sintaxis más intuitiva.En lo que respecta al hardware moderno, se busca optimizar el uso de GPU, SIMD y computación paralela.

# **2. CAMPO DE APLICACIÓN**



El lenguaje de programación C++ es una de las herramientas más utilizadas en el desarrollo de software de alto rendimiento, particularmente en áreas donde la eficiencia y el control sobre los recursos son fundamentales.Su versatilidad implica que puede ser aplicado en diversos campos, incluyendo sistemas operativos, software embebido, desarrollo de videojuegos, finanzas, navegadores web, inteligencia artificial y sistemas en tiempo real. La capacidad de gestionar procesos complejos y aprovechar al máximo los recursos de memoria ha convertido a C++ en una herramienta fundamental para aplicaciones.

**Ejemplos reales**


* Videojuegos: Programas como Unreal Engine y juegos como Doom, Counter-Strike y The Witcher 3 usan el lenguaje de programación C++.
* Sistemas operativos: Windows, macOS y Linux incorporan componentes desarrollados en el lenguaje de programación C++
* Software embebido: Se usa en medicina, coches (Tesla) y proyectos aeroespaciales (NASA).
* Finanzas y trading: Plataformas como NASDAQ y Bloomberg utilizan C++ para operaciones de alta frecuencia.
* Navegadores web: Los motores de renderizado de Chrome, Firefox y Safari usan C++.
* Inteligencia artificial y procesamiento de datos: Frameworks como TensorFlow y OpenCV integran componentes en C++.


# **3. TIPADO DE LAS VARIABLES Y PARADIGMAS**

C++ es un lenguaje de tipado estático y fuerte, lo que significa que el tipo de una variable se define en tiempo de compilación y no puede cambiar durante la ejecución. Al programar en C++, es necesario declarar el tipo de dato que almacenará una variable al momento de definirla. Esto permite un mejor control de la memoria y evita errores en la manipulación de datos, pero también puede generar problemas si se intenta asignar un valor incompatible con el tipo declarado. En C++, existen diversas reglas para nombrarlas correctamente:

* Solo pueden contener letras y números.
* No pueden comenzar con un número.
* No deben iniciar con mayúsculas.

**1. Tipos primitivos:**

* char - carácter o entero pequeño
* short - entero corto
* int - entero 
* long - entero largo
* bool - booleano (true o false)
* float - número de punto flotante
* double - de punto flotante de doble precisión
* long double - long de punto flotante de doble precisción

**2. Tipos enumerados**

* enum - Los tipos enumerados son un mecanismo usado en C++ que nos permite agrupar constantes simbólicas.

**3. Tipos complejos**

* Arrays (Matrices): Colecciones de datos del mismo tipo. Son estructuras estáticas, lo que significa que su tamaño no cambia en tiempo de ejecución.

* Estructuras (struct): Permiten almacenar múltiples tipos de datos en una misma unidad.

### **Paradigmas**

C++ es un lenguaje multiparadigma, combinando programación imperativa, orientada a objetos, genérica y funcional. Su enfoque principal es imperativo, donde el programa ejecuta instrucciones secuenciales que modifican el estado del sistema.

También admite programación orientada a objetos (POO), organizando el código en clases y objetos para mejorar la reutilización y mantenimiento. La programación genérica permite escribir código flexible mediante plantillas, mientras que la programación funcional introduce expresiones lambda y funciones de orden superior.

# **4. CURIOSIDADES**

La Standard Template Library (STL) de C++ es un librería que contiene clases y funciones para trabajar con datos y algoritmos comunes. Fue creada por Alexander Stepanov e incluida en el estándar C++ en 1998. Antes de eso, C++ no tenia una biblioteca estándar completa, los programadores debían crear sus propias estructuras y algoritmos.

# **5. IDEs**

# **6. FRAMEWORKS**

Los frameworks, también llamados marcos de trabajo, son un conjunto de componentes de software que se utilizan para crear la estructura base de un software o aplicación.

**1. Qt**

Es un framework de desarrollo de aplicaciones multiplataforma. Algunas de las aplicaciones mas conocidas desarrolladas con Qt son KDE, Opera, Spotify, Teamviewer y Skype. Qt fue desarrollado originalmente por la empresa noruega **Trolltech en 1995**. En **2008, Nokia **adquirió la tecnología, y en **2012**, la empresa finlandesa **Digia** tomó el control. Actualmente, su desarrollo continúa a través del Proyecto Qt, con soporte tanto para código abierto como para licencias comerciales. 

Tiene una **doble licencia:**
* Código abierto (GPL/LGPL) para proyectos gratuitos.
* Comercial, con soporte y opciones avanzadas.

**2. OpenFrameworks**

OpenFrameworks es un framework de código abierto creado en 2005 por **Zach Lieberman y un grupo de desarrolladores**. Está diseñado para hacer arte digital, visualización de datos, instalaciones interactivas y proyectos multimedia. Se distribuye bajo la **licencia MIT**, lo que permite su uso en proyectos comerciales y no comerciales. **Es multiplataforma** compatible con Windows, macOS, Linux, iOS y Android. Además, es **flexible**, permitiendo el uso de entornos como XCode, Visual Studio, Eclipse y Code::Blocks.

**3. Seastar**

Seastar es un framework de código abierto desarrollado por **ScyllaDB** para desarrollar aplicaciones de servidor eficientes en máquinas con múltiples núcleos. Está diseñado para un rendimiento óptimo en aplicaciones complejas, aprovechando el hardware disponible. Se distribuye bajo **la licencia Apache 2.0**, para uso comercial y no comercial.

Es un framework de **alto rendimiento para servidores multi-core**, que destaca por su optimización en **velocidad**, manejo eficiente de eventos asincrónicos y su **API bien documentada**.

**4. Abseil**

Abseil es un framework de código abierto **creado por Google** que complementa y mejora la biblioteca estándar de C++. Diseñado para facilitar el desarrollo de aplicaciones robustas y seguras, proporciona piezas de código que faltan en la librería estándar de C++.Se distribuye bajo la **licencia Apache 2.0**, lo que permite su uso en proyectos comerciales y no comerciales.

Es un framework **robusto y seguro**, probado en producción por Google. Está diseñado para **complementar la biblioteca estándar de C++** al proporcionar funciones adicionales que pueden faltar en esta. Además, sigue las guías de estilo de C++ de Google, asegurando un código coherente y optimizado.

Hay más frameworks en C++, como **Boost, JUCE y TreeFrog**, que ofrecen soluciones para distintos proyectos. Cada uno tiene sus propias características y ventajas, lo que da más opciones a los desarrolladores según lo que necesiten.