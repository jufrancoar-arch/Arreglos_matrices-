#Autor 
# Juan Eduardo Franco Arbelaez 
# Arreglos_matrices


# Codigo para sumar dos matrices del mismo tamaño

A = [[3, 2, 5],
     [4, 1, 6]]

B = [[7, 8, 9],
     [10, 11, 12]]
resultado = []
for i in range(len(A)):
    fila = []
    for j in range(len(A[0])):
        fila.append(A[i][j] + B[i][j])
    resultado.append(fila)
print("Suma de matrices:")
for fila in resultado:
    print(fila)





# Codigo para multiplicar dos matrices (A * B)

A = [[3, 5],
     [1, 7]]

B = [[8, 9],
     [3, 4]]
resultado = [[0, 0],
             [0, 0]]
for i in range(len(A)):
    for j in range(len(B[0])):
        for k in range(len(B)):
            resultado[i][j] += A[i][k] * B[k][j]
print("Multiplicación de matrices:")
for fila in resultado:
    print(fila)







# codigo para Sumar una columna específica de una matriz

matriz = [[1, 2, 3],
          [4, 5, 6],
          [7, 8, 9]]
columna = int(input("Ingrese el número de columna (0-2): "))
suma = 0
for i in range(len(matriz)):
    suma += matriz[i][columna]
print("La suma de la columna", columna, "es:", suma)










# Sumar una fila específica de una matriz

matriz = [[9, 8, 7],
          [ 12, 6, 5],
          [10, 2, 3]]
fila = int(input("Ingrese el número de fila (0-2): "))
suma = 0
for j in range(len(matriz[fila])):
    suma += matriz[fila][j]
print("La suma de la fila", fila, "es:", suma)








# Codigo para definir si la matriz es magica 

def es_matriz_magica(matriz):
    n = len(matriz)
    suma_objetivo = sum(matriz[0])
    
# Verificamos filas y columnas
    
    for i in range(n):
        if sum(matriz[i]) != suma_objetivo or sum(matriz[j][i] for j in range(n)) != suma_objetivo:
            return False

    if sum(matriz[i][i] for i in range(n)) != suma_objetivo or sum(matriz[i][n-i-1] for i in range(n)) != suma_objetivo:
        return False
    return True
    
matriz = [
    [2, 7, 6],
    [9, 5, 1],
    [4, 3, 8]]
print("La matriz es mágica." if es_matriz_magica(matriz) else "La matriz no es mágica.")
