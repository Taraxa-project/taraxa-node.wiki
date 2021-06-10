### What I have used:

* https://github.com/gperftools/gperftools
* https://github.com/google/pprof

### How to use:

* Install ^ those packages
* Run cmake with ` -DTARAXA_GPERF=1`
* Run node with `env HEAPPROFILE=/tmp/taraxa.hprof taraxad`
* To see output run: `pprof -http=":9090" build/bin/taraxad /tmp/taraxa.hprof.0001.heap`
