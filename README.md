# 🛒 Análisis de Ventas E-commerce (Online Retail UK)

Análisis exploratorio de un dataset **real** de ~542.000 transacciones de una tienda online del Reino Unido (diciembre 2010 – diciembre 2011), usando **Python, pandas, matplotlib y Jupyter Notebook**.

Segundo proyecto de mi portafolio como analista de datos. El foco de este proyecto fue la **limpieza de datos reales y sucios**, que es ~80% del trabajo real de un analista.

---

## 🎯 Objetivo

Tomar datos crudos y desordenados, limpiarlos, y extraer conclusiones útiles para el negocio: qué se vende, dónde, cuándo y a quién.

---

## 🧹 Limpieza de datos realizada

Partiendo de **541.909 filas** con problemas reales:

- Convertir `InvoiceDate` de texto a tipo **fecha** (`datetime`).
- Eliminar filas sin `CustomerID` (~135.000 nulos).
- Quitar devoluciones y precios inválidos (`Quantity <= 0`, `UnitPrice <= 0`).
- Eliminar filas duplicadas.
- Crear la columna `TotalPrice = Quantity * UnitPrice`.

➡️ Dataset final limpio: **392.692 filas**.

---

## 📊 Análisis y hallazgos

- **Resumen:** £8.887.208 en ventas · 18.532 pedidos · 4.338 clientes · 37 países.
- 🌍 **Reino Unido concentra ~82% de las ventas** → fuerte dependencia de un solo mercado.
- 📦 **Productos estrella:** "Paper Craft, Little Birdie" y "Regency Cakestand 3 Tier".
- 📈 **Estacionalidad:** las ventas crecen notablemente hacia **noviembre** (temporada navideña).
- 👥 **Efecto Pareto:** pocos clientes concentran gran parte de las ventas (el top 1 gastó £280.206).

---

## 🛠️ Tecnologías

- Python 3
- pandas
- matplotlib
- Jupyter Notebook

---

## ▶️ Cómo ejecutarlo

```bash
# 1. Crear y activar el entorno virtual
python3 -m venv venv
source venv/bin/activate

# 2. Instalar dependencias
pip install pandas matplotlib seaborn jupyter openpyxl

# 3. Descargar el dataset desde Kaggle (carrie1/ecommerce-data)
#    y colocar data.csv en la carpeta del proyecto

# 4. Abrir el notebook
jupyter notebook analisis.ipynb
```

> El dataset (`data.csv`) no se incluye en el repositorio por su tamaño.
> Se descarga desde [Kaggle: Online Retail](https://www.kaggle.com/datasets/carrie1/ecommerce-data).