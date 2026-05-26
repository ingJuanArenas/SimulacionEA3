# EA3 — Simulación Bancaria M/M/1 · Banco de Colombia

Simulación de eventos discretos para optimizar la configuración de cajeros del Banco de Colombia. Desarrollado con SimPy en Python.

## Problema

El banco opera 3 cajeros durante 8 horas diarias atendiendo dos tipos de operación: retiros (70% del flujo) y pagos (30%). Cada cajero se modela como un sistema **M/M/1 independiente**. Se busca determinar la distribución óptima de cajas entre ambos tipos de operación.

## Estructura del notebook

| Sección | Contenido |
|---|---|
| Parámetros | Tasas λ/μ ponderadas por subtipo de usuario |
| Motor SimPy | Generador de llegadas + proceso por usuario + registro de métricas |
| 10 réplicas | Ejecución con seeds fijos para reproducibilidad |
| Punto 1 | Cajero con menor y mayor tiempo promedio de atención |
| Punto 2 | Promedio de usuarios por tipo en los 3 cajeros combinados |
| Punto 3 | Total de usuarios por tipo en cada réplica + réplica con menor afluencia |
| Punto 4 | Análisis de necesidad de un cajero adicional (ρ teórico + esperas empíricas) |
| Punto 5 | Comparación Config A (2 retiros + 1 pago) vs Config B (1 retiro + 2 pagos) |
| Dashboard | Panel de 6 gráficas con resumen visual de resultados |


## Dependencias

```
simpy · numpy · pandas · matplotlib · seaborn · scipy
```



## Ejecución

Abrir en Google Colab y ejecutar todas las celdas en orden. No requiere configuración adicional.
