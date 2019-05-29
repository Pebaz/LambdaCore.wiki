### Description

Returns any value from a function. Cannot be used to break out of loops (use [`break`](https://github.com/Pebaz/LambdaCore/wiki/Keyword:-break) for that).

### Usage

```clojure
(defn 'foo ['a 'b 'sub] '[
    (if sub '[
        (ret (- a b))
    ]'[
        (ret (+ a b))
    ])
])

(foo 4 1 True)  :: Returns 3
```