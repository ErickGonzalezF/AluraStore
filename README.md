# 📊 Análisis de Tiendas – Alura Store

Este proyecto tiene como objetivo analizar el desempeño de las cuatro tiendas de la cadena **Alura Store** con el fin de recomendar al Sr. Juan cuál debería vender para iniciar un nuevo emprendimiento.

El análisis se realizó en Google Colab utilizando Python y librerías de ciencia de datos, generando gráficos y métricas clave sobre ventas, productos, calificaciones de clientes y costos de envío.

---

## 📌 Objetivo

Identificar la tienda menos eficiente de la cadena, considerando:
- Ingresos totales por tienda.
- Categorías de productos más y menos vendidas.
- Calificaciones promedio de los clientes.
- Productos más y menos vendidos.
- Coste de envío promedio.

---

<br>

## Importación de datos e importación de librerias
```py
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.ticker as mtick
import numpy as np


url = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_1%20.csv"
url2 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_2.csv"
url3 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_3.csv"
url4 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_4.csv"

tienda = pd.read_csv(url)
tienda2 = pd.read_csv(url2)
tienda3 = pd.read_csv(url3)
tienda4 = pd.read_csv(url4)

tienda.info()
```

---

## 🛠️ Tecnologías utilizadas
- Python  
- Pandas  
- Matplotlib
- Numpy 
- Google Colab  

---

## 📈 Resultados principales

1. **Ingresos:**  
   - Tienda 1 lidera la facturación.  
   - Tienda 4 presenta los ingresos más bajos.  

2. **Categorías de ventas:**  
   - Productos estrella: TV LED UHD 4K, Refrigerador, iPhone 15.  
   - Productos con baja rotación: Set de vasos, Ajedrez de madera, Cuerda para saltar.  

3. **Calificaciones de clientes:**  
   - Tienda 3 obtiene la mejor puntuación promedio (4.04).  
   - Tienda 4 (3.99) no presenta ventaja competitiva.  

4. **Coste de envío:**  
   - Tienda 1 registra los envíos más altos (mayor volumen de ventas).  
   - Tienda 4 tiene los más bajos, reflejo de su menor actividad.  

---

## ✅ Conclusión
Después de analizar todos los factores, se recomienda que el **Sr. Juan venda la Tienda 4**.  
Las razones son:
- Menor facturación y volumen de pedidos.  
- Dependencia de un producto exclusivo (Tablet ABXY).  
- Calificación promedio sin ventaja competitiva.  
- Baja escala logística que limita eficiencia.  

👉 Conservar las Tiendas 1, 2 y 3 garantiza rentabilidad y potencial de crecimiento, mientras que vender la Tienda 4 libera capital para un nuevo emprendimiento.

---

## 📂 Estructura del proyecto
📁 AluraStore-Analysis
┣ 📄 README.md
┣ 📊 AluraStoreLatam.ipynb
┗ 📊 colab1.pdf (reporte en PDF)

## 👩‍💻 Autor
**Erick Gonzalez Flores**  
---
