## Ramas
  
|Nombre rama   |Propósito   |
|---|---|
|Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Hotfix | Esta rama temporal se crea para corregir errores presentados en producción.  |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Convenciones de nombramiento para ramas Feature

Las ramas feature se deben crear con la siguiente estructura:

`FrontEnd -` + ABC + `-` + numero de historia

Ejemplo: `FrontEnd-ABC-30`

## Flujo de trabajo (GitHub-Flow)

<img width="940" alt="Screenshot 2023-10-22 at 7 40 16 PM" src="https://github.com/cesa96/MISW-4501-GRUPO25/assets/36201331/f43cde3e-c16b-49be-8e77-0937838583c5">

### Evidencia del flujo trabajo

![Flujo de trabajo](https://github.com/cesa96/MISW-4501-GRUPO25/assets/98660364/ecba226b-d035-442b-bbe3-975ac8bad803)
https://github.com/cesa96/MISW-4501-GRUPO25/branches

## Acuerdos
  
En el equipo se definieron una serie de acuerdos para el uso adecuado del repositorios y sus ramas. 

| Acción | Quién | Cuándo | Dónde |                                                                                                                                                                   
| ------ | ----- | ------ | ----- |
| Clonar repositorio remoto                                                 | Todos      | Semana 1     | Repositorio Local        |                                                                                                                                                    
| Actualizar Repositorio Local con los cambios del repositorio centralizado | Todos | Antes de iniciar el desarrollo de una nueva historia de usuario trabajar en los desarrollos asignados |    Repositorio Local        |                                                                                  
| Actualizar Repositorio Local con los cambios del repositorio centralizado | Todos | Antes de realizar un Pull sobre el repositorio centralizado. | Repositorio Local|
| Integración de cambios del repositorio local al repositorio centralizado  | Todos      | Luego de finalizar una historia de usuario y ejecución del set de pruebas para validar los criterios de aceptación | Repositorio Centralizado |
| Crear la rama _feature_ correspondiente a cada HU                         | Todos | Al inicio del desarrollo de la HU | Repositorio Local |
| Solicitud de revisión mediante pull request                               | Todos| Al hacer push del trabajo terminado | Repositorio centralizado |
| Hacer el merge con la rama _main_                                         | Cesar Garcia | Al finalizar exitosamente la revisión de la HU | Repositorio centralizado |

                                               