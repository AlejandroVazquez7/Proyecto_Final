1. ¿Por qué la normalización (StandardScaler) cambia el resultado de K-Means?
    R = K-Means calcula distancias euclidianas. Si una variable tiene un rango mayor
    (ej. temperatura en decenas vs. lluvia en decimales), dominará el cálculo de la distancia,
    sesgando el cluster. StandardScaler pone todas las variables en la misma escala (media 0, 
    varianza 1), permitiendo que todas contribuyan por igual a la segmentación.

2. "Lazy Evaluation" en Spark.
    R = las transformaciones (.filter(), .map()) no se ejecutan inmediatamente. Spark construye 
    un Grafo Acíclico Dirigido (DAG) y solo cuando llamas a una acción (como .count() o .show()), 
    Spark optimiza y ejecuta todo el plan de trabajo. Esto evita cálculos innecesarios.

3. Importancia del Método del Codo.
    R = K-Means requiere definir k de antemano. El Método del Codo ayuda a encontrar el balance 
    óptimo: minimiza la varianza dentro de los clusters sin aumentar k innecesariamente.

4. ¿Cuándo dejar de usar Pandas para Spark?
    R = Pandas carga todo en RAM. Recomendable migrar a Spark cuando: 
        1) El dataset supera la memoria RAM de tu máquina (Big Data)
        2) Necesitas realizar procesamiento distribuido en cluster para reducir tiempos de cómputo, o:
        3) El pipeline requiere escalabilidad horizontal hacia el futuro.