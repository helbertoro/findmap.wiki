# Casos de Uso

## Usuario

### Caso 1
| CU-1001 | Crear cuenta |
| ------ | ------ |
| Precondición | Ingresar a la aplicación |
| Secuencia | <ol><li>Digitar formulario de creación de perfil</li></ol> |
| Post-condición | <ul><li>Notificar al usuario vía e-mail</li><li>Notificar al administrador sobre el resultado de la operación</li></ul> |
| Comentarios |  |

### Caso 2
| CU-1002 | Iniciar sesión |
| ------ | ------ |
| Precondición | Crear cuenta |
| Secuencia | <ol><li>Digitar formulario de inicio de sesión</li></ol> |
| Post-condición | <ul><li>Validar credenciales</li></ul> |
| Comentarios | <ul><li>Tener enlace para crear una cuenta</li><li>Iniciar sesión con redes sociales</li></ul> |

### Caso 3
| CU-1003 | Buscar ubicaciones |
| ------ | ------ |
| Precondición | Iniciar sesión |
| Secuencia | <ol><li>Click en el input de búsqueda</li><li>Realizar la búsqueda<ul><li>Escribir el lugar deseado</li><li>Seleccionar una opción recomendada</li><li>Seleccionar un lugar favorito</li></ul></li><li>Seleccionar la ruta deseada</li></ol> |
| Post-condición |  |
| Comentarios | <ul><li>Recomendaciones para la búsqueda</li><li>Imprimir lugares favoritos</li><li>Tiempo por cada ruta</li><li>Tráfico por cada ruta</li><li>Si no encuentra resultados mantener al usuario en la vista de búsqueda</li></ul> |

### Caso 4
| CU-1004 | Editar perfil |
| ------ | ------ |
| Precondición | Iniciar sesión |
| Secuencia | <ol><li> Clic en desplegar opciones </li> <li> Clic en editar perfil </li> <li> Guardar los cambios </li></ol> |
| Post-condición |  |
| Comentarios | <ul> <li>Opciones de edición de perfil <ul> <li> Nombre </li> <li> Contraseña </li> <li> Foto </li> </ul> </li> </ul> |

### Caso 5
| CU-1005 | Reportes de tráfico |
| ------ | ------ |
| Precondición | Iniciar sesión |
| Secuencia | <ol><li> Clic en botón "Nuevo reporte" </li> <li> Seleccionar el tipo de reporte </li> <li> Guardar </li></ol> |
| Post-condición | <ul><li>Mostrar el nuevo reporte en el mapa</li></ul> |
| Comentarios | <ul> <li>Listar tipo de reportes</li><li>El reporte debe tener tiempo de vencimiento</li> </ul> |

## Administrador

### Caso 1
| CA-1001 | Editar o eliminar reportes |
| ------ | ------ |
| Precondición | Iniciar sesión |
| Secuencia | <ol><li> Clic en botón "Edtar" o "Eliminar" reporte </li> <li> Confirmar la decisión </li> <li> Guardar </li></ol> |
| Post-condición | <ul><li>Eliminar el reporte en el mapa</li></ul> |
| Comentarios | <ul> <li>Listar todos los reportes</li> </ul> |

[Regresar al home](https://github.com/helbertoro/findmap/wiki/Home/)