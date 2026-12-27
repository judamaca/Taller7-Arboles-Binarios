# Árbol binario con balanceo por rotaciones en Java

Árbol binario hecho desde cero, que se construye por consola y se puede balancear con las rotaciones de los árboles AVL. Es un taller de la materia Estructuras de Datos de la Universidad Industrial de Santander (UIS).

Permite construir el árbol, mostrarlo, recorrerlo en preorden, inorden y posorden, ver el factor de equilibrio de cada nodo y balancearlo.

## Cómo funciona

**Construir el árbol.** El programa pide la raíz y luego los hijos de cada nodo, nivel por nivel, de izquierda a derecha.

**Medir el equilibrio.** El factor de equilibrio (`fe`) de un nodo es la altura de su lado derecho menos la de su lado izquierdo. Un nodo está balanceado si su factor es -1, 0 o 1.

**Balancear.** Se empieza por los nodos de abajo y se sube hasta la raíz. Si un nodo está desbalanceado, se rota:

| Factor del nodo | Factor del hijo más alto | Rotación |
|---|---|---|
| Menor que -1 | -1 o 0 | Simple a la derecha |
| Menor que -1 | 1 | Doble: izquierda y luego derecha |
| Mayor que 1 | 0 o 1 | Simple a la izquierda |
| Mayor que 1 | -1 | Doble: derecha y luego izquierda |

Después de rotar, el nodo que bajó puede seguir desbalanceado. Por eso se revisa otra vez ese subárbol, hasta que no haga falta rotar más.

Las rotaciones cambian la forma del árbol, pero no el recorrido inorden.

## Limitaciones

- **No es un árbol AVL completo.** Un AVL también es un árbol de búsqueda: guarda los menores a la izquierda y los mayores a la derecha, y se balancea en cada inserción. Aquí el usuario decide dónde va cada valor, y el balanceo se hace cuando lo pide.
- **Buscar un valor es O(n).** Como los valores no están ordenados, puede ser necesario revisar todos los nodos.
- **Las alturas se recalculan cada vez**, porque los nodos no las guardan. Con árboles grandes, balancear es más lento.

## Archivos

- `TreeNode.java`: un nodo, con su dato y sus dos hijos.
- `BinaryTree.java`: el árbol y sus operaciones.
- `Main.java`: el menú por consola.

## Cómo ejecutarlo

Necesitas tener instalado el JDK de Java.

```bash
git clone https://github.com/judamaca/Taller7-Arboles-Binarios.git
cd Taller7-Arboles-Binarios
javac -encoding UTF-8 -d out *.java
java -cp out Main
```

## Ejemplo de salida

Este es el resultado de balancear (opción 7) una cadena de 7 nodos, en la que cada uno es hijo derecho del anterior:

```
=== ÁRBOL ANTES DEL BALANCEO ===
1 (fe = 6)
└── [R] 2 (fe = 5)
    └── [R] 3 (fe = 4)
        └── [R] 4 (fe = 3)
            └── [R] 5 (fe = 2)
                └── [R] 6 (fe = 1)
                    └── [R] 7 (fe = 0)

=== ÁRBOL DESPUÉS DEL BALANCEO ===
4 (fe = 0)
├── [L] 2 (fe = 0)
│   ├── [L] 1 (fe = 0)
│   └── [R] 3 (fe = 0)
└── [R] 6 (fe = 0)
    ├── [L] 5 (fe = 0)
    └── [R] 7 (fe = 0)
```
