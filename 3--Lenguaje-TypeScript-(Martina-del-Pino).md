Autor: Martina del Pino

# Acerca de Typescript 

# HISTORIA DEL LENGUAJE 

TypeScript es un lenguaje de programación desarrollado por Microsoft y lanzado en 2012 como un superconjunto de JavaScript. Su principal objetivo es agregar tipado estático opcional y características avanzadas para facilitar el desarrollo de aplicaciones a gran escala.

Antes de TypeScript, JavaScript carecía de un sistema de tipos robusto, lo que podía generar errores difíciles de detectar. TypeScript resuelve este problema al agregar verificación de tipos en tiempo de desarrollo, lo que ayuda a los programadores a escribir código más seguro y mantenible.

A diferencia de otros lenguajes que compilan a JavaScript, TypeScript no busca reemplazarlo, sino extenderlo. Todo código JavaScript válido también es código TypeScript válido. Esto permite que los desarrolladores adopten TypeScript de manera progresiva sin necesidad de reescribir grandes partes de su código.

Typescript no cuenta con ningún intérprete o máquina virtual que lo ejecute directamente. Primero hay que convertirlo a código javascript y, entonces, ya se puede ejecutar en un entorno de ejecución que disponga de un intérprete de javascript, normalmente el browser o node.js.

## Evolución y versiones destacadas
Desde su lanzamiento, TypeScript ha tenido múltiples actualizaciones que han mejorado su rendimiento, compatibilidad y herramientas para los desarrolladores. 

### Algunas versiones importantes son:
1. TypeScript 1.0 (2014): Primera versión estable, con soporte básico para tipado y clases.
2. TypeScript 2.0 (2016): Introdujo características como tipos opcionales, null y undefined más seguros, y el operador readonly.
3. TypeScript 3.0 (2018): Agregó soporte para parámetros de tipo en tuplas, nuevas utilidades de tipos y mejoras en el rendimiento del compilador.
4. TypeScript 4.0 (2020): Incorporó mejoras en la inferencia de tipos, control de flujo y optimización del editor de código.
5. Versiones recientes (4.x y 5.x): Se han centrado en mejorar la compatibilidad con JavaScript moderno, optimizar el rendimiento del compilador y agregar nuevas herramientas para facilitar la programación funcional y orientada a objetos.

### Futuro de TypeScript
El equipo de desarrollo de Microsoft sigue actualizando TypeScript con mejoras enfocadas en:
1. Mayor integración con JavaScript moderno y frameworks populares como React, Angular y Vue.
2. Optimizaciones en el rendimiento del compilador y el editor de código.
3. Nuevas características de tipado para hacer el lenguaje aún más seguro y expresivo.

# CAMPO DE APLICACIÓN 

TypeScript es un lenguaje versátil utilizado en múltiples áreas del desarrollo de software, principalmente en aplicaciones basadas en JavaScript. Sus principales campos de aplicación incluyen:

1. Desarrollo web (Front-end y Back-end).
2. Desarrollo de aplicaciones móviles.
3. Desarrollo de herramientas de línea de comandos (CLI).
4. Desarrollo de videojuegos.
5. Desarrollo en la nube y microservicios.

# TIPADO DE VARIABLES / ENTORNO DE EJECUCIÓN 

TypeScript sigue un sistema de tipado robusto y flexible, permitiendo escribir código más seguro y escalable, lo que significa que cada variable tiene un tipo de dato asociado. Sin embargo, el compilador puede inferir automáticamente el tipo de una variable según el valor asignado, sin necesidad de declararlo explícitamente.

## Declaración e Inicialización de Variables

El alcance de una variable determina desde dónde se puede acceder a ella dentro de un programa. En TypeScript, existen tres tipos principales de ámbitos:

### Ámbito global:
* Se aplica a las variables declaradas fuera de cualquier función o clase.
* Son accesibles desde cualquier parte del código.

### Ámbito de clase:
* También llamadas campos, son variables declaradas dentro de una clase pero fuera de sus métodos.
* Se accede a ellas mediante instancias de la clase o, si son estáticas, a través del nombre de la clase.

### Ámbito local:
* Se aplica a variables declaradas dentro de funciones, bloques (if, for, etc.).
* Solo son accesibles dentro del bloque donde fueron definidas

