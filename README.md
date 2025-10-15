# 📊 Supply–Demand–Inventory Dashboard (Power BI)

**Proyecto:** Análisis y gestión dinámica de inventario para un negocio de productos o servicios.  
**Herramientas:** Power BI, DAX, Power Query, modelado de datos.

---

## 🧭 Objetivo del proyecto
Diseñar un modelo integral de **Supply–Demand–Inventory (SDI)** que permita a cualquier empresa:

- Consolidar en un único panel la **demanda**, el **suministro** y el **stock disponible**.
- Calcular automáticamente indicadores de cobertura, rotación y reposición.
- Detectar riesgos de quiebre de inventario y planificar compras con anticipación.
- Medir el desempeño de proveedores y su impacto en la cadena de suministro.

---

## 📁 Contenido del repositorio
- `Inventario_SDI.pbix` → Archivo Power BI completo y editable.
- `Dashboard_Preview.pdf` → Vista previa en PDF del panel ejecutivo.
- `/data` → Tablas de ejemplo utilizadas para el modelo (demandas, suministros, productos, etc.).

---

## 📊 Características principales del proyecto

✅ **Panel ejecutivo (Portada):**
- **Stock total (Closing Qty)**  
- **% de productos que requieren reposición**  
- **% de recepciones a tiempo (On-Time Receipts %)**  
- **Cobertura promedio (Cover Days)**  
- **Tasa de reposición (%)**

✅ **Watchlist inteligente:**
- Alerta automática por producto si la cobertura cae por debajo del umbral (`Lead Time + Safety Stock`).
- Colores condicionales para identificar prioridades.
- Notas de reposición para la toma de decisiones.

✅ **Página de detalle (Drilldown):**
- Evolución histórica del stock por mes.
- Comparativa Demanda vs. Suministro.
- Cascada de movimientos de inventario.
- Segmentadores sincronizados por producto, categoría, ubicación y fecha.

✅ **Funcionalidades adicionales:**
- Slicers interactivos para filtrar por mes, categoría.
- Navegación entre portada y detalle mediante botones.
- Modelo escalable: solo requiere actualizar las tablas de entrada para reutilizarlo en otros negocios.

---

## 📈 Valor para el negocio
Este proyecto puede adaptarse a empresas de **retail, salud, logística, e-commerce o manufactura**, ofreciendo:

- **Alertas tempranas** sobre productos críticos.  
- **Optimización de compras** para reducir exceso o quiebre de stock.  
- **Mayor visibilidad** del ciclo completo desde demanda hasta recepción.  
- **Insights accionables** para la toma de decisiones estratégicas.

---

## 🧑‍💼 Autor

**Javier Reitano – Contador Público & Data Analyst**  
📧 Contacto disponible a solicitud

---

💡 *Este proyecto es parte de mi portfolio como analista de datos, con foco en transformar información operativa en herramientas accionables de gestión.*
