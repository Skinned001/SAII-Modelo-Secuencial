# SAII-Modelo-Secuencial
# Visualización de Entrenamiento: Modelo Lineal en TensorFlow.js

Este proyecto es una demostración interactiva que entrena un modelo de Machine Learning directamente en el navegador web. Su objetivo principal es mostrar cómo una red neuronal "aprende" a lo largo del tiempo, visualizando la caída de su margen de error (la función de pérdida) usando un gráfico en tiempo real.

## Explicación sencilla

### 1. El Problema a Resolver (Los Datos)
En nuestro código, le pasamos al modelo un conjunto de datos ficticios:
* **Entradas (x):** -1, 0, 1, 2, 3, 4
* **Salidas (y):** -3, -1, 1, 3, 5, 7

El modelo no sabe esto, pero esos números siguen una regla matemática estricta: 
$$y = 2x - 1$$
*(Por ejemplo: si x es 2, entonces 2*2 - 1 = 3).*

### 2. El Proceso de Entrenamiento
Cuando presionamos el botón **"Iniciar Entrenamiento"**, ocurren tres cosas fundamentales:

* **El Intento a Ciegas:** El modelo hace una adivinanza inicial (generalmente muy mala) de cuál podría ser la regla.
* **La Función de Pérdida (Loss):** Compara lo que el modelo adivinó con las respuestas reales. Si la diferencia es muy grande, el valor de "Loss" (pérdida/error) será muy alto.
* **El Optimizador:** Al ver que se equivocó, el modelo ajusta ligeramente sus cálculos matemáticos internos para intentar hacerlo mejor la próxima vez.

### 3. Las Épocas (Epochs)
Una **época** es un ciclo completo donde el modelo lee todos los datos de ejemplo, adivina, es calificado (loss) y se ajusta. 
En este proyecto, configuramos `epochs: 100`, lo que significa que el modelo repetirá este proceso de estudio y ajuste 100 veces.

### 4. El Gráfico (El Callback)
La consigna principal de este proyecto era capturar el aprendizaje en vivo. Para lograrlo, usamos una herramienta de TensorFlow llamada `onEpochEnd`. 
Básicamente, le decimos al sistema: *"Cada vez que termines una época , haz una pausa, dime cuál fue tu nivel de error (loss), guárdalo en una lista y actualiza el gráfico"*.

Por eso, en el gráfico vemos una **curva descendente**:
* **Época 1:** El modelo no sabe nada. El error (loss) está por las nubes.
* **Época 50:** El modelo ya fue corregido varias veces. El error bajó drásticamente.
* **Época 100:** El modelo descubrió la regla matemática. El error es cercano a cero.
---

## Cómo ejecutar el proyecto

1. Descarga los archivos (`index.html` y `style.css`) en una misma carpeta.
2. No necesitas instalar nada extra ni configurar servidores locales.
3. Haz doble clic en el archivo `index.html` para abrirlo en tu navegador.
4. Presiona el botón "Iniciar Entrenamiento" y observa.