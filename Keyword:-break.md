### Description

Breaks out of loops.

### Usage

```clojure

(loop 'i 3 '[
    (break)
])

:: Loop foo
(loop 'x 4 '[
    (prin "X: ")(print x)

    :: Loop bar
    (loop 'y 4 '[
        (prin "Y: ")(print y)
        (if (= y 2) '[(break)])  :: break out of bar
    ])

    (if (= x 2) '[(break)])  :: break out of foo
])
```