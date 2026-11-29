<p align="center"><b>МОНУ НТУУ КПІ ім. Ігоря Сікорського ФПСПМ СПіСКС</b></p>

<p align="center">
<b>Звіт з розрахунково-графічної роботи</b><br/>
з дисципліни "Вступ до функціонального програмування"<br/>
</p>

<p align="right"><b>Студентка</b>: Швидько Крістіна Романівна КВ-31</p>
<p align="right"><b>Рік</b>: 2026</p>

### Загальне завдання

```lisp
;; 1. Реалізувати програму для обчислення функції згідно
;; варіанту мовою Common Lisp.
;; Варіант обирається згідно списку варіантів для
;; лабораторних робіт за модулем 16:
;; 1 -> 1, 2 -> 2, ..., 17 -> 1, 18 -> 2 і т.д.
;; 2. Виконати тестування реалізованої програми.
;; 3. Порівняти результати роботи програми мовою
;; Common Lisp з розрахунками іншими засобами.
```

### Варіант 1

<p align="center">
<img src="rgr.png" alt="Завдання варіанту 1">
</p>

### Лістинг реалізації

```lisp
(defun calcf ()
  (let ((f (make-array 21 :initial-element 0.0d0)))

    (setf (aref f 1) 1.0d0)
    (setf (aref f 11) 1.0d0)

    (loop for i from 2 to 10 do
      (setf (aref f i)
            (* (cos (aref f (1- i)))
               (sqrt (float i 1.0d0)))))

    (loop for i from 12 to 20 do
      (setf (aref f i)
            (* (sin (aref f (1- i)))
               (sqrt (float i 1.0d0)))))

    (format t "Results:~%")
    (loop for i from 1 to 20 do
      (format t "F[~2D] = ~,6F~%"
              i (aref f i)))

    f))
```

### Тестові набори та утиліти

```lisp
(defun equalnum(a b &optional (eps 1.0d-6))
  (< (abs (- a b)) eps))

(defparameter *expectedresult*
  #(0.0d0
    1.000000d0
    0.764103d0
    1.250547d0
    0.629607d0
    1.807322d0
   -0.573979d0
    2.221762d0
   -1.713898d0
   -0.427843d0
    2.877239d0
    1.000000d0
    2.914941d0
    0.810225d0
    2.710616d0
    1.617972d0
    3.995550d0
   -3.108352d0
   -0.141001d0
   -0.612577d0
   -2.571378d0))

(defun run-tests ()
  (let ((f (calcf)))

    (format t "~%Test 1: Array size~%")
    (assert (= (length f) 21))
    (format t "Test OK~%")

    (format t "~%Test 2: First values~%")
    (assert (= (aref f 1) 1.0d0))
    (assert (= (aref f 11) 1.0d0))
    (format t "Test OK~%")

    (format t "~%Test 3: Cosinus sequence~%")
    (loop for i from 2 to 10 do
      (assert
       (equalnum
        (aref f i)
        (* (cos (aref f (1- i)))
           (sqrt (float i 1.0d0))))))
    (format t "Test OK~%")

    (format t "~%Test 4: Sinus sequence~%")
    (loop for i from 12 to 20 do
      (assert
       (equalnum
        (aref f i)
        (* (sin (aref f (1- i)))
           (sqrt (float i 1.0d0))))))
    (format t "Test OK~%")

    (format t "~%Test 5: Expected result~%")
    (loop for i from 1 to 20 do
      (assert
       (equalnum
        (aref f i)
        (aref *expectedresult* i)))
      (format t "F[~2D]: OK~%" i))

    (format t "~%All tests passed!~%")))
```

### Тестування

```lisp
(run-tests)
```

### Результат виконання :

```text
Results:
F[ 1] = 1.000000
F[ 2] = 0.764103
F[ 3] = 1.250547
F[ 4] = 0.629607
F[ 5] = 1.807322
F[ 6] = -0.573979
F[ 7] = 2.221762
F[ 8] = -1.713898
F[ 9] = -0.427843
F[10] = 2.877239
F[11] = 1.000000
F[12] = 2.914941
F[13] = 0.810225
F[14] = 2.710616
F[15] = 1.617972
F[16] = 3.995550
F[17] = -3.108352
F[18] = -0.141001
F[19] = -0.612577
F[20] = -2.571378

Test 1: Array size
Test OK

Test 2: First values
Test OK

Test 3: Cosinus sequence
Test OK

Test 4: Sinus sequence
Test OK

Test 5: Expected result
F[ 1]: OK
F[ 2]: OK
F[ 3]: OK
F[ 4]: OK
F[ 5]: OK
F[ 6]: OK
F[ 7]: OK
F[ 8]: OK
F[ 9]: OK
F[10]: OK
F[11]: OK
F[12]: OK
F[13]: OK
F[14]: OK
F[15]: OK
F[16]: OK
F[17]: OK
F[18]: OK
F[19]: OK
F[20]: OK

All tests passed!
```

### Порівняння результатів з обчисленням іншими програмними засобами

Для того, щоб перевірити правильність обчислень я використала мову Python

### Реалізація мовою Python

```python
import math

f = [0.0] * 21

f[1] = 1.0
f[11] = 1.0

for i in range(2, 11):
    f[i] = math.cos(f[i - 1]) * math.sqrt(i)

for i in range(12, 21):
    f[i] = math.sin(f[i - 1]) * math.sqrt(i)

print("Results:")

for i in range(1, 21):
    print(f"F[{i:2d}] = {f[i]:.6f}")
```

### Результат виконання програми мовою Python

```text
Results:
F[ 1] = 1.000000
F[ 2] = 0.764103
F[ 3] = 1.250547
F[ 4] = 0.629607
F[ 5] = 1.807322
F[ 6] = -0.573979
F[ 7] = 2.221762
F[ 8] = -1.713898
F[ 9] = -0.427843
F[10] = 2.877239
F[11] = 1.000000
F[12] = 2.914941
F[13] = 0.810225
F[14] = 2.710616
F[15] = 1.617972
F[16] = 3.995550
F[17] = -3.108352
F[18] = -0.141001
F[19] = -0.612577
F[20] = -2.571378
```

### Таблиця для порівняння результатів

| i   | Common Lisp | Python    |
| --- | ----------- | --------- |
| 1   | 1.000000    | 1.000000  |
| 2   | 0.764103    | 0.764103  |
| 3   | 1.250547    | 1.250547  |
| 4   | 0.629607    | 0.629607  |
| 5   | 1.807322    | 1.807322  |
| 6   | -0.573979   | -0.573979 |
| 7   | 2.221762    | 2.221762  |
| 8   | -1.713898   | -1.713898 |
| 9   | -0.427843   | -0.427843 |
| 10  | 2.877239    | 2.877239  |
| 11  | 1.000000    | 1.000000  |
| 12  | 2.914941    | 2.914941  |
| 13  | 0.810225    | 0.810225  |
| 14  | 2.710616    | 2.710616  |
| 15  | 1.617972    | 1.617972  |
| 16  | 3.995550    | 3.995550  |
| 17  | -3.108352   | -3.108352 |
| 18  | -0.141001   | -0.141001 |
| 19  | -0.612577   | -0.612577 |
| 20  | -2.571378   | -2.571378 |
