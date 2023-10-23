## Repositorios

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
| criverao/ingsoft-app-mobiles | https://github.com/criverao/ingsoft-app-mobiles  | Repositorio de la aplicación front-end del proyecto   |
| TheSoftwareDesignLab/BackVynils | https://github.com/TheSoftwareDesignLab/BackVynils | Repositorio de la API del proyecto |

  
## Ramas
  
|Nombre rama   |Propósito   |
|---|---|
|Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Develop   | En esta rama se integran los cambios desarrollados en cada rama feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Convenciones de nombramiento para ramas Feature

Las ramas feature se deben crear con la siguiente estructura:

`feature-` + identificador (sin guión separador) + `-` + Título de la HU reemplazando espacios por guiones

Ejemplo: `feature-ep17-ver-detalle-de-album`

## Flujo

![gitflow](https://user-images.githubusercontent.com/98676704/187012928-644818d6-f3cb-4923-b56c-e42ea12dfc5f.jpg)
  
## Acuerdos
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

| Acción                                                                    | Quién                         | Cuándo                                                                                                                                                         | Dónde                    |
| ------------------------------------------------------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| Clonar repositorio remoto                                                  | Cada miembro del equipo       | Semana 3                                                                                                                                                      | Repositorio Local        |
| Actualizar Repositorio Local con los cambios del repositorio centralizado | Cada miembro del equipo       | Todos los días al momento de iniciar a trabajar en los desarrollos asignados                                                                                   | Repositorio Local        |
| Actualizar Repositorio Local con los cambios del repositorio centralizado | Cada miembro del equipo       | Antes de realizar un Pull sobre el repositorio centralizado.                                                                                                   | Repositorio Local        |
| Integración de cambios del repositorio local al repositorio centralizado  | Cada miembro del equipo       | Luego de finalizar una historia de usuario,  hacer pull del repositorio centralizado y ejecución del set de pruebas para validar la consistencia de la versión | Repositorio Centralizado |
| Crear la rama _feature_ correspondiente a cada HU desde la rama _develop_ | Cada miembro responsable de la HU | Al inicio del desarrollo de la HU | Repositorio Local |
| Realizar solicitud de revisión mediante pull request a criverao | Cada miembro responsable de la HU | Al hacer push del trabajo terminado | Repositorio centralizado |
| Hacer el merge con la rama _develop_ cuando el desarrollo de la rama _feature_ esté completado | Cada miembro responsable de la HU junto con criverao | Al finalizar exitosamente la revisión de la HU | Repositorio centralizado |
| Reunión de validación de merge | Todos los miembros del equipo | Si al momento de hacer un pull se genera algún conflicto entre los archivos                                                                                    | Virtual |
                                               