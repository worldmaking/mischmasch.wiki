
can be either 'mul' or 'add'

in the case of the subtract op
```json
    "sub": {
        "classification": "mathemagical",
        "inputs": {
            "value1": {
                "info": "input value 1",
                "value": 0,
                "range": [
                    -1,
                    1
                ],
                "kind": "inlet"
            },
            "value2": {
                "info": "input value 2",
                "value": 0,
                "range": [
                    0,
                    1
                ],
                "kind": "knob",
                "trim": "add"
            }
        },
        "outputs": {
            "difference": "in1 - in2"
        },
        "sign": "subtract"
    }
```
