### Description

Equivalent of a `for` loop in other languages. Loops a number of times and sets the control variable to the current value of the iteration.

### Usage

```clojure
:>
Prints:
0
1
2
<:
(loop 'i 3 '[
    (print i)
])
```