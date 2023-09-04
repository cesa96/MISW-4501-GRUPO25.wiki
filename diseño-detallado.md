A continuación en encuentra el enlace a los diagramas de diseño detallado del proyecto:

### Estilo N-Niveles

![Estilo N-Niveles](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/c929bca7-c4a4-4103-90f3-e46d3de63a9b)

Una de las decisiones de diseño es construir el sistema por capas, que nos permitan dividir las responsabilidades. De tal manera que hemos combinado el estilo de microservicios con el estilo de capas. 

- Se coloca la capa de front-end que permitiráel diseño de las diferentes formas de interacción con la información, web y mobil. 
- Una capa de seguridad qeu será independiente y se encargará de validar la integridad, consistencia y autorización sobre la información. 
- Un api gateway (nos soportaremos en tecnología AWS) que permitirá el acceso a los distintos microservicios. 
- La capa de microservicios que manejará la lógica de negocios y de acceso a datos. 
- Por último, y que en este momento no se ve en el diagrama, una capa de base de datos en Postgres que será independiente para cada uno de los microservicios pero no incluída dentro del microservicio para poder cumplir con la premisa de que cada componente de microservicios sea sin estado. 




### Detalle de información

![Información](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/b80b5722-5b68-49c4-9264-8e76343b3831)


Incluímos este diagrama de información para poder visualizar el flujo de información entre los diferentes componentes (microservicios)

- Se ve como desde el componente de empresas vamos a registrar la información de los perfiles que va a solicitar para sus proyectos. 
- También se puede visualizar como el micros servicio de aplicación va a enlazar la información entre todos los demás microservicios, ya que desde ahí se valida los candidatos que se asocian a una empresa y sobre las aplicaciones (En estado seleccionada) se hacen las evaluaciones de desempeño. 


### Despliegue de Microservicios

![Despliegue de Microservicios](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/75eeeecb-a102-416a-9a6a-2e14cfd146c5)

En esta vista de despliegue se registran las siguientes decisiones de diseño:
- El aplicativo será de estilo microservicios y no monolítico.
- Se pueden ver las relaciones que tendran los microservicios.
- Se puede ver que cada microservicios (Siempre y cuando necesite acceso a datos) tendrán su base de datos independiente aunque externa al microservicio con el fin de respetar la stateless de cada componente. 
- Se puede ver el micro servicios que permitirá validar la autorización sobre un compoente y el microservicios que validará la integridad de cada informacieon que sea procesada por el sistema. 



### Dominio de Microservicios

![Dominio microservicios](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/702b9e5c-7e54-4f3a-9565-c194839076e6)

- En este diagrama se puede ver el modelo de clases del aplicativo
- Tambien se puede ver la relación de cada clase con el microservicio al que pertenece lo que nos ayuda a determinar en que base de datos va a encontrares la información. 

### Monitoreo

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/2f7db24f-c5fd-4da0-8ac3-90b1aa2af4b4)


![Monitoreo](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/e7a7fa05-3f83-4261-b8e7-9a3a3f2c4a0f)

- Con este diagrama de actividades correspondiente a la vista lógica hemos decidimos detallar como será el monitoreo de las funcionalidades de los microservicios apra que se garantice que el proceso correcto siempre esté disponible y así evitar fallas en los procesos. 



### Escalabilidad

![Escalabilidad](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/b076c135-0e89-4172-b83e-9d8ec984d159)

Utilizamos este modelo para expresar las siguiente desiciones de arquitectura:

- Se decide el modelo de microservicios para facilitar la escalabilidad
- Se decide utilizar la plataforma AWS y el servicio EKS para favorecer la escalabilidad de los diferentes componentes.


### Seguridad

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/73536bcd-8962-43db-9e35-45e1564eedca)

- Se decide por el patron de autorizador para garantizar el acceso a los microservicios. 
- Se decide utilizar el patrón de validador de integridad para garantizar la integridad de los datos del sistema a través de un microservicio que realice de forma independiente esta validación. 



