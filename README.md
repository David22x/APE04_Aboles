# Práctica de Estructuras de Datos: Árboles

---

# Descripción

Repositorio práctico enfocado en la implementación de algoritmos sobre árboles utilizando:

- C++
- Java

Temas trabajados:

- Árboles N-arios
- Árboles Binarios
- BST (Binary Search Tree)
- Recorridos
- Árbol espejo
- Recursividad

---

# Objetivos

✅ Comprender estructuras de árboles.  
✅ Implementar inserción en BST.  
✅ Aplicar recursividad en árboles.  
✅ Realizar recorridos In-Order.  
✅ Transformar árboles mediante inversión.

---

# Conceptos Básicos

## Árbol Binario

Cada nodo puede tener máximo dos hijos:

- Izquierdo
- Derecho

---

## BST (Binary Search Tree)

Reglas principales:

- Menores → izquierda
- Mayores → derecha

---

## Recursividad

La mayoría de algoritmos sobre árboles utilizan recursión.

```cpp
if(nodo == nullptr)
```

---

# Estructura del Repositorio

```bash
APE03_Aboles/
│
├── Ejercicio1/
├── Ejercicio2/
├── Ejercicio3/
├── Ejercicio4/
├── Ejercicio5/
└── README.md
```

---

# Ejercicios

| Ejercicio | Tema               |
| --------- | ------------------ |
| 1️⃣        | Conteo de nodos    |
| 2️⃣        | Inserción en BST   |
| 3️⃣        | Altura máxima      |
| 4️⃣        | Recorrido In-Order |
| 5️⃣        | Árbol espejo       |

---

# Ejercicio 1 — Conteo de nodos

## Árbol utilizado

```text
        1
     /  |  \
    2   3   4
   / \
  5   6
```

## Evidencia

C++

<p align="center">
  <img src="![alt text](image.png)" width="700">
   <img src="![alt text](image-1.png)" width="700">
</p>

Java

<p align="center">
  <img src="![alt text](image-2.png)" width="700">
  <img src="![alt text](image-3.png)" width="700">
</p>

---

# Ejercicio 2 — Inserción en BST

```text
        10
       /  \
      5    15
     /
    3
```

## Evidencia

C++

<p align="center">
  <img src="![alt text](image-4.png)" width="700">
   <img src="![alt text](image-5.png)" width="700">
</p>

Java

<p align="center">
  <img src="![alt text](image-6.png)" width="700">
  <img src="![alt text](image-7.png)" width="700">
</p>
---

# Ejercicio 3 — Altura máxima

```text
    1
     \
      2
     /
    3
```

## Fórmula

```text
altura = 1 + max(izq, der)
```

## Evidencia

C++

<p align="center">
  <img src="![alt text](image-8.png)" width="700">
   <img src="![alt text](image-9.png)" width="700">
</p>

Java

<p align="center">
  <img src="![alt text](image-10.png)" width="700">
</p>
---

# Ejercicio 4 — Recorrido In-Order

```text
        4
      /   \
     2     6
    / \   / \
   1  3  5   7
```

## Resultado esperado

```text
1 2 3 4 5 6 7
```

## Evidencia

C++

<p align="center">
  <img src="![alt text](image-11.png)" width="700">
   <img src="![alt text](image-12.png)" width="700">
</p>

Java

<p align="center">
  <img src="![alt text](image-13.png)" width="700">
  <img src="![alt text](image-14.png)" width="700">
</p>
---

# Ejercicio 5 — Árbol espejo

## Antes

```text
      1
     / \
    2   3
```

## Después

```text
      1
     / \
    3   2
```

## Evidencia

C++

<p align="center">
  <img src="![alt text](image.png)" width="700">
   <img src="![alt text](image-1.png)" width="700">
</p>

Java

<p align="center">
  <img src="images/ejercicio1.png" width="700">
  <img src="images/ejercicio1.png" width="700">
</p>
---

# Resultados

✅ Implementación de algoritmos recursivos.  
✅ Aplicación de BST y recorridos.  
✅ Comprensión de transformaciones estructurales.

---

# Autor

## David Mathias Cuenca Arevalo

Universidad Técnica de Ambato

---
