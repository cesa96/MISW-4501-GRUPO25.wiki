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

### Despliegue de Microservicios

![Despliegue de Microservicios](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/75eeeecb-a102-416a-9a6a-2e14cfd146c5)

### Dominio de Microservicios

![Dominio microservicios](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/702b9e5c-7e54-4f3a-9565-c194839076e6)

### Monitoreo

![Monitoreo](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/e7a7fa05-3f83-4261-b8e7-9a3a3f2c4a0f)

### Escalabilidad

![Escalabilidad](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/b076c135-0e89-4172-b83e-9d8ec984d159)
