Autor: Sandra García Grancha

Lenguaje escogido: **Elixir**
__________________________________________________


### **1. Historia de ELIXIR**

**Orígenes**

Es un lenguaje de programación funcional creado por **José Valim (Universidad de Sao Paulo) en 2011**, en el contexto de un proyecto de la empresa de consultoría de software ___Plataformatec___, por el que se buscaba la máxima eficiencia de la máquina virtual **Erlang** pero con una menor complejidad en el aprendizaje de su lenguaje madre (Erlang).

Es decir, [Elixir](https://es.wikipedia.org/wiki/Elixir_(lenguaje_de_programaci%C3%B3n)) se ejecuta por encima de la máquina virtual [Erlang](https://www.erlang.org/blog/a-brief-beam-primer/), que fue originalmente diseñada para el lenguaje de código abierto Erlang desarrollado a mediados de la década de **1980 por Ericsson**, con el objetivo de abordar problemas de concurrencia y tolerancia a fallos en sistemas de telecomunicaciones. Erlang demostró su eficacia en la construcción de sistemas de tiempo real escalables de forma masiva y con requisitos de alta disponibilidad (como telecomunicaciones, banca, comercio electrónico, telefonía informática y mensajería instantánea)



**Versiones**

* Última versión estable con soporte: 1.16.0 | 22 Dic 2023

* Versiones anteriores con soporte:
1.15 | 19 Jun 2023 y 
1.14 | 01 Sep 2022

* Versiones anteriores sin soporte:
1.13 | 03 Dec 2021
* Última versión en pruebas:
1.5.0-rc.2 | 20 Jul 2017



**Visión de futuro**

Todo nace del lenguaje de programación Erlang, que, gracias a sus funciones prácticas que permiten el desarrollo de actividades al mismo tiempo, se crea Elixir como una alternativa que alcanza ese mismo nivel, pero siendo mucho más fácil de aprender.
Erlang es el responsable de que podamos realizar multitareas, como, por ejemplo, mantener un servicio de telefonía y señal al mismo tiempo que el teléfono móvil actualiza software. Otro ejemplo es el hecho de que WhatsApp mantenga interconexión entre millones de usuarios sin colapsar. Todo es gracias a servidores con Erlang.

Pero la curvatura de aprendizaje de Erlang es muy complicada. Por lo que, Elixir llegó para ocupar su lugar, aportando lo mejor de este lenguaje con una curva de aprendizaje mucho más sencilla e intuitiva. 
La concurrencia obtenida por Erlang no es fácil de emular por otro lenguaje. Y se convierte en algo de suma importancia cuando tienes que proveer simultáneamente a millones de usuarios.

Se dice que, con el crecimiento de usuarios en internet, el futuro es funcional, y Elixir es un lenguaje que facilita la transición a este paradigma a todo tipo de programadores.
Por lo tanto, se trata un lenguaje que permite el desarrollo de proyectos a gran escala, con un alto manejo de información y datos, sin necesidad de comprender un código muy complejo. Y por eso se considera uno de los lenguajes con mayor potencial a futuro.


***


### **2. Campo de aplicación**

**Campo de aplicación**

Elixir fue concebido como un lenguaje cuyo valor primordial es el manejo de datos de información a gran escala. Por esta razón, dentro de sus funciones o bien, su propósito, es crear programas o aplicaciones que puedan albergar grandes cantidades de información en un mismo punto. Todo esto, con la característica fundamental de que no sea un desarrollo demasiado complejo.

Las aplicaciones escritas en Elixir cuentan con algunas características que las hacen ideales para ambientes de alto tráfico:

* Está basado en los lenguajes de programación Erlang y Ruby.

* Su sintaxis es **fácil de entender**.

* Puede utilizarse libremente para cualquier proyecto, independientemente de su propósito.

* Es un lenguaje **funcional** (sus funciones son puras y los valores inmutables).

* Es un lenguaje **distribuido** (Beam está pensado para trabajar en redes y poder distribuir el software y la carga a través de los distintos nodos que la forman).

* Es un lenguaje **concurrente** (no requiere de un orden para su ejecución).

* Es un lenguaje **resiliente** (gran resistencia a fallos y errores, garantizando un alto nivel de disponibilidad).

* Es un lenguaje **rápido** al ejecutarse en Beam y aprovechar todos los núcleos de procesamiento que se encuentren disponibles.

* Trabaja con **tipado dinámico** (no hay que declarar y mantener los tipos de variables para cada operación).

La máquina virtual ejecuta procesos (diferentes a los procesos del sistema operativo) que son mucho más ligeros y puede realizar millones de ellos a la vez. La comunicación entre ellos es a través de mensajes.




**Ejemplos reales**

* **WhatsApp**, teniendo 2 mil millones de usuarios solo necesitaban un equipo de 50 ingenieros de desarrollo y operaciones.

* **Bleacher Report**, un sitio web de deportes, migraron a Elixir y bajaron la cantidad de servidores de 150 a 5.

* **Discord**, es una aplicación de VoIP (para gamers) que permite comunicar via voz, texto y videos, 56 millones de usuarios.

* Otro ejemplo es **Pinterest**, la plataforma ideal para los artistas, donde se encuentran toda clase de proyectos artísticos, desde imágenes, manualidades, etc...

* Elixir puede utilizarse como lenguaje de **desarrollo web en el backend**. Si queremos desarrollar páginas web con Elixir podemos hacer uso del framework Phoenix.

***


### **3. Tipado de variables y entorno de ejecución**

**Tipado de las variables**

**Elixir** es un lenguaje dinámico y funcional, esto quiere decir que no se necesita declarar los tipos de datos en el código, y que usa funciones para la transformación de datos, no soporta orientación a objetos. Su creador tomó la sintaxis del código [Ruby](https://es.wikipedia.org/wiki/Ruby).

El tipado de Elixir, aun siendo dinámico, es fuerte, por lo que no están permitidas cosas que sí están permitidas en lenguajes con un tipado más débil, como JavaScript. Por ejemplo, la operación 1 + "1" es perfectamente válida en JavaScript, pero provoca un error de ejecución en Elixir.


* **Tipado dinámico:** No se declara el tipo explícitamente, se asigna en tiempo de ejecución.

* **Tipado fuerte:** No hay conversiones implícitas entre tipos incompatibles.

* **Inferencia de tipos:** Elixir detecta automáticamente el tipo de las variables.

* **Patrones de asignación:** Se usa = para hacer matching de estructuras de datos.



> **1. Tipado Dinámico**

No es necesario declarar el tipo de una variable antes de usarla.
El tipo se asigna en tiempo de ejecución según el valor que almacena la variable.
Se puede reasignar una variable con un valor de un tipo diferente.

Ejemplo:

x = 10        # x es un número entero
x = "Hola"    # Ahora x es una cadena de texto

En este caso, x primero es un número (integer), pero luego se le asigna un string, sin necesidad de especificar tipos.


> **2. Tipado Fuerte**

No se permite la conversión implícita entre tipos incompatibles.
Por ejemplo, no puedes sumar un número y un string directamente:

Ejemplo incorrecto:

IO.puts(10 + "5")   # Error: no se puede sumar un número y un string

Forma correcta (conversión explícita):

IO.puts(10 + String.to_integer("5"))  # Salida: 15


> **3. Principales Tipos de Datos en Elixir**

Elixir ofrece varios tipos de datos, incluyendo:

Números:
*  integer (enteros): 1, -42, 1000
*  float (decimales): 3.14, -0.25
*  Booleanos: true, false
*  Átomos: :ok, :error, :elixir
*  Cadenas (Strings): "Hola mundo"
*  Listas: [1, 2, 3, 4]
*  Tuplas: {:ok, "Mensaje"}
*  Mapas (Diccionarios clave-valor): %{nombre: "Juan", edad: 30}
*  Funciones anónimas: fn x -> x * 2 end

> **4. Inferencia de Tipo**

Elixir infiere automáticamente el tipo de los valores asignados a las variables.
Puedes verificar el tipo con la función is_*.

Ejemplo:

IO.puts is_integer(10)      # true
IO.puts is_float(3.14)      # true
IO.puts is_atom(:ok)        # true
IO.puts is_list([1, 2, 3])  # true



**Paradigmas en los que enmarca**

Cuando nos encontremos desarrollando en Elixir lo haremos utilizando el paradigma de programación funcional, dejando a un lado el tema de objetos para concentrarse principalmente en funciones y módulos.



**Ejecución: compilado/interpretado/híbrido**

La sintaxis se basa en la sintaxis de **Ruby**

Ejemplo: 

![Ejemplo Elixir](https://github.com/user-attachments/assets/9bea6615-4f1d-44e4-a299-f10726655ba5)


Todo el código en Elixir, se organiza en módulos con defmodule y dentro de esos módulos se declaran las funciones que compondrán nuestra aplicación. 
Las funciones pueden ser públicas def y accesibles desde fuera del módulo, o privadas defp y solo accesibles si son llamadas desde dentro del mismo módulo. Las funciones en Elixir se distinguen por su nombre y número de parámetros (arity). La función get_message del ejemplo es descrita por el compilador de Elixir como get_message/1. Si tuviéramos otra función con el mismo nombre, pero que recibiera dos parámetros sería get_message/2.


GenbetaDev.Syntax.Example1:


* **defmodule GenbetaDev.Syntax.Example1 do**: Define un módulo llamado GenbetaDev.Syntax.Example1. Todos los métodos o funciones dentro de este módulo pertenecerán a él.

* **Función print(option):** Esta función toma un argumento llamado option.
option |> get_message |> IO.puts: Aquí, option se pasa como argumento a la función get_message, que devuelve un mensaje basado en el valor de option. Luego, el resultado se imprime en la consola usando IO.puts.

* **Función Privada get_message(opt):**
Esta es una función privada (defp) que recibe un argumento llamado opt.
Utiliza una expresión cond para evaluar diferentes casos:
Si opt es igual a 1, devuelve "Hello".
Si opt es igual a 2, devuelve "Hello, World".
En cualquier otro caso (true), devuelve "Hello planet Earth".


***


### **4. Curiosidades** 

**⚡ 2. Concurrencia extrema sin estrés**

Gracias a la Máquina Virtual de Erlang (BEAM), **Elixir **maneja miles o incluso millones de procesos en paralelo sin problemas de rendimiento.
Empresas como WhatsApp usan BEAM para soportar millones de usuarios con pocos servidores.

**🔄 3. "Todo es inmutable"**

Las variables en Elixir son inmutables, lo que significa que no pueden cambiar su valor después de ser asignadas.
Esto evita errores de estado compartido y hace que el código sea más seguro en entornos concurrentes.

**🧩 4. Programación funcional pura**
Elixir es un lenguaje funcional, lo que significa que favorece el uso de **funciones puras** (sin efectos secundarios).
**No tiene bucles tradicionales (for, while),** sino que usa recursión y funciones de alto orden (map, reduce, filter).

**🚀 5. Usado en empresas de alto tráfico**

Empresas como Discord, Pinterest, Bleacher Report y Lonely Planet usan Elixir para manejar millones de usuarios en tiempo real.
En Discord, Elixir permite manejar más de 5 millones de mensajes por segundo.

**🔥 6. Supervisores: Código que nunca muere**

En Elixir, los procesos pueden fallar, pero se reinician automáticamente usando supervisores.
Este modelo de "Let it crash" viene de Erlang y permite que las aplicaciones sean altamente resilientes.

**💎 7. Sintaxis inspirada en Ruby, pero con superpoderes**
La sintaxis de Elixir es clara y expresiva, similar a Ruby, pero con todas las ventajas de un lenguaje funcional.

**🔌 8. Soporta Metaprogramación y Macros**
Puedes escribir código que genere código usando macros.
Esto permite crear DSLs (Lenguajes específicos de dominio) dentro de Elixir.

**🔮 9. Elixir tiene su propio framework web: Phoenix**
Phoenix es un framework web optimizado para rendimiento y escalabilidad.
Es más rápido que Rails o Django y soporta WebSockets en tiempo real de forma nativa.

**🏆 10. Comunidad pequeña pero poderosa**
Aunque no es tan popular como JavaScript o Python, la comunidad de Elixir es muy activa y entusiasta.
Existen meetups, conferencias y recursos para aprender Elixir rápidamente.


***


### **5. IDEs**

**🔹1. VS Code (Visual Studio Code) ✅ Recomendado**

Empresa: Microsoft

Licencia: [MIT (código fuente) + Licencia propietaria (binarios)](https://github.com/microsoft/vscode)

Extensión: [ElixirLS (Elixir Language Server)](https://marketplace.visualstudio.com/items?itemName=JakeBecker.elixir-ls)

Características:

✔ Autocompletado
✔ Depuración
✔ Formateo automático
✔ Diagnósticos y sugerencias
✔ Soporte para Phoenix

Ideal para: Programadores de Elixir de todos los niveles.

**🔹 2. IntelliJ IDEA con el plugin de Elixir**

Empresa: JetBrains

Licencia:
* Community Edition: Apache 2.0 (Open-source y gratuita).
* Ultimate Edition: Licencia propietaria de pago.

Requiere: Instalar el [plugin de Elixir](https://plugins.jetbrains.com/plugin/7522-elixir).

Características:

✔ Resaltado de sintaxis
✔ Soporte para Phoenix
✔ Autocompletado avanzado
✔ Inspección de código

Ideal para: Desarrolladores que ya usan IntelliJ para otros lenguajes como Java o Kotlin.

**🔹 3. Sublime Text**

Empresa: Sublime HQ Pty Ltd

Licencia: Propietaria (pago único, con versión de prueba gratuita)

Extensión: ElixirSublime

Características:

✔ Resaltado de sintaxis
✔ Soporte básico para código Elixir

Ideal para: Quienes prefieren un editor ligero y rápido.

**🔹 4. Emacs con [Alchemist](https://github.com/tonini/alchemist.el)**

Empresa: Proyecto GNU (Free Software Foundation)

Licencia: GPL v3 (100% Software Libre)

Paquete: Alchemist

Características:

✔ Herramientas avanzadas para Elixir
✔ Integración con Mix y IEx
✔ Inspección de código

Ideal para: Desarrolladores avanzados que ya usan Emacs.

**🔹 5. Vim / Neovim**

Empresa: Comunidad Open Source

Licencia:
* Vim: Licencia Vim (similar a GPL, pero permite distribución sin código fuente).
* Neovim: Apache 2.0 (100% Open Source).


Plugins recomendados:
[elixir.nvim](https://github.com/mhanberg/elixir.nvim)
[vim-elixir](https://github.com/elixir-editors/vim-elixir)

Características:

✔ Resaltado de sintaxis
✔ Soporte para Mix e IEx

Ideal para: Usuarios avanzados de Vim.

**¿Cuál elegir?**


✅ Si buscas facilidad y productividad → VS Code con ElixirLS

✅ Si ya usas IntelliJ → IntelliJ con el plugin de Elixir

✅ Si prefieres ligereza → Sublime Text

✅ Si eres fan de Emacs → Emacs con Alchemist

✅ Si amas Vim/Neovim → vim-elixir


**Para la mayoría de los casos, VS Code + ElixirLS es la mejor opción. 🚀**

***


### **6. Frameworks**

Para la parte web, Chris McCord creó un framework web para aplicaciones que requieren comunicaciones en tiempo real [Phoenix](https://www.phoenixframework.org/). Es el framwork más popular y, para quien quiera iniciarse en Elixir, es el más adecuado, pues tiene más documentación y soporte.


**🔹 1. Phoenix 🚀 (El más popular)**

Empresa: Comunidad Open Source (Mantenido por DockYard y Chris McCord)

Licencia: MIT (100% Open Source)

Características:

✔ Framework rápido y escalable basado en Ecto y Plug.

✔ Soporta WebSockets y LiveView para aplicaciones en tiempo real.

✔ Manejo eficiente de miles de conexiones simultáneas con pocos recursos.

✔ Inspirado en Ruby on Rails, pero con mejor rendimiento.

Ideal para:

✅ Aplicaciones web modernas y escalables.

✅ Sitios en tiempo real como chats, dashboards, redes sociales.

✅ API REST y GraphQL con Absinthe.

✅ Alternativa más rápida y concurrente a Rails o Django.


**🔹 2. Nerves 🤖 (Para IoT y hardware)**

Empresa: Comunidad Open Source (Apoyado por DockYard y la Fundación Nerves)

Licencia: Apache 2.0

Características:

✔ Framework para programar dispositivos embebidos (IoT) con Elixir.

✔ Uso eficiente de memoria y energía.

✔ Compatible con Raspberry Pi, BeagleBone, ESP32 y más.

✔ Sistema de archivos solo lectura, ideal para dispositivos industriales.

Ideal para:

✅ Proyectos de Internet de las Cosas (IoT).

✅ Desarrollo de robots y sistemas embebidos.

✅ Empresas que buscan una alternativa a C/C++ en hardware.


**🔹 3. Broadway 📦 (Procesamiento de datos en tiempo real)**

Empresa: Mantenido por Plataformatec (ahora parte de Nubank)

Licencia: Apache 2.0

Características:

✔ Optimizado para procesamiento de datos en streaming.

✔ Integración con Kafka, RabbitMQ, SQS y Google Pub/Sub.

✔ Manejo de altas tasas de mensajes con concurrencia nativa.

Ideal para:

✅ Empresas que manejan grandes volúmenes de datos en tiempo real.

✅ Procesos de ETL, logs y sistemas de mensajería.

✅ Alternativa a Apache Flink o Spark Streaming.

**🔹 4. Ash Framework 🔥 (Para desarrollo rápido de APIs y sistemas empresariales)**

Empresa: Comunidad Open Source

Licencia: Apache 2.0

Características:

✔ Generación automática de APIs y CRUD.

✔ Integración con Ecto y Phoenix.

✔ Soporte para GraphQL y JSON API.

Ideal para:

✅ Empresas que necesitan generar APIs rápidamente.

✅ Proyectos con mucha lógica de datos.

✅ Alternativa a Django REST Framework o Ruby Grape.

**🔹 5. Scenic 🖥 (Para interfaces gráficas en Elixir)**

Empresa: Comunidad Open Source

Licencia: Apache 2.0

Características:

✔ Framework para crear interfaces gráficas en Elixir sin necesidad de HTML/CSS.

✔ Usa OpenGL para gráficos en 2D/3D.

✔ Optimizado para dispositivos táctiles e interfaces embebidas.

Ideal para:

✅ Aplicaciones gráficas en sistemas embebidos e industriales.

✅ Sistemas con pantallas táctiles y dashboards gráficos.

**🔹 6. Axon 🧠 (Machine Learning en Elixir)**

Empresa: Comunidad Open Source (Creado por Sean Moriarity)

Licencia: Apache 2.0

Características:

✔ Alternativa a TensorFlow/PyTorch en Elixir.

✔ Basado en Nx (Numerical Elixir) para cálculos optimizados en CPU/GPU.

✔ Soporta redes neuronales y modelos de Deep Learning.

Ideal para:

✅ Investigadores de Machine Learning en Elixir.

✅ Aplicaciones que necesitan procesamiento numérico eficiente.



**¿Cuál elegir?**


✅ Para desarrollo web: Phoenix

✅ Para IoT y hardware: Nerves

✅ Para Big Data y streaming: Broadway

✅ Para APIs rápidas: Ash

✅ Para gráficos y UI: Scenic

✅ Para inteligencia artificial: Axon



***

