NAME : SAUMYA SHREE
PRN : 25070123161

## AIM: Introduction to NumPy Arrays and Operations

---

##  Theory

###  What is NumPy?

NumPy (Numerical Python) is a powerful Python library used for:

* Working with arrays
* Performing mathematical operations
* Scientific computing
* Handling multi-dimensional data efficiently

NumPy provides the `ndarray` object which is faster and more efficient than Python lists.

---
### PROGRAMS!

### 🔹 Import Statement

```python
import numpy as np
```

* Imports the NumPy library.
* `np` is an alias (short name) for NumPy.

---

### 🔹 Array Creation

```python
np.array()
```

* Creates a NumPy array from a list or tuple.

Example:

```python
a = np.array([1,10,20])
```

---

### 🔹 Array Properties

#### 1️⃣ `ndim`

```python
a.ndim
```

* Returns the number of dimensions of the array.
* 1D array → 1
* 2D array → 2

---

#### 2️⃣ `size`

```python
a.size
```

* Returns total number of elements in the array.

---

#### 3️⃣ `shape`

```python
a.shape
```

* Returns the structure of the array.
* For example `(2,3)` means 2 rows and 3 columns.

---

#### 4️⃣ `dtype`

```python
a.dtype
```

* Returns the data type of array elements (int32, float64, etc.).

---

### 🔹 Built-in NumPy Functions

#### 1️⃣ `np.zeros()`

```python
np.zeros((2,3))
```

* Creates a 2×3 array filled with zeros.

---

#### 2️⃣ `np.ones()`

```python
np.ones((3,3))
```

* Creates a 3×3 array filled with ones.

---

#### 3️⃣ `np.eye()`

```python
np.eye(3)
```

* Creates a 3×3 identity matrix.
* Identity matrix has 1s on the diagonal and 0s elsewhere.

---

#### 4️⃣ `np.arange()`

```python
np.arange(1,10,2)
```

* Generates numbers from 1 to 9 with step size 2.
* Syntax: `np.arange(start, stop, step)`

---

#### 5️⃣ `np.linspace()`

```python
np.linspace(0,1,4)
```

* Generates 4 equally spaced numbers between 0 and 1.
* Syntax: `np.linspace(start, stop, number_of_values)`

---

### 🔹 Arithmetic Operations

#### Multiplication

```python
b * 2
```

* Multiplies every element of array `b` by 2.

#### Addition

```python
a + 5
```

* Adds 5 to every element of array `a`.

---

### 🔹 Statistical Functions

#### 1️⃣ `np.mean()`

```python
np.mean(a)
```

* Returns the average value of the array.

---

#### 2️⃣ `np.max()`

```python
np.max(a)
```

* Returns the maximum value.

---

#### 3️⃣ `np.min()`

```python
np.min(a)
```

* Returns the minimum value.

---

#### 4️⃣ `np.sum()`

```python
np.sum(a)
```

* Returns the sum of all elements.

---

#### 5️⃣ `np.median()`

```python
np.median(a)
```

* Returns the middle value when elements are arranged in order.

---

## Conclusion

This experiment helped in understanding:

* Creation and manipulation of NumPy arrays
* Array attributes and properties
* Built-in NumPy functions
* Arithmetic and statistical operations

NumPy makes numerical computations efficient and easy compared to traditional Python lists.

---

