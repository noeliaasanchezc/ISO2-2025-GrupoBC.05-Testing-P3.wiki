# **Bienvenidos a la wiki de ISO25-ISO2-BC5-Testing-P3!**
   <img width="708" height="152" alt="image" src="https://github.com/user-attachments/assets/fd813529-b066-49db-8b4e-89f41cd87e25" />

## 📖Historia
2025/26
Ingeniería del Software II.  
UCLM – Escuela Superior de Informática - Grupo BC5.  
Pareja 3: Noelia Palomino y Roberto Martínez.   

## 🔗 Enlaces a Documentos (rama `develop`)

A continuación se incluyen los enlaces directos a los elementos más relevantes del proceso de testing.  
Todos los documentos y resultados se encuentran en la **rama `develop`** del repositorio.

### 📊 Informe de Cobertura (JaCoCo)

- 📁 **Informe HTML de cobertura (principal)**  
  👉 [target/site/jacoco/index.html](https://github.com/ISO2-2025-GrupoBC05/ISO2-2025-GrupoBC.05-Testing-P3/tree/develop/target/site/jacoco)  
  Informe visual generado por JaCoCo donde se muestra la cobertura de líneas, ramas y métodos.

- 📄 **Informe XML de JaCoCo**  
  👉 [jacoco.xml](https://github.com/ISO2-2025-GrupoBC05/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/target/site/jacoco/jacoco.xml)  
  Archivo utilizado para análisis automático de cobertura.

- 📄 **Informe CSV de JaCoCo**  
  👉 [jacoco.csv](https://github.com/ISO2-2025-GrupoBC05/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/target/site/jacoco/jacoco.csv)  
  Resumen numérico de los datos de cobertura obtenidos.

### 🧪 Resultados de Ejecución de Pruebas

- 📁 **Resultados de las pruebas unitarias (Maven Surefire)**  
  👉 [target/surefire-reports](https://github.com/ISO2-2025-GrupoBC05/ISO2-2025-GrupoBC.05-Testing-P3/tree/develop/target/surefire-reports)  
  Contiene los informes generados tras la ejecución de los tests unitarios.

### 📂 Código de Pruebas Unitarias

- 📁 **Tests JUnit**  
  👉 [src/test/java/com/grupoBC05/testing](https://github.com/ISO2-2025-GrupoBC05/ISO2-2025-GrupoBC.05-Testing-P3/tree/develop/src/test/java/com/grupoBC05/testing)  
  Implementación de las pruebas unitarias asociadas a las clases del proyecto.

### ⚙️ Configuración de Testing

- 📄 **Configuración Maven (pom.xml)**  
  👉 [pom.xml](https://github.com/ISO2-2025-GrupoBC05/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/pom.xml)  
  Incluye la configuración de los plugins:
  - Maven Surefire Plugin
  - JaCoCo Maven Plugin


## 📈 Análisis de Resultados

El informe de JaCoCo muestra un nivel adecuado de cobertura sobre las clases principales del proyecto, permitiendo verificar que los métodos más relevantes han sido correctamente probados.

Las pruebas unitarias se han ejecutado sin errores, lo que indica un comportamiento correcto del sistema según los casos de prueba definidos.



## 🧪 Parte Testing

En esta sección se recoge todo el trabajo relacionado con la verificación y validación del software desarrollado en la Práctica 3 de Ingeniería del Software II.

Se han aplicado pruebas unitarias automáticas utilizando **JUnit 5**, junto con herramientas de análisis de cobertura (**JaCoCo**) y ejecución de pruebas (**Maven Surefire**), con el objetivo de garantizar la corrección del código y medir el grado de cobertura alcanzado.

La planificación de tareas será:  

| 📌 Problema | 👥 Pareja 1: Lucia y Carlos            | 👥 Pareja 2: Mariam y Manuel            | 👥 Pareja 3: Noelia y Roberto            |
|-------------|------------------------|------------------------|------------------------|
| **Problema 1** | Implementar programa   | Ejercicio teórico      | Prácticas de laboratorio |
| **Problema 2** | Prácticas de laboratorio | Implementar programa   | Ejercicio teórico      |
| **Problema 3** | Ejercicio teórico      | Prácticas de laboratorio | Implementar programa   |
