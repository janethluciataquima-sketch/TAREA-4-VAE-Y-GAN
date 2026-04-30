# TAREA-4-VAE-Y-GAN

# Tarea 4: Deep Learning - Modelos Generativos ☁️🦙

**Estudiante:** Taquima Janeth Lucia  

Este repositorio contiene la implementación y el análisis de dos modelos fundamentales de Deep Learning: **VAE** (Variational Autoencoder) y **GAN** (Generative Adversarial Network).

## 🧠 Problema 1: Variational Autoencoder (VAE)
El VAE fue implementado para aprender a comprimir y reconstruir imágenes de números escritos a mano.

- **Objetivo:** Comprimir una imagen de 28x28 píxeles en un espacio latente de solo 8 dimensiones.
- **Resultado:** El modelo logra reconstruir la estructura de los números, aunque con un acabado **borroso**. Esto ocurre porque el VAE intenta captar la "esencia promedio" del dato.
- **Gráficas:** Se observa una curva de pérdida (Loss) estable que disminuye constantemente.

## 🥊 Problema 2: Generative Adversarial Network (GAN)
Se entrenó una GAN básica donde dos redes compiten entre sí: un Generador y un Discriminador.

- **Objetivo:** El Generador crea imágenes desde cero y el Discriminador intenta detectar si son falsas.
- **Resultado:** A diferencia del VAE, las imágenes generadas son mucho más **nítidas** y con mayor contraste.
- **Análisis de Pérdida:** La gráfica de GAN Losses muestra una fluctuación competitiva, lo que indica un entrenamiento exitoso hacia el equilibrio.

## 👟 Aplicación práctica: NUBE ANDINA 🦙🐑

El proyecto **Nube Andina**, donde se fabrica calzado artesanal con fibras naturales, estas tecnologías tienen un potencial enorme:

1. **Innovación con VAE:** Lo usaría para mezclar diseños existentes. Por ejemplo, si ingreso un botín de alpaca y una pantufla de oveja, el VAE puede generar un "diseño intermedio" que mantenga la identidad de la marca pero con una forma nueva.
2. **Creatividad con GAN:** Ideal para el diseño de texturas. La GAN puede inventar patrones de tejido o combinaciones de colores de lana totalmente nuevos y nítidos, permitiéndome visualizar el producto antes de tejerlo manualmente.

---

## 🛠️ Herramientas utilizadas
- Google Colab 🐍
- TensorFlow / Keras 🤖
- Matplotlib (Visualización de resultados) 📊
