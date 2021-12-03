Welcome to the tramites wiki!
# Coding Standard

## Estructura del proyecto**

```bash
.

├── App.js

├── app.json

├── babel.config.js

├── Main.js

├── node\_modules

├── package.json

├── setup-tests.js

├── README.md

├── app

│ ├──assets

│ │ └── jsons

│ ├── components

│ │ └── about

│ │ ├── AboutScreen.js

│ │ ├── AboutItem.js

│ │ ├── \_\_tests\_\_

│ │ │ ├── aboutScreen.test.js

│ │ │ └── aboutItem.test.js

│ │ └── styles

│ │ ├── aboutScreen.js

│ │ └── aboutItem.js

│ ├── styles

│ │ ├── globalStyles.js

│ │ └── colors.js

│ └── navigation

```

Se sigue la siguiente estructura de directorios:

- **app.-**
  - **assets.-** contiene todas los archivos que son usados por los componentes. no contienen lógica del negocio, son las siguientes tipos de archivos: archivos JSON, fuentes (ttf), Imagenes (PNG SVG) como logos e Iconos y archivos de texto plano
  - **componentes.-** Contiene todos los componentes de la aplicación, se estructuran de la siguiente forma
    - Directorio con el nombre de la página o ventana ( **about** ), y contiene componentes que constituyen el componente principal si se nombran usando [snake case](https://en.wikipedia.org/wiki/Snake_case).
      - Los componentes se nombran usando [camel case](https://en.wikipedia.org/wiki/Camel_case) con la primera letra siempre en mayúscula y si es el componente principal debe terminar con `Screen` (AboutScreen.js).
    - **\_\_test\_\_**** ,** es el directorio que contiene todos los archivos de pruebas de los componentes que estén dentro del directorio padre (about).
      - Los Archivos de pruebas tienen una doble extensión tal que: `aboutScreen.test.js` y se nombran usando [camel case](https://en.wikipedia.org/wiki/Camel_case)
    - **styles,** contiene los archivos de estilos de los componentes que están dentro del directorio padre (about)
      - Los archivos de estilos se nombran usando [camel case](https://en.wikipedia.org/wiki/Camel_case) (aboutScreen.js)
  - **styles.-** Contiene únicamente estilos globales que pueden componerse en un `globalStyles.js`, tales como: colores, textos (tamaños y fuentes), y otros que sean de uso general y no en un componente en particular
  - **navigation.-** Contiene archivos y la arquitectura para la navegación dentro de la aplicación, puede contener protección de rutas si es necesario.

- **Estándar Global**
  - **Indentado:** 2 espacios.
  - **ESLint:** Asegura que el código escrito sigue los estándares acordados y además de verificar el uso de importaciones o variables que no son usadas, también para asegurar que se corran las pruebas y los estándares sean respetados antes de hacer un push al repositorio de Github
- **Contenido de Componentes:** Se consideran los archivos de &quot;componentes&quot;, no así los archivos de estilos, navegación, context, test, o que estén en el directorio &#39;assets&#39;.
  - Máximo de líneas de código: **200.**
  - Máximo de columnas: **100.** Se permite exceder este límite en casos de URLs o importaciones
  - Uso de componentes funcionales (Functional components)
  - En caso que que un componente requiera más de un &#39;prop&#39; se coloca cada &#39;prop&#39; en una nueva línea indentada al componente:

![](RackMultipart20211203-4-mfg1z7_html_82adcc808627c3b2.png)

  - Se provee un prop &#39;testID&#39; para las pruebas que se realizan.
  - Los archivos de componentes no contienen código que pertenezca a los estilos del mismo a excepción de la importación de los estilos que le corresponden: import {styleComponent as styles } from &#39;path/to/styles&#39;

- **Test:** Los archivos de pruebas van dentro del directorio: &#39;\_\_test\_\_&#39; y llevan el nombre con la extensión &#39;.test.js&#39; usando [camel case](https://en.wikipedia.org/wiki/Camel_case) ejm.: &#39;componentExample.test.js&#39;
  - Cada archivo de prueba tiene un &#39;describe&#39; que describe el componente que se está testeando, dentro se encuentran las pruebas unitarias del componente, deben contener la siguiente información:
    - Describen la función que están probando.
    - Describe el escenario
    - El resultado esperado

![](RackMultipart20211203-4-mfg1z7_html_aacbbf4119935ba.png)