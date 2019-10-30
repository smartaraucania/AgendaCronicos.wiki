## Atributos enfermedad crónica

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| enfermedad| String | - | Nombre de la enfermedad crónica a crear |

## createCronica(POST)

Permite ingresar una nueva enfermedad crónica al sistema

>  **URL: /public/cronica**

### **Parámetros** 
| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
enfermedad* | Alfanumérico| enfermedad crónica a crear 

*: Requerido

### Respuestas

**Correcta**:

*   Objeto enfermedad crónica.
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404 o 401

## getAllCronicas(GET)

Permite obtener todas las enfermedades crónicas registradas en el sistema

>  **URL: /public/cronicas**

### Respuestas

**Correcta**:

*   Arreglo de objetos Enfermedad Crónica.
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404 o 401

## getCronicaPorId(GET)

>  **URL: /public/cronicas/{cronica}**

>  cronica = id enfermedad crónica

### Respuestas

**Correcta**:

*   Objeto Enfermedad Crónica.
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404 o 401

