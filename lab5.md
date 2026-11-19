<p align="center"><b>МОНУ НТУУ КПІ ім. Ігоря Сікорського ФПСПМ СПіСКС</b></p>
<p align="center">
<b>Звіт з лабораторної роботи 5</b><br/>
"Робота з базою даних"<br/>
дисципліни "Вступ до функціонального програмування"
</p>
<p align="right"><b>Студентка</b>: Швидько Крістіна Романівна КВ-31</p>
<p align="right"><b>Рік</b>: 2026</p>

### Загальне завдання

```lisp
;; В роботі необхідно реалізувати утиліти для роботи з базою даних, заданою
;; за варіантом (п. 5.1.1). База даних складається з кількох таблиць. Таблиці
;; представлені у вигляді CSV
;; файлів. При зчитуванні записів з таблиць, кожен запис має бути
;; представлений певним
;; типом в залежності від варіанту: структурою, асоціативним списком або
;; геш-таблицею.
;; 1. Визначити структури та/або утиліти для створення записів з таблиць (в
;; залежності від типу записів, заданого варіантом).
;; 2. Розробити утиліту(-и) для зчитування таблиць з файлів. Значення колонок
;; мають бути розібрані відповідно до типу даних у них. Наприклад, рядок — це
;; просто рядок; числові колонки необхідно розібрати як цілі числа або числа
;; з рухомою крапкою.
;; 3. Розробити функцію select , яка отримує на вхід шлях до файлу з
;; таблицею, а також якийсь об'єкт, який дасть змогу зчитати записи
;; конкретного типу або структури. Це може бути ключ, список з якоюсь
;; допоміжною інформацією, функція і т. і. За потреби параметрів може бути
;; кілька. select повертає лямбда-вираз, який, в разі виклику, виконує
;; "вибірку" записів з таблиці, шлях до якої було
;; передано у select . При цьому лямбда-вираз в якості ключових параметрів
;; може отримати на вхід значення полів записів таблиці, для того щоб
;; обмежити вибірку лише заданими значеннями (виконати фільтрування). Вибірка
;; повертається у вигляді списку записів.
;; 4. Написати утиліту(-и) для запису вибірки (списку записів) у файл.
;; 5. Написати функції для конвертування записів у інший тип (в залежності від
;; варіанту):
;; структури у геш-таблиці
;; геш-таблиці у асоціативні списки
;; асоціативні списки у геш-таблиці
;;6. Написати функцію(-ї) для "красивого" виводу записів таблиці
;; (pretty-print).
```

### Варіант 17

```lisp
;; 5.1.1 Варіанти завдань для частини першої
;; Номер варіанту обирається як номер у списку групи, який надсилає викладач
;; на початку семестру, за модулем 12: 1 -> 1, 2 -> 2, ..., 13 -> 1, 14 ->
;; 2, .... Список варіантів наведено у таблиці 5.1.
```

<p align="center">
<img src="lab5.png" alt="Структура списку">
</p>
<p align="center">
<img src="lab5.2.png" alt="Структура списку">
</p>

### Лістинг реалізації

