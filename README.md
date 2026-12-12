# ConnectaTel · Análisis de uso móvil

[Abrir el cuaderno en Google Colab](https://colab.research.google.com/github/daniel684434-alt/connectatel-analisis-uso/blob/main/ConnectaTel.ipynb)

El proyecto analiza cómo se utilizan las llamadas y los mensajes de ConnectaTel en México y Colombia. Compara el uso entre planes y grupos de edad, detecta valores atípicos y propone pruebas para ajustar la oferta. El análisis temporal incluye **39.950 eventos fechados entre el 1 de enero y el 30 de junio de 2024** y un perfil de **4.000 clientes**.

## Archivos y fuentes

El análisis, el código, los gráficos y las conclusiones están en [ConnectaTel.ipynb](ConnectaTel.ipynb). Descarga los tres CSV del material del proyecto y conserva sus nombres.

| Archivo | Contenido |
| --- | --- |
| [plans.csv](https://drive.google.com/file/d/17Mkcs9rRWwiC_gaqVBYuFieON7s9v7Bn/view) | Catálogo de planes, precios, beneficios y cargos por excedentes. |
| [users_latam.csv](https://drive.google.com/file/d/17wuqxalUsUnw9PXvCN2_UaAz6xeS9B0T/view) | Clientes, edad, ciudad, plan y fechas de registro y baja. |
| [usage.csv](https://drive.google.com/file/d/11T8MQf-ouxJu9tia4F8aNpY7M_fb9O4h/view) | Llamadas y mensajes por cliente, con fecha, duración o longitud. |

## Cómo reproducir el análisis

1. Descarga o clona el repositorio.
2. En la misma carpeta que `ConnectaTel.ipynb`, crea `datasets/` y guarda allí los tres CSV.
3. Abre el cuaderno en Jupyter o Colab y ejecuta todas las celdas en orden, desde un entorno nuevo.

### Jupyter en tu equipo

Instala JupyterLab y las bibliotecas de análisis en un entorno de Python 3. Abre una terminal en la carpeta del proyecto.

```bash
python -m pip install jupyterlab "pandas>=2.2,<4" numpy matplotlib "seaborn==0.13.2"
python -m jupyterlab
```

En JupyterLab, abre [ConnectaTel.ipynb](ConnectaTel.ipynb) y usa **Kernel → Restart Kernel and Run All Cells**. El cuaderno también admite la ruta `/datasets` del entorno del curso.

La ejecución se comprobó con Python 3.12, pandas 3.0.1 y Seaborn 0.13.2, y también con Python 3.9, pandas 1.2.4 y Seaborn 0.11.1.

### Google Colab

1. En Colab, abre **Archivo → Subir cuaderno** y selecciona `ConnectaTel.ipynb`.
2. En el panel **Archivos**, crea la carpeta `datasets` y carga los tres CSV dentro de ella.
3. Usa **Entorno de ejecución → Ejecutar todo**.

## Etapas del análisis

1. **Exploración y calidad.** Se inspeccionaron las tablas, los nulos, los códigos de ausencia y las fechas fuera del período.
2. **Limpieza.** Se imputaron edades inválidas con la mediana de edades válidas, se marcaron las ciudades desconocidas y las fechas de registro posteriores al corte.
3. **Perfil por cliente.** Se agregaron mensajes, llamadas y minutos. Los minutos se calcularon exclusivamente con eventos de llamada y el resumen temporal usó eventos fechados en 2024.
4. **Distribuciones y atípicos.** Se compararon los planes con histogramas y se usaron diagramas de caja y el método IQR para identificar valores extremos.
5. **Segmentación y conclusiones.** Se clasificaron los clientes por uso y edad, se contrastó el consumo mensual con el catálogo y se documentaron recomendaciones y limitaciones.

## Resultados principales

- El grupo de **uso medio** reúne a 2.941 clientes y genera el **77,6 %** de las llamadas y mensajes analizados.
- La mediana por cliente es de **5 mensajes, 4 llamadas y 19,73 minutos** en el período observado.
- El contraste de fechas encontró **10.058 eventos anteriores al alta registrada**. El cuaderno muestra el análisis base y una comprobación de sensibilidad. La cronología y el formato de las bajas deben validarse antes de estimar retención.
