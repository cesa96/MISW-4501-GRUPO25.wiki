# PROPÓSITO DEL EXPERIMENTO
Evaluar la capacidad de escalabilidad del sistema para determinar cómo responde a un incremento de 30 a 100 usuarios concurrentes y cuántas instancias se requieren para mantener un rendimiento óptimo. 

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

![image](https://github.com/cesa96/MISW-4501-GRUPO25/assets/89115318/1f6ce5a2-10e9-40e3-9bc5-99c865d26760)

# RESULTADOS 

Se ejecutaron 8 escenarios

- Escenario 1: 1 replica 30 usuarios
- Escenario 2: 1 replica 100 usuarios
- Escenario 3: 2 replica 30 usuarios
- Escenario 4: 2 replica 100 usuarios
- Escenario 5: 3 replica 30 usuarios
- Escenario 6: 3 replica 100 usuarios
- Escenario 7: 4 replica 30 usuarios
- Escenario 8: 4 replica 100 usuarios

En cada escenario se recolectaron los datos. 

| Escenario                | Datos | Promedio (ms) | Mediana (ms) | 90% | 95% | 99% | Mínimo | Máximo |  Error % | Duración   | Recividos | Kb/sec |
| ------------------------ | ----- | ------------- | ------------ | --- | --- | --- | ------ | ------ | -------- | ---------- | --------- | ------ |
| 1 Replica - 30 Usuarios  | 5000  | 164           | 160          | 214 | 229 | 268 | 101    | 336    | 0.000%   | 15.928.640 | 46.51     | 51.64  |
| 1 Replica - 100 Usuarios | 5000  | 549           | 544          | 659 | 714 | 974 | 137    | 1060   | 0.000%   | 17.475.796 | 51.03     | 56.66  |
| 2 Replica - 30 Usuarios  | 5000  | 134           | 126          | 173 | 193 | 223 | 101    | 263    | 0.000%   | 18.422.992 | 53.79     | 59.73  |
| 2 Replica - 100 Usuarios | 5000  | 271           | 276          | 358 | 381 | 435 | 103    | 628    | 0.000%   | 33.563.805 | 98.00     | 108.82 |
| 3 Replica - 30 Usuarios  | 5000  | 126           | 118          | 156 | 171 | 227 | 100    | 291    | 0.000%   | 19.936.204 | 58.21     | 64.64  |
| 3 Replica - 100 Usuarios | 5000  | 208           | 184          | 315 | 379 | 559 | 102    | 723    | 0.000%   | 41.645.844 | 121.60    | 135.02 |
| 4 Replica - 30 Usuarios  | 5000  | 122           | 117          | 142 | 153 | 223 | 102    | 270    | 0.000%   | 20.598.737 | 60.15     | 66.78  |
| 4 Replica - 100 Usuarios | 5000  | 176           | 161          | 256 | 291 | 392 | 100    | 507    | 0.000%   | 48.847.206 | 142.63    | 158.37 |


# Conclusiones

- Se puede concluir que con una sola replica del microservicio el sistema responde en menos de 200 ms cuando se trabaja con 30 usuarios lo cual está de acuerdo con las medidas para el atributo de calidad de desempeño que se definió. 
- Si esperamos que el usuario no vea impacto en su desempeño en los momentos picos de trabajo aun cuando hayan 100 usuarios conectados,  esperamos que el desempeño se mantenga en menos de 200 milisegundos. 
- Dado lo anterior podemos concluir que mínimo de replicas para cada microservicio será de 1 lo que dará un desempeño acorde a los atributos de calidad. 
- Para mantener el desempeño cuando se escalen los usuarios hasta 100 se concluye que se deben usar 4 replicas de cada microservicio lo cual permitirá que los usuarios no vean disminución en el desempeño de la aplicación. 