```lisp

(in-package #:cl-user)

(defparameter *project-columns*
  '((:id :integer) (:name :string) (:domain :string)
    (:model-id :integer) (:year :integer)))

(defparameter *model-columns*
  '((:id :integer) (:name :string) (:provider :string)
    (:task :string) (:score :float)))

(defun table-columns (table)
  (ecase table
    (:projects *project-columns*)
    (:models *model-columns*)))

(defun parse-csv-float (value)
  (let ((token (string-trim '(#\Space #\Tab) value)))
    (unless (and (plusp (length token))
                 (every (lambda (ch)
                          (find ch "0123456789+-.eEdD"))
                        token))
      (error "Invalid decimal number ~S." value))
    (with-standard-io-syntax
      (let ((*read-eval* nil)
            (*read-default-float-format* 'double-float))
        (multiple-value-bind (number end)
            (read-from-string token nil nil)
          (unless (and (realp number)
                       (= end (length token)))
            (error "Invalid decimal number ~S." value))
          (float number 1d0))))))

(defun make-record (columns values)
  (unless (= (length columns) (length values))
    (error "Expected ~D CSV fields, got ~D."
           (length columns) (length values)))
  (let ((record (make-hash-table :test #'eq)))
    (loop for (key type) in columns
          for value in values
          do (setf (gethash key record)
                   (ecase type
                     (:string value)
                     (:integer (parse-integer value))
                     (:float (parse-csv-float value)))))
    record))

(defun read-csv-row (stream)
  (let ((field (make-array 0
                           :element-type 'character
                           :adjustable t
                           :fill-pointer 0))
        (fields nil)
        (state :start))
    (flet ((finish-field ()
             (push (coerce (copy-seq field)
                           'simple-string)
                   fields)
             (setf (fill-pointer field) 0
                   state :start)))
      (loop for ch = (read-char stream nil nil)
            do (cond
                 ((null ch)
                  (when (eq state :quoted)
                    (error "Unclosed quoted CSV field."))
                  (when (or fields
                            (not (eq state :start)))
                    (finish-field))
                  (return (nreverse fields)))
                 ((eq state :quoted)
                  (if (char= ch #\")
                      (if (eql (peek-char nil stream nil nil)
                               #\")
                          (vector-push-extend
                           (read-char stream) field)
                          (setf state :closed))
                      (vector-push-extend ch field)))
                 ((char= ch #\,)
                  (finish-field))
                 ((find ch '(#\Newline #\Return))
                  (when (and (char= ch #\Return)
                             (eql (peek-char nil stream nil nil)
                                  #\Newline))
                    (read-char stream))
                  (finish-field)
                  (return (nreverse fields)))
                 ((and (eq state :start)
                       (char= ch #\"))
                  (setf state :quoted))
                 ((or (eq state :closed)
                      (char= ch #\"))
                  (error "Unexpected character ~S in CSV field."
                         ch))
                 (t
                  (setf state :plain)
                  (vector-push-extend ch field)))))))

(defun csv-header (columns)
  (loop for (key type) in columns
        collect (string-downcase (symbol-name key))))

(defun read-table (path table)
  (let ((columns (table-columns table)))
    (with-open-file (stream path
                            :direction :input
                            :external-format :utf-8)
      (let ((header (read-csv-row stream))
            (expected (csv-header columns)))
        (unless (equal header expected)
          (error "~A: expected CSV header ~S, got ~S."
                 path expected header)))
      (loop for fields = (read-csv-row stream)
            for row-number from 2
            while fields
            collect
            (handler-case (make-record columns fields)
              (error (condition)
                (error "~A, CSV record ~D: ~A"
                       path row-number condition)))))))

(defun select (path table)
  (let ((file (merge-pathnames path))
        (columns (table-columns table)))
    (lambda (&rest filters &key &allow-other-keys)
      (loop for (key value) on filters by #'cddr
            unless (assoc key columns)
              do (error "Unknown filter ~S for table ~S."
                        key table))
      (remove-if-not
       (lambda (record)
         (loop for (key expected) on filters by #'cddr
               for actual = (gethash key record)
               always
               (if (and (numberp actual)
                        (numberp expected))
                   (= actual expected)
                   (equal actual expected))))
       (read-table file table)))))

(defun record-value (record key)
  (multiple-value-bind (value present-p)
      (gethash key record)
    (unless present-p
      (error "Record has no field ~S." key))
    value))

(defun write-csv-field (value stream)
  (let ((text
          (etypecase value
            (string value)
            (integer (format nil "~D" value))
            (float
             (with-standard-io-syntax
               (let ((*read-default-float-format*
                       'double-float))
                 (prin1-to-string
                  (float value 1d0))))))))
    (if (find-if
         (lambda (ch)
           (find ch '(#\, #\" #\Newline #\Return)))
         text)
        (progn
          (write-char #\" stream)
          (loop for ch across text
                do (when (char= ch #\")
                     (write-char #\" stream))
                   (write-char ch stream))
          (write-char #\" stream))
        (write-string text stream))))

(defun write-csv-row (values stream)
  (loop for (value . remaining) on values
        do (write-csv-field value stream)
           (when remaining
             (write-char #\, stream)))
  (terpri stream))

(defun write-selection (path table records)
  (let ((columns (table-columns table)))
    (with-open-file (stream path
                            :direction :output
                            :if-exists :supersede
                            :if-does-not-exist :create
                            :external-format :utf-8)
      (write-csv-row (csv-header columns) stream)
      (dolist (record records)
        (write-csv-row
         (loop for (key type) in columns
               collect (record-value record key))
         stream))))
  path)

(defun record-to-alist (record)
  (loop for key being the hash-keys of record
        using (hash-value value)
        collect (cons key value)))

(defun display-value (value)
  (let ((text (princ-to-string value)))
    (map 'string
         (lambda (ch)
           (if (find ch '(#\Newline #\Return #\Tab))
               #\Space
               ch))
         text)))

(defun pretty-print-records
    (records table &optional (stream *standard-output*))
  (let* ((columns (table-columns table))
         (header (csv-header columns))
         (rows
          (loop for record in records
                collect
                (loop for (key type) in columns
                      collect
                      (display-value
                       (record-value record key)))))
         (widths (mapcar #'length header)))
    (dolist (row rows)
      (setf widths
            (mapcar #'max widths
                    (mapcar #'length row))))
    (flet ((print-row (row)
             (loop for value in row
                   for width in widths
                   for first-p = t then nil
                   do (unless first-p
                        (write-string " | " stream))
                      (format stream "~VA" width value))
             (terpri stream)))
      (print-row header)
      (print-row
       (mapcar
        (lambda (width)
          (make-string width
                       :initial-element #\-))
        widths))
      (dolist (row rows)
        (print-row row)))
    (format stream "~&Records: ~D~%"
            (length records)))
  (values))

```

