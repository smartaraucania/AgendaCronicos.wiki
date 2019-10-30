#  [Backend] Auth

## loginUsuario(post)

Permite autenticación de un usuario 

>  **URL: /auth/login**

### **Parámetros** 
| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
rut* | Alfanumérico| Rut del usuario a loguearse 
password* | Alfanumérico | Clave del usuario a loguearse (clave paciente por defecto 4 ultimos digitos del rut)

*: Parámetros requeridos 

### **Respuestas**

**Correcta:** 
* Token de usuario logueado 
* Cod: 200 

**Incorrecta:** 
* Objeto error con los errores detectados 
* Cod: 500 o 404 o 401 o 403 

## registrarMedico(post)

permite registrar un medico en el sistema

>  **URL: /auth/register**

### **Parámetros** 
| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
rut*(U) | Alfanumérico| Rut del usuario a loguearse 
correo* | Alfanumérico | Clave del usuario a loguearse (clave paciente por defecto 4 ultimos digitos del rut)
telefono* | Numerico | Número de telefono del médico
nombre* | Alfanumerico | Nombre del medico a registrar
apellido* | Alfanumerico | Apellido del medico a registrar
password* | Alfanumerico | Password del medico a registrar
cesfam* | ID | id del cesfam al que pertenece el médico

* *: Parámetros requeridos 
* U: Único 

### **Respuestas** 

**Correcta:** 
* Objeto User sin la contraseña. 
* Cod: 201 

**Incorrecta:** 
* Objeto error con los errores detectados
* Cod: 500