#### Performance
Avoiding repeated allocations (like of a slice). For a function that receives some bytes and wants to write them to an `io.Writer`, it would be wasteful to allocate a slice of bytes all the time: 
```go
var pool = sync.Pool{
	New: func() any {
		return make([]byte, 1024)
	}
}

func write(w io.Writer) {
	buffer := pool.Get().([]byte)
	buffer = buffer[:0] // important - resets the buffer
	defer pool.Put(buffer)
	
	getResponse(buffer)
	_, _ = w.Write(buffer)
}
```
Enabling `pprof` HTTP endpoints
```go
import {
...
_ "net/http/pprof"_
}
```