### Тестові набори та утиліти

```lisp

(defun create-test-data ()
  (with-open-file (out "projects.csv"
                       :direction :output
                       :if-exists :supersede
                       :if-does-not-exist :create)
    (format out "id,name,domain,model-id,year~%")
    (format out "1,ChatBot,Education,1,2024~%")
    (format out "2,ImageAI,Art,2,2023~%")
    (format out "3,SmartTutor,Education,1,2025~%"))

  (with-open-file (out "models.csv"
                       :direction :output
                       :if-exists :supersede
                       :if-does-not-exist :create)
    (format out "id,name,provider,task,score~%")
    (format out "1,GPT-4,OpenAI,Text,95.5~%")
    (format out "2,Stable Diffusion,Stability AI,Image,90.2~%")))
(defun check-record-count (records expected)
  (assert (= (length records) expected))
  (format t "Test passed: ~D records~%"
          expected))
(defun run-tests ()
  (create-test-data)

  (format t "~%Test 1: All projects~%")
  (let ((records
         (funcall (select "projects.csv" :projects))))
    (check-record-count records 3)
    (pretty-print-records records :projects))

  (format t "~%Test 2: Filter by domain~%")
  (let ((records
         (funcall (select "projects.csv" :projects)
                  :domain "Education")))
    (check-record-count records 2)
    (pretty-print-records records :projects))

  (format t "~%Test 3: Filter by year~%")
  (let ((records
         (funcall (select "projects.csv" :projects)
                  :year 2024)))
    (check-record-count records 1)
    (pretty-print-records records :projects))

  (format t "~%Test 4: All models~%")
  (let ((records
         (funcall (select "models.csv" :models))))
    (check-record-count records 2)
    (pretty-print-records records :models))

  (format t "~%Test 5: Convert to alist~%")
  (let* ((records
          (funcall (select "projects.csv" :projects)))
         (alist (record-to-alist (first records))))
    (assert (= (length alist) 5))
    (print alist))

  (format t "~%Test 6: Write selection~%")
  (let ((records
         (funcall (select "projects.csv" :projects)
                  :domain "Education")))
    (write-selection "selected.csv" :projects records)
    (check-record-count
     (funcall (select "selected.csv" :projects))
     2))

  (format t "~%All tests passed!~%"))

```

### Тестування

```lisp
(run-tests)
```

### Результат виконання:

```lisp
Test 1: All projects
Test passed: 3 records
id | name       | domain    | model-id | year
-- | ---------- | --------- | -------- | ----
1  | ChatBot    | Education | 1        | 2024
2  | ImageAI    | Art       | 2        | 2023
3  | SmartTutor | Education | 1        | 2025
Records: 3

Test 2: Filter by domain
Test passed: 2 records
id | name       | domain    | model-id | year
-- | ---------- | --------- | -------- | ----
1  | ChatBot    | Education | 1        | 2024
3  | SmartTutor | Education | 1        | 2025
Records: 2

Test 3: Filter by year
Test passed: 1 records
id | name    | domain    | model-id | year
-- | ------- | --------- | -------- | ----
1  | ChatBot | Education | 1        | 2024
Records: 1

Test 4: All models
Test passed: 2 records
id | name             | provider     | task  | score
-- | ---------------- | ------------ | ----- | ------
1  | GPT-4            | OpenAI       | Text  | 95.5d0
2  | Stable Diffusion | Stability AI | Image | 90.2d0
Records: 2

Test 5: Convert to alist

((:ID . 1) (:NAME . "ChatBot") (:DOMAIN . "Education") (:MODEL-ID . 1)
 (:YEAR . 2024))
Test 6: Write selection
Test passed: 2 records

All tests passed!
```
