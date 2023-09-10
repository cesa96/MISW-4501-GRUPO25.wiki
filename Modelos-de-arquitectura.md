A continuación en encuentran los modelos de arquitectura del proyecto:

### Modelo de contexto

![Modelo de Contexto](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/4751b689-735a-4258-917a-faa6ddbb73cb)

El diagrama de contexto del proyecto representa de manera clara las relaciones entre los actores clave y los diversos componentes del sistema. Los actores, que incluyen al usuario administrador empresa cliente, usuario de selección de empresa cliente, usuarios funcionarios de ABC Jobs, directores de ABC Jobs y usuarios candidatos los cuales interactúan a través de dos portales principales: el portal de empresas y el portal de candidatos. Estos portales se conectan a través del módulo de búsqueda avanzada, lo que permite a las empresas clientes buscar y evaluar candidatos de manera eficiente. Además, ambos portales están vinculados al sistema contable y al sistema de gestión existente en ABC Jobs, lo que garantiza una integración efectiva y un flujo de información coherente en toda la organización. 


### Modelo funcional

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/4221ee98-ac6f-4d49-bfcd-1fbefaec5a13)


El modelo funcional propuesto para el sistema destaca una organización clara y coherente de las funcionalidades clave. En el componente "Empresas", se agrupan las tareas de administración de empresas. Existe un componente intermedio para la búsqueda de candidatos para perfiles. Este componente se comunica con el componente "Candidatos", que abarca el registro de candidatos y entrevistas. Este enfoque estructurado y modular del modelo funcional promete una gestión eficiente de talento tecnológico remoto, permitiendo un seguimiento y control precisos tanto de las empresas como de los candidatos en todo el ciclo de selección y evaluación.

### Modelo de despliegue

![Modelo de despliegue](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/42f74d0c-f593-4e66-a8a2-7eb395a61b97)

En el contexto de este proyecto, se ha desarrollado un modelo de despliegue que establece una estructura de 4 servidores claramente definida para el sistema. En primer lugar el "Servidor Empresas", el "Servidor Selección", el "Servidor Candidatos" y Finalmente se encuentra el "Servidor Motor de Búsqueda". Este diseño de despliegue proporciona una base sólida y organizada para la implementación del sistema, asegurando una distribución efectiva de las funcionalidades en servidores dedicados, lo que facilita la gestión y el mantenimiento del proyecto en su totalidad.

### Despliegue de Microservicios

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/c9566b8e-9de8-4907-a718-cf26081010f2)

En esta vista de despliegue se registran las siguientes decisiones de diseño:
- El aplicativo será de estilo microservicios y no monolítico.
- Se pueden ver las relaciones que tendrán los microservicios.
- Se puede ver que cada microservicio (Siempre y cuando necesite acceso a datos) tendrán su base de datos independiente aunque externa al microservicio con el fin de respetar la stateless de cada componente. 
- Se puede ver el microservicio que permitirá validar la autorización sobre un componente y el microservicio que validará la integridad de cada información que sea procesada por el sistema. 

### Modelo de dominio

![Modelo de dominio](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/98d5adeb-0f7e-4cf6-9ab8-0194958eb3dd)

El diagrama de dominio desempeña un papel crítico en este proyecto al proporcionar una representación visual clara de las entidades y relaciones clave. Su importancia radica en su capacidad para ofrecer una visión integral de la estructura de datos del sistema, lo que nos permite tanto equipo como a los interesados comprender y planificar mejor las interacciones entre empresas, perfiles y candidatos de los procesos de ABC Jobs. Además proporciona una base sólida para el diseño de la base de datos y la implementación del sistema en su conjunto ya que brinda claridad y promueve una comunicación efectiva entre todas las partes involucradas.




