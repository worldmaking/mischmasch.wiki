this document is maintained by automerge, and represents the state of the mischmasch graph in both XR and genish. Each parent key is the object's uuid, and it contains data pertaining to:

### meta
- uuid

### vr 
- position
- orientation

### genish
- op
- - op outlet(s) & cable connections
- - op inlet(s)

Example:

```javascript
doc = {
        xyz: {
                uuid: “xyz”,
                op: “phasor"
        }
}
```