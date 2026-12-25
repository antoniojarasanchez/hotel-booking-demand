# Hotel Booking Demand (MLY0100 - Machine Learning)

Proyecto semestral de la asignatura **Machine Learning (MLY0100)** (Duoc UC), desarrollado bajo la metodología **CRISP-DM** (hasta la fase de Evaluación). Aborda la predicción supervisada y segmentación no supervisada de cancelaciones hoteleras sobre *Hotel Booking Demand* (`119.390` registros, `32` variables, `2` hoteles en Portugal, `2015-2017`; variable objetivo binaria `is_canceled`).

## Estructura del repositorio

```text
hotel-booking-demand/
├── README.md
├── requirements.txt
├── dataset/
│   ├── hotel_booking_demand.csv     # Dataset de 119.390 x 32
│   └── hotel_booking_clean.csv      # Dataset preparado
├── informe/
│   ├── mly0100_jara_soto_informe.tex
│   └── mly0100_jara_soto_informe.pdf
└── notebook/
    ├── mly0100_jara_soto.ipynb      # Flujo CRISP-DM
    ├── figuras/                     # 17 gráficos exportados desde el notebook
    └── modelos/                     # *.joblib locales (excluidos)
```

## Ejecución del notebook

- **Local:** ejecutar `notebook/mly0100_jara_soto.ipynb` desde `notebook/`. La carga lee `../dataset/hotel_booking_demand.csv`, guarda `../dataset/hotel_booking_clean.csv` y exporta las figuras en `figuras/`.
- **Google Colab:** subir o abrir `notebook/mly0100_jara_soto.ipynb`; al no existir `../dataset`, el archivo se descarga automáticamente desde este repositorio (`URL_CSV`) y los resultados se guardan en el directorio de trabajo actual.

> Los modelos se generan localmente al ejecutar la etapa de `GridSearchCV` del notebook.

## Fuente y licencia del dataset

- **Título:** *Hotel booking demand datasets*
- **Autores:** Nuno Antonio, Ana de Almeida y Luis Nunes (2019)
- **Copyright original:** © 2018 The Authors (publicado por Elsevier Inc. en *Data in Brief*, vol. 22, febrero 2019, pp. 41-49)
- **Fuente:** DOI [10.1016/j.dib.2018.11.126](https://doi.org/10.1016/j.dib.2018.11.126) | PubMed Central [PMC6297060](https://pmc.ncbi.nlm.nih.gov/articles/PMC6297060/)
- **Licencia original:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) ([texto legal](https://creativecommons.org/licenses/by/4.0/legalcode))
- **Cambios realizados:**
  - `dataset/hotel_booking_demand.csv`: versión consolidada previa al repositorio que combina los dos archivos originales del artículo (`H1.csv`, `40.060` registros de Resort Hotel, y `H2.csv`, `79.330` registros de City Hotel), renombra sus `31` columnas de `PascalCase` a `snake_case` y agrega la columna `hotel` (`119.390` registros y `32` variables en total).
  - `dataset/hotel_booking_clean.csv`: versión derivada y modificada mediante el notebook (exclusión de variables con fuga temporal, imputación de nulos, tratamiento de duplicados y atípicos e ingeniería de características; `118.560` registros y `38` variables).
- **Nota:** el material se distribuye tal cual, sin garantías (Sección 5 de CC BY 4.0), y los autores originales no avalan este repositorio ni sus resultados.