### Las variables se declaran usando let o const:
let: Permite declarar variables con ámbito de bloque. Su valor puede cambiar después de la asignación inicial.
const: Se usa para declarar constantes, es decir, valores que no pueden ser reasignados. También tienen ámbito de bloque.

## Tipos de datos

Ofrece una amplia variedad de tipos para definir variables y estructuras de datos. Se pueden clasificar en las siguientes categorías:

### Tipos Primitivos
Son los tipos básicos presentes en la mayoría de los lenguajes de programación:
* number → Números enteros y decimales (let edad: number = 30;).
* bigint → Números enteros grandes (let numeroGrande: bigint = 9007199254740991n;).
* string → Cadenas de texto (let nombre: string = "Juan";).
* boolean → Valores true o false (let activo: boolean = true;).
* symbol → Identificadores únicos.
* any → Puede almacenar cualquier tipo de dato (se recomienda evitar su uso).
* void → Indica que una función no devuelve valor.
* null y undefined → Representan valores vacíos o no inicializados.

### Tipos Definidos por el Usuario
Son estructuras personalizadas para representar información específica de la aplicación:
* enum → Permite definir un conjunto de valores constantes
* class → Para definir objetos y su comportamiento.
* array → Para listas de valores. Ejemplo: let numeros: number[] = [1, 2, 3];.
* function → Define funciones con tipos específicos para parámetros y retorno.

### Tipos Genéricos
Permiten crear componentes reutilizables que trabajan con diferentes tipos de datos sin especificarlos previamente.

### Decoradores
Los decoradores permiten modificar el comportamiento de clases, métodos o propiedades mediante metadatos

## Paradigma

Admite tanto el paradigma orientado a objetos (imperativo) como el paradigma funcional (declarativo).

### Programación Orientada a Objetos (OOP):
* Expande las capacidades de JavaScript al agregar clases, interfaces, herencia y modificadores de acceso.
* Permite un enfoque basado en objetos para organizar el código.

### Programación Funcional (FP):
* Soporta programación funcional, utilizando funciones de orden superior, inmutabilidad, expresiones lambda y composición de funciones.

## Entorno de ejecución

Es un lenguaje compilado pero de una manera diferente a lenguajes como C++ o Java. TypeScript usa un compilador (tsc) que convierte su código en JavaScript estándar para que pueda ejecutarse en cualquier navegador o entorno que soporte JavaScript

### Cómo funciona la compilación en TypeScript?
1. Escribes código TypeScript (.ts).
2. El compilador (tsc) lo convierte en JavaScript (.js).
3. El JavaScript generado se ejecuta en el navegador o en Node.js.

# IDEs 

Los IDEs (Entornos de Desarrollo Integrados) son herramientas de software que facilitan el desarrollo al integrar funcionalidades como edición de código, depuración, pruebas y despliegue en una sola interfaz gráfica. Están diseñados para mejorar la productividad de los desarrolladores, proporcionando un flujo de trabajo más ágil y una gestión eficiente del código.

## 1. Visual Studio Code
Visual Studio Code (VS Code) es uno de los IDEs más populares y utilizados en el mundo del desarrollo web, especialmente con TypeScript.
Plataformas: Windows, Linux, macOS.
Desarrollado por: Microsoft.

### Ventajas de VS Code:
* Compatible con casi cualquier plataforma.
* Excelente rendimiento.
* Gran comunidad de usuarios con extensiones y configuraciones personalizables.
* Código abierto y gratuito.
* Amplio soporte para TypeScript y otras tecnologías web.

### Desventajas de VS Code:
* No permite desacoplar pestañas y moverlas a nuevas ventanas.
* El uso de extensiones puede afectar el rendimiento del IDE, especialmente en proyectos grandes.

## 2. WebStorm
WebStorm es un IDE potente, desarrollado por JetBrains, que se especializa en tecnologías web como JavaScript, TypeScript, HTML y CSS.
Plataformas: Windows, macOS, Linux.
Desarrollado por: JetBrains.

### Ventajas de WebStorm:
* Funcionalidades integradas (como depuración, pruebas y autocompletado) listas para usar, sin necesidad de extensiones adicionales.
* Gran rendimiento y confiabilidad.
* Permite arrastrar y soltar pestañas para crear ventanas nuevas.
* Soporta TypeScript de manera nativa mediante el servicio de lenguaje TypeScript, proporcionando verificación en tiempo real.

