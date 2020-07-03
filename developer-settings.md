Running app.js, teaparty.js, and host.js on just one machine:

```shell
node teaparty.js -l

node host.js -l

node app.js -l
```

**Not yet ready:**
Running app.js, teaparty.js, and host.js on a local network:

```shell
node teaparty.js -lan=true

node host.js -lan=true

node app.js -lan=true  -ip=<nnn.nnn.nnn.nnn> 
```