### Description

Defines a function with a body of code that runs every time the function is called. LambdaCore functions only support positional arguments so each argument passed to the function is bound to the name at the same index.

### Usage

```clojure
(defn 'hello-world ['person] '[
    (prin "Hello ")
    (prin person)
    (print "!")
])

(hello-world "Bill")  :: "Hello Bill!"
```