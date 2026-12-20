# gradient-descent-transformers

Descenso del gradiente y su papel en el entrenamiento de Transformers: teoría de optimización convexa y una comparación experimental de SGD, Adam y AdamW en clasificación de imágenes.

Es mi Trabajo de Fin de Grado, *Problema del descenso del gradiente: aplicación a Transformers* (Doble Grado en Ingeniería Informática y Matemáticas, Universidad de Granada, curso 2024-2025), dirigido por Francisco Herrera Triguero.

*Bachelor's thesis (in Spanish): convex-optimisation theory behind gradient descent, and an experimental comparison of SGD, Adam and AdamW on Vision Transformers with CIFAR-100.*

## Contenido

- [`tfg.pdf`](tfg.pdf): la memoria completa.
- [`experimentos/`](experimentos): los cuadernos, con sus salidas.

| Cuaderno | Qué hace |
|---|---|
| `00_datos` | Exploración de CIFAR-100 |
| `01_simple_vit` | Transformer entrenado desde cero |
| `02_vgg16` | Red convolucional preentrenada, como referencia |
| `03_vit`, `05_deit` | ViT y DeiT preentrenados con los tres optimizadores |
| `04_vit_tecnicas_avanzadas`, `06_deit_tecnicas_avanzadas` | Lo mismo con calentamiento, decaimiento cosenoidal y recorte del gradiente |

## Resultados

Porcentaje de aciertos en validación sobre CIFAR-100:

| Modelo | SGD | Adam | AdamW |
|---|---|---|---|
| Simple ViT (desde cero) | 37,7 | 31,5 | **46,4** |
| ViT | **85,1** | 74,4 | 82,2 |
| DeiT | **88,1** | 73,2 | 86,6 |
| ViT + técnicas avanzadas | **88,4** | 76,9 | 81,8 |
| DeiT + técnicas avanzadas | 82,8 | 76,1 | **89,4** |

Cada optimizador usa sus propios hiperparámetros y todo se ha medido sobre un único conjunto de datos, así que la tabla no es una clasificación general de optimizadores.

## Entorno

Google Colab con una GPU NVIDIA A100 y PyTorch 2.6.
