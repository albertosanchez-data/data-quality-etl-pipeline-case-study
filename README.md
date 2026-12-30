# Data Quality & ETL Pipeline — Caso de estudio

Pipeline completo para ventas, inventario y clientes: Excel sucio → Python/pandas → PostgreSQL → reporte Excel validado.

Resultados con datos simulados:
- Ventas 500 → 488, total $348,247 vs calculado $344,535, 18 recargos 10% documentados
- Inventario 120 → 112, valor $702,967, 8 stock negativos marcados REVISAR
- Clientes 80 → 75, 8 teléfonos incompletos y 5 sin correo marcados sin inventar datos
- Cruces PostgreSQL: 0 productos huérfanos, diferencia de catálogos clientes detectada

Método: diagnóstico, limpieza sin inventar datos, validación con testigos, cruces LEFT JOIN y reporte de excepciones.

Código y archivos de trabajo no publicados: es servicio aplicado a cada negocio.
Contacto: LinkedIn Alberto Sánchez Data
