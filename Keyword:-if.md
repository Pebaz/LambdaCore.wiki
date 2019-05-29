### Description

Compares a given Boolean condition to True. Runs the code in the `True` branch if True and `False` branch otherwise.

### Usage

```clojure
(if True  :: Prints "It's True!"
    '[(print "It's True!")]
    '[(print "It's False!")])

(if False '[] '[
    (set 'val "NO")
    (print val)
])
```