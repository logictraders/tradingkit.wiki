El optimizador basado en algoritmo genético tiene 2 requisitos:

1. El genoma (los parámetros a optimizar).

        El tipo de los parámetros a optimizar pueden ser float, entero o bolean. 

        Cada parámetro se define con su tipo y el rango [0, 1] en caso de los boleanos. 
    

2. Una función de evaluación (método que ejecuta la simulación).

        La función consiste en un método que recibe los parámetros y devuelve el resultado de la simulación. El método inicia todos los objetos necesarios 
        para la simulación con los parámetros recibidos y ejecuta una nueva simulación.  