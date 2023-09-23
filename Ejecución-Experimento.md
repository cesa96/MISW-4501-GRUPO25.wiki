# BASE DE DATOS

Se creó una base de datos Postgres para soportar el experimento. 

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/dcef480c-1306-44f5-bd44-b7f23b087c5f)


# IMAGEN

Se cargó la imagen docker del servicio del experimento. 

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/4bd92ca4-7388-4c13-b203-f30956974924)

# REST API. 

- Se creó el Deployment (El deployment se realizó 4 veces, con 1 replica, 2 replicas, 3 replicas y 4 replicas) con el fin de validar el performance y la latencia dependiendo del número de usuarios que se conecten al sistema. De esta forma podemos identificar los mínimos y máximos. 

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/d9b46893-2080-4d7e-ab01-0af294a0813a)

- Se agregó el servicio
- Se agregó el ingress para el acceso al servicio. 

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/7dce9ddb-11d4-45b2-b000-fc4a0448ee7f)

# Proyecto JMETER

Se crearon los hilos para la ejecución y los request a los servicios para poder generar la información. 

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/b95a4af4-166a-4c64-be61-424cf363279b)


