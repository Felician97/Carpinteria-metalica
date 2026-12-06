# Plataforma Web Educativa de Carpintería Metálica – CODEXIA TECH

Plataforma web educativa inspirada en la experiencia de uso de Google Classroom y adaptada a la formación técnica en **Carpintería Metálica** del **SENA (Centro de Materiales y Ensayos)**. Centraliza la organización de cursos, guías, planos, informes técnicos, trazado geométrico paso a paso, bitácoras de taller, entregas de evidencias, evaluaciones y seguimiento académico[cite: 3, 5].

## Contexto y Planteamiento
En el área de Carpintería Metálica, la gestión académica y práctica suele dispersarse entre chats, correos, documentos físicos y carpetas sueltas, dificultando el seguimiento individual y la centralización de planos, guías, videos, evidencias fotográficas y calificaciones. Este proyecto busca unificar dichos procesos en un entorno web accesible desde computadores y dispositivos móviles[cite: 3, 5].

## Perfiles y Actores del Sistema
* **Instructor:** Crea y administra cursos, organiza grupos, publica materiales y guías, asigna actividades, busca y filtra aprendices, revisa evidencias, califica, registra retroalimentación y genera reportes de seguimiento[cite: 3, 5].
* **Aprendiz:** Ingresa a sus cursos, consulta materiales, crea y gestiona expedientes de proyectos, carga documentación e informes técnicos, registra planos y trazado geométrico paso a paso, documenta la bitácora de taller y consulta sus calificaciones[cite: 3, 5].
* **Administrador:** Gestiona accesos, roles y credenciales de usuario dentro de la plataforma[cite: 1, 3].

## Módulos Principales
1. **Gestión de cursos:** Creación y administración de cursos, registro de aprendices, códigos de acceso y grupos de formación.
2. **Material de aprendizaje:** Publicación de guías, planos, documentos PDF, videos demostrativos y organización por competencias.
3. **Actividades y tareas:** Creación de talleres y actividades, fechas de entrega, carga de archivos/fotografías y control de pendientes.
4. **Evaluaciones y calificaciones:** Calificación de evidencias por etapa, observaciones, retroalimentación y consulta de resultados[cite: 3, 5].
5. **Seguimiento académico:** Consulta de entregas, identificación de aprendices pendientes, visualización de avances y reportes.
6. **Comunicación y avisos:** Publicación de anuncios, fechas importantes y notificaciones del curso[cite: 5].

## Requisitos Funcionales (`RF01`–`RF08`)
* **RF01 – Autenticación:** Ingreso mediante usuario y contraseña validados según el rol[cite: 3, 5].
* **RF02 – Búsqueda y Filtrado por Aprendiz:** Consulta y filtrado de aprendices para localizar fácilmente su información y evidencias[cite: 3, 5].
* **RF03 – Procesamiento de Datos (Evaluación y Calificación):** Evaluación y calificación de evidencias cargadas en cada etapa del proyecto[cite: 3, 5].
* **RF04 – Generación de Reportes y Observaciones:** Registro de observaciones, comentarios de retroalimentación y reportes sobre evidencias evaluadas[cite: 3, 5].
* **RF05 – Gestión de Proyectos por Aprendiz:** Creación de un expediente digital por cada proyecto de carpintería metálica asignado[cite: 3, 5].
* **RF06 – Carga de Documentación General e Informe Técnico:** Carga de archivos adjuntos (`PDF`, `DOCX`, hojas de cálculo) y registro de informe técnico estructurado[cite: 3, 5].
* **RF07 – Repositorio de Diseño, Planos y Trazado Paso a Paso:** Carga de archivos de diseño y sección secuencial del trazado geométrico del dibujo técnico[cite: 3, 5].
* **RF08 – Bitácora de Desarrollo y Ejecución (Paso a Paso):** Registro cronológico de fases de taller (*corte*, *trazado en material*, *armado*, *soldadura*, *acabado*) con descripciones y evidencias visuales[cite: 3, 5].

