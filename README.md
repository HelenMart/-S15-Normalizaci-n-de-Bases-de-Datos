# Normalización de la tabla `Registro_Cursos`

##  Objetivo
El propósito de este proyecto es aplicar los **principios de normalización** de bases de datos hasta la **Tercera Forma Normal (3NF)**.
---

##  Tabla original

La universidad mantiene toda la información en una sola tabla llamada **`Registro_Cursos`**, que contiene datos de cursos, profesores y estudiantes.  
Al inicio, algunos campos contenían **valores múltiples** (por ejemplo, varios estudiantes y correos en una misma celda).

| ID_Registro | Curso             | Profesor       | Email_Profesor     | Estudiantes            | Emails_Estudiantes                     | Créditos | Facultad     |
|--------------|------------------|----------------|--------------------|------------------------|----------------------------------------|-----------|---------------|
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | Luis, María, Jorge | luis@uni.edu, maria@uni.edu, jorge@uni.edu | 4 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Pedro, Ana, Lucía | pedro@uni.edu, ana@uni.edu, lucia@uni.edu | 5 | Ingeniería |

---

##  Primera Forma Normal (1NF)

**Regla 1NF:**  
Eliminar valores repetidos o multivaluados.  
Cada campo debe contener un **único valor atómico**.

**solución:**  
Se separan los estudiantes y correos en filas individuales.

| ID_Registro | Curso             | Profesor       | Email_Profesor     | Estudiante | Email_Estudiante   | Créditos | Facultad     |
|--------------|------------------|----------------|--------------------|-------------|--------------------|-----------|---------------|
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | Luis  | luis@uni.edu | 4 | Ingeniería |
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | María | maria@uni.edu | 4 | Ingeniería |
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | Jorge | jorge@uni.edu | 4 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Pedro | pedro@uni.edu | 5 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Ana | ana@uni.edu | 5 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Lucía | lucia@uni.edu | 5 | Ingeniería |

 **Cumple con 1NF:** cada celda contiene un valor único.

---

##  Segunda Forma Normal (2NF)

**Regla 2NF:**  
Eliminar **dependencias parciales**, es decir, que cada campo dependa de **toda la clave primaria**.

En 1NF, la clave candidata es `(ID_Registro, Estudiante)`.  
Sin embargo, los campos `Curso`, `Profesor`, `Email_Profesor`, `Créditos` y `Facultad` dependen solo de `ID_Registro`.

**Solución:**  
Separar los datos en dos conjuntos: uno para la información del curso y otro para los estudiantes.

**Tabla de cursos:**

| ID_Registro | Curso             | Profesor       | Email_Profesor     | Créditos | Facultad     |
|--------------|------------------|----------------|--------------------|-----------|---------------|
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | 4 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | 5 | Ingeniería |

**Tabla de estudiantes por curso:**

| ID_Registro | Estudiante | Email_Estudiante   |
|--------------|-------------|--------------------|
| 1 | Luis  | luis@uni.edu |
| 1 | María | maria@uni.edu |
| 1 | Jorge | jorge@uni.edu |
| 2 | Pedro | pedro@uni.edu |
| 2 | Ana   | ana@uni.edu |
| 2 | Lucía | lucia@uni.edu |

 **Cumple con 2NF:** no existen dependencias parciales.

---

##  Tercera Forma Normal (3NF)

**Regla 3NF:**  
Eliminar **dependencias transitivas**, es decir, cuando un atributo depende de otro que no es clave.

En este caso:
- `Email_Profesor` depende de `Profesor`.
- `Facultad` depende del `Curso`.

**Solución:**  
Separar los datos relacionados con profesores y facultades.

**Tabla CURSOS**

| ID_Registro | Curso             | Créditos | Facultad     |
|--------------|------------------|-----------|---------------|
| 1 | Bases de Datos | 4 | Ingeniería |
| 2 | Programación Web | 5 | Ingeniería |

**Tabla PROFESORES**

| Profesor       | Email_Profesor     |
|----------------|--------------------|
| Ana Torres     | ana@uni.edu        |
| Carlos López   | carlos@uni.edu     |

**Tabla ESTUDIANTES_POR_CURSO**

| ID_Registro | Estudiante | Email_Estudiante   |
|--------------|-------------|--------------------|
| 1 | Luis  | luis@uni.edu |
| 1 | María | maria@uni.edu |
| 1 | Jorge | jorge@uni.edu |
| 2 | Pedro | pedro@uni.edu |
| 2 | Ana   | ana@uni.edu |
| 2 | Lucía | lucia@uni.edu |

 **Cumple con 3NF:** cada atributo depende solo de la clave primaria de su tabla.

---

##  Resumen de Normalización

| Forma Normal | Problema que resuelve | Acción realizada | Resultado |
|---------------|-----------------------|------------------|------------|
| **1NF** | Valores múltiples en una celda | Separar datos en filas únicas | Cada campo tiene un valor único |
| **2NF** | Dependencias parciales | Dividir cursos y estudiantes | Atributos dependen de toda la clave |
| **3NF** | Dependencias transitivas | Separar profesores y facultades | Atributos dependen solo de la clave primaria |

---

##  Conclusión

El proceso de normalización permitió transformar una tabla desorganizada en un **modelo de datos estructurado, sin redundancias** y con una **mayor integridad de la información**.  
Cada forma normal aportó una mejora: la 1NF eliminó los datos repetidos, la 2NF separó las dependencias parciales y la 3NF aseguró la independencia total entre entidades.

---
