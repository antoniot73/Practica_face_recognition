# Practica_face_recognition
Pipeline de reconocimiento facial en Python que integra detección, codificación y comparación de rostros mediante face_recognition, orientado a identificación biométrica en entornos controlados.
Perfecto, te dejo el **README ajustado completamente a tu proyecto `Practica_face_recognition`**, manteniendo el mismo nivel, estructura y estilo profesional del anterior:

---

# Practica_face_recognition

Implementación de un pipeline de reconocimiento facial para identificación biométrica en imágenes.

## Reconocimiento Facial con face_recognition en Python

Proyecto de percepción computacional alojado en GitHub y ejecutado en Google Colab para detectar, codificar y reconocer rostros en imágenes mediante la biblioteca `face_recognition`. El sistema identifica personas previamente registradas y clasifica como *Unknown* aquellas no incluidas en la base de referencia.

---

## Descripción general

Este proyecto implementa un flujo de trabajo orientado al reconocimiento facial en imágenes RGB, basado en la generación de codificaciones faciales y su comparación mediante distancias. El código fue desarrollado como práctica académica de Percepción Computacional y ejecutado en Google Colab, utilizando Google Drive para el acceso a las imágenes y almacenamiento de datos.

---

## Flujo general del sistema

* Carga del notebook desde GitHub en Google Colab
* Montaje de Google Drive
* Lectura de imágenes de entrenamiento
* Generación de codificaciones faciales (`face_encodings`)
* Almacenamiento de identidades conocidas
* Carga de imagen de prueba
* Detección de rostros (`face_locations`)
* Codificación de rostros detectados
* Comparación de identidades (`compare_faces`)
* Cálculo de similitud (`face_distance`)
* Clasificación como identidad conocida o *Unknown*
* Visualización de resultados con etiquetas

---

## Entorno de trabajo

| Elemento                | Especificación                              |
| ----------------------- | ------------------------------------------- |
| Repositorio             | GitHub                                      |
| Entorno de ejecución    | Google Colab                                |
| Lenguaje                | Python 3                                    |
| Sistema operativo       | Linux (Colab)                               |
| Bibliotecas principales | face_recognition, NumPy, Pillow, Matplotlib |
| Almacenamiento          | Google Drive                                |
| Aceleración             | GPU opcional                                |

---

## Dataset

El pipeline trabaja con imágenes organizadas en dos grupos:

* **Imágenes de entrenamiento (known faces)**: rostros etiquetados por identidad
* **Imágenes de prueba (unknown images)**: imágenes donde se desea identificar personas

Las imágenes de entrenamiento se utilizan para generar codificaciones faciales que conforman la base de referencia del sistema.

---

## Objetivo

Desarrollar un pipeline reproducible de reconocimiento facial capaz de:

* Detectar rostros en imágenes
* Generar representaciones numéricas (encodings)
* Comparar identidades mediante distancia facial
* Identificar personas registradas
* Rechazar rostros no incluidos en la base

---

## Pipeline del modelo

El sistema sigue las siguientes etapas:

1. **Carga de imágenes**
2. **Detección facial** (`face_locations`)
3. **Codificación facial** (`face_encodings`, vector de 128 dimensiones)
4. **Comparación de identidades** (`compare_faces`, `face_distance`)
5. **Visualización del resultado** (Pillow)

---

## Resultados principales

El sistema demuestra:

* Identificación correcta de rostros incluidos en la base
* Clasificación como *Unknown* de rostros no registrados
* Visualización clara mediante cajas delimitadoras y etiquetas

Este comportamiento confirma la coherencia del pipeline para aplicaciones biométricas.

---

## Estructura del proyecto

| Archivo                          | Descripción                        |
| -------------------------------- | ---------------------------------- |
| Face_Reconginition_Familia.ipynb | Notebook principal                 |
| Detector_Rostros.zip             | Imágenes de entrenamiento y prueba (dataset)|
| README.md                        | Documentación del proyecto         |

---

## Dependencias

```bash
pip install face_recognition numpy pillow matplotlib
```

---

## Ejecución en Google Colab

1. Abrir el notebook desde GitHub
2. Montar Google Drive
3. Ajustar rutas del dataset
4. Ejecutar todas las celdas
5. Visualizar resultados

---

## Limitaciones

* Dependencia de rutas en Google Drive
* Número reducido de imágenes por identidad
* Sensibilidad a variaciones de imagen
* Entorno controlado

---

## Mejoras futuras

* Incrementar imágenes por persona
* Ajuste de umbral de similitud
* Optimización del pipeline
* Integración en aplicaciones en tiempo real

---

## Usuario del script

Antonio Nicolás Toro González
Práctica desarrollada para la asignatura Percepción Computacional
Maestría en Inteligencia Artificial para la Transformación Digital

---

## Licencia

Material compartido con fines académicos y educativos.
