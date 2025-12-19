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

- 📁 **[Informe HTML de cobertura (pricipal)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/jacoco/index.html)**     
  Informe visual generado por JaCoCo donde se puede comprobar la cobertura de líneas, métodos y ramas del código.
![WhatsApp Image 2025-12-19 at 18 19 53](https://github.com/user-attachments/assets/c1b2f34a-0cc4-42a7-af6e-2d771a07c1fa)


- 📄 **[Informe XML de JaCoCo](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/jacoco/jacoco.xml)**    
  Archivo utilizado para análisis automático de la cobertura.

- 📄 **[Informe CSV de JaCoCo](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/jacoco/jacoco.csv)**    
  Resumen numérico de los resultados de cobertura obtenidos.

### 🧪 Resultados de las Pruebas Unitarias

- 📁 **[Informes de ejecución (Maven Surefire)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/tree/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/surefire-reports)**     
  Contiene los informes generados tras la ejecución de las pruebas unitarias, mostrando los tests ejecutados y su resultado.
![WhatsApp Image 2025-12-19 at 18 22 24](https://github.com/user-attachments/assets/319c6c57-536a-42a7-8a87-551772727680)
![WhatsApp Image 2025-12-19 at 18 22 24 (1)](https://github.com/user-attachments/assets/e1006e12-47a6-4fa7-a077-9001846a3727)

### 📂 Código Analizado y Probado

- 📄 **[Clase principal del sistema](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/src/main/java/RecomendadorActividades.java)**  
  Clase principal sobre la que se han diseñado y aplicado las pruebas unitarias.

- 📄 **[Clase de pruebas unitarias (JUnit)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/src/test/java/com/grupoBC05/testing/RecomendadorActividadesTest.java)**     
  Implementación de las pruebas unitarias que validan el comportamiento de la clase principal.

- 📁 **[Directorio completo de tests](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/tree/develop/ISO2-2025-GrupoBC.05-Testing-P3/src/test/java/com/grupoBC05/testing)**  
Contiene todas las pruebas unitarias desarrolladas para el proyecto.

### ⚙️ Configuración del Testing

- 📄 **[Archivo de configuración Maven (pom.xml)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/pom.xml)**     
  Incluye la configuración de las herramientas de testing utilizadas:
  - Maven Surefire Plugin
  - JaCoCo Maven Plugin

### 🛠️ Evidencias de Mantenimiento del Proyecto

Las pruebas de mantenimiento del proyecto se apoyan en los informes automáticos generados por Maven Site, ubicados en el directorio: [Mantenimiento](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/tree/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site)

Desde el archivo [index](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/jacoco/index.html) se accede de forma centralizada a todas las evidencias que permiten evaluar la mantenibilidad, calidad y estructura del código

#### 📊 Informes de mantenimiento más relevantes
- ##### [Cobertura de código (JaCoCo)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/jacoco/jacoco.xml)
- ##### [RecomendadorActividadesTest.txt](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/surefire-reports/com.grupoBC05.testing.RecomendadorActividadesTest.txt)
- ##### [RecomendadorActividadesTest.xml](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/surefire-reports/TEST-com.grupoBC05.testing.RecomendadorActividadesTest.xml)
Permite comprobar la cobertura por clases y métodos, identificar código no cubierto y apoyar tareas de refactorización y mantenimiento evolutivo.

- ##### [Resultados de pruebas (Surefire)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/surefire-report.html)
Muestra los tests ejecutados y su estado, garantizando la estabilidad del sistema tras cambios.

- ##### [Análisis estático del código](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/pmd.html)
Detecta problemas de estilo, duplicación, malas prácticas y errores potenciales que afectan a la mantenibilidad.

- ##### [Estructura del proyecto](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/blob/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/plugins.html)
Facilita la comprensión del proyecto, sus dependencias y las herramientas configuradas.

- ##### [Documentación y navegación del código](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P3/tree/develop/ISO2-2025-GrupoBC.05-Testing-P3/target/site/xref-test)
Proporciona documentación JavaDoc y navegación entre clases, apoyando el mantenimiento correctivo y evolutivo.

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
