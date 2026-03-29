# Ejecución rápida

1. Crear entorno virtual:
```bash
python3 -m venv .venv
```

2. Instalar dependencias:
```bash
.venv/bin/python -m pip install -r requirements.txt
```

3. Ejecutar notebook de EDA/preprocesamiento:
```bash
.venv/bin/jupyter-nbconvert --to notebook --execute --inplace notebooks/eda_preprocesamiento_sns.ipynb --ExecutePreprocessor.timeout=600
```

4. Ejecutar notebook de modelado:
```bash
.venv/bin/jupyter-nbconvert --to notebook --execute --inplace notebooks/modelado_clustering_sns.ipynb --ExecutePreprocessor.timeout=1200
```

5. Ejecutar notebook de validación/evaluación:
```bash
.venv/bin/jupyter-nbconvert --to notebook --execute --inplace notebooks/validacion_evaluacion_sns.ipynb --ExecutePreprocessor.timeout=1200
```

6. Ejecutar notebook de interpretación crítica:
```bash
.venv/bin/jupyter-nbconvert --to notebook --execute --inplace notebooks/interpretacion_critica_sns.ipynb --ExecutePreprocessor.timeout=900
```

7. Ejecutar notebook de reporte ejecutivo (gráficas para presentación):
```bash
.venv/bin/jupyter-nbconvert --to notebook --execute --inplace notebooks/reporte_ejecutivo_sns.ipynb --ExecutePreprocessor.timeout=1200
```

## Salidas principales
- Notebooks ejecutados:
  - `notebooks/eda_preprocesamiento_sns.ipynb`
  - `notebooks/modelado_clustering_sns.ipynb`
  - `notebooks/validacion_evaluacion_sns.ipynb`
  - `notebooks/interpretacion_critica_sns.ipynb`
  - `notebooks/reporte_ejecutivo_sns.ipynb`
- Gráfico EDA: `outputs/eda_resumen.png`
- Dataset limpio: `outputs/establecimientos_salud_sns_clean.csv`
- Métricas de modelado: `outputs/modelado_metricas.csv`
- Clusters etiquetados: `outputs/modelado_clusters.csv`
- Métricas de validación: `outputs/validacion_metricas_base.csv`
- Estabilidad: `outputs/validacion_estabilidad_resumen.csv`
- Resumen crítico: `outputs/interpretacion_resumen.csv`
- KPIs y hallazgos para presentación:
  - `outputs/reporte_kpis.csv`
  - `outputs/reporte_hallazgos_accionables.csv`
  - `outputs/reporte_top_provincias.png`
  - `outputs/reporte_perfil_oferta.png`
  - `outputs/reporte_atipicos_provincia.png`