## Requisitos No Funcionales (`RNF01`–`RNF05`)
* **RNF01 – Rendimiento:** Procesamiento de tareas, consultas, filtros y respuestas en un máximo de **2 segundos**[cite: 3, 5].
* **RNF02 – Disponibilidad:** Acceso continuo desde navegadores web en computadores y dispositivos móviles[cite: 3, 5].
* **RNF03 – Seguridad:** Credenciales cifradas, control de acceso por rol e identificación unívoca de ingresos[cite: 3, 5].
* **RNF04 – Usabilidad:** Interfaz intuitiva, clara y sencilla sin requerir capacitación compleja[cite: 3, 5].
* **RNF05 – Soporte Multimedia y Persistencia de Datos:** Soporte para formatos técnicos (imágenes `JPG`/`PNG` para evidencias y trazados, `PDF` para informes y planos) con almacenamiento seguro y persistente durante todo el periodo de formación[cite: 3, 5].

## Casos de Uso (`CU-01` a `CU-08`)
| ID | Caso de Uso | Actor(es) | RF Asociado |
| :--- | :--- | :--- | :--- |
| **CU-01** | Autenticación / Iniciar sesión | Aprendiz, Instructor, Administrador | RF01 |
| **CU-02** | Buscar y filtrar aprendices | Instructor | RF02 |
| **CU-03** | Evaluar y calificar | Instructor | RF03 |
| **CU-04** | Generar reportes y observaciones / retroalimentación | Instructor | RF04 |
| **CU-05** | Crear y gestionar expediente del proyecto | Aprendiz (seguimiento: Instructor) | RF05 |
| **CU-06** | Cargar documentación general e informe técnico | Aprendiz | RF06 |
| **CU-07** | Gestionar repositorio de diseño, planos y trazado paso a paso | Aprendiz | RF07 |
| **CU-08** | Registrar bitácora de desarrollo y ejecución paso a paso | Aprendiz | RF08[cite: 1, 3, 5]

## Alcance y Limitaciones
* **Sin modelado 3D:** No incluye modelado 3D por limitaciones técnicas, de conocimiento y de tiempo[cite: 5].
* **Dependencia de archivos externos:** Los aprendices suben imágenes y archivos desde sus dispositivos; no se crean planos o diagramas directamente dentro de la plataforma[cite: 5].
* **Enfoque de gestión académica:** Organiza cursos, materiales, actividades, calificaciones, observaciones, reportes y bitácoras de taller, sin reemplazar software especializado de diseño CAD, simulación estructural o cálculo de ingeniería[cite: 5].
* **Formatos soportados:** Prioriza imágenes (`JPG`, `PNG`, `JPEG`), documentos de Microsoft 365 (`.docx`, hojas de cálculo) y `PDF`[cite: 3, 5].
* **Cronograma:** Sujeto al tiempo disponible en la etapa lectiva[cite: 5].

## Tecnologías Propuestas
* **HTML5:** Estructura de la plataforma[cite: 5].
* **CSS3:** Diseño visual e interfaces[cite: 5].
* **JavaScript:** Funcionalidades e interactividad[cite: 5].
* **Python:** Desarrollo de back-end[cite: 5].
* **MySQL:** Almacenamiento de información[cite: 5].

## Cronograma Referencial (8 Semanas)
* **Semana 1:** Recolección y análisis de requisitos[cite: 5].
* **Semana 2:** Diseño de interfaz y base de datos[cite: 5].
* **Semana 3:** Desarrollo de usuarios y autenticación[cite: 5].
* **Semana 4:** Desarrollo de cursos y materiales[cite: 5].
* **Semana 5:** Desarrollo de actividades y entregas[cite: 5].
* **Semana 6:** Evaluaciones y seguimiento académico[cite: 5].
* **Semana 7:** Pruebas, correcciones e integración[cite: 5].
* **Semana 8:** Implementación, capacitación y entrega[cite: 5].

## Instalación y Ejecución Local
1. Clonar el repositorio:
   ```bash
   git clone <https://github.com/Felician97/Carpinteria-metalica>