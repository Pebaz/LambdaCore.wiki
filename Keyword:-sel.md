### Description

Used to check a given value to see if it matches one of several other values. If no value matches, a `default` clause can be added that will be run in that event.

### Usage

```clojure
(set 'num 2)

(sel (+ num 1)
    1 '[
        (print "It's One!")
    ]

    2 '[
        (print "It's Two!")
    ]

    3 '[
        (print "It's Three!")
    ]

    'default '[
        (print "Nothing matched :(")
    ])

:: Prints "It's Two!"
```