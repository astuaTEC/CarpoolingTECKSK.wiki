ALGORITMO FLOYD:

El algoritmo de Floyd trabaja con grafos ponderados. Es decir, el valor de la “arista” que representamos en la matriz puede ser cualquier entero o infinito. Infinito marca que no existe unión entre los nodos.

En este proyecto se decidió utilizar el algoritmo Floyd para obtener las rutas más cortas. Para ello se implementó una clase llamada CaminosMinimos, la cual cuenta con un ArrayList que contiene elementos de tipo Contenedor( Es una clase molde que ayuda a guardar datos para facilitar los resultados de los caminos mínimos). 

Además, la clase CaminosMinimos cuenta con un método llamado algoritmoFloyd(), el cual recibe como parámetro una matriz de pesos que representa el grafo al que se desea obtener los caminos mínimos con las distancias respectivas entre sus vértices.

 Este método va a llenar una Lista con objetos de tipo Contenedor, en esta lista van a estar las rutas más cortas de un nodo a cualquier nodo que se encuentre en el grafo.