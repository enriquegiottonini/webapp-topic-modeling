# webapp-topic-modeling

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://enriquegiottonini-webapp-topic-modeling-home-m76hgh.streamlit.app/)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

Modelado de los temas de las mañaneras utilizando alocación de Dirichlet latente (LDA).

Una app de Streamlit para explorar cómo cambiaron los temas de las conferencias matutinas del presidente
semana a semana, de diciembre de 2018 a marzo de 2023. Eliges los temas y el periodo, y la app grafica qué
parte de cada semana ocupó cada tema.

> **In English:** a Streamlit app that shows how the topics of Mexico's presidential morning press
> conferences changed week by week, from December 2018 to March 2023. The weekly topic shares come from an
> LDA model trained on the conference transcripts.

**Pruébala en línea:** <https://enriquegiottonini-webapp-topic-modeling-home-m76hgh.streamlit.app/>
(si la app estuvo inactiva, Streamlit tarda unos segundos en despertarla).

[![Captura de la app: relevancia semanal del tema Vacunación, 2018–2023](resources/images/app-screenshot.jpg)](https://enriquegiottonini-webapp-topic-modeling-home-m76hgh.streamlit.app/)

**Temas:** 14, entre ellos Vacunación, Tren Maya, Economía, La industria petrolera, Aeropuertos y vuelos y
Ley y crimen.

**Equipo:** Andrés Burruel, Oscar Galaviz, Enrique Giottonini y Abraham Villalba. Proyecto final de
Procesamiento de Lenguaje Natural, LCC, Universidad de Sonora.

**Datos:** las transcripciones de [NOSTRODATA/conferencias_matutinas_amlo](https://github.com/NOSTRODATA/conferencias_matutinas_amlo).
El modelo LDA se entrenó en [jabrahamvm/topic-modeling](https://github.com/jabrahamvm/topic-modeling); esta
app solo muestra sus resultados.

## Cómo correrlo

Con Python 3.10 y pipenv:

```bash
pipenv install
pipenv run streamlit run home.py
```

## Estructura

```
home.py                 <- la app
resources/data/         <- distribución de temas por semana (data.csv) y palabras más representativas
resources/images/       <- banner y captura de la app
utils/data_creator.py   <- genera datos de prueba con el mismo formato que data.csv
```

## Licencia

El código de este repositorio usa la licencia [GPL-3.0](LICENSE).