### Desventajas de WebStorm:
Precio: Es un producto de pago (aunque ofrece prueba gratuita).
Curva de aprendizaje algo pronunciada para nuevos usuarios.
Requiere más recursos del sistema en comparación con otros IDEs.

## 3. Atom
Atom es un editor de texto gratuito y de código abierto que fue desarrollado por GitHub. Aunque ha sido muy popular, el proyecto ha sido descontinuado.
Plataformas: Windows, macOS, Linux.
Desarrollado por: GitHub.

### Ventajas de Atom:
* Código abierto y gratuito.
* Alta personalización con extensiones y complementos.
* Amplia base de usuarios y buena documentación.

### Desventajas de Atom:
* Desempeño: El uso de extensiones puede afectar significativamente el rendimiento.
* Requiere personalizaciones extensas para adaptarse a un flujo de trabajo más avanzado.
* Descontinuado: GitHub ha dejado de mantener el proyecto, lo que significa que no recibirá más actualizaciones ni soporte.

# FRAMEWORKS 

Un framework es un conjunto de herramientas y bibliotecas que proporciona una estructura básica para desarrollar aplicaciones de manera más rápida y eficiente, ayudando a organizar el código y facilitando tareas comunes.

Los 10 frameworks más populares que se pueden usar con TypeScript:

1. Angular: Framework completo para el desarrollo de aplicaciones web de una sola página (SPA) basado en TypeScript. Es muy popular en grandes proyectos y empresas.
2. NestJS: Framework para aplicaciones backend, basado en Node.js y TypeScript. Ofrece una estructura modular y se inspira en Angular para la organización de código.
3. React : Biblioteca para la construcción de interfaces de usuario que, aunque no es un framework en sentido estricto, es muy utilizado con TypeScript para construir aplicaciones de una sola página (SPA).
4. Next.js: Framework para React que facilita el desarrollo de aplicaciones con renderizado en el lado del servidor (SSR) y generación de sitios estáticos.
5. Vue 3 : Framework progresivo que facilita la creación de interfaces de usuario y es completamente compatible con TypeScript en su versión 3.
6. SvelteKit: Framework que usa Svelte para crear aplicaciones web rápidas y reactivas, con soporte completo para TypeScript.
7. Express.js : Framework minimalista y flexible para aplicaciones web y API en Node.js, ampliamente utilizado con TypeScript para mejorar la seguridad y escalabilidad del código.
8. Ionic : Framework para desarrollar aplicaciones móviles híbridas utilizando tecnologías web como HTML, CSS y JavaScript, con soporte robusto para TypeScript.
9. LoopBack 4: Framework para crear API RESTful y microservicios utilizando Node.js y TypeScript, ideal para aplicaciones backend escalables.
10. Gatsby: Framework basado en React que permite crear sitios web estáticos y aplicaciones web con optimización de rendimiento, utilizando TypeScript para mejorar la seguridad y el mantenimiento del código.

# CURIOSIDADES 

 1. ¿Sabías que TypeScript se basa en el estándar ECMAScript, lo que le permite incorporar rápidamente las nuevas características de JavaScript? Esto significa que puedes disfrutar de las últimas funcionalidades de JavaScript mientras aprovechas las ventajas adicionales de TypeScript, como la tipificación estática y una mayor seguridad en el código. ¡Es una excelente manera de escribir código más mantenible y escalable!

2. TypeScript se compila a JavaScript, lo que lo hace totalmente compatible con cualquier entorno que soporte JavaScript, desde navegadores web hasta servidores Node.js. Además, es un proyecto de código abierto con una comunidad activa de desarrolladores que continuamente contribuyen a su mejora y crecimiento, asegurando que siempre esté actualizado con las mejores prácticas y herramientas. ¡Así que es un lenguaje que está en constante evolución!

3. En el futuro, TypeScript continuará evolucionando para hacer que el desarrollo de aplicaciones sea aún más eficiente. Con el aumento del uso de tecnologías como React, Angular y Node.js, TypeScript se está consolidando como el lenguaje de referencia para proyectos a gran escala. Se espera que continúe mejorando su soporte para tipos más complejos y su integración con nuevas características de JavaScript, como el soporte completo para "pattern matching" (coincidencia de patrones) y mejoras en la inferencia de tipos. ¡Así que el futuro de TypeScript promete seguir siendo brillante y revolucionar aún más el desarrollo web y de aplicaciones!
