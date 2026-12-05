# 🌿 HerbarioData · Explorador de Biodiversidad Vegetal y Calidad Taxonómica

**HerbarioData** es una aplicación de escritorio desarrollada en Python para la exploración, auditoría de calidad de datos, cartografía y curación colaborativa de registros botánicos. Combina una base de datos local en **SQLite**, sincronización con la API pública de **Trefle.io**, ingesta flexible de archivos y un motor de búsqueda multicriterio con tolerancia a erratas.

---

## ✨ Características Principales

* **Interfaz de Escritorio Botánica:** Construida con `tkinter`, cuenta con un motor visual opcional basado en **Pillow** que genera fondos de acuarela procedurales, paneles de cristal esmerilado (*glassmorphism*) y una barra de navegación estilo *Dark Neon Lens* (con modo plano automático si Pillow no está instalado).
* **Persistencia Híbrida (SQLite + API Trefle):**
  * Almacena especies, historial de curación y estado de los filtros en `herbario.db`.
  * Migra automáticamente bancos iniciales desde `datos_especies.json` o utiliza datos semilla integrados.
  * Permite sincronizar lotes de especies en vivo desde la API de **Trefle.io** respetando pausas seguras entre peticiones.
* **Motor de Búsqueda Avanzado (`motor_busqueda.py`):**
  * **Consultas estructuradas:** Soporta búsqueda por frase exacta (`"rubus idaeus"`), exclusiones (`-rosa`), filtros por campo (`familia:rosaceae`, `pais:espana`, `rango:species`) y combinación con filtros laterales.
  * **Autocompletado y Corrección de Erratas:** Utiliza índices de bigramas y distancia de **Damerau-Levenshtein** acotada para sugerir términos en tiempo real (*"¿Quisiste decir…?"*).
* **Seis Vistas Analíticas Interactivas:**
  1. **Resumen:** KPIs globales, tira fenológica mensual (floración vs. actividad moderada), gráfico de dispersión (completitud vs. cobertura geográfica) y ranking de países.
  2. **Taxonomía:** Diagrama interactivo de los 6 rangos taxonómicos de Trefle, distribución por familia botánica e integración con `pandas` + `matplotlib` para gráficos externos.
  3. **Pivote:** Tabla dinámica configurable en tiempo real (filas, columnas y métricas con mapa de calor).
  4. **Mapa:** Proyección cartográfica interactiva con burbujas proporcionales a la riqueza de especies por país.
  5. **Calidad:** Auditoría de los 50 campos estructurados por especie, cobertura por módulo de ficha y síntesis rápida.
  6. **Catálogo y Curación:** Tabla ordenable, inspector de ficha detallada y cola de revisión colaborativa donde los investigadores pueden proponer, aprobar o revertir correcciones directamente en SQLite.
* **Ingesta y Exportación Multiformato:**
  * **Ingesta (`ingesta.py`):** Importa y valida archivos `.json`, `.jsonl` y `.csv`, generando un reporte detallado de registros aceptados y rechazados.
  * **Exportación (`sintesis_exportacion.py`):** Genera archivos **CSV** limpios (UTF-8 con BOM), libros **Excel (`.xlsx`)** de 3 hojas con formato ejecutivo, paquetes **JSON** analíticos y reportes ejecutivos en **Markdown (`.md`)**.

---

## 📁 Estructura del Proyecto

| Archivo | Descripción |
| :--- | :--- |
| `herbario3_app_3-v2_7.py` | Punto de entrada principal. Contiene la interfaz gráfica, el motor visual, los lienzos de gráficos y la capa de persistencia SQLite. |
| `motor_busqueda.py` | Motor de indexación en memoria, análisis sintáctico de consultas, algoritmo Damerau-Levenshtein, tabla pivote y gráficos con `pandas`. |
| `ingesta.py` | Módulo de lectura, normalización y validación de bancos externos (`.json`, `.jsonl`, `.csv`) y control de frecuencia de API. |
| `sintesis_exportacion.py` | Cálculo de métricas de calidad/cobertura y generador de exportaciones (`CSV`, `XLSX`, `JSON`, `MD` y paquetes por lotes). |
| `datos_especies.json` | Banco inicial de especies utilizado para la migración automática hacia SQLite en el primer arranque. |
| `estado_herbario.json` | Archivo de respaldo/migración inicial con el estado de filtros, pestaña activa y cola de curación. |
| `herbario.db` | Base de datos SQLite generada automáticamente al ejecutar la aplicación. |

---

## 🛠️ Requisitos e Instalación

### Requisitos Base
* **Python 3.9 o superior** (incluye `tkinter`, `sqlite3`, `json`, `csv` y `urllib` en su biblioteca estándar).

### Dependencias Opcionales Recomendadas
Aunque la aplicación puede ejecutarse únicamente con la biblioteca estándar de Python, se recomienda instalar los siguientes paquetes para habilitar todas sus capacidades visuales y de reporte:

| Paquete | Función que habilita |
| :--- | :--- |
| `pillow` | Fondo de acuarela, efectos de cristal esmerilado, sombras suaves y pantalla de carga animada. |
| `openpyxl` | Exportación de libros Excel (`.xlsx`) con múltiples hojas, estilos y filtros automáticos. |
| `pandas` y `matplotlib` | Generación de gráficos estadísticos complementarios (Top-15 familias) en la pestaña *Taxonomía*. |

Para instalar todas las dependencias recomendadas, ejecuta en tu gestor de paquetes:
`pip install pillow openpyxl pandas matplotlib`

---

## 🚀 Ejecución y Configuración

### Iniciar la aplicación
Ejecuta el archivo principal desde tu entorno de Python:
`python herbario3_app_3-v2_7.py`

*(Opcional)* Si deseas utilizar tus propias ilustraciones botánicas como textura de fondo, crea una carpeta llamada `fondos/` en el mismo directorio del proyecto y coloca allí imágenes `.png`, `.jpg` o `.webp` sobre fondo blanco.

### Conexión con la API de Trefle.io (Opcional)
Para habilitar el botón **⟳ Sincronizar API**:
1. Obtén un token gratuito en [Trefle.io](https://trefle.io/).
2. Configúralo mediante cualquiera de estas dos opciones:
   * **Variable de entorno:** Define `TREFLE_TOKEN` en tu sistema.
   * **Archivo de configuración:** Crea un archivo `config_trefle.json` junto al script con el siguiente formato:
     ```json
     {
       "token": "TU_TOKEN_DE_TREFLE_AQUI"
     }
     ```

---

## ⌨️ Atajos de Teclado y Sintaxis de Búsqueda

### Atajos Rápidos
* `Ctrl + F`: Enfocar el cuadro de búsqueda principal.
* `Esc`: Restablecer todos los filtros activos y limpiar la búsqueda.
* `Ctrl + 1` … `Ctrl + 6`: Cambiar directamente entre las pestañas (*Resumen*, *Taxonomía*, *Pivote*, *Mapa*, *Calidad*, *Catálogo*).

### Operadores de Búsqueda
* **Búsqueda general:** `frambueso` (busca en nombre científico, común en español/inglés, familia y biorregión).
* **Frase exacta:** `"rubus idaeus"`
* **Exclusión de términos:** `betula -nana`
* **Filtro por campo específico:** `familia:rosaceae`, `pais:espana`, `rango:species`, `bioregion:mediterraneo`

Antes de compilar se debe instalar: python -m pip install pillow
