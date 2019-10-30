# [Backend] Cesfam

## Atributos cesfam

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| nombre| String | - | Nombre del cesfam a crear |
| telefono| String | - | Teléfono de contacto del cesfam |
| direccion| String | - | Dirección fisica del cesfam |
| localizacion | Objeto | - |  Objeto que contiene la latitud y longitud del cesfam a crear|
| localizacion.latitud | String | - | latitud del cesfam|
| localizacion.longitud | String | - | longitud del cesfam|
| coordinador| String | - | Nombre del coordinador del cesfam |

## createCesfam(post)

Permite ingresar un nuevo cesfam al sistema

>  **URL: /public/cesfam**

### **Parámetros** 
| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
nombre* | Alfanumérico| Rut del usuario a loguearse 
telefono* | Alfanumérico | Teléfono de contacto del cesfam
direccion* | Alfanumérico | Dirección fisica del cesfam
localizacion * | Alfanumérico | Objeto que contiene la latitud y longitud del cesfam a crear
localizacion.latitud* | Alfanumérico | latitud del cesfam
localizacion.longitud* | Alfanumérico | longitud del cesfam
coordinador* | Alfanumérico | Nombre del coordinador del cesfam

*: Requerido

### Respuestas

**Correcta**:

*   Objeto Cesfam.
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404 o 401

## getAllCesfams(GET)

Permite obtener todos los cesfams registrados en el sistema

>  **URL: /public/cesfams**

### Respuestas

**Correcta**:

*   Arreglo de objetos Cesfam.
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404 o 401

## getCesfamPorId(GET)

>  **URL: /public/cesfam/{cesfamId}**

>  cesfamId= id del cesfam a buscar

### Respuestas

**Correcta**:

*   Objeto Cesfam.
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404 o 401

## getMedicosCesfam(GET)

Permite obtener todos los médicos asociados a un cesfam en especifico

>  **URL: /public/cesfam/{cesfamId}/medicos**

> cesfamId = id del cesfam especifico

### Respuestas

**Correcta**:

*   Arreglo objetos usuario.
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404 o 401

## getPacientesCesfam(GET)

Permite obtener todos los pacientes asociados a un cesfam en especifico

>  **URL: /public/cesfam/{cesfamId}/pacientes**

> cesfamId = id del cesfam especifico

### Respuestas

**Correcta**:

*   Arreglo objetos usuario.
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404 o 401