[![Quark o gluón · Clasificación de jets con datos abiertos de CMS](cover.png)](https://oscartiz.github.io/#tesis)

**[Leer la tesis](Tesis_Altas_Energias_Tiznado_Moya.pdf)** · [Red neuronal](DNN_TIZNADOMOYA.ipynb) · [Histogramas](plots_divididos.ipynb) · [Guía completa](GUIDE.md)

## ¿Qué tan bien distingue la red un jet de quark?

Entrené una red en Keras con colisiones simuladas de protones a **13 TeV**. La red usa propiedades del jet, como su masa y la distribución de energía, para identificar la partícula que lo originó.

El [cuaderno de entrenamiento](DNN_TIZNADOMOYA.ipynb) incluye los resultados de la búsqueda en cuadrícula.

| Origen real | Predicción de gluón | Predicción de quark |
| --- | ---: | ---: |
| Gluón | **9 311** | 1 116 |
| Quark ligero | 2 122 | **4 196** |

La red identificó correctamente **4 196 de 6 318** jets de quarks ligeros (66,4 %). Para comparar los modelos con distintos umbrales, consulta la gráfica «Comparación curvas ROC» del mismo cuaderno.

Puedes ver los resultados guardados sin instalar nada. Para repetir el análisis, [configura ROOT y las rutas de los datos](GUIDE.md#reproducir).
