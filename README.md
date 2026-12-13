# Lab 4: Sistema frontal de junio 2023 en el Maule

### Autores: Felipe Araya - Mariana Morales
### Computación Numérica - Sección 2

Entre el 22 y el 26 de junio de 2023 la región del Maule se vio enfrentada a un sistema frontal tan intenso que resultó en varios daños materiales y registros de fallecidos como consecuencia de crecidas de ríos y acumnulación de agua en las calles.

El objetivo es analizar los datos haciendo uso de métodos numéricos de interpolación, derivación e integración (Interpolación de Newton, Vandermonde, Lagrange, Diferenciación numérica, Integración de Newton, etc.) con tal de responder las preguntas que se nos presentan.

Se trabajará sobre datos obtenidos de fuentes oficiales:

### Datos utilizados

- `lluvia_talca.csv`: datos de precipitación acumulada
  obtenidos del reanálisis ERA5 mediante Open-Meteo.
- `lluvia_talca_adicional.csv`: datos complementarios
  utilizados para verificar la interpolación y calcular
  la intensidad de la lluvia.
- `caudal_maule.csv`: datos de caudal medio diario del
  río Maule, obtenidos del modelo GloFAS mediante
  Open-Meteo.


## Ejecución
### Requisitos

- Python 3.12
- NumPy
- Matplotlib

### Instalación de dependencias

Desde la raíz del repositorio, ejecutar:

```bash
python -m pip install -r requirements.txt
```

### Comandos de ejecución

```bash
python src/p1_newton.py
python src/p2_vandermonde_lagrange.py
python src/p3_derivacion.py
python src/p4_integracion.py
python src/p5_volumenes.py
```

Los resultados, tablas y gráficos generados se almacenan
en la carpeta `results/`, separados por pregunta.


## Estructura de carpetas del repositorio
La estructura de las carpetas se encuentra de la siguiente forma:
```
computacionnumerica_lab4_felipearaya_marianamorales/
├── data/
│    ├── lluvia_talca.csv
│    ├── lluvia_talca_adicional.csv
│    └── caudal_maule.csv
├── results/
│    ├── p1/
│    │    ├── diferencias_orden4.csv
│    │    ├── diferencias_orden5.csv
│    │    ├── interpolacion_newton.png
│    │    └── resultados.csv
│    ├── p2/
│    │    ├── comparacion_peaks.png
│    │    └── resultados.csv
│    ├── p3/
│    │    ├── derivadas_caudal.csv
│    │    ├── derivadas_lluvia.csv
│    │    ├── intensidad_lluvia.png
│    │    ├── resultados.csv
│    │    └── variacion_caudal.png
│    ├── p4/
│    │    ├── caudal_maule.png
│    │    ├── comparacion_metodos.png
│    │    ├── newton_cotes.csv
│    │    ├── resultados.csv
│    │    ├── simpson_13.csv
│    │    ├── simpson_38.csv
│    │    └── trapecio.csv
│    └── p5/
│         └── resultados.csv
├── src/
│    ├── p1_newton.py
│    ├── p2_vandermonde_lagrange.py
│    ├── p3_derivacion.py
│    ├── p4_integracion.py
│    └── p5_volumenes.py
├── README.md
├── informe.md
├── requirements.txt
└── .gitignore
```

## Informe

[Aquí puede consultar el informe del laboratorio](informe.md).

## Licencia y uso académico

Este proyecto fue desarrollado con fines académicos para la asignatura Computación Numérica. Su código y documentación se presentan como material de estudio y evaluación del laboratorio. No se establece una licencia de software para su redistribución o uso comercial.

## Herramientas de IA utilizadas
* ChatGPT