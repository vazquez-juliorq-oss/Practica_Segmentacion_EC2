# Segmentación de Clientes con K-Means y PCA en AWS EC2

Implementación de un flujo de aprendizaje no supervisado para agrupar perfiles de clientes en comercio electrónico a partir de seis variables de comportamiento (gasto anual, volumen de pedidos, tiempo de navegación, devoluciones, tickets de soporte y antigüedad), ejecutado sobre una instancia Ubuntu en AWS EC2.

## Estructura del Flujo
1. **Estandarización (`StandardScaler`):** Se escalan las variables con media cero y desviación estándar unitaria antes de entrenar, evitando que métricas con magnitudes altas dominen el cálculo de distancias euclidianas.
2. **Selección de $K$:** Se evalúa un rango de 2 a 5 clústeres contrastando tres métricas internas (`Silhouette`, `Davies-Bouldin` y `Calinski-Harabasz`) para elegir el punto de corte de forma objetiva.
3. **Compresión con PCA:** Se proyectan las 6 dimensiones originales a un espacio de 2 componentes principales para facilitar la visualización sin perder la estructura global de los grupos.
4. **Serialización (`joblib`):** Se exportan por separado el escalador, el modelo de agrupamiento y el transformador PCA para su consumo posterior.

## Ejecución
```bash
python3 practica_segmentacion_ec2.py
