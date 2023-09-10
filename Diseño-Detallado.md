A continuación en encuentra el enlace a los diagramas de diseño detallado del proyecto:

### Estilo N-Niveles

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/8036e0e6-7580-4dce-a567-d2b5c4ec5cdc)

Una de las decisiones de diseño es construir el sistema por capas, que nos permitan dividir las responsabilidades. De tal manera que hemos combinado el estilo de microservicios con el estilo de capas. 

- Se coloca la capa de front-end que permitirá el diseño de las diferentes formas de interacción con la información, web y movil. 
- Una capa de seguridad que será independiente y se encargará de validar la integridad, consistencia y autorización sobre la información. 
- Un Api Gateway (nos soportaremos en tecnología AWS) que permitirá el acceso a los distintos microservicios. 
- La capa de microservicios que manejará la lógica de negocios y de acceso a datos. 
- Por último, y que en este momento no se ve en el diagrama, una capa de base de datos en Postgres que será independiente para cada uno de los microservicios pero no incluida dentro del microservicio para poder cumplir con la premisa de que cada componente de microservicios sea sin estado. 

### Detalle de información

![Información](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/b80b5722-5b68-49c4-9264-8e76343b3831)


Incluimos este diagrama de información para poder visualizar el flujo de información entre los diferentes componentes (microservicios)

- Se ve como desde el componente de empresas vamos a registrar la información de los perfiles que va a solicitar para sus proyectos. 
- También se puede visualizar como el microservicio de aplicación va a enlazar la información entre todos los demás microservicios, ya que desde ahí se valida los candidatos que se asocian a una empresa y sobre las aplicaciones (En estado seleccionada) se hacen las evaluaciones de desempeño. 


### Despliegue de Microservicios

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/c9566b8e-9de8-4907-a718-cf26081010f2)

En esta vista de despliegue se registran las siguientes decisiones de diseño:
- El aplicativo será de estilo microservicios y no monolítico.
- Se pueden ver las relaciones que tendrán los microservicios.
- Se puede ver que cada microservicio (Siempre y cuando necesite acceso a datos) tendrán su base de datos independiente aunque externa al microservicio con el fin de respetar la stateless de cada componente. 
- Se puede ver el microservicio que permitirá validar la autorización sobre un componente y el microservicio que validará la integridad de cada información que sea procesada por el sistema. 


### Dominio de Microservicios

![Dominio microservicios](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/702b9e5c-7e54-4f3a-9565-c194839076e6)

- En este diagrama se puede ver el modelo de clases del aplicativo
- También se puede ver la relación de cada clase con el microservicio al que pertenece lo que nos ayuda a determinar en que base de datos va a encontrares la información. 

### Monitoreo - Switch Breaker

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/f130f780-116b-41d2-ad13-93bb066f88d3)


- Se aplicará para todos los componentes, con excepción de Búsqueda el patrón swith breaker,  cada microservicios asociado a un componente tendrá un microservicio adicional que hará de switch breaker entre el API GATEWAY y el componente. Dependiendo del estado (Close, open o half open) el switch solicitará respuesta (Close),  hará ping (half close),  o no se comunicará (open) con el componente. 

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/1bc2ad1a-577e-4a8a-939b-84d1e8ab9e92)

- En el diagrama de estados se pueden ver los estados que se trabajaran en el patrón. 

> - Close: Cuento el sistema está trabajando correctamente, o los errores no han alcanzado el límite definido
> - Open: Se alcanza el límite de errores y el sistema no se comunicará con el componente del negocio. Cambiará a Half-open luego de un tiempo de espera
> - Half-open: Hace ping hacia los componentes de negocio, si responden cambia a Close de lo contrario vuelve a OPEN. 

### Búsquedasa - Publicador/Suscriptor

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/7b30a659-8899-48c8-9df4-ad5b64e52377)

- El componente de búsqueda se dividirá en 3 componentes independientes para aplicar el patrón Publicador/Suscriptor
> - Busqueda: Recibirá y responderá las peticiones del API Gateway. Publicará las búsquedas en la cola de búsqueda y leerá los resultados que registre el motor de búsqueda
> - Cola de Búsquedas: Recibirá y almacenará las peticiones de búsqueda mientras son resueltas. 
> - Motor de Búsqueda: Procesará las búsquedas que encuentre en la Cola de Búsquedas y registrará los resultados. 

- La aplicación de este patrón permitirá evitar tiempos de espera del cliente al realizar búsquedas y bloqueos sobre los servicios que responden al api gateway favoreciendo de esta forma el atributo de calidad de desempeño en su dimesión de latencia. 


### Escalabilidad

![Escalabilidad](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/b076c135-0e89-4172-b83e-9d8ec984d159)

Utilizamos este modelo para expresar las siguiente desiciones de arquitectura:

- Se decide el modelo de microservicios para facilitar la escalabilidad
- Se decide utilizar la plataforma AWS y el servicio EKS para favorecer la escalabilidad de los diferentes componentes.


### Seguridad

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/73536bcd-8962-43db-9e35-45e1564eedca)

- Se decide por el patrón de autorizador para garantizar el acceso a los microservicios. 
- Se decide utilizar el patrón de validador de integridad para garantizar la integridad de los datos del sistema a través de un microservicio que realice de forma independiente esta validación. 



