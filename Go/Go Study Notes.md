# Go study notes — from *100 Go Mistakes and How to Avoid Them* and *Cloud Native Go*

*Teiva Harsanyi* and *Matthew A. Titmus* · built from my BOOX highlights · reorganised by topic

**How to read this:** every passage marked with a page number is one of my highlights, quoted from the book: <sub>p. N</sub> marks *100 Go Mistakes* and <sub>CNG p. N</sub> marks *Cloud Native Go* (page numbers are BOOX reader pages). Everything else is added context written in my own words to explain why the highlight matters. Mistake numbers in headings, such as (mistake 54), point back to the *100 Go Mistakes* section. Passages marked <sub>my notes</sub> come from my own earlier Go notes in this vault.

## Contents

1. [[#1. Basic types, variables and constants|Basic types, variables and constants]]
2. [[#2. Strings, bytes and runes|Strings, bytes and runes]]
3. [[#3. Arrays and slices|Arrays and slices]]
4. [[#4. Maps, control flow and empty structs|Maps, control flow and empty structs]]
5. [[#5. Comparing values (mistake 29)|Comparing values (#29)]]
6. [[#6. Functions and methods|Functions and methods]]
7. [[#7. Structs, interfaces and embedding|Structs, interfaces and embedding]]
8. [[#8. API design patterns — init functions and functional options|API design patterns: init functions and functional options]]
9. [[#9. Generics|Generics]]
10. [[#10. Error handling|Error handling]]
11. [[#11. Concurrency — goroutines, races and the memory model|Concurrency: goroutines, races and the memory model]]
12. [[#12. Channels|Channels]]
13. [[#13. Synchronisation — sync.Cond and errgroup|Synchronisation: sync.Cond and errgroup]]
14. [[#14. Context|Context]]
15. [[#15. Standard library — time|Standard library: time]]
16. [[#16. Standard library — encoding/json, YAML and struct tags|Standard library: encoding/json, YAML and struct tags]]
17. [[#17. Standard library — database/sql|Standard library: database/sql]]
18. [[#18. Standard library — building HTTP servers|Standard library: building HTTP servers]]
19. [[#19. Standard library — net/http and closing resources|Standard library: net/http and closing resources]]
20. [[#20. Files and I/O|Files and I/O]]
21. [[#21. gRPC and Protocol Buffers|gRPC and Protocol Buffers]]
22. [[#22. Plug-ins|Plug-ins]]
23. [[#23. Architecture and resilience patterns|Architecture and resilience patterns]]
24. [[#24. Configuration|Configuration]]
25. [[#25. Observability — tracing, metrics and logging|Observability: tracing, metrics and logging]]
26. [[#26. Security|Security]]
27. [[#27. Tooling, documentation and build tags|Tooling, documentation and build tags]]
28. [[#28. Testing|Testing]]
29. [[#29. Benchmarks (mistake 89)|Benchmarks (#89)]]
30. [[#30. Performance and runtime internals|Performance and runtime internals]]
31. [[#31. Appendix — asides and exercises from *Cloud Native Go*|Appendix: asides and exercises from Cloud Native Go]]

---

## 1. Basic types, variables and constants

### Numeric types at a glance

Go has sized integers (`int8` … `int64`, `uint8` … `uint64`), `float32`/`float64`, and complex numbers. `int` and `uint` are sized to the platform (64-bit on 64-bit machines), which is fine when the exact width doesn't matter.

> Sadly, there's no machine-dependent floating-point number type.  <sub>CNG p. 84</sub>

In practice, default to `float64`.

> byte, which is an alias for uint8, and rune, which is an alias for int32.  <sub>CNG p. 84</sub>

An *alias* (`type byte = uint8`) is the same type under another name, so no conversion is needed. A *defined* type (`type MyInt int`) is a distinct type.

Complex numbers are built in (`complex64`, `complex128`). An imaginary literal takes an `i` suffix:

- `3.1415i`  <sub>CNG p. 84</sub>

`var x complex64 = 3.1415i` prints `(0+3.1415i)`. Use `real()` and `imag()` to take the parts apart.

### Integer overflow (mistake 18)

Go's fixed-size integers wrap around silently: there is no panic and no compiler warning at run time. Starting from the maximum value of an `int32` and incrementing it gives the minimum value.

- `math.MaxInt32`  <sub>p. 175</sub>

```go
var counter int32 = math.MaxInt32
counter++
fmt.Println(counter) // -2147483648
```

If overflow is possible (counters, sizes, multiplying user input), check against the `math.MaxXxx` / `math.MinXxx` constants before the operation.

### Floating point (mistake 19)

Floats follow IEEE-754, so dividing by zero doesn't panic. Instead it produces special values: `+Inf`, `-Inf` and `NaN`. `NaN` is the only value for which `f != f` is true, which is why you need helpers rather than `==`:

- `math.IsInf`  <sub>p. 186</sub>
- `math.IsNaN`  <sub>p. 186</sub>

Also keep in mind that decimal-to-float conversion loses precision, and the error grows across a sequence of operations. Compare floats with a tolerance (delta) rather than with `==`.

### Short variable declarations

`:=` declares and initialises in one step, and needs at least one *new* name on the left:

> if a short variable declaration has a mix of new and existing variables on its left-hand side, the short variable declaration acts like an assignment to the existing variables.  <sub>CNG p. 89</sub>

That is why `a, err := f()` followed by `b, err := g()` compiles: `err` is reused. The trap is an inner scope (an `if` block or a loop), where `:=` creates a *new* `err` that shadows the outer one. See [[#Linters — catching shadowed variables (mistake 16)|catching shadowed variables]].

The same rule from my own notes, with an example: `:=` can overwrite a variable in the same block, but only when the line also declares at least one *new* variable:

```go
var varA = "Hello, "
varA, varB := "World", "foobar"
```
<sub>my notes</sub>

### The blank identifier

`_` throws away a value you must receive but don't need, such as an unused return value or a `range` index. It also has an import form:

> import a package solely for its side effects:
> `import _ "github.com/lib/pq"`  <sub>CNG p. 93</sub>

The package's `init` function runs and registers the PostgreSQL driver with `database/sql`, even though your code never calls the package by name. See [[#Opening a database and checking the connection|database/sql]].

### Import forms

From my notes. A blank import also silences the "imported and not used" error, for example while debugging unfinished code:

```go
import (
	"fmt"
	"math"
	_ "os"
	"strings"
)
```
<sub>my notes</sub>

A **dot import** brings the package's exported names into the current file's namespace, so `Println` works without the `fmt.` prefix:

```go
import (
	. "fmt"
	. "math"
)
```
<sub>my notes</sub>

Dot imports make it unclear where a name comes from, and two dot-imported packages can collide. Linters flag them, and they're best kept to tests or DSL-like packages. You can also *rename* an import (`import str "strings"`), which is the usual fix for name clashes.

### fmt formatting verbs

The most common verbs for `fmt.Printf` / `Sprintf` / `Errorf`:

> %v   The value in a default format
> %T   A representation of the type of the value
> %%   A literal percent sign; consumes no value
> %t   Boolean: the word true or false
> %b   Integer: base 2  <sub>CNG p. 91</sub>

> %d   Integer: base 10
> %f   Floating point: decimal point but no exponent,  e.g., 123.456
> %s   String: the uninterpreted bytes of the string or  slice
> %q   String: a double-quoted string (safely escaped  with Go syntax)  <sub>CNG p. 92</sub> <sub>CNG p. 92</sub>

(I highlighted the `%d` line twice.) Also handy: `%+v` prints struct field names, `%#v` prints Go syntax, and `%x` prints hex. `%w` works only in `fmt.Errorf`, where it wraps an error (see [[#Wrapping vs converting errors (mistake 49)|error wrapping]]).

### Constants and iota

Inside a `const ( … )` block, `iota` is the index of the current line, starting at 0. If a line has no expression, it repeats the previous line's expression with the new `iota` value. Two details:

- `iota == 2; c == 3 (iota increments anyway!)`  <sub>CNG p. 298</sub>

`iota` counts lines, not uses, so a line that ignores it still moves it forward.

- `v float64 = iota * 42   // iota == 1; v == 42.0`  <sub>CNG p. 298</sub>

Constants are *untyped* unless you give them a type. Untyped constants have arbitrary precision and take on a type only where they are used. Here `v` is explicitly a `float64` constant.

The classic idiom, combining a defined type, a skipped zero value and implicit repetition:

```go
type ByteSize uint64

const (
    _           = iota                  // iota == 0; ignore the zero value
    KB ByteSize = 1 << (10 * iota)      // iota == 1; KB  == 2^10
    MB                                  // iota == 2; MB  == 2^20
    GB                                  // iota == 3; GB  == 2^30
    TB                                  // iota == 4; TB  == 2^40
    PB                                  // iota == 5; PB  == 2^50
```
<sub>CNG p. 299</sub>

The simplest and most common use, an enumeration (from my notes):

```go
const (
    StatusNew = iota       // 0
    StatusRunning          // 1
    StatusStopped          // 2
)
```
<sub>my notes</sub>

Give the constants a defined type (`type Status int`) so they can't be mixed up with plain ints, and consider making the zero value mean "unknown", so a forgotten field isn't silently `StatusNew`. `go generate` with `stringer` can add a `String()` method.

---

## 2. Strings, bytes and runes

### String literals — interpreted vs raw

A double-quoted literal processes escapes such as `\n` and `\"`. A back-quoted *raw* literal takes everything literally, including newlines and quotes, and processes no escapes. It is ideal for JSON, SQL, regular expressions and multi-line text:

```go
`"Hello
world!"`
```
<sub>CNG p. 85</sub>

That literal is equal to the interpreted string `"\"Hello\nworld!\""`.

### What a rune is (mistake 36)

A rune is a Unicode code point. UTF-8 encodes a code point in 1–4 bytes, so a rune needs up to 32 bits:

- `type rune = int32`  <sub>p. 320</sub>

A Go **string is just an immutable sequence of bytes**. String literals are UTF-8 because Go source files are UTF-8, but a string read from a file or a socket can hold any bytes at all.

### Iterating over strings (mistake 37)

`len(s)` counts bytes, not characters. To count characters, use the `unicode/utf8` package:

- `utf8.RuneCountInString(s)) //`  <sub>p. 326</sub>

A `for i := range s` loop yields byte offsets. Indexing `s[i]` then returns a single byte, which is wrong for multi-byte characters such as `ê`:

> we iterate over each starting index of a rune,  <sub>p. 326</sub>

The fix is to use the second value of `range`, which is the decoded rune:

```go
for i, r := range s {
    fmt.Printf("position %d: %c\n", i, r)
```
<sub>p. 327</sub>

For `"hêllo"` the positions are 0, 1, 3, 4, 5, because `ê` takes two bytes. If you need rune *indices* (0, 1, 2, 3, 4), convert the string first:

- `runes := []rune(s)`  <sub>p. 328</sub>

The conversion allocates and costs O(n), so prefer the `range` form when you only need to iterate.

### Trim functions (mistake 38)

The `strings` trim functions come in two families that are easy to confuse:

> TrimRight removes all the trailing runes contained in a given set.  <sub>p. 332</sub>

So `strings.TrimRight("123oxo", "xo")` returns `"123"`: the second argument is a **set of runes**, and trimming continues while the last rune is in that set.

> On the other hand, TrimSuffix returns a string without a provided trailing suffix:  <sub>p. 333</sub>

`strings.TrimSuffix("123oxo", "xo")` returns `"123o"`, and it removes the suffix only once. `TrimLeft` and `TrimPrefix` mirror these at the start of the string.

> Trim applies both TrimLeft and TrimRight on a string.  <sub>p. 333</sub>

### Efficient concatenation (mistake 39)

Concatenating with `+=` in a loop creates a new string on every step, because strings are immutable. `strings.Builder` appends to an internal byte buffer instead:

```go
sb := strings.Builder{}
for _, value := range values {
    _, _ = sb.WriteString(value)
}
return sb.String()
```
<sub>p. 335</sub>

If you know the final size up front, preallocate so the buffer never has to grow:

- `sb.Grow(total)`  <sub>p. 337</sub>

### Work with byte slices when the data is bytes (mistake 40)

Most I/O produces `[]byte`. Converting to `string` and back costs an allocation each way. The `bytes` package mirrors nearly every function in `strings` (`Split`, `Contains`, `Index`, `TrimSpace`, …), so you can often stay in bytes the whole time:

```go
func sanitize(b []byte) []byte {
    return bytes.TrimSpace(b)
}
```
<sub>p. 343</sub>

### Substrings and memory leaks (mistake 41)

A substring `s[a:b]` shares the original string's backing memory. If you keep a 36-byte UUID sliced out of a 1 MB log line, the whole megabyte stays alive. Since Go 1.18 you can make an independent copy:

- `uuid := strings.Clone(log[:36])`  <sub>p. 348</sub>

Also remember that substring bounds are byte offsets, not rune indices.

---

## 3. Arrays and slices

### Arrays

An array's length is part of its type (`[3]int` and `[4]int` are different types). Arrays are values: assigning one or passing it to a function copies every element.

- `b := [3]int{2, 4, 6}`  <sub>CNG p. 97</sub>
- `b := [...]int{2, 4, 6}`  <sub>CNG p. 97</sub> — `...` lets the compiler count the elements
- `fmt.Println(b[len(b)-1])`  <sub>CNG p. 97</sub> — the last element; Go has no negative indices

In everyday code you'll almost always use slices, which are views onto an array.

### Slice basics

Slices, maps and channels have to be created before use. That's why they need `make` (or a literal):

> Built-in reference types like maps and channels, which are represented internally as pointers to mutable structures, are initialized by the make function.  <sub>CNG p. 65</sub>

- `n := make([]int, 3)`  <sub>CNG p. 100</sub> — length 3, all zero; an optional third argument sets the capacity
- `m := []int{1}`  <sub>CNG p. 100</sub> — a slice literal

`append` is variadic. It may need to allocate a bigger backing array, so always assign its result:

- `m = append(m, 3, 4)`  <sub>CNG p. 101</sub>
- `m = append(m, m...)   // Append m to itself`  <sub>CNG p. 101</sub> — `...` spreads a slice into the variadic arguments

To copy elements between slices, use the built-in `copy`. It copies as many elements as fit and returns how many it copied:

```go
slA := []int{1, 2, 3, 4}
slB := []int{5, 6}
n := copy(slB, slA)
fmt.Println(n, slB) // 2 [1 2]
```
<sub>my notes</sub>

A correction to my earlier note, which said the limit is the destination's *capacity*. It's actually the shorter **length**: `copy` copies `min(len(dst), len(src))` elements, and the destination never grows. So `copy(make([]int, 0, 10), src)` copies nothing. To get a full independent copy, use `dst := make([]T, len(src)); copy(dst, src)`, or `slices.Clone(src)` (Go 1.21+). This copy is also the fix for the [[#Slices and memory leaks (mistake 26)|slice memory leaks]] below.

Slicing is half-open (`s[low:high]` includes `low` and excludes `high`). The result **shares** the backing array with the original:

- `s2 := s0[3:]`  <sub>CNG p. 102</sub>

Writing to `s2[0]` also changes `s0[3]`. That sharing is behind the [[#Slices and memory leaks (mistake 26)|memory leaks]] below and the [[#Substrings and memory leaks (mistake 41)|substring leak]].

### nil vs empty slices (mistake 22)

A nil slice (`var s []string`) has no backing array and needs no allocation. An empty slice (`[]string{}` or `make([]string, 0)`) has length 0 but is not nil. Most code doesn't need to care about the difference:

> Regardless of whether a slice is nil, calling the append built-in function works.  <sub>p. 211</sub>

For that reason, functions should usually return `nil` rather than an "empty but non-nil" slice. Writing `[]int(nil)` is a one-line way to start from a nil slice:

- `s := append([]int(nil), 42)`  <sub>p. 213</sub>

Where the difference *does* matter: `reflect.DeepEqual` and `encoding/json` treat them differently (a nil slice marshals to `null`, an empty one to `[]`).

### Slices and memory leaks (mistake 26)

**Leaking capacity.** Re-slicing keeps the whole backing array alive. Even the full slice expression `msg[:5:5]` doesn't let the GC free the rest of the array. The book shows this by measuring heap allocation:

```go
var m runtime.MemStats
runtime.ReadMemStats(&m)
fmt.Printf("%d KB\n", m.Alloc/1024)
```
<sub>p. 237</sub>

> runtime.GC() to force running a garbage collection,  <sub>p. 237</sub>

Even after a forced GC, the memory isn't reclaimed. The fix is to **copy** the bytes you need into a new slice.

**Slices of pointers.** In the second experiment, a 1,000-element slice of structs is re-sliced to its first two elements. Each struct holds a 1 MB `[]byte`. `runtime.KeepAlive` prevents the compiler from considering the result dead before the measurement:

- `runtime.KeepAlive(two)`  <sub>p. 239</sub>

> if the element is a pointer or a struct with pointer fields, the elements won't be reclaimed by the GC.  <sub>p. 241</sub>

The 998 hidden elements, and the megabyte each one references, stay in memory for as long as the short slice lives. Fixes: copy the elements you need into a new slice, or set the unused elements to `nil` before re-slicing.

---

## 4. Maps, control flow and empty structs

### Map basics

- `freezing := make(map[string]float32)`  <sub>CNG p. 106</sub>

```go
fmt.Println(len(freezing))             // "3"
delete(freezing, "kelvin")
```
<sub>CNG p. 106</sub>

A map literal; the trailing comma after the last entry is mandatory when the closing brace is on its own line:

```go
freezing := map[string]float32{
    "celsius":    0.0,
    "fahrenheit": 32.0,
    "kelvin":     273.2,          // The trailing comma is  required!
}
```
<sub>CNG p. 107</sub>

Reading a missing key returns the zero value, so `0` could mean either "absent" or "stored as zero". Use the *comma ok* form to tell them apart:

- `newton, ok := freezing["newton"]`  <sub>CNG p. 108</sub> — `ok` is `false` when the key is absent

The same `v, ok` pattern appears in type assertions and channel receives. Remember too that a nil map can be read but panics on write, and maps are not safe for concurrent writes (see [[#Sharding a map to reduce lock contention|sharding]]).

> Adding element to uninitialized map initializes it. Getting non-existing element from a map return a zero-value.  <sub>my notes</sub>

The second sentence is right. The first one isn't: assigning to a nil map (`var m map[string]int; m["a"] = 1`) **panics** with "assignment to entry in nil map". A map must be created with `make` or a literal before you write to it. (Maybe I was thinking of slices, where `append` to a nil slice does work; see [[#nil vs empty slices (mistake 22)|nil vs empty slices]].)

### for — Go's only loop

`for` covers every kind of loop. Leave out the init and post statements and it becomes a "while":

```go
for i < 10 {         // Equivalent to: for ; i < 10;
    sum += i
```
<sub>CNG p. 115</sub>

Leave out everything and it loops forever (exit with `break` or `return`):

```go
for {
    fmt.Println("...and ever")
}
```
<sub>CNG p. 115</sub>

`range` iterates over slices, arrays, strings, maps and channels:

```go
for i, v := range s {        // range gets each index/value
    fmt.Println(i, "->", v)  // Output index and its value
}
```
<sub>CNG p. 116</sub>

Use `for _, v := range s` when you don't need the index. Since Go 1.22 you can also write `for i := range 10`.

### if with an initialisation statement

> useful idiom. For example:

```go
if _, err := os.Open("foo.ext"); err != nil {
    fmt.Println(err)
} else {
    fmt.Println("All is fine.")
}
```
<sub>CNG p. 119</sub>

A variable declared in the init statement exists only inside the `if`/`else` blocks. That keeps `err` out of the surrounding scope.

### switch

Go's `switch` cases **don't fall through** by default, so no `break` is needed. You opt in with `fallthrough`, which runs the next case's body without testing its condition:

```go
switch i % 3 {
case 0:
    fmt.Println("Zero")
    fallthrough
```
<sub>CNG p. 120</sub>

With `i == 0` this prints "Zero" and then "One".

A switch with no expression tests each case as a boolean condition, a neat replacement for if/else-if chains:

```go
hour := time.Now().Hour()
switch {
case hour >= 5 && hour < 9:
    fmt.Println("I'm writing")
case hour >= 9 && hour < 18:
    fmt.Println("I'm working")
default:
    fmt.Println("I'm sleeping")
}
```
<sub>CNG p. 122</sub> <sub>CNG p. 122</sub>

(I highlighted this block twice, with and without the `hour :=` line.)

> switch true. A  <sub>CNG p. 122</sub>

An expressionless switch is exactly `switch true`: the first case that evaluates to `true` wins. Like `if`, a switch can start with an init statement (note the semicolon followed by an empty expression):

```go
switch hour := time.Now().Hour(); {  // Empty expression  means "true"
case hour >= 5 && hour < 9:
    fmt.Println("I'm writing")
```
<sub>CNG p. 122</sub>

### range loops reuse one variable (mistake 32)

> we must recall that all the values are assigned to a unique variable with a single unique address.  <sub>p. 297</sub>

If you store `&customer` from inside a `range` loop, every stored pointer refers to the same variable, which ends up holding the last element. Fixes: declare a new local variable inside the loop, or take the address of the element by index (`&customers[i]`).

> Since Go 1.22 each iteration gets its own loop variable, so this exact bug no longer happens. The book predates that change, and older modules still behave the old way.

### Adding to a map while ranging over it (mistake 33)

The Go spec doesn't say whether an entry added during iteration will be visited later in the same loop, so the output can differ from run to run. To get predictable results, read from the original map and write to a copy:

- `m2 := copyMap(m)`  <sub>p. 305</sub>

(Map iteration order is also deliberately randomised, so never rely on it.)

### The empty struct — zero bytes (mistake 65)

An empty struct `struct{}` takes no memory at all:

- `unsafe.Sizeof(s))`  <sub>p. 544</sub>

That makes it the idiomatic type for "no data". Use `map[K]struct{}` for a set and `chan struct{}` for a pure notification channel. An empty interface, by contrast, takes 16 bytes on 64-bit platforms.

---

## 5. Comparing values (mistake 29)

The `==` operator works only on *comparable* types. For the less obvious kinds:

> Channels—Compare whether two channels were created by the same call to make or if both are nil.  <sub>p. 261</sub>

> Structs and arrays—Compare whether they are composed of similar types.  <sub>p. 262</sub>

A struct or array is comparable only if all its fields or elements are. A struct that contains a slice or a map won't compile with `==`. For those types, there is reflection:

- `reflect.DeepEqual(cust1, cust2))`  <sub>p. 264</sub>

Two caveats with `reflect.DeepEqual`:
- it distinguishes nil collections from empty ones;
- it is slow, so avoid it in hot paths, where a hand-written comparison is better.

Tests are the typical place to use it.

---

## 6. Functions and methods

### Declaring functions

Consecutive parameters of the same type can share one type name:

- `func foo(i, j int, a, b string)`  <sub>CNG p. 127</sub>

### Variadic functions

A final parameter `...T` accepts zero or more arguments and arrives inside the function as a `[]T`:

```go
func product(factors ...int) int {
    p := 1
    for _, n := range factors {
        p *= n
    }
    return p
}
```
<sub>CNG p. 135</sub>

`product()` returns 1. To pass an existing slice, spread it:

- `fmt.Println(product(m...))`  <sub>CNG p. 136</sub>

The slice is passed as-is, not copied, so the function can modify the caller's elements. Variadic parameters are what make the [[#Functional options (mistake 11)|functional options]] pattern work.

### Function values and closures

Functions are first-class values. Their type is their signature:

- `var f func(int, int) int`  <sub>CNG p. 137</sub>

Any function with that signature can be assigned to `f`. Anonymous functions *close over* the variables around them and keep them alive. The resilience patterns later in these notes rely on this: [[#23. Architecture and resilience patterns|Breaker, Debounce and Throttle]] all return a closure that holds its own state (counters, mutexes, timers).

### Value vs pointer receivers (mistake 42)

> With a value receiver, Go makes a copy of the value and passes it to the method. Any changes to the object remain local to the method. The original object remains unchanged.  <sub>p. 352</sub>

A **pointer** receiver is required when the method mutates the receiver, or when the type contains fields that must not be copied (for example a `sync.Mutex`). It is usually better for large structs too. On the other hand, there are cases where the receiver:

> receiver must be a value  <sub>p. 356</sub>

for instance, when you need to enforce immutability, or:

> If the receiver is a map, function, or channel. Otherwise, a compilation error occurs.  <sub>p. 356</sub>

Those types are already reference-like, so a pointer to them adds nothing.

### Named result parameters (mistake 43)

Naming the results declares them as variables initialised to their zero values, and a bare `return` returns their current values:

```go
func f(a int) (b int) {
    b = a
    return
}
```
<sub>p. 360</sub>

Named results can make a signature clearer, for example `(lat, lng float32, err error)`. They are also *required* when a deferred closure must change what the function returns (see [[#Errors in deferred calls (mistake 54)|defer and errors]]). Avoid bare returns in long functions, because they hurt readability.

### Returning a nil pointer as an interface (mistake 45)

An interface value is a pair: (dynamic type, value). If you return a typed nil pointer, such as a `*MultiError` that is nil, as an `error`, the type slot is filled. The interface is therefore **not** nil, and `err != nil` is true even though nothing went wrong.

The fix is to return a literal `nil` when there is no error:

```go
if m != nil {
    return m
}
return nil
```
<sub>p. 375</sub>

> an interface converted from a nil pointer isn't a nil interface.  <sub>p. 376</sub>

This affects any interface implemented with pointer receivers, not only `error`.

---

## 7. Structs, interfaces and embedding

### Structs

```go
type Vertex struct {
```
<sub>CNG p. 141</sub>

Structs are never nil. A zero-valued struct has every field set to its zero value. Literals can set fields in order or by name:

```go
v = Vertex{1.0, 2.0}    // Defining fields, in order
fmt.Println(v)          // "{1 2}"
v = Vertex{Y:2.5}       // Defining specific fields,  by label
fmt.Println(v)
```
<sub>CNG p. 141</sub>

Prefer named fields: positional literals break as soon as someone adds a field.

### Implementing interfaces implicitly

A type satisfies an interface just by having the right methods. There is no `implements` keyword. In the book's example, `Circle` and `Rectangle` both get an `Area() float64` method, so both count as a `Shape`:

- `math.Pi`  <sub>CNG p. 145</sub> *(used in `Circle.Area`: `math.Pi * c.Radius * c.Radius`)*

Because satisfaction is implicit, the consumer can define the interface, which keeps interfaces small (see [[#Small interfaces and testing (mistake 5)|interface pollution]]).

### Type assertions and any

A type assertion gets the concrete value back out of an interface:

- `c := s.(Circle)`  <sub>CNG p. 147</sub>

This form **panics** if `s` doesn't hold a `Circle`. The safe form is `c, ok := s.(Circle)`. To branch on several types, use a type switch (`switch v := s.(type)`), shown under [[#Before generics (mistake 9)|generics]].

> any, an alias for the empty interface: interface{}.  <sub>CNG p. 147</sub>

`any` places no constraint, so it tells the compiler nothing. Use it sparingly.

### Composition with embedding

Go has no inheritance. It composes types by **embedding**. Interfaces can embed interfaces:

```go
type ReadWriter interface {
    Reader
    Writer
}
```
<sub>CNG p. 149</sub>

and structs can embed types, here pointers:

```go
type ReadWriter struct {
    *Reader
    *Writer
}
```
<sub>CNG p. 150</sub>

The embedded types' methods are **promoted**, so they can be called directly on the outer struct:

```go
var rw *bufio.ReadWriter = GetReadWriter()
var bytes []byte = make([]byte, 1024)
n, err := rw.Read(bytes) {
    // Do something
}
```
<sub>CNG p. 152</sub>

(The `{` after the call is a typo in the book's snippet.) An embedded field is still a normal field, named after its type, so you can reach it directly:

```go
func UseReader(r *bufio.Reader) {
    fmt.Printf("We got a %T\n", r)      // "We got a  *bufio.Reader"
}
func main() { … }
```
<sub>CNG p. 152</sub>

- `UseReader(rw.Reader)`  <sub>CNG p. 153</sub>

In a literal, initialise embedded fields by their type name:

- `rw := &bufio.ReadWriter{Reader: &bufio.Reader{}, Writer: &bufio.Writer{}}`  <sub>CNG p. 153</sub>

Embedding is not subtyping. A `*bufio.ReadWriter` can't be passed where a `*bufio.Reader` is expected, which is why `UseReader(rw.Reader)` is needed. Embedding also promotes methods you might not want, which is the [[#Custom marshalling and embedding (mistake 77)|JSON marshalling trap]].

### Small interfaces and testing (mistake 5)

The book's advice is to discover interfaces when you need them, not create them up front. A function written against `io.Reader` / `io.Writer` instead of `*os.File` is easier to reuse, and much easier to test, because the standard library already provides in-memory implementations:

- `strings.NewReader(input)`  <sub>p. 78</sub>
- `bytes.NewBuffer(make([]byte, 0))`  <sub>p. 78</sub>
- `dest.String()`  <sub>p. 78</sub>

In the book's example, `strings.NewReader` supplies the `io.Reader` source and `bytes.Buffer` is the `io.Writer` destination. The test then checks `dest.String()`. No files are needed.

### Loose coupling

*Cloud Native Go* makes the same point at the architecture level:

> In Go, this might be a function that requires an os.File when an io.Reader would do.  <sub>CNG p. 488</sub>

Depending on a concrete type couples the function to one implementation. Depending on the smallest interface you need leaves callers free to pass a file, a network connection, a buffer or a test fake.

---

## 8. API design patterns — init functions and functional options

### When an init function is fine (mistake 3)

`init` functions run automatically when the package loads. They have no way to return an error, they make testing harder, and they encourage global state. They are acceptable for static setup that cannot fail. The book's example is the Go blog registering its HTTP routes:

- `http.Redirect(w, r, "/", http.StatusFound)`  <sub>p. 68</sub>
- `http.Dir("static"))`  <sub>p. 68</sub>
- `http.Handle("/favicon.ico", static)`  <sub>p. 69</sub>

The pieces: a redirect handler, `http.FileServer(http.Dir("static"))` to serve static files, and `http.Handle` to register it for several paths. None of these calls can fail, no global variables are created, and tests are unaffected.

### Functional options (mistake 11)

This pattern lets a constructor accept optional configuration without long parameter lists or exported config structs. Each option is a closure that changes an unexported `options` struct and can reject invalid values:

```go
type Option func(options *options) error

func WithPort(port int) Option {
    return func(options *options) error {
        if port < 0 {
            return errors.New("port should be positive")
        }
        options.port = &port
        return nil
    }
}
```
<sub>p. 142</sub>

The constructor takes the options as a variadic parameter and applies them in order:

- `opts ...Option) (`  <sub>p. 143</sub>

```go
for _, opt := range opts {
    err := opt(&options)
```
<sub>p. 143</sub>

- `err := opt(&options)`  <sub>p. 143</sub>

A caller then writes `NewServer("localhost", WithPort(8080), WithTimeout(time.Second))`, or just `NewServer("localhost")` for the defaults. The port is stored as a pointer so the constructor can tell "not set" (nil, use the default) apart from "explicitly 0" (pick a random port).

---

## 9. Generics

### Before generics (mistake 9)

Writing "get the keys of any map" used to mean duplicated code, code generation, or `any` with a type switch:

- `switch t := m.(type)`  <sub>p. 108</sub>
- `case map[string]int:`  <sub>p. 108</sub>

Every supported map type needs its own `case` that repeats the same logic. Unsupported types fail only at run time, and you lose static typing because the function returns `[]any`.

### Type parameters and constraints

The generic version states the constraints in the signature:

- `[K comparable, V any](`  <sub>p. 110</sub>

i.e. `func getKeys[K comparable, V any](m map[K]V) []K`. Map keys must be `comparable`, while values can be anything. A constraint is an interface, and it can list allowed types:

```go
type customConstraint interface {
    ~int | ~string
}
```
<sub>p. 112</sub>

The tilde makes the constraint cover more types:

> whereas ~int restricts all the types whose underlying type is an int.  <sub>p. 113</sub>

With `~int`, a custom type such as `type customInt int` satisfies the constraint. With plain `int`, it doesn't. A constraint can also require methods, for example "any int-based type that has `String() string`".

### More generic functions and types (Cloud Native Go)

A generic function that counts occurrences works for any comparable element type:

- `func Count[T comparable](ss []T) map[T]int`  <sub>CNG p. 156</sub>

You can pass the type argument explicitly:

- `m := Count[string](ss)`  <sub>CNG p. 157</sub>

Types can be generic too. Their methods use the type parameter through the receiver:

```go
type Tree[T any] struct {
    left, right *Tree[T]
    value       T
}

func (t *Tree[T]) Lookup(x T) *Tree[T] { ... }
```
<sub>CNG p. 158</sub> <sub>CNG p. 158</sub>

- `var stringTree Tree[string]`  <sub>CNG p. 158</sub> — instantiating the generic type

A constraint can be a named interface listing types:

```go
type Number interface {
    int64 | float64
}
```
<sub>CNG p. 159</sub>

or written inline in the type parameter list:

```go
func Square[T int64 | float64](v T) T {
    return v * v
}
```
<sub>CNG p. 160</sub>

The arithmetic (`v * v`) compiles only because every type in the constraint supports `*`. With `any` it wouldn't compile. In most calls the compiler **infers** the type argument from the arguments:

- `s := Square(n)   //`  <sub>CNG p. 161</sub> *(with `var n int64 = 9`, `T` is inferred as `int64` and `s` is 81)*

Inference works from function arguments, not from return values or unrelated context. The standard `cmp.Ordered` and `golang.org/x/exp/constraints` packages provide ready-made constraints, so you don't have to write `int | int8 | …` yourself.

### Limitation — methods cannot have their own type parameters

> they can't be used with method arguments, only with function arguments or method receivers.  <sub>p. 115</sub>

`func (Foo) bar[T any](t T)` fails to compile with "methods cannot have type parameters". To use generics with methods, make the *type* generic (`type Node[T any] struct{…}`) and give the methods a receiver of `Node[T]`.

When to use generics: data structures and functions that work the same way for any element type. When not to: when a plain interface parameter (such as `io.Writer`) is enough, or when it only makes the code harder to read.

---

## 10. Error handling

### The error interface

`error` is an ordinary built-in interface:

```go
type error interface {
    Error() string
}
```
<sub>CNG p. 124</sub>

Anything with an `Error() string` method is an error. That's how custom error types (such as `transientError` [[#Checking error types — errors.As (mistake 50)|below]]) work. The two quick ways to create one:

```go
e1 := errors.New("error 42")
e2 := fmt.Errorf("error %d", 42)
```
<sub>CNG p. 124</sub>

By convention, errors are returned as the last result and checked straight away with `if err != nil`.

A common shortcut in examples:

- `log.Fatal(err)`  <sub>CNG p. 123</sub>

`log.Fatal` logs and then calls `os.Exit(1)`. Deferred functions **don't run**, so a `return` after it is unreachable. Use it only in `main` or during startup, never in library code (see [[#The standard log package|logging]]).

### panic and recover (mistake 48)

A panic unwinds the stack of the current goroutine. `recover` stops it, but only when called from inside a deferred function:

```go
defer func() {
    if r := recover(); r != nil {
        fmt.Println("recover", r)
    }
}()
```
<sub>p. 396</sub>

Reserve panics for truly exceptional situations, such as programmer errors or a required dependency failing at startup. Everything else should return an `error`.

### Wrapping vs converting errors (mistake 49)

Since Go 1.13, the `%w` verb wraps an error. It adds context while keeping the original error available to callers:

- `return fmt.Errorf("bar failed: %w", err)`  <sub>p. 405</sub>

The `%v` verb only formats the error into a new message. The source error is gone, so callers can no longer inspect it:

- `return fmt.Errorf("bar failed: %v", err)`  <sub>p. 406</sub>

Choose deliberately. Wrapping makes the source error part of your API, because callers may start depending on it. Converting hides an implementation detail.

### Checking error types — errors.As (mistake 50)

Once errors are wrapped, a type switch on `err` no longer matches, because the outer error is the wrapper. `errors.As` searches the whole chain:

> This function recursively unwraps an error and returns true if an error in the chain matches the expected type.  <sub>p. 415</sub>

- `if errors.As(err, &transientError{})`  <sub>p. 415</sub>

In the book's handler, this decides between a 503 (transient error, retry later) and a 400 response.

### Checking sentinel values — errors.Is (mistake 51)

For sentinel errors (package-level values such as `sql.ErrNoRows` or `io.EOF`), use `errors.Is` rather than `==`, so the check still works when the error has been wrapped with `%w`:

- `if errors.Is(err, sql.ErrNoRows)`  <sub>p. 420</sub>

Rule of thumb: `errors.As` checks an error *type*, `errors.Is` checks an error *value*.

### Errors in deferred calls (mistake 54)

`defer rows.Close()` silently throws away the error from `Close`. If you really don't care about it, say so explicitly:

- `defer func() { _ = rows.Close() }()`  <sub>p. 432</sub>

Often you *do* care. To send a deferred error back to the caller, the function needs a named error result (see [[#Named result parameters (mistake 43)|named results]]):

- `err error)`  <sub>p. 434</sub>

```go
defer func() {
    err = rows.Close()
}()
```
<sub>p. 434</sub>

That version has a bug: if `Scan` already failed, `Close` overwrites the error, often with `nil`. The final version keeps the first error and only logs the close failure:

```go
defer func() {
    closeErr := rows.Close()
    if err != nil {
        if closeErr != nil {
            log.Printf("failed to close rows: %v", err)
        }
        return
    }
    err = closeErr
}()
```
<sub>p. 436</sub>

- `err = closeErr`  <sub>p. 437</sub>

---

## 11. Concurrency — goroutines, races and the memory model

### Concurrency vs parallelism

> Parallelism
> Describes the simultaneous execution of multiple independent processes  <sub>CNG p. 61</sub>

> Concurrency
> Describes the composition of independently executing processes; it says nothing about when processes will execute  <sub>CNG p. 61</sub>

(I highlighted the parallelism definition twice; the second time it was together with the concurrency one.) Concurrency is a way to *structure* a program; parallelism is a way to *run* it. A concurrent program may run in parallel on several cores, or interleaved on one core. That is why [[#Concurrency is not automatically faster (mistake 56)|concurrency isn't automatically faster]].

### Starting goroutines

The `go` keyword runs any function call in a new goroutine. With an anonymous function:

```go
go func() {
    fmt.Fprintln(w, message)
}() // Don't forget the trailing parentheses!
```
<sub>CNG p. 163</sub>

The closure captures `w` and `message`. The caller doesn't wait, so `Log` returns immediately. In real code, always know how and when a goroutine will end; otherwise it leaks (see [[#Tickers and goroutines that never stop|tickers]]).

### Concurrency is not automatically faster (mistake 56)

The book's parallel merge sort starts one goroutine per half and waits for both with a `sync.WaitGroup`:

- `go func() {`  <sub>p. 472</sub>
- `func() {`  <sub>p. 472</sub>

```go
var wg sync.WaitGroup
wg.Add(2)
go func() { defer wg.Done(); parallelMergesortV1(s[:middle]) }()
go func() { defer wg.Done(); parallelMergesortV1(s[middle:]) }()
wg.Wait()
merge(s, middle)
```

Done naively, this is *slower* than the sequential version. Starting a goroutine costs more than sorting a handful of elements. The fix is a threshold: only parallelise when a half is large enough, and sort small halves sequentially. Benchmark to find the threshold.

### Data race vs race condition (mistake 58)

A **data race** happens when two goroutines access the same memory at the same time and at least one of them writes. The result is undefined. Mutexes, atomics or channels eliminate it. But:

> An application can be free of data races but still have behavior that depends on uncontrolled events (such as goroutine execution, how fast a message is published to a channel, or how long a call to a database lasts); this is a race condition.  <sub>p. 478</sub>

Fixing a race condition takes **coordination**: enforcing an order, for example with channels. Making each individual access safe isn't enough.

### The Go memory model — happens-before guarantees

The memory model defines when one goroutine is guaranteed to see another's writes. The main guarantees:
- creating a goroutine happens before that goroutine starts;
- a send on a channel happens before the matching receive completes;
- closing a channel happens before a receive that observes the close.

The surprising one:

> a receive from an unbuffered channel happens beforethe send on that channel completes.  <sub>p. 482</sub>
> *(highlighted in a different colour from the rest)*

With an unbuffered channel, the sender blocks until a receiver takes the value. So whatever the receiving goroutine did before its receive is visible to the sender once the send returns. A buffered channel gives no such guarantee, so the same code written with one has a data race.

---

## 12. Channels

### Channel basics

A channel is typed and created with `make`:

- `var ch chan int = make(chan int)`  <sub>CNG p. 164</sub>

The arrow shows which way data flows:

```go
ch <- val     // Sending on a channel
val = <-ch    //
```
<sub>CNG p. 164</sub>

A bare `<-ch` receives and throws the value away. Function parameters can restrict direction: `chan<- T` is send-only and `<-chan T` is receive-only, which the compiler enforces.

**Buffering.** An unbuffered channel makes sender and receiver meet: each blocks until the other is ready. A buffered channel decouples them up to its capacity:

- `ch := make(chan string, 2)`  <sub>CNG p. 166</sub>

Two sends succeed straight away. A third blocks until someone receives. Receiving from an empty buffer blocks.

**Closing.** `close(ch)` means "no more values". Values already buffered can still be received. Once they're gone, receives return the zero value with `ok == false`:

```go
msg, ok := <-ch
fmt.Printf("%q, %v\n", msg, ok)
```
<sub>CNG p. 168</sub>

With one buffered value and then a close, this prints `"foo", true` and then `"", false`. Only the sender should close a channel, and sending on a closed channel panics.

`range` over a channel receives until the channel is closed **and** drained:

```go
for s := range ch {         // Range will continue to the  "closed" flag
    fmt.Println(s)
}
```
<sub>CNG p. 169</sub>

If nobody ever closes `ch`, this loop blocks forever. A loop that uses `select` instead has to check the flag itself:

> `case foo, ok = <-ch`. The bool returned by a channel read in this way will be false if the channel in question has been closed, setting the value of ok and terminating the for loop.  <sub>CNG p. 314</sub>

### select

`select` waits on several channel operations and runs whichever becomes ready first:

```go
select {
case <-ch1:                         // Discard received  value
    fmt.Println("Got something")
case x := <-ch2:                    // Assign received  value to x
    fmt.Println(x)
case ch3 <- y:                      // Send y to channel
    fmt.Println(y)
default:
    fmt.Println("None of the above")
}
```
<sub>CNG p. 170</sub>

With a `default` case, `select` never blocks: this is how to do a non-blocking send or receive. Without one, it blocks until some case is ready.

> If multiple cases are ready, select will execute one at random.  <sub>CNG p. 171</sub>

The random choice prevents starvation, but it also means you can't give one case priority just by writing it first.

> keep in mind that a closed channel never blocks and is always readable  <sub>CNG p. 171</sub>

A closed channel's case is therefore *always* ready, which is what causes the busy loop described under [[#Closed channels|closed channels]] below.

**Timeouts with select.** `time.After` returns a channel that receives once after the given duration:

```go
var ch = make(chan int)
select {
case m := <-ch:                        // Read from ch;  blocks forever
    fmt.Println(m)
case <-time.After(10 * time.Second):   // time.After returns a channel
    fmt.Println("Timed out")
}
```
<sub>CNG p. 172</sub>

This is fine for a one-off wait. Inside a loop it leaks a timer on every iteration; reuse a `time.Timer` instead ([[#time.After in a loop leaks memory (mistake 76)|time.After in a loop]]). A `context.WithTimeout` is usually the better tool anyway (see [[#14. Context|Context]]).

### nil channels (mistake 66)

A nil channel blocks forever, both on receive and:

> The principle is the same if we send a message to a nil channel. This goroutine blocks forever:
> `var ch chan int`
> `ch <- 0`  <sub>p. 546</sub>

This turns out to be useful. Inside a `select`, a case on a nil channel can never be chosen, so setting a channel variable to `nil` disables that case.

### Closed channels

> Receiving from a closed channel is a non-blocking operation:  <sub>p. 550</sub>

A receive on a closed channel returns the zero value immediately, again and again. A `for`/`select` loop that merges two channels will therefore spin and receive endless zeros once either input is closed. To tell a real value apart from a close, use the two-value form:

- `v, open := <-ch1`  <sub>p. 551</sub>

Putting the two together gives the book's `merge`: when `open` is false, set that channel to `nil` so `select` ignores it, and return once both inputs are nil.

Since closing is observed by *every* receiver, a close works as a broadcast. Use `chan struct{}` for channels that only signal (see [[#The empty struct — zero bytes (mistake 65)|empty struct]]).

### Pipeline patterns — fan-in and fan-out

**Fan-in** merges several input channels into one. One goroutine per source forwards values, and a `WaitGroup` closes the output once every source is done:

- `wg := sync.WaitGroup{}`  <sub>CNG p. 229</sub>
- `wg.Add(len(sources))`  <sub>CNG p. 229</sub> — call `Add` *before* starting the goroutines, never inside them
- `defer wg.Done()`  <sub>CNG p. 229</sub> — in each forwarding goroutine
- `wg.Wait()`  <sub>CNG p. 230</sub> — in a separate goroutine, followed by `close(dest)`

Waiting in a separate goroutine is what lets `Funnel` return the output channel straight away.

**Fan-out** spreads one input across *n* workers:

- `source <-chan int, n int) []<-chan in`  <sub>CNG p. 235</sub> *(the signature `func Split(source <-chan int, n int) []<-chan int`)*

Each output channel gets its own goroutine that ranges over the shared `source`. The goroutines compete for values, so each value goes to exactly one worker, and each goroutine closes its own output when `source` is closed. Returning receive-only channels (`<-chan int`) stops callers from sending or closing on them.

Compare this with the [[#Closed channels|merge using nil channels]] and with [[#errgroup — goroutines that can fail (mistake 73)|errgroup]], which also handles errors and cancellation.

---

## 13. Synchronisation — sync.Cond and errgroup

### Mutexes and sync.Once

*Cloud Native Go*'s patterns use two more `sync` tools, which are covered with the code that uses them:
- **`sync.RWMutex`**: many readers *or* one writer. Use `RLock`/`RUnlock` for reads and `Lock`/`Unlock` for writes. Worth it when reads far outnumber writes. See the [[#Circuit breaker|circuit breaker]].
- **`sync.Once`**: runs a function exactly once, even when called from many goroutines at the same time. Ideal for lazy initialisation. See the [[#Throttle (token-bucket rate limiting)|throttle]].

### sync.Cond — broadcasting to many waiters (mistake 72)

A channel delivers each message to only *one* receiver. To wake several goroutines every time something changes (in the book, a donation balance), use a condition variable:

- `cond    *sync.Cond`  <sub>p. 598</sub>

It is created with a mutex, `sync.NewCond(&sync.Mutex{})`. Each listener follows this pattern:

- `donation.cond.L.Lock()`  <sub>p. 598</sub>
- `donation.cond.Wait()`  <sub>p. 598</sub>
- `donation.cond.L.Unlock()`  <sub>p. 599</sub>

and the updater changes the balance while holding the lock, then calls:

- `donation.cond.Broadcast()`  <sub>p. 599</sub>

> The call to Wait must happen within a critical section, which may sound odd.  <sub>p. 600</sub>

It isn't a deadlock, because `Wait` atomically *unlocks* the mutex, suspends the goroutine, and *re-locks* the mutex on wake-up. Always call `Wait` inside a `for` loop that rechecks the condition (`for balance < goal { Wait() }`).

Caveat: if no goroutine is waiting at the moment of the broadcast, the notification is lost. A buffered channel would keep it.

- `Signal`  <sub>p. 602</sub>

`Signal()` wakes just one waiting goroutine, roughly like a non-blocking send on a `chan struct{}`. `Broadcast()` wakes all of them.

### errgroup — goroutines that can fail (mistake 73)

`golang.org/x/sync/errgroup` is a `WaitGroup` that also collects errors and cancels a shared context:

- `g, ctx := errgroup.WithContext(ctx)`  <sub>p. 608</sub>
- `g.Go(func() error {`  <sub>p. 608</sub>

```go
if err := g.Wait(); err != nil {
    return nil, err
}
```
<sub>p. 608</sub>

`Wait` blocks until all goroutines finish and returns the **first** non-nil error. As soon as one goroutine fails, the derived `ctx` is cancelled, so the others can stop early if they watch it. Each goroutine writes its result to its own index in a preallocated slice (`results[i] = result`), which avoids a data race without needing a mutex.

---

## 14. Context

### Creating contexts

Every context tree starts from one of two empty roots:

- `Background() Context`  <sub>CNG p. 181</sub> — the root for `main`, initialisation and tests
- `TODO() Context`  <sub>CNG p. 181</sub> — a placeholder for "I don't know which context to use yet"

You derive child contexts from a parent. Cancelling a parent cancels all of its children, but never the other way round:

> `WithDeadline(Context, time.Time) (Context, CancelFunc)`
> Accepts a specific time at which the Context will be canceled and the Done channel will be closed.
> `WithTimeout(Context, time.Duration) (Context, CancelFunc)`
> Accepts a duration after which the Context will be canceled and the Done channel will be closed.
> `WithCancel(Context) (Context, CancelFunc)`
> Unlike the previous functions, WithCancel accepts nothing additional and only returns a function that can be called to explicitly cancel the Context.  <sub>CNG p. 182</sub>

Always call the returned `cancel` (usually `defer cancel()`), even if the work finishes early. Otherwise the context's resources stay allocated until the parent is cancelled; `go vet` warns about this.

Since Go 1.20/1.21 there are `…Cause` variants that record *why* a context was cancelled:

- `WithDeadlineCause(Context, time.Time, error) (Context, CancelFunc)`  <sub>CNG p. 183</sub>
- `WithTimeoutCause(Context, time.Duration, error) (Context, CancelFunc)`  <sub>CNG p. 183</sub>
- `WithCancelCause(Context) (Context, CancelCauseFunc)`  <sub>CNG p. 183</sub>

`ctx.Err()` still returns only `Canceled` or `DeadlineExceeded`. `context.Cause(ctx)` returns your custom error.

And for request-scoped data:

- `WithValue(parent Context, key, val any) Context`  <sub>CNG p. 184</sub>

### Using a context with a timeout

The typical shape: derive a context with a deadline, pass it on, and watch for cancellation.

- `dctx, cancel := context.WithTimeout(ctx, 10 * time.Second`  <sub>CNG p. 186</sub>

```go
res, err := SlowOperation(dctx)   // res is a Value  channel
if err != nil {                   // True if dctx  times out
    return err
}
for {
    select {
    case out <- <-res:            // Read from res;  send to out
    case <-ctx.Done():
```
<sub>CNG p. 186</sub>

- `return ctx.Err()`  <sub>CNG p. 187</sub>

`dctx` times out after 10 seconds while the caller's `ctx` stays alive: cancellation flows down the tree only. (Beware the subtle `out <- <-res` case: the receive from `res` happens *before* `select` picks a case, so this line can block outside the `select`.)

The minimal version of the Timeout pattern is just a few lines:

```go
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
result, err := SomeFunction(ctx)
```
<sub>CNG p. 222</sub>

For this to work, `SomeFunction` must check `ctx.Done()` (or pass `ctx` to something that does, like `database/sql` or `http.NewRequestWithContext`).

### Context values (mistake 60)

`context.WithValue` attaches request-scoped data. A typical place is HTTP middleware that passes information to the next handler:

- `ServeHTTP(w, r.WithContext(ctx))`  <sub>p. 507</sub>

The middleware computes a value (here, whether the host is valid), builds `ctx := context.WithValue(r.Context(), key, value)`, and calls the next handler with `r.WithContext(ctx)`. Use an **unexported custom key type** (`type key string`) so other packages can't collide with your keys.

### Cancellation — Done and Err

`ctx.Done()` returns a receive-only channel that is **closed** when the work should stop:

> The Done channel related to a context created with context.WithCancel is closed when the cancel function is called.
> The Done channel related to a context created with context.WithDeadline is closed when the deadline has expired.  <sub>p. 508</sub>

The channel is closed rather than sent on because a close reaches every listener at once.

> context.Context exports an Err method that returns nil if the Done channel isn't yet closed.  <sub>p. 509</sub>

Once `Done` is closed, `Err` explains why:

> A context.Canceled error if the channel was canceled
> A context.DeadlineExceeded error if the context's deadline passed  <sub>p. 509</sub>

The standard pattern for a context-aware loop:

```go
for {
    select {
    case msg := <-ch:
        // handle msg
    case <-ctx.Done():
        return ctx.Err()
    }
}
```
<sub>p. 510</sub>

### Server-side timeouts with the request context

Every HTTP request carries a context. It is cancelled when the client disconnects or when the handler returns. Derive your timeouts from it, so work stops if the client goes away *or* the deadline passes:

```go
rctx := r.Context()
ctx, cancel := context.WithTimeout(rctx, 10*time.Second)
defer cancel()
```
<sub>CNG p. 620</sub>

Then map the possible errors to status codes:

```go
case errors.Is(err, sql.ErrNoRows):
    http.Error(w, "no such user", http.StatusNotFound)
case errors.Is(err, context.DeadlineExceeded):
    http.Error(w, "database timeout", http.StatusGatewayTimeout)
case err != nil:
    http.Error(w, err.Error(), http.StatusInternalServerError)
default:
    w.Write([]byte(username))
```
<sub>CNG p. 620</sub>

This uses `errors.Is` from [[#Checking sentinel values — errors.Is (mistake 51)|error handling]] and a tagless `switch` from [[#switch|control flow]].

---

## 15. Standard library — time

### Always use time.Duration units (mistake 75)

`time.Duration` is an `int64` that counts **nanoseconds**. `time.NewTicker(1000)` therefore ticks every microsecond, not every second. Always write the unit:

- `NewTicker(time.Microsecond)`  <sub>p. 622</sub>
- `NewTicker(1000 * time.Nanosecond)`  <sub>p. 622</sub>

### time.After in a loop leaks memory (mistake 76)

Calling `time.After(d)` inside a `select` in a loop creates a new timer on every iteration, and each one holds its resources until it fires (an hour later, in the book's example). Create one timer and reuse it:

- `timer := time.NewTimer(timerDuration)`  <sub>p. 627</sub>
- `timer.Reset(timerDuration)`  <sub>p. 627</sub>
- `case <-timer.C:`  <sub>p. 627</sub>

`Reset` allocates nothing on the heap, so it is cheaper than creating a new timer or context each time. In real code, also release the timer when the loop exits:

- `defer timer.Stop(),`  <sub>p. 628</sub>

The same problem appears in code that runs repeatedly without a loop, such as an HTTP handler that calls `time.After`.

### Monotonic clock and time zones (mistake 77)

`time.Now()` includes a *monotonic* clock reading alongside the wall-clock time. JSON marshalling drops it, so a struct that has been round-tripped through JSON is no longer `==` to the original. Compare the times with `Equal`, which ignores the monotonic part:

- `event1.Time.Equal(event2.Time`  <sub>p. 639</sub>

Alternatively, strip the monotonic part when you create the value, and `==` on the whole struct works again:

- `Time: t.Truncate(0),`  <sub>p. 640</sub>

The time zone also matters. `time.Now()` uses local time, and the marshalled output includes the offset. To get consistent results, pin a location (or use `.UTC()`):

- `location, err := t`  <sub>p. 642</sub> *(i.e. `location, err := time.LoadLocation("America/New_York")`)*
- `time.Now().In(location)`  <sub>p. 642</sub>

### Tickers and goroutines that never stop

A `time.Ticker` keeps firing until you stop it, and the goroutine reading from it keeps running. Always release both:

- `defer ticker.Stop()`  <sub>CNG p. 461</sub>

This highlight comes from *Cloud Native Go*'s section on memory leaks (*"Memory Leaks Can… fatal error: runtime: out of memory"*). A goroutine that never exits, or a ticker that is never stopped, slowly uses up memory. Give every long-lived goroutine an exit condition, usually `<-ctx.Done()`, and stop its tickers in a `defer`. The same idea appears in [[#Throttle (token-bucket rate limiting)|the throttle]] and [[#Watching for configuration changes|config polling]].

---

## 16. Standard library — encoding/json, YAML and struct tags

### Marshal and Unmarshal basics

`json.Marshal` turns a value into JSON bytes. Only **exported** fields (capitalised names) are included:

```go
bytes, err := json.Marshal(c)
fmt.Println(string(bytes))
```
<sub>CNG p. 699</sub>

For human-readable output, add a prefix and an indent:

```go
bytes, err := json.MarshalIndent(c, "", "   ")
fmt.Println(string(bytes))
```
<sub>CNG p. 700</sub>

`json.Unmarshal` goes the other way. Always pass a **pointer** so it can fill in the value:

```go
bytes := []byte(`{"Host":"127.0.0.1","Port":1234,"Tags":{"foo":"bar"}}`)
err := json.Unmarshal(bytes, &c)
```
<sub>CNG p. 702</sub>

Field names are matched case-insensitively, and unknown JSON fields are silently ignored. To reject them, use `json.NewDecoder(r)` with `DisallowUnknownFields()`. Prefer the streaming `json.NewDecoder`/`NewEncoder` when you read from or write to an `io.Reader`/`io.Writer` such as an HTTP body.

### Struct field tags

A tag is a string literal attached to a field. Packages read it through reflection:

- `` type User struct {    Name string `example:"name"`} ``  <sub>CNG p. 706</sub>

The conventional format is `key:"value"`, with several keys separated by spaces (`json:"name" yaml:"name"`). The `encoding/json` options:

- `` CustomKey string `json:"custom_key"` ``  <sub>CNG p. 707</sub> — rename the key
- `` OmitEmpty string `json:",omitempty"` ``  <sub>CNG p. 708</sub> — leave the field out when it holds the zero value
- `` IgnoredName string `json:"-"` ``  <sub>CNG p. 708</sub> — never marshal this field

`omitempty` treats `0`, `false` and `""` as "empty", so you can't send an explicit zero. Use a pointer field when "absent" and "zero" need to be told apart. (Go 1.24 added `omitzero`, which also handles structs such as `time.Time` correctly.)

### YAML

`gopkg.in/yaml.v3` mirrors the JSON API:

- `bytes, err := yaml.Marshal(c)`  <sub>CNG p. 710</sub>
- `err := yaml.Unmarshal(bytes, &c)`  <sub>CNG p. 712</sub>

YAML must be indented with spaces, never tabs. By default, field names are lowercased. The YAML tag options include:

- `` Flow map[string]string `yaml:"flow"` ``  <sub>CNG p. 713</sub> — the field name to use; adding `,flow` writes the value in flow style (`{a: b}`)
- `` Inline map[string]string `yaml:",inline"` ``  <sub>CNG p. 713</sub> — merge the field's contents into the parent instead of nesting them

### Custom marshalling and embedding (mistake 77)

`json.Marshal` uses a type's own `MarshalJSON` method if it has one (the `json.Marshaler` interface):

```go
func (foo) MarshalJSON() ([]byte, error) {
    return []byte(`"foo"`), nil
}
```
<sub>p. 632</sub>

The trap: if you **embed** a type that implements `Marshaler` (for example `time.Time`), the method is promoted to the outer struct. The embedded type's `MarshalJSON` then replaces the default encoding of the *entire* struct, so the other fields disappear from the output. Use a named field instead of embedding, or write your own `MarshalJSON`.

### Numbers in a map of any

When you unmarshal into `map[string]any`, every JSON number becomes a `float64`, even `32`:

- `f("%T\n"`  <sub>p. 644</sub> *(`fmt.Printf("%T\n", m["id"])` prints `float64`)*

A type assertion such as `m["id"].(int)` will therefore panic.

---

## 17. Standard library — database/sql

### sql.DB is a connection pool (mistake 78)

> sql.Open returns an *sql.DB struct. This struct doesn't represent a single database connection; instead, it represents a pool of connections.  <sub>p. 647</sub>

Don't build your own pool. Open one `*sql.DB` and share it. Its defaults are rarely right for production, so tune them:

- `SetMaxOpenConns`  <sub>p. 649</sub> — maximum open connections (default: unlimited; cap it to protect the database)
- `SetMaxIdleConns`  <sub>p. 649</sub> — maximum idle connections kept around (default: 2; raise it if you have bursts of traffic)
- `SetConnMaxIdleTime`  <sub>p. 649</sub> — close a connection after it has been idle this long (default: unlimited)
- `SetConnMaxLifetime`  <sub>p. 650</sub> — close a connection after this total lifetime (default: unlimited; useful behind load balancers or with DNS changes)

Also note that `sql.Open` doesn't necessarily connect. Call `db.Ping()` to check the connection.

### Opening a database and checking the connection

```go
connStr := fmt.Sprintf("host=%s dbname=%s user=%s password=%s",
    config.host, config.dbName, config.user, config.password)
db, err := sql.Open("postgres", connStr)
```
<sub>CNG p. 324</sub>

The `"postgres"` driver name is available because the driver package was [[#The blank identifier|blank-imported]] for its side effects. `sql.Open` only checks its arguments and doesn't connect, so test the connection explicitly:

- `err = db.Ping()`  <sub>CNG p. 324</sub>

Prefer `db.PingContext(ctx)` with a timeout at startup. Building the DSN with `Sprintf` breaks if the password contains spaces or quotes; a `url.URL` or the driver's config struct is safer.

### Prepared statements

A prepared statement is compiled by the database once and then executed many times. It is faster for repeated queries and protects against SQL injection:

- `stmt, err := db.Prepare("SELECT * FROM ORDER WHERE ID = ?")`  <sub>p. 651</sub>
- `stmt.Query(id)`  <sub>p. 651</sub>

### NULL values

`Scan` into a `string` fails with "converting NULL to string is unsupported" when the column is NULL.

> If a column can be nullable, there are two options to prevent Scan from returning an error.  <sub>p. 653</sub>

Option 1: scan into a pointer, which becomes nil for NULL:

- `department *string`  <sub>p. 654</sub>

Option 2: use a `sql.NullXxx` wrapper (`NullString`, `NullInt64`, `NullBool`, `NullTime`, …):

- `department sql.NullString`  <sub>p. 654</sub>

> String contains the string value, and Valid conveys whether the string isn't NULL.  <sub>p. 655</sub>

### Executing statements and reading rows

Use `Exec` for statements that return no rows (INSERT, UPDATE, DELETE). Pass values as **placeholders**, never by string concatenation (see [[#Input validation and sanitisation|SQL injection]]). PostgreSQL numbers them `$1, $2, …`, while MySQL uses `?`:

```go
query := `INSERT INTO transactions
            (event_type, key, value)
            VALUES ($1, $2, $3)`
```
<sub>CNG p. 327</sub>

```go
_, err := l.db.Exec(                // Execute  the INSERT query
    query,
    e.EventType, e.Key, e.Value)
```
<sub>CNG p. 327</sub>

`Exec` returns an `sql.Result` with `RowsAffected()` and `LastInsertId()`. For queries that return rows:

```go
query := `SELECT sequence, event_type, key, value
          FROM transactions
          ORDER BY sequence`
rows, err := l.db.Query(query)
```
<sub>CNG p. 329</sub>

- `defer rows.Close()`  <sub>CNG p. 329</sub>

Use `Scan` to copy the columns of the current row into variables, in column order:

```go
for rows.Next() {                       // Iterate  over the rows
    err = rows.Scan(                    // Read the  values from the
        &e.Sequence, &e.EventType,      // row into  the Event.
        &e.Key, &e.Value)
```
<sub>CNG p. 329</sub>

For a single row, `db.QueryRow(...).Scan(...)` is shorter and returns `sql.ErrNoRows` when nothing matches.

### Row iteration errors

A `for rows.Next()` loop stops when it runs out of rows *or* when an error occurs while fetching the next one, and the loop itself can't tell you which. Always check afterwards:

```go
if err := rows.Err(); err != nil {
    return "", 0, err
}
```
<sub>p. 658</sub>

*Cloud Native Go*'s playback function does the same check after its loop:

- `err = rows.Err()`  <sub>CNG p. 330</sub>

Remember to close `rows` as well (see [[#Errors in deferred calls (mistake 54)|errors in deferred calls]]).

---

## 18. Standard library — building HTTP servers

### A minimal net/http server

A handler is any function with the signature `func(http.ResponseWriter, *http.Request)`:

```go
func helloGoHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello net/http!")
}
```
<sub>CNG p. 264</sub>

Register it on a path, then start the server:

- `http.HandleFunc("/", helloGoHandler)`  <sub>CNG p. 264</sub>
- `http.ListenAndServe(":8080", nil))`  <sub>CNG p. 264</sub> *(wrapped in `log.Fatal(...)`)*

Passing `nil` as the handler means the global `http.DefaultServeMux`. `ListenAndServe` blocks and only ever returns an error, which is why it is wrapped in `log.Fatal`. In production, build an explicit `http.Server` with timeouts ([[#Never use the default client and server in production (mistake 81)|never use the defaults]]). Also note that `"/"` matches *every* path not claimed by a more specific pattern.

### Routing with gorilla/mux

The book uses `github.com/gorilla/mux` because the old standard mux could not match on methods or path variables:

```go
r := mux.NewRouter()
r.HandleFunc("/", helloMuxHandler)
log.Fatal(http.ListenAndServe(":8080", r))
```
<sub>CNG p. 269</sub>

The router itself implements `http.Handler`, so it plugs into `ListenAndServe`. Path variables can carry a regex constraint:

- `r.HandleFunc("/articles/{category}/{id:[0-9]+}", ArticleHandler)`  <sub>CNG p. 272</sub>

```go
vars := mux.Vars(request)
category := vars["category"]
```
<sub>CNG p. 273</sub>

Matchers chain to narrow a route:

```go
r.HandleFunc("/products", ProductsHandler).
    Host("www.example.com").
    Methods("GET", "PUT").                  // Only match  GET+PUT methods
    Schemes("http")
```
<sub>CNG p. 273</sub> <sub>CNG p. 274</sub>

**Update since the book:** Go 1.22's standard `http.ServeMux` supports methods and wildcards directly: `mux.HandleFunc("GET /articles/{category}/{id}", h)` with `r.PathValue("id")`. For new projects that often makes gorilla/mux unnecessary, although the standard mux has no regex constraints.

### A RESTful handler

The book's key-value store implements `PUT /v1/key/{key}`. The handler reads the key from the path and the value from the request body:

- `io.ReadAll(r.Body)`  <sub>CNG p. 277</sub>
- `defer r.Body.Close()`  <sub>CNG p. 277</sub>

On the server side, closing the request body is optional because the server does it for you ([[#Always close the response body (mistake 79)|see closing bodies]]). The real concern is size: `io.ReadAll` on an unbounded body lets a client use up your memory. Wrap the body in `http.MaxBytesReader`.

On failure, reply with an error and **return** ([[#http.Error doesn't return (mistake 80)|http.Error doesn't return]]):

```go
http.Error(w,
    err.Error(),
    http.StatusInternalServerError)
return
```
<sub>CNG p. 277</sub>

On success, send the status code:

- `w.WriteHeader(http.StatusCreated)`  <sub>CNG p. 277</sub>

`WriteHeader` must come before any body write. The first `Write` implicitly sends `200 OK`, after which the status can't be changed.

The GET handler maps a sentinel error to a 404 with `errors.Is` ([[#Checking sentinel values — errors.Is (mistake 51)|checking sentinel values]]):

> if errors.Is(err, ErrorNoSuchKey) {    http.Error(w, err.Error(), http.StatusNotFound)    return}Now that you have your absolute minimal function set (really, really minimal), don't forget to write tests. We're not going to do that here, but if you're feeling anxious to move forward (or lazy—lazy works too), you can grab the code from the GitHub repository created for this book.
> Generation 1: The Monolith
> Now that you have a minimally functional key-value API, you can begin building a service around it. There are a few different options for how to do this. First, you could use something like GraphQL, and while there are some decent open source packages out there that you could use, you don't have the kind of complex data landscape to necessitate it.
> Second, you could use remote procedure calls (RPCs), w  <sub>CNG p. 263</sub>

(This long highlight runs on into the next section of the book, where the author weighs GraphQL and RPC against a plain REST API and goes with REST over `net/http`.) The same check appears again in the handler itself:

```go
if errors.Is(err, ErrorNoSuchKey) {
    http.Error(w,err.Error(), http.StatusNotFound)
```
<sub>CNG p. 280</sub>

and the value is written as the response body:

- `fmt.Fprint(w, value)`  <sub>CNG p. 281</sub>

`http.ResponseWriter` is an `io.Writer`, so every `fmt.Fprint*` function, `io.Copy` and `json.NewEncoder(w)` work on it.

---

## 19. Standard library — net/http and closing resources

### Making requests — the convenience functions

`net/http` has package-level helpers that use `http.DefaultClient`:

- `func Get(url string) (*http.Response, error) {}`  <sub>CNG p. 504</sub> <sub>CNG p. 504</sub>
- `Head`  <sub>CNG p. 504</sub> — `func Head(url string) (*Response, error)`, which fetches only the headers
- `// Post issues a POST to the specified URL`  <sub>CNG p. 507</sub> — `func Post(url, contentType string, body io.Reader) (*Response, error)`
- `func PostForm(url string, data url.Values) (*Response, error) {}`  <sub>CNG p. 508</sub> — sends URL-encoded form data

The response:

```go
type Response struct {
    Status     string       // e.g. "200 OK"
    StatusCode int          // e.g. 200
    // Header maps header keys to values.
    Header Header
    // Body represents the response body.
    Body io.ReadCloser
    // ContentLength records the length of the associated  content. The
    // value -1 indicates that the length is unknown.
    ContentLength int64
    // Request is the request that was sent to obtain this  Response.
    Request *Request
```
<sub>CNG p. 505</sub>

`Body` is an `io.ReadCloser`: you read it as a stream and you must close it. A complete POST round trip:

- `` const json = `{ "name":"Matt", "age":44 }` ``  <sub>CNG p. 508</sub>
- `in := strings.NewReader(json)`  <sub>CNG p. 508</sub> — `Post` wants an `io.Reader`, so wrap the string
- `resp, err := http.Post("http://example.com/upload", "text/json", in)`  <sub>CNG p. 508</sub>
- `defer resp.Body.Close()`  <sub>CNG p. 508</sub> — only after checking `err`
- `message, err := io.ReadAll(resp.Body)`  <sub>CNG p. 509</sub>
- `fmt.Printf(string(message))`  <sub>CNG p. 509</sub>

Two nits on this example: the standard content type is `application/json`, and passing data as a *format string* to `Printf` misbehaves if it contains `%`. Use `fmt.Println` or `os.Stdout.Write`. Also, a non-2xx status is **not** an error: `err` is nil for a 404 or a 500, so always check `resp.StatusCode`.

### Always close the response body (mistake 79)

An unclosed `resp.Body` leaks the connection and its goroutines. Close it in a `defer` and log any failure:

- `err := resp.Body.Close()`  <sub>p. 661</sub>

On the server side you don't need to do this, because the server closes request bodies itself.

Closing alone isn't enough to reuse a keep-alive connection. The body must also have been **read to the end**. If you don't care about the content, discard it:

```go
_, _ = io.Copy(io.Discard, resp.Body)
return resp.StatusCode, nil
```
<sub>p. 663</sub>

`io.Copy` into `io.Discard` reads without keeping the data, so it is cheaper than `io.ReadAll`.

Don't add an `if resp != nil` check in the error path. When `err != nil`, the response can be ignored, and in the one edge case (`CheckRedirect` failing) its body is already closed:

> We should stick with the initial solution that closes the body in a defer function only if there is no error.  <sub>p. 665</sub>

More generally, close everything that implements `io.Closer`: `sql.Rows`, `os.File`, and so on.

### os.File — closing doesn't mean the data is on disk

A successful `Close` on a file opened for writing doesn't guarantee the data reached the disk; it may still be in an OS buffer. When durability matters, flush explicitly. After that, errors from `Close` can be ignored:

- `return f.Sync()`  <sub>p. 671</sub>

### http.Error doesn't return (mistake 80)

> http.Error doesn't stop a handler execution and must be added manually.  <sub>p. 675</sub>

`http.Error` writes the error response, then the handler keeps running unless you `return` straight after it.

### Never use the default client and server in production (mistake 81)

`http.DefaultClient` and a bare `http.Server{}` have **no timeouts**, so a slow peer can block a request forever. For the client:

- `Timeout: 5 * time.Second,`  <sub>p. 679</sub>

*Cloud Native Go* gives the minimal version, the first thing to do with any client you create:

```go
var client = &http.Client{
    Timeout: 10 * time.Second,
}
response, err := client.Get(url)
```
<sub>CNG p. 511</sub>

Create the client once and reuse it. It holds the connection pool, so creating one per request defeats keep-alive.

`http.Client.Timeout` is the global limit for the whole request. Finer-grained timeouts live in `http.Transport`: dial (`net.Dialer.Timeout`), `TLSHandshakeTimeout` and `ResponseHeaderTimeout`. Also consider the connection pool settings: `MaxIdleConnsPerHost` defaults to only 2.

For the server:

```go
ReadHeaderTimeout: 500 * time.Millisecond,
ReadTimeout:       500 * time.Millisecond,
Handler:           http.TimeoutHandler(handler, time.Second, "foo"),
```
<sub>p. 685</sub>

`http.TimeoutHandler` returns a 503 with the given message if the handler takes longer than the limit. For keep-alive connections, also set:

- `IdleTimeout: time.Second,`  <sub>p. 685</sub>

If `IdleTimeout` isn't set, the server falls back to `ReadTimeout`. If neither is set, idle connections stay open until the client closes them, which is an easy target for denial-of-service attacks.

---

## 20. Files and I/O

### Opening files for appending

`os.Open` is read-only and `os.Create` truncates. For anything else, use `os.OpenFile` with flags combined using `|`:

- `file, err := os.OpenFile(filename, os.O_RDWR|os.O_APPEND|os.O_CREATE, 0755)`  <sub>CNG p. 303</sub>
- `os.O_RDWR`  <sub>CNG p. 304</sub> — open for reading and writing
- `os.O_APPEND`  <sub>CNG p. 304</sub> — every write goes to the end of the file
- `os.O_CREATE`  <sub>CNG p. 304</sub> — create the file if it doesn't exist (the permission bits are used only then)

`0755` makes the file executable. For a data file, `0644` or `0600` is more appropriate. Remember that a successful write isn't durable until you call [[#os.File — closing doesn't mean the data is on disk|`Sync`]].

The constructor returns the concrete logger as an interface:

- `return &FileTransactionLogger{`  <sub>CNG p. 303</sub>

### The transaction log — an interface with two implementations

The book's key-value store persists every mutation as an event in a *transaction log*, then replays the log on startup to rebuild its state. It is first defined as an interface:

- `TransactionLogger`  <sub>CNG p. 303</sub>

with methods such as `WritePut`, `WriteDelete`, `ReadEvents` and `Run`. There are then two implementations: one appends to a file, and [[#Executing statements and reading rows|one inserts into PostgreSQL]]. The service depends only on the interface, so the storage can be swapped without touching the handlers (see [[#Hexagonal architecture (ports and adapters)|hexagonal architecture]]).

### Reading line by line with bufio.Scanner

- `scanner := bufio.NewScanner(l.file)`  <sub>CNG p. 308</sub>

```go
for scanner.Scan() {
    line := scanner.Text()
    if err := fmt.Sscanf(line, "%d\t%d\t%s\t%s",
        &e.Sequence, &e.EventType, &e.Key, &e.Value);
```
<sub>CNG p. 308</sub>

`Scan` returns false at EOF *or* on an error. As with [[#Row iteration errors|`rows.Err`]], check afterwards:

- `if err := scanner.Err(); err != nil {`  <sub>CNG p. 309</sub>

Two gotchas: the default maximum token size is 64 KB, so call `scanner.Buffer(...)` for longer lines, and `%s` in `Sscanf` stops at whitespace, so values containing spaces break this simple format. The book's playback goroutine sends events on an unbuffered channel and errors on a buffered channel of size 1. That way it can report one error and exit without blocking, even if nobody is reading the error channel yet.

### bufio.Reader and Scanner split functions

From my notes. `bufio.Reader` reads up to and **including** a delimiter:

```go
reader := bufio.NewReader(os.Stdin)
b, err := reader.ReadBytes('\n') // Input into `b`: Hello World!\n
if err != nil {
	log.Fatal(err)
}
fmt.Println(string(b))
s, err := reader.ReadString('d')
if err != nil {
	log.Fatal(err)
}
```
<sub>my notes</sub>

The delimiter stays in the result, so trim it with `strings.TrimSuffix(s, "\n")`, and also strip `"\r"` for Windows input. At end of input, `ReadString` returns the data read so far together with `io.EOF`, so handle a final line that has no trailing newline.

`bufio.Scanner` reads line by line by default, and the delimiter is **not** included:

```go
scanner := bufio.NewScanner(os.Stdin)
for scanner.Scan() {
    line := scanner.Text() // Input: Sheldon Cooper 100 98 Physics\n
    fmt.Println(line)     // Output: Sheldon Cooper 100 98 Physics
}
```
<sub>my notes</sub>

A different *split function* tokenises by words, runes or bytes:

```go
wordScanner := bufio.NewScanner(os.Stdin)
wordScanner.Split(bufio.ScanWords)
// or ScanRunes, ScanBytes
for wordScanner.Scan() { // Input: Among Us ඞ\n
    fmt.Println(wordScanner.Text())
}
```
<sub>my notes</sub>

You can also write your own split function, for example one that wraps `ScanWords` and rejects tokens that aren't booleans. Register it with `scanner.Split(ScanBools)`:

```go
func ScanBools(data []byte, atEOF bool) (advance int, token []byte, err error) {
    advance, token, err = bufio.ScanWords(data, atEOF)
    if err == nil && token != nil {
        _, err = strconv.ParseBool(string(token))
    }
    return advance, token, err
}
```
<sub>my notes</sub>

When a split function returns an error, `Scan` stops and `scanner.Err()` reports that error. As always, [[#Row iteration errors|check the error after the loop]]. Call `Split` before the first `Scan`.

---

## 21. gRPC and Protocol Buffers

gRPC is an RPC framework. Services and messages are defined in `.proto` files and compiled into Go code. Messages are encoded as binary Protocol Buffers and carried over HTTP/2.

> gRPC: Up and Running  <sub>CNG p. 513</sub>

(The book recommends this O'Reilly title for going deeper.)

### Tooling

```sh
brew install protobuf
$ protoc --version
```
<sub>CNG p. 515</sub>

- `$ go install google.golang.org/protobuf/cmd/protoc-gen-go`  <sub>CNG p. 516</sub>

For services you also need `google.golang.org/grpc/cmd/protoc-gen-go-grpc`. Both plug-ins must be on your `$PATH` (in `$GOBIN`). Pin their versions with `@vX.Y.Z` so generated code is reproducible.

### Defining messages and services

```protobuf
  int32 x = 1;
  int32 y = 2;
  string label = 3;
}
// Line contains start and end Points
message Line {
  Point start = 1;
  Point end = 2;
  string label = 3;
}
// Polyline contains any number (including zero) of Points
message Polyline {
  repeated Point point = 1;
  string label = 2;
```
<sub>CNG p. 517</sub>

The numbers are **field tags**: they identify fields on the wire, so never change or reuse one once deployed. `repeated` means a list. Messages can nest other messages.

```protobuf
service KeyValue {
  rpc Get(GetRequest) returns (GetResponse);
  rpc Put(PutRequest) returns (PutResponse);
  rpc Delete(DeleteRequest) returns (DeleteResponse);
```
<sub>CNG p. 522</sub>

Each RPC takes exactly one request message and returns one response message, which makes it easy to add fields later.

### Generating code

```sh
protoc --proto_path=$SOURCE_DIR \
    --go_out=$DEST_DIR --go_opt=paths=source_relative \
    --go-grpc_out=$DEST_DIR --go-grpc_opt=paths=source_relative \
    $SOURCE_DIR/keyvalue.proto
```
<sub>CNG p. 524</sub>

`--go_out` generates the message types (`keyvalue.pb.go`), and `--go-grpc_out` generates the client and server stubs (`keyvalue_grpc.pb.go`). Many teams now use `buf` in place of raw `protoc` commands.

### Implementing the server

```go
type server struct {
    pb.UnimplementedKeyValueServer
}
```
<sub>CNG p. 527</sub>

> Create the server struct. Our server struct embeds pb.UnimplementedKeyValueServer. This is not optional: gRPC requires your server struct to similarly embed its generated UnimplementedXXXServer.  <sub>CNG p. 528</sub>

The embedded struct provides a default "Unimplemented" error for every method, which is how [[#Composition with embedding|embedding]] is used here. When new RPCs are added to the `.proto`, old servers still compile. You then write a method for each RPC, `func (s *server) Get(ctx context.Context, r *pb.GetRequest) (*pb.GetResponse, error)`, and wire everything up:

```go
s := grpc.NewServer()
pb.RegisterKeyValueServer(s, &server{})
```
<sub>CNG p. 527</sub>

```go
lis, err := net.Listen("tcp", ":50051")
if err != nil {
    log.Fatalf("failed to listen: %v", err)
}
```
<sub>CNG p. 527</sub>

```go
if err := s.Serve(lis); err != nil {
    log.Fatalf("failed to serve: %v", err)
```
<sub>CNG p. 527</sub>

### Implementing the client

```go
conn, err := grpc.Dial("localhost:50051",
    grpc.WithInsecure(), grpc.WithBlock(), grpc.WithTimeout(time.Second))
if err != nil {
    log.Fatalf("did not connect: %v", err)
}
defer conn.Close()
```
<sub>CNG p. 531</sub>

- `client := pb.NewKeyValueClient(conn)`  <sub>CNG p. 531</sub>
- `value = strings.Join(os.Args[3:], " ")`  <sub>CNG p. 531</sub> — the CLI joins the remaining arguments into the value

```go
r, err := client.Get(ctx, &pb.GetRequest{Key: key})
if err != nil {
    log.Fatalf("could not get value for key %s:  %v\n", key, err)
}
log.Printf("Get %s returns: %s", key, r.Value)
```
<sub>CNG p. 531</sub>

- `_, err := client.Put(ctx, &pb.PutRequest{Key: key, Value: value})`  <sub>CNG p. 531</sub>

The generated client methods look like local calls, but every one of them takes a `ctx`. That is where deadlines and cancellation travel across the network.

### Timeouts for gRPC calls

> The grpc.WithTimeout option is deprecated and will eventually be remove  <sub>CNG p. 626</sub>

Instead, put the deadline in a context:

```go
conn, err := grpc.DialContext(ctx, serverAddr, opts...)
if err != nil {
    log.Fatalf(err)
}
defer conn.Close()
```
<sub>CNG p. 627</sub>

**Update since the book:** `grpc.Dial`, `DialContext`, `WithInsecure` and `WithBlock` are all deprecated now. Current code uses `grpc.NewClient(addr, grpc.WithTransportCredentials(insecure.NewCredentials()))`, which connects lazily, and sets a per-call deadline with `context.WithTimeout` on each RPC. (Also, `log.Fatalf(err)` doesn't compile as written: it needs a format string.) For TLS, see [[#TLS — HTTPS and gRPC over TLS|gRPC over TLS]].

---

## 22. Plug-ins

Go can load extra functionality at run time in two ways. The book uses a toy `Sayer` interface (`Says() string`) to show both.

### In-process — the plugin package

The standard `plugin` package loads a shared object built with a special build mode:

- `$ go build -buildmode=plugin -o duck/duck.so duck/duck.go`  <sub>CNG p. 544</sub>

- `func Open(path string) (*Plugin, error) {}`  <sub>CNG p. 540</sub>
- `func (p *Plugin) Lookup(symName string) (Symbol, error) {}`  <sub>CNG p. 540</sub>

`Lookup` returns a `plugin.Symbol`, which is an empty interface. Assert it to the type you expect, using the [[#Type assertions and any|comma-ok form]] so a mismatch doesn't panic:

```go
animal, ok := symbol.(Sayer)
if !ok {
    log.Fatal("that's not a Sayer")
}
// Now we can use our loaded plug-in!
fmt.Printf("A %s says: %q\n", name, animal.Says())
```
<sub>CNG p. 549</sub>

Strong caveats: it works only on Linux, FreeBSD and macOS, needs cgo, and the plug-in and host must be built with **exactly** the same Go version and dependency versions. Plug-ins can't be unloaded either. That's why most projects choose the RPC approach below.

### Out-of-process — HashiCorp's go-plugin over RPC

`github.com/hashicorp/go-plugin` (used by Terraform and Vault) runs each plug-in as a **separate process** and talks to it over RPC. A crash in a plug-in can't take the host down, and the two sides can be built independently.

Shared code defines a type that knows how to create both ends of the connection:

```go
type SayerPlugin struct {
    Impl Sayer
}

func (SayerPlugin) Client(b *plugin.MuxBroker, c *rpc.Client)
        (any, error) {
    return &SayerRPC{client: c}, nil
}

func (p *SayerPlugin) Server(*plugin.MuxBroker) (any, error) {
    return &SayerRPCServer{Impl: p.Impl}, nil
```
<sub>CNG p. 555</sub>

The client side implements `Sayer` by forwarding calls over `net/rpc`:

```go
type SayerRPC struct{ client *rpc.Client }

func (g *SayerRPC) Says() string {
    var resp string
    err := g.client.Call("Plugin.Says", new(any), &resp)
    if err != nil {
        panic(err)
    }
    return resp
```
<sub>CNG p. 555</sub>

The server side wraps the real implementation in the `net/rpc` method shape `(args, *reply) error`:

```go
type SayerRPCServer struct {
    Impl Sayer    // Impl contains our actual implementation
}

func (s *SayerRPCServer) Says(args any, resp *string) error {
    *resp = s.Impl.Says()
    return nil
}
```
<sub>CNG p. 557</sub>

A handshake stops the host from running a random binary as a plug-in, and stops a plug-in binary from being run directly by a user:

```go
var HandshakeConfig = plugin.HandshakeConfig{
    ProtocolVersion:  1,
    MagicCookieKey:   "BASIC_PLUGIN",
    MagicCookieValue: "hello",
}
```
<sub>CNG p. 556</sub>

The magic cookie is a usability check, **not** a security feature.

**The plug-in binary** implements the interface and serves it:

```go
type Duck struct{}

func (g *Duck) Says() string {
    return "Quack!"
}
```
<sub>CNG p. 558</sub>

```go
sayer := &Duck{}
// pluginMap is the map of plug-ins we can dispense.
var pluginMap = map[string]plugin.Plugin{
    "sayer": &commons.SayerPlugin{Impl: sayer},
```
<sub>CNG p. 558</sub>

```go
plugin.Serve(&plugin.ServeConfig{
    HandshakeConfig: handshakeConfig,
    Plugins:         pluginMap,
})
```
<sub>CNG p. 559</sub>

**The host** starts the plug-in process, connects to it, and *dispenses* the interface:

```go
var pluginMap = map[string]plugin.Plugin{
    "sayer": &commons.SayerPlugin{},
}
// Launch the plugin process!
client := plugin.NewClient(&plugin.ClientConfig{
    HandshakeConfig: commons.HandshakeConfig,
    Plugins:         pluginMap,
    Cmd:             exec.Command(module),
})
defer client.Kill()
// Connect to the plugin via RPC
rpcClient, err := client.Client()
if err != nil {
```
<sub>CNG p. 562</sub> <sub>CNG p. 562</sub>

(I highlighted this block twice; the first time stopped at `defer client.Kill()`.)

- `raw, err := rpcClient.Dispense("sayer")`  <sub>CNG p. 564</sub>

```go
sayer := raw.(commons.Sayer)
// Now we can use our loaded plug-in!
fmt.Printf("A %s says: %q\n", name, sayer.Says())
```
<sub>CNG p. 564</sub>

From the host's point of view, `sayer` is an ordinary interface value. Every call to it is actually an RPC to another process. `defer client.Kill()` makes sure the child process doesn't outlive the host. go-plugin also supports gRPC transport, which lets plug-ins be written in other languages.

---

## 23. Architecture and resilience patterns

### Hexagonal architecture (ports and adapters)

The book refactors its key-value service into a *core* that holds the business logic and knows nothing about HTTP or storage. The core talks to the outside world through interfaces (*ports*). Concrete *adapters* implement those interfaces: *driver* adapters (the REST or gRPC front end) call into the core, and *driven* adapters (the file or Postgres transaction log) are called by it. `main` wires them together:

> Makes the core application instance, into which it passes the driven components, and which it passes to the driver adapters.  <sub>CNG p. 572</sub>

This is dependency injection by hand, with no framework. It works naturally in Go because interfaces are [[#Implementing interfaces implicitly|satisfied implicitly]].

### Circuit breaker

When a downstream service keeps failing, stop calling it for a while instead of piling on more requests. Then let a trial request through to see whether it has recovered. The book's `Breaker` wraps a function of type `Circuit` (`func(context.Context) (string, error)`) and returns a function of the same type. State shared between calls lives in variables captured by the closure:

- `var last = time.Now()`  <sub>CNG p. 194</sub> — the time of the last attempt
- `var m sync.RWMutex`  <sub>CNG p. 194</sub>

Each call first takes a read lock, to check whether the circuit is open:

- `m.RLock()`  <sub>CNG p. 194</sub>

When the consecutive failures exceed the threshold, the retry time moves exponentially further away:

- `last.Add((2 << d) * time.Second)`  <sub>CNG p. 194</sub> — `d` is failures minus threshold, so the wait is 2 s, 4 s, 8 s, …
- `time.Now().After(shouldRetryAt)`  <sub>CNG p. 194</sub> — if this is still false, fail fast with "service unreachable"
- `m.RUnlock()`  <sub>CNG p. 194</sub> — release the read lock *before* calling the circuit, so slow calls don't hold it

After the call returns, the shared state is updated under the write lock:

- `m.Lock()`  <sub>CNG p. 194</sub>
- `defer m.Unlock()`  <sub>CNG p. 194</sub>

On success the failure count resets to 0; on failure it goes up. Note that the code reads the state, unlocks, calls, and then re-locks to write. That's fine for a breaker, because an occasional extra trial call during the race window does no harm. For production, see `github.com/sony/gobreaker`.

### Debounce

Collapse a burst of calls into one. *Function-first* debounce runs the first call and caches its result for the rest of the burst. *Function-last* waits until the calls stop and then runs once. The function-last version uses `time.AfterFunc`, which runs a function in its own goroutine after a delay:

```go
time.AfterFunc(d, func() {
    r, e := circuit(cctx)
    ch <- struct {
        result string
        err    error
    }{r, e}
})
```
<sub>CNG p. 206</sub>

The anonymous struct type avoids declaring a named result type just for one channel. `AfterFunc` returns a `*time.Timer`, so each new call in the burst can `Stop`/`Reset` it.

### Throttle (token-bucket rate limiting)

Allow at most *n* calls per time period. A bucket holds up to `max` tokens; each call uses one, and a ticker adds `refill` tokens every `d`. The refill goroutine has to start exactly once, the first time the throttled function is called:

- `var once sync.Once`  <sub>CNG p. 218</sub>
- `once.Do(func()`  <sub>CNG p. 218</sub>
- `ticker := time.NewTicker(d)`  <sub>CNG p. 218</sub>
- `defer ticker.Stop()`  <sub>CNG p. 218</sub> — stop the ticker when the goroutine exits (it exits on `<-ctx.Done()`)
- `case <-ticker.C:`  <sub>CNG p. 219</sub> — refill under the mutex, never above `max`

Note that the refill goroutine is tied to the context of the *first* call. If that context is cancelled, refills stop for everyone. In real code, prefer `golang.org/x/time/rate` (`rate.NewLimiter(r, burst)` with `Allow`/`Wait`), which is a well-tested token bucket.

### Sharding a map to reduce lock contention

A single `sync.RWMutex` around one big map becomes a bottleneck under load. Instead, split the data into *N* shards, each with its own lock, and pick the shard by hashing the key:

```go
str := reflect.ValueOf(key).String()  // Get string  representation of key
hash := fnv.New32a()                  // Get a hash  implementation
hash.Write([]byte(str))
```
<sub>CNG p. 251</sub>

- `int(hash.Sum32())`  <sub>CNG p. 251</sub> — then `% len(m)` gives the shard index

FNV-1a (`hash/fnv`) is fast and non-cryptographic, which is fine for distributing keys but not for security. Be careful with `reflect.ValueOf(key).String()`: for non-string keys it returns a placeholder such as `"<int Value>"`, so every int key would land in the *same* shard. `fmt.Sprint(key)` or a type-specific hash is safer. The book leaves extra methods as an exercise; I highlighted `Contains` (which appears in the [[#Efficient caching with an LRU cache|LRU cache]] API below as well). `sync.Map` is the standard-library alternative, tuned for keys that are written once and read many times.

### Efficient caching with an LRU cache

`github.com/hashicorp/golang-lru/v2` is a thread-safe, generic, fixed-size cache that evicts the least recently used entry:

```go
func New[K comparable, V any](size int) (*Cache[K, V], error) {}

// NewWithEvict creates an LRU cache with the given capacity  and also accepts
// an "eviction callback" function that's called when an  eviction occurs.
func NewWithEvict[K comparable, V any](size int,
    onEvicted func(key K, value V)) (*Cache[K, V], error) {}
```
<sub>CNG p. 443</sub>

The main methods:

- `) Add(`  <sub>CNG p. 444</sub> — `Add(key, value) bool`, which reports whether an eviction happened
- `Contains`  <sub>CNG p. 444</sub> — checks for a key *without* making it more recent
- `Get`  <sub>CNG p. 444</sub> — returns `(value, ok)` and marks the entry as recently used
- `Remove`  <sub>CNG p. 444</sub>

The book's example creates the cache in an `init` function:

- `func init() {`  <sub>CNG p. 445</sub>

With capacity 2, adding a third key evicts whichever key was used least recently, and the callback prints it. (Consider the [[#When an init function is fine (mistake 3)|init caveats]]; a constructor called from `main` is easier to test.)

### Load shedding

When a service is overloaded, rejecting some requests quickly is better than serving all of them slowly. Middleware wraps the real handler and returns 503 when the queue is too deep:

```go
func loadSheddingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // CurrentQueueDepth is fictional and for example  purposes only.
        if CurrentQueueDepth() > MaxQueueDepth {
            log.Println("load shedding engaged")
            http.Error(w,
                err.Error(),
                http.StatusServiceUnavailable)
            return
        }
        next.ServeHTTP(w, r)
```
<sub>CNG p. 604</sub>

- `r.Use(loadSheddingMiddleware)`  <sub>CNG p. 605</sub> — registers it on a gorilla/mux router for every route

The middleware signature, `func(http.Handler) http.Handler`, is the standard Go way to wrap handlers. Logging, auth, tracing ([[#Autoinstrumentation|otelhttp]]) and timeouts ([[#Never use the default client and server in production (mistake 81)|TimeoutHandler]]) all use it. (There's no `err` variable in scope in the snippet, so in practice you'd write a fixed message.)

### Retries with exponential backoff and jitter

Retrying immediately can overwhelm a service that is already struggling. Double the wait after each failure, up to a cap, and add randomness (*jitter*) so many clients don't all retry at the same moment:

- `jitter := rand.Int63n(int64(backoff * 3))`  <sub>CNG p. 613</sub>

In the book's loop the sleep is `base + jitter`, and `backoff` doubles each time (`backoff <<= 1`) until it reaches `cap`. Only retry **idempotent** operations, and stop when the request's context is cancelled.

> The addition of jitter to the example's backoff function is left as an exercise  <sub>CNG p. 616</sub>

(This refers to the backoff example in the circuit-breaker recap. The recipe above is the solution: add `rand.Int63n(...)` to each wait.)

### Health checks

The book describes three levels of health check:
1. **Reachability**: "the process is up and can answer HTTP". Cheap, but says little.
2. **Shallow**: also checks local resources the service needs (disk, memory, a writable temp directory).
3. **Deep**: also checks dependencies such as the database. This is risky, because one slow database can make every instance report itself unhealthy at once.

```go
func healthReachabilityHandler(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    w.Write([]byte("OK"))
})

func main() {
    r := mux.NewRouter()
    http.HandleFunc("/health", healthReachabilityHandler)
    log.Fatal(http.ListenAndServe(":8080", r))
}
```
<sub>CNG p. 650</sub>

(Bug in the snippet: the route is registered on `http.DefaultServeMux`, but the server is given `r`, so `/health` would return 404.) A shallow check that proves the disk is writable:

```go
tmpFile, err := os.CreateTemp(os.TempDir(), "shallow-")
if err != nil {
    http.Error(w, err.Error(), http.StatusServiceUnavailable)
    return
}
defer os.Remove(tmpFile.Name())
// Make sure that we can write to the file.
text := []byte("Check.")
if _, err = tmpFile.Write(text); err != nil {
```
<sub>CNG p. 652</sub>

(It should also `tmpFile.Close()`, or file descriptors leak.) In Kubernetes these map to **liveness** probes ("restart me if this fails") and **readiness** probes ("stop sending me traffic").

### Graceful shutdown with signals

When an orchestrator stops a container it sends **SIGTERM**, waits a grace period, then sends SIGKILL. A well-behaved service stops accepting new work, finishes requests that are in flight, releases resources and exits. Catching signals the classic way:

```go
c := make(chan os.Signal, 1)
// Relay incoming SIGTERM, SIGINT, and SIGQUIT signals to the  channel
signal.Notify(c, syscall.SIGTERM, syscall.SIGINT, syscall.SIGQUIT)
// Wait for a signal
<-c
```
<sub>CNG p. 661</sub>

The channel **must** be buffered, because `signal.Notify` doesn't block when sending. The modern form turns signals into context cancellation:

```go
func NotifyContext(parent context.Context, signals ...os.Signal)
    (context.Context, context.CancelFunc)
```
<sub>CNG p. 662</sub>

The book puts it all together. Within the "health" framing of the chapter (I highlighted the word):

- `health`  <sub>CNG p. 665</sub>

`main` gets a signal-aware context, creates the server, and registers cleanup:

- `server.RegisterOnShutdown(doCleanup)`  <sub>CNG p. 665</sub>
- `("/ready", handleReadiness(ct`  <sub>CNG p. 665</sub> — a readiness endpoint built from that context

```go
func handleReadiness(ctx context.Context) http.Handler {
    f := func(w http.ResponseWriter, r *http.Request) {
        select {
        case <-ctx.Done():
            w.WriteHeader(http.StatusServiceUnavailable)
        default:
            w.WriteHeader(http.StatusOK)
```
<sub>CNG p. 666</sub>

Once the signal arrives, readiness starts returning 503, so the load balancer stops routing traffic to this instance. Then:

- `if err := server.Shutdown(context.Background());`  <sub>CNG p. 666</sub>

`Shutdown` stops accepting new connections and waits for active requests to finish. Pass a context with a timeout rather than `context.Background()`, so a hung request can't block exit past the grace period. `ListenAndServe` returns `http.ErrServerClosed` immediately when `Shutdown` is called, so don't treat that as a failure.

---

## 24. Configuration

The twelve-factor rule: keep configuration (anything that changes between deployments) out of the code. The book covers three sources: environment variables, command-line flags and files. Viper combines all three.

### Environment variables

- `name := os.Getenv("NAME")`  <sub>CNG p. 405</sub>

`Getenv` returns `""` both when the variable is unset and when it is set to empty. `LookupEnv` distinguishes the two:

- `if val, ok := os.LookupEnv(key); ok {`  <sub>CNG p. 682</sub>

Never put secrets in code. Environment variables or a secret manager are the usual places for them (see [[#Token-based authentication with JWT|JWT signing keys]]).

### Command-line flags — the flag package

Each `flag.X` call defines a flag with a name, a default and a usage string, and returns a **pointer**:

- `strp := flag.String("string", "foo", "a string")`  <sub>CNG p. 684</sub>

```go
intp := flag.Int("number", 42, "an integer")
boolp := flag.Bool("boolean", false, "a boolean")
```
<sub>CNG p. 684</sub>

Nothing is parsed until you call `flag.Parse()`, and dereferencing before that gives the defaults:

- `flag.Parse()    // Print`  <sub>CNG p. 684</sub>

```go
fmt.Println("boolean:", *boolp)
fmt.Println("args:", flag.Args())
```
<sub>CNG p. 684</sub>

`flag.Args()` holds the positional arguments left after the flags. `-h` prints usage automatically. The `flag.StringVar(&s, …)` variants write into an existing variable instead of returning a pointer.

### Cobra — commands and subcommands

`github.com/spf13/cobra` (used by `kubectl`, `docker` and `hugo`) adds subcommands, POSIX-style short and long flags (`-n`/`--number`) and generated help:

```go
var rootCmd = &cobra.Command{
    Use:  "flags",
    Long: "A simple flags experimentation command, built with  Cobra.",
    Run:  flagsFunc,
```
<sub>CNG p. 687</sub>

```go
rootCmd.Flags().StringVarP(&strp, "string", "s", "foo", "a string")
rootCmd.Flags().IntVarP(&intp, "number", "n", 42, "an integer")
rootCmd.Flags().BoolVarP(&boolp, "boolean", "b", false, "a boolean")
```
<sub>CNG p. 687</sub>

The `…VarP` suffix means "bind to a variable" (`Var`) and "with a short alias" (`P`).

```go
func flagsFunc(cmd *cobra.Command, args []string) {
    fmt.Println("string:", strp)
    fmt.Println("integer:", intp)
    fmt.Println("boolean:", boolp)
```
<sub>CNG p. 687</sub>

```go
if err := rootCmd.Execute(); err != nil {
    fmt.Println(err)
    os.Exit(1)
```
<sub>CNG p. 688</sub>

Subcommands are just more commands attached to a parent:

- `Short: "Experiment with flags",`  <sub>CNG p. 691</sub> — the one-line description shown in the parent's help
- `rootCmd.AddCommand(flagsCmd)`  <sub>CNG p. 691</sub>

Now `cng flags -n 3` runs `flagsFunc`. Use `RunE` instead of `Run` to return errors rather than printing them yourself.

### Configuration files

JSON and YAML config files are just [[#Marshal and Unmarshal basics|`Unmarshal`]] into a struct, with [[#Struct field tags|tags]] controlling the key names.

### Watching for configuration changes

To reload configuration without restarting, either poll the file or subscribe to filesystem events.

**Polling with a content hash.** Hashing the content catches real changes even when timestamps are unreliable:

```go
file, err := os.Open(filepath)  // Open the file for  reading
if err != nil {
    return "", err
}
defer file.Close()              // Be sure to close your  file!
hash := sha256.New()            // Use the Hash in  crypto/sha256
if _, err := io.Copy(hash, file); err != nil {
    return "", err
}
sum := fmt.Sprintf("%x", hash.Sum(nil))
```
<sub>CNG p. 720</sub>

`hash.Hash` is an `io.Writer`, so `io.Copy` streams the file into it without loading it all into memory. The watcher goroutine checks every second:

```go
ticker := time.NewTicker(time.Second)
for range ticker.C {
    newhash, err := calculateFileHash(filepath)
```
<sub>CNG p. 721</sub>

When the hash differs, it sends the file name on a `changes` channel. (This goroutine has no exit condition, so in real code add one; see [[#Tickers and goroutines that never stop|tickers and goroutines that never stop]].)

**OS notifications with fsnotify.** This reacts immediately and doesn't poll:

```go
watcher, err := fsnotify.NewWatcher()         // Get an  fsnotify.Watcher
if err != nil {
    return nil, nil, err
```
<sub>CNG p. 723</sub>

- `err = watcher.Add(filepath)`  <sub>CNG p. 724</sub>

```go
for event := range watcher.Events {        // Range  over watcher events
    if event.Op&fsnotify.Write == fsnotify.Write {
        changes <- event.Name
```
<sub>CNG p. 724</sub>

`event.Op` is a bit mask, so `&` tests whether the Write bit is set (newer versions offer `event.Has(fsnotify.Write)`). Also read `watcher.Errors`. Many editors and Kubernetes ConfigMaps replace the file instead of writing to it, so it is often more reliable to watch the parent *directory*.

### Viper — one API for every source

`github.com/spf13/viper` merges configuration from several sources with a fixed precedence: explicit `Set` > flags > environment > config file > key/value store > defaults.

**Explicit values** (highest precedence):

```go
viper.Set("Verbose", true)
viper.Set("LogFile", LogFile)
```
<sub>CNG p. 726</sub>

**Flags.** Bind a Cobra (pflag) flag to a Viper key:

```go
rootCmd.Flags().IntP("number", "n", 42, "an integer")
viper.BindPFlag("number", rootCmd.Flags().Lookup("number"))
```
<sub>CNG p. 727</sub> <sub>CNG p. 727</sub>

- `n := viper.GetInt("number")`  <sub>CNG p. 728</sub>

**Environment variables:**

```go
viper.BindEnv("id")                     // Bind "id" to var  "ID"
viper.BindEnv("port", "SERVICE_PORT")   // Bind "port" to var  "SERVICE_PORT"
id := viper.GetInt("id")
id := viper.GetInt("port")
```
<sub>CNG p. 728</sub>

(The second `id :=` is a typo in the book and won't compile.) Environment values are read when you call `Get`, not when you bind:

```go
viper.BindEnv("id")            // Will be uppercased automatically
viper.SetDefault("id", "13")   // Default value is "13"
id1 := viper.GetInt("id")
fmt.Println(id1)               // 13
os.Setenv("ID", "50")          // Typically done outside of  the app!
id2 := viper.GetInt("id")
fmt.Println(id2)
```
<sub>CNG p. 405</sub>

- `viper.SetDefault("id", "13")`  <sub>CNG p. 734</sub> — defaults are the lowest-precedence fallback (highlighted again in the Viper section)

`GetInt` converts the string `"13"` for you. Viper is loosely typed, so a typo in a key silently returns the zero value. Calling `viper.Unmarshal(&cfg)` into a struct gives you type safety and one place to validate everything.

**Config files.** Viper searches several paths for a file with the given name:

```go
viper.SetConfigName("config")
// Optional if the config has a file extension
viper.SetConfigType("yaml")
viper.AddConfigPath("/etc/service/")
viper.AddConfigPath("$HOME/.service")
```
<sub>CNG p. 730</sub>

- `if err := viper.ReadInConfig(); err != nil {`  <sub>CNG p. 730</sub>

**Live reload** (built on fsnotify):

```go
viper.WatchConfig()
viper.OnConfigChange(func(e fsnotify.Event) {
    fmt.Println("Config file changed:", e.Name)
})
```
<sub>CNG p. 731</sub>

The callback runs on another goroutine, so guard any shared state it changes.

**Remote key/value stores** (etcd, Consul). Support is enabled with a [[#The blank identifier|blank import]]:

- `import _ "github.com/spf13/viper/remote"`  <sub>CNG p. 732</sub>

```go
viper.AddRemoteProvider("etcd", "http://127.0.0.1:4001","/config/service.json")
viper.SetConfigType("json")
err := viper.ReadRemoteConfig()
```
<sub>CNG p. 733</sub>

### Dynamic feature flags

The book's last iteration evaluates feature flags per request. An explicitly configured value wins; otherwise a registered function decides, for example based on the request:

- `viper.IsSet(flag)`  <sub>CNG p. 747</sub>

`IsSet` separates "configured as false" from "not configured", the same distinction as the [[#Map basics|comma-ok form]] and [[#Environment variables|`LookupEnv`]].

---

## 25. Observability — tracing, metrics and logging

*Observability* means being able to work out what is happening inside a running system from what it emits. The three standard signals are traces, metrics and logs. *Cloud Native Go* uses **OpenTelemetry** (OTel), the vendor-neutral standard, for traces and metrics, and the standard library's `log/slog` for logs.

### Tracing — exporters and the tracer provider

A *trace* follows one request through every service it touches. It is a tree of *spans*, where each span is one timed operation. Setup has three parts: exporters (where spans go), a tracer provider (which batches and sends them) and a global registration.

An exporter that prints spans to the console, handy while developing:

```go
stdExporter, err := stdouttrace.New(
    stdouttrace.WithPrettyPrint(),
)
```
<sub>CNG p. 776</sub>

An exporter that sends spans over OTLP/gRPC to a backend (Jaeger in the book; Tempo, Honeycomb and others accept OTLP too):

```go
otlpExporter, err := otlptracegrpc.New(
    context.Background(),
    otlptracegrpc.WithEndpoint(jaegerEndpoint),
    otlptracegrpc.WithInsecure(),
```
<sub>CNG p. 777</sub>

```go
tp := sdktrace.NewTracerProvider(
    sdktrace.WithResource(res),
    sdktrace.WithSyncer(stdExporter),
    sdktrace.WithSyncer(jaegerExporter),
```
<sub>CNG p. 780</sub>

`WithSyncer` exports every span synchronously as it ends, which is simple for demos but slow. In production, use `WithBatcher`. Call `tp.Shutdown(ctx)` on exit so buffered spans get flushed.

- `otel.SetTracerProvider(tp)`  <sub>CNG p. 781</sub>
- `gtp := otel.GetTracerProvider()`  <sub>CNG p. 781</sub>

Registering the provider globally lets libraries emit spans without you passing a provider through every layer.

### Spans

Get a named tracer (usually named after the package or service):

- `tr := otel.GetTracerProvider().Tracer("fibonacci")`  <sub>CNG p. 782</sub>

Start a span. It returns a new context that carries the span:

```go
ctx, sp := tr.Start(context.Background(), "main")
defer sp.End()
```
<sub>CNG p. 784</sub>

> It's significant that SomeFunction uses the Context value derived from the original Start call in main.  <sub>CNG p. 785</sub>

That's how parent-child relationships work: a span started from a context that already holds a span becomes its child. Pass `ctx` down, and the trace tree builds itself. Forgetting to pass the derived `ctx` gives you disconnected root spans. This is one more reason every function that does I/O should take a [[#14. Context|`context.Context`]].

### Span metadata — attributes, resources and events

**Attributes** are key/value pairs on a span. Set them when the span starts:

```go
trace.WithAttributes(
    attribute.String("greeting", "hello"),
    attribute.String("foo", "bar"),
```
<sub>CNG p. 786</sub>

or later, once the value is known:

- `span.SetAttributes(attribute.Int("answer", answer))`  <sub>CNG p. 787</sub>

**Resource attributes** describe the *process* emitting the telemetry (service name, version, host) and are attached to everything it emits. Use the semantic-convention keys so backends recognise them:

```go
resources := resource.NewWithAttributes(
    semconv.SchemaURL,
    semconv.ServiceName(serviceName),
    semconv.ServiceVersion(serviceVersion),
```
<sub>CNG p. 788</sub>

- `resources, err := resource.Merge(resource.Default(), resources)`  <sub>CNG p. 788</sub> — adds the SDK's defaults (SDK name and version, plus `OTEL_RESOURCE_ATTRIBUTES` from the environment)

**Events** are timestamped log lines inside a span:

> lock:
> `span.AddEvent("Acquiring mutex lock")`  <sub>CNG p. 789</sub>

Events can carry attributes too. My highlight here ran on into the start of the autoinstrumentation section:

> span.AddEvent("Canceled by external signal",    attribute.Int("pid", 1234),    attribute.String("signal", "SIGHUP"))Autoinstrumentation
> Autoinstrumentation, broadly, refers to instrumentation code that you didn't write. This is a useful feature that can spare you from a fair amount of unnecessary bookkeeping.
> OpenTelemetry supports autoinstrumentation through various wrappers and helper functions around many popular frameworks and libraries, including ones that we cover in this book, like net/http, gorilla/mux, and grpc.
> While using these functionalities doesn't free you from having to configure OpenTelemetry at startup, they do remove some of the effort associated with having to manage your traces.
> Autoinstrumenting net/http and gorilla/mux
> In OpenTelemetry v1.28.0, autoinstrumentation support for both the standard net/http library and gorilla/mux, both of which we first covered in Chapter 5 in the context of building a RESTful web service, is provided by  <sub>CNG p. 790</sub>

To record a failure on a span, use `span.RecordError(err)` together with `span.SetStatus(codes.Error, msg)`.

### Autoinstrumentation

Wrapping a handler with `otelhttp` creates a span for every request. It also reads incoming trace headers (W3C `traceparent`), so spans from different services join the same trace:

```go
http.Handle("/",
    otelhttp.NewHandler(http.HandlerFunc(helloGoHandler), "root"))
```
<sub>CNG p. 792</sub>

```go
r.Handle("/",
    otelhttp.NewHandler(http.HandlerFunc(helloGoHandler), "root"))
```
<sub>CNG p. 792</sub>

It's ordinary [[#Load shedding|middleware]], so it works the same with gorilla/mux. On the client side, `otelhttp.NewTransport(http.DefaultTransport)` adds the headers to outgoing requests. For gRPC, interceptors do the same job:

```go
s := grpc.NewServer(
    grpc.UnaryInterceptor(otelgrpc.UnaryServerInterceptor()),
    grpc.StreamInterceptor(otelgrpc.StreamServerInterceptor()),
)
pb.RegisterKeyValueServer(s, &server{})
```
<sub>CNG p. 795</sub>

(Newer `otelgrpc` versions replace the interceptors with `grpc.StatsHandler(otelgrpc.NewServerHandler())`.) Inside a handler, get the span the middleware created and add to it:

```go
ctx := req.Context()                    // Get the request Context
span := trace.SpanFromContext(ctx)
```
<sub>CNG p. 796</sub>

### Putting it together — the Fibonacci service

The book's demo service reads `n` from the query string:

- `req.URL.Query()["n"]`  <sub>CNG p. 800</sub>

`Query()` returns `url.Values` (`map[string][]string`) because a parameter can appear more than once. `Query().Get("n")` returns just the first value. Errors are recorded on the span *and* returned to the client:

```go
sp.SetStatus(codes.Error, msg)
http.Error(w, msg, http.StatusBadRequest)
```
<sub>CNG p. 800</sub>

- `strconv.Atoi(args[0])`  <sub>CNG p. 800</sub>

> take a minute to add support for  <sub>CNG p. 799</sub>

(The "extra credit" is adding context cancellation to the Fibonacci function: check `ctx.Done()` inside the loop.)

### Metrics with OpenTelemetry and Prometheus

Metrics are cheap numeric aggregates (counts, gauges, histograms) that you can graph and alert on.

> in May 2016, Prometheus joined the Cloud Native Computing Foundation as its second hosted project (after Kubernetes).  <sub>CNG p. 816</sub>

Prometheus *pulls*: it scrapes an HTTP endpoint on your service at regular intervals. OTel can feed it through a Prometheus exporter:

- `prometheus.New()`  <sub>CNG p. 821</sub>

```go
sdkmetric.NewMeterProvider(sdkmetric.WithReader(exporter))
// Set it as the global meter provider.
otel.SetMeterProvider(mp)
```
<sub>CNG p. 822</sub>

- `http.Handle("/metrics", promhttp.Handler())`  <sub>CNG p. 823</sub> — the endpoint Prometheus scrapes

Then get a meter and create *instruments*:

- `meter := otel.GetMeterProvider().Meter("fibonacci")`  <sub>CNG p. 826</sub>

```go
requests, err = meter.Int64Counter("fibonacci_requests_total",
    metric.WithDescription("Total number of Fibonacci requests."),
```
<sub>CNG p. 831</sub>

The Prometheus naming conventions: snake_case, a unit suffix such as `_bytes` or `_seconds`, and `_total` for counters.

**Synchronous instruments** record a value at the moment something happens, for example a counter incremented on each request:

```go
var attributes = []attribute.KeyValue{
    attribute.Key("application").String(serviceName),
    attribute.Key("container_id").String(os.Getenv("HOSTNAME")),
```
<sub>CNG p. 833</sub>

- `requests.Add(ctx, 1, metric.WithAttributes(attributes...))`  <sub>CNG p. 833</sub>

Keep attribute values low-cardinality. Every distinct combination of values creates a separate time series, so never use user IDs or raw URLs as attributes.

**Asynchronous (observable) instruments** are read through a callback each time metrics are collected. That suits values you sample rather than count, such as memory use (compare `runtime.ReadMemStats` in [[#Slices and memory leaks (mistake 26)|slices and memory leaks]]):

```go
var m runtime.MemStats
_, err = meter.Int64ObservableUpDownCounter(
    "fibonacci_memory_usage_bytes",
    metric.WithInt64Callback(
        func(_ context.Context, result metric.Int64Observer) error {
            runtime.ReadMemStats(&m)
            result.Observe(int64(m.Sys),
                metric.WithAttributes(attributes...))
            return nil
        }
    ),
    metric.WithDescription("Amount of memory used."),
```
<sub>CNG p. 837</sub>

```go
o.Observe(int64(runtime.NumGoroutine()),
    metric.WithAttributes(attributes...))
```
<sub>CNG p. 837</sub>

A goroutine count that keeps growing is the classic sign of a [[#Tickers and goroutines that never stop|goroutine leak]]. Note that `ReadMemStats` briefly stops the world, so don't call it at a high rate.

### The standard log package

The `log` package writes to stderr with a timestamp. Two families of helpers end the program:

> followed by a call to os.Exit(1):  <sub>CNG p. 855</sub>

That's `log.Fatal`, `Fatalf` and `Fatalln`. Deferred functions do **not** run (see [[#The error interface|`log.Fatal(err)`]]).

> followed by a call to panic:  <sub>CNG p. 855</sub>

That's `log.Panic` and friends: the stack unwinds and deferred functions run, and it can be [[#panic and recover (mistake 48)|recovered]].

Flags control the prefix on each line:

- `log.SetFlags(log.Ldate | log.Ltime | log.Lshortfile)`  <sub>CNG p. 856</sub>

`Lshortfile` adds `file.go:42` to each line. The flags are bits combined with `|`, just like [[#Opening files for appending|`os.O_*` flags]].

### Structured logging with log/slog

Go 1.21 added `log/slog`: leveled, structured logs as key/value pairs, which log pipelines can parse without regexes.

- `slog.Info("Hello, world!")`  <sub>CNG p. 858</sub>

Levels are just integers (`Debug` = -4, `Info` = 0, `Warn` = 4, `Error` = 8), so custom levels are possible:

- `slog.Log(context.TODO(), 2, "Hello, world!")`  <sub>CNG p. 860</sub>

The package-level functions use the default logger, and you can also use it explicitly:

```go
logger := slog.Default()
logger.Info("Hello, world!")
```
<sub>CNG p. 860</sub>

Attributes can be alternating keys and values:

- `slog.Info("Hello", "number", 3)`  <sub>CNG p. 861</sub>

or typed `slog.Attr` values. These are safer, because a missing value can't shift every following pair, and they allocate less:

- `slog.Info("Hello", slog.Int("number", 3))`  <sub>CNG p. 862</sub>

`With` returns a child logger that adds the given attributes to every message. Useful for per-request context:

```go
logger := slog.Default()
logger2 := logger.With("url", r.URL)
```
<sub>CNG p. 863</sub>

A *handler* decides the output format. Use the JSON handler for production log collectors:

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("Hello, world!", "number", 3)
```
<sub>CNG p. 865</sub>

Pass `&slog.HandlerOptions{Level: slog.LevelDebug}` to change the minimum level, and call `slog.SetDefault(logger)` to make it the default everywhere. `go vet` checks for mismatched key/value pairs.

> If you've never seen Charity Majors' blog, I recommend that you check it out immediately. It's one part genius plus one part experience, tied together with rainbows, cartoon unicorns, and a generous helping of rude language.  <sub>CNG p. 868</sub>

(Charity Majors co-founded Honeycomb and writes widely about observability; her blog is charity.wtf.)

---

## 26. Security

### Broken access control — limit what a file server can reach

```go
dir := http.Dir("/var/www/myapp/files/")    // Define the  allowed path
fs := http.FileServer(dir)                  // Get the  file server handler
http.Handle("/", fs)
```
<sub>CNG p. 882</sub>

`http.Dir` confines the server to one directory tree and rejects `..` path traversal. Never serve a directory that also holds config files or secrets. (The same `http.FileServer(http.Dir(...))` appears in the [[#When an init function is fine (mistake 3)|init example]].) Go 1.24's `os.Root` offers the same kind of traversal-safe access for your own file operations.

### Input validation and sanitisation

**Validate** input as it arrives: is it well-formed, within limits, the expected type? **Sanitise** or encode output for its destination: HTML, SQL, shell.

Check that text is valid UTF-8 before processing it (Go strings can hold [[#What a rune is (mistake 36)|arbitrary bytes]]):

> utf8.ValidString(string) or utf8.Valid([]byte)  <sub>CNG p. 889</sub>

**Double encoding.** Attackers hide payloads like `%253Cscript%253E` behind several layers of URL encoding, hoping that one layer of decoding gets past a filter and a later one turns them back into something dangerous. *Canonicalise* first: decode repeatedly until the value stops changing, with a cap on the number of rounds:

```go
if in, err = url.QueryUnescape(in); err != nil {
    return "", err
}
c
```
<sub>CNG p. 892</sub>

The surrounding loop runs while `in != prev` and fails after 10 rounds. Validate only the canonical form.

**HTML escaping:**

- `html.EscapeString`  <sub>CNG p. 900</sub>

> < , > , & , ', and ".  <sub>CNG p. 900</sub>

These are the only five characters it escapes. That is enough for HTML text and quoted attribute values, but not for JavaScript, CSS or URL contexts. For generating HTML, use `html/template`, which escapes automatically according to context. The reverse:

- `html.UnescapeString`  <sub>CNG p. 901</sub>

> It unescapes a larger range of entities than EscapeString escapes,  <sub>CNG p. 901</sub>

So `UnescapeString(EscapeString(s)) == s` always holds, but the reverse doesn't. For SQL, the answer is always [[#Executing statements and reading rows|placeholders]], never escaping by hand.

### Storing passwords with bcrypt

Never store passwords, even encrypted. Store a slow, salted hash. `golang.org/x/crypto/bcrypt`:

- `GenerateFromPassword(password []byte, cost int) ([]byte, error)`  <sub>CNG p. 913</sub>
- `CompareHashAndPassword(hashedPassword, password []byte) error`  <sub>CNG p. 914</sub>
- `bcrypt.DefaultCost)`  <sub>CNG p. 914</sub> — the cost is a log₂ work factor; the default is 10, so raise it as hardware gets faster

The salt is generated randomly and stored inside the output string, so you don't manage it separately. Comparison returns `nil` on a match. Bcrypt uses only the first 72 bytes of the password. Argon2id (`x/crypto/argon2`) is the modern recommendation.

### Token-based authentication with JWT

A JSON Web Token is `header.payload.signature`, each part base64url-encoded. The signature proves the token was issued by someone who holds the key and hasn't been changed:

> HMACSHA256(secret, base64UrlEncode(header) + "." +  base64UrlEncode(payload))  <sub>CNG p. 922</sub>

The payload is only encoded, **not encrypted**, so anyone can read it. Never put secrets in claims.

**Issuing a token** with `github.com/golang-jwt/jwt/v5`:

```go
claims := jwt.MapClaims{
    "iat":  issuedAt.Unix(),
    "exp":  expirationTime.Unix(),
    "name": username
```
<sub>CNG p. 924</sub>

- `token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)`  <sub>CNG p. 924</sub>
- `return token.SignedString(secret)`  <sub>CNG p. 925</sub> — the HMAC key comes from an environment variable, never from source code

In the login handler, the form has to be parsed before its fields are available:

- `if err := r.ParseForm();`  <sub>CNG p. 927</sub>

```go
username := r.Form.Get("username")
password := r.Form.Get("password")
```
<sub>CNG p. 927</sub>

After the password checks out (with [[#Storing passwords with bcrypt|bcrypt]]), the handler returns the token:

- `fmt.Fprint(w, tokenString)`  <sub>CNG p. 927</sub>

**Verifying a token.** Define your claims by [[#Composition with embedding|embedding]] the registered ones (`exp`, `iat`, `sub`, …):

```go
type CustomClaims struct {
    Name string `json:"name"`
    jwt.RegisteredClaims
}
```
<sub>CNG p. 929</sub>

The key function tells the parser which key to verify with:

```go
func keyFunc(token *jwt.Token) (any, error) {
    return secret, nil
}
```
<sub>CNG p. 929</sub>

This version accepts any algorithm. Real code should check `token.Method` (or pass `jwt.WithValidMethods([]string{"HS256"})`), so an attacker can't switch the algorithm.

- `token, err := jwt.ParseWithClaims(tokenString, &CustomClaims{}, keyFunc)`  <sub>CNG p. 930</sub> — checks the signature and `exp`
- `claims, ok := token.Claims.(*CustomClaims)`  <sub>CNG p. 930</sub> — a comma-ok type assertion
- `return claims, nil`  <sub>CNG p. 930</sub>

Clients send the token in the `Authorization` header:

```go
header := r.Header.Get("Authorization")
token := strings.TrimPrefix(header, "Bearer ")
```
<sub>CNG p. 930</sub>

`TrimPrefix`, not `TrimLeft` ([[#Trim functions (mistake 38)|the trim trap]]). If the result equals the original header, the prefix was missing, so reject the request with 401.

### TLS — HTTPS and gRPC over TLS

TLS needs a certificate and its private key, usually stored as PEM files:

- `cert.pem`  <sub>CNG p. 337</sub> — the certificate, which is public

> key.pem
> A private key, not to be shared  <sub>CNG p. 338</sub>

Serving HTTPS is a single call:

- `http.ListenAndServeTLS(":8080", "cert.pem", "key.pem", nil)`  <sub>CNG p. 340</sub>

In production, use `http.Server{TLSConfig: …}.ListenAndServeTLS` so the [[#Never use the default client and server in production (mistake 81)|timeouts]] apply, or use `golang.org/x/crypto/acme/autocert` for automatic Let's Encrypt certificates. For gRPC:

- `creds, err := credentials.NewServerTLSFromFile("cert.pem", "key.pem")`  <sub>CNG p. 935</sub>
- `s := grpc.NewServer(grpc.Creds(creds))`  <sub>CNG p. 935</sub>

Clients then use `grpc.WithTransportCredentials(credentials.NewClientTLSFromFile(...))` instead of insecure credentials.

### Cryptography — which packages to use

> most modern algorithms have been implemented under the supplemental golang.org/x/crypto packages. You should prefer those instead.  <sub>CNG p. 941</sub>

That covers bcrypt, argon2, chacha20poly1305 and ssh, among others. The standard library holds the core primitives (AES, SHA-2, RSA, ECDSA, Ed25519 and TLS). Never use MD5 or SHA-1 for security, and never write your own crypto.

### Symmetric encryption — AES-GCM

GCM is an *authenticated* mode: it encrypts the data and also detects tampering. The steps:

- `block, err := aes.NewCipher(key)`  <sub>CNG p. 945</sub> — the key must be 16, 24 or 32 bytes (AES-128/192/256)
- `gcm, err := cipher.NewGCM(block)`  <sub>CNG p. 946</sub>
- `nonce := make([]byte, gcm.NonceSize())`  <sub>CNG p. 946</sub> — filled from `crypto/rand`; a nonce must **never** be reused with the same key
- `ciphertext := gcm.Seal(nonce, nonce, plaintext, nil)`  <sub>CNG p. 946</sub>

Passing `nonce` as the first argument (`dst`) appends the ciphertext to the nonce, so the nonce travels at the front of the output. Decryption splits it off again:

- `nonce, cipherbytes := ciphertext[:nonceSize], ciphertext[nonceSize:]`  <sub>CNG p. 948</sub>
- `plaintext, err := gcm.Open(nil, nonce, cipherbytes, nil)`  <sub>CNG p. 948</sub> — returns an error if the data was changed in any way

Check `len(ciphertext) >= nonceSize` before slicing, or a short input panics.

### Asymmetric encryption — RSA-OAEP

- `rsa.GenerateKey(rand.Reader, bits)`  <sub>CNG p. 952</sub> — use 2048 bits at minimum, 3072 or more for long-term keys

Exporting keys to PEM:

```go
privBytes := x509.MarshalPKCS1PrivateKey(privateKey)
privPEM := pem.EncodeToMemory(
    &pem.Block{
```
<sub>CNG p. 953</sub>

```go
        Type:  "RSA PRIVATE KEY",
        Bytes: privBytes,
    })
pubBytes, _ := x509.MarshalPKIXPublicKey(publicKey)
pubPEM := pem.EncodeToMemory(
    &pem.Block{
        Type:  "RSA PUBLIC KEY",
        Bytes: pubBytes,
    })
```
<sub>CNG p. 954</sub>

(Strictly, PKIX-encoded public keys use the PEM type `"PUBLIC KEY"`; `"RSA PUBLIC KEY"` is the label for PKCS#1. Tools that check labels may reject the mismatch.)

```go
ciphertext, err := rsa.EncryptOAEP(
    sha256.New(), rand.Reader, publicKey, message, nil)
```
<sub>CNG p. 955</sub>

```go
plaintext, err := rsa.DecryptOAEP(
    sha256.New(), rand.Reader, privateKey, ciphertext, nil)
i
```
<sub>CNG p. 956</sub>

RSA can only encrypt messages smaller than the key size (minus the padding overhead). Real systems use *hybrid* encryption: encrypt the data with a random AES key, and encrypt only that key with RSA.

### Cryptographic randomness

```go
b := make([]byte, 10)
if _, err := rand.Read(b);
```
<sub>CNG p. 961</sub>

This is `crypto/rand`, not `math/rand`. Use it for keys, nonces, tokens and session IDs. `math/rand` is predictable and is meant for simulations and [[#Retries with exponential backoff and jitter|jitter]]. Since Go 1.24, `crypto/rand.Read` never returns an error, and `rand.Text()` generates secure random strings.

---

## 27. Tooling, documentation and build tags

### Deprecation comments (mistake 15)

A paragraph in a doc comment that starts with `Deprecated:` is recognised by `go doc`, IDEs and linters, which warn anyone who calls the function:

> Deprecated: This function uses a deprecated way to compute
> // the fastest path. Use ComputeFastestPath instea  <sub>p. 160</sub>

Always say what to use instead.

### Linters — catching shadowed variables (mistake 16)

Variable shadowing (`:=` inside an inner scope that silently creates a new variable) is a classic Go bug. `go vet` doesn't check for it by default, but you can plug in the `shadow` analyser:

- `go vet -vettool=$(which shadow)`  <sub>p. 165</sub>

(Install it first with `go install golang.org/x/tools/go/analysis/passes/shadow/cmd/shadow`.) In practice, `golangci-lint` bundles this check and many others.

### Modules

Every project starts with a module, whose path becomes the import prefix for its packages:

- `go mod init example.com/gorilla`  <sub>CNG p. 270</sub>

> go mod tidy
> go: finding mo  <sub>CNG p. 271</sub>

`go mod tidy` adds requirements for every package you import, removes unused ones, and updates `go.sum` (checksums for reproducible builds). Run it before committing.

### Static binaries for minimal containers

Go can produce a single statically linked binary that runs in an empty (`FROM scratch`) container image:

- `CGO_ENABLED=0 GOOS=linux go build -a -o kvs`  <sub>CNG p. 361</sub>

`CGO_ENABLED=0` stops it linking against the C library, and `GOOS`/`GOARCH` cross-compile from any machine. `-a` forces a full rebuild; it's rarely needed today. Adding `-ldflags="-s -w"` strips debug info and makes the binary smaller. To check the result:

> file kvs
> kvs: ELF 6  <sub>CNG p. 362</sub>

The output should report a "statically linked" 64-bit ELF executable. A `scratch` image has no CA certificates and no time zone data, so copy them in (or use `gcr.io/distroless/static`) if the service makes TLS calls or uses time zones. A **multi-stage** Dockerfile builds in a full `golang` image and copies only the binary into the final image. The book suggests adding a test stage as well:

> but I encourage you to try it for yourself.  <sub>CNG p. 367</sub>

### Build tags (mistake 82)

A `//go:build` line at the very top of a file (before `package`) decides whether the file is compiled:

- `//go:build foo`  <sub>p. 691</sub>

It replaced the older `// +build foo` syntax in Go 1.17. Tags take boolean expressions (`!`, `&&`, `||`). Tags are most useful for sorting tests into categories (see [[#Categorising tests (mistake 82)|Testing]]).

---

## 28. Testing

### Categorising tests (mistake 82)

**1. Build tags, per file.** Put `//go:build integration` in the integration test file:

- `t(t *testing.T) {`  <sub>p. 696</sub> *(the `TestInsert(t *testing.T)` test in that file)*

Such files run only when the tag is passed. Untagged files always run as well:

- `go test --tags=integration -v .`  <sub>p. 693</sub>

To run *only* the integration tests, mark the unit test files with a negated tag:

- `//go:build !integration`  <sub>p. 694</sub>

**2. Environment variables, per test.** Skip a test unless a variable is set:

```go
if os.Getenv("INTEGRATION") != "true" {
    t.Skip("skipping integration test")
}
```
<sub>p. 696</sub>

Unlike a tag, this makes the skip visible in the test output.

**3. Short mode, per test.** Mark slow tests so they can be skipped during quick local runs:

```go
if testing.Short() {
    t.Skip("skipping long-running test")
}
```
<sub>p. 697</sub>

- `% go test -short -v`  <sub>p. 698</sub>

### The race detector (mistake 83)

Run concurrent code under `go test -race`. It instruments memory accesses to catch data races, but only on code paths the tests actually execute. It is too expensive (memory and CPU) for production, so use it locally and in CI. To exclude a file containing tests that race on purpose:

- `//go:build !race`  <sub>p. 704</sub>

### Execution modes — parallel and shuffle (mistake 84)

Mark a test as parallel:

```go
func TestFoo(t *testing.T) {
    t.Parallel()
```
<sub>p. 706</sub>

Go runs all the sequential tests first, then the parallel ones together. At most `GOMAXPROCS` tests run at once by default. You can raise that limit for tests that mostly wait on I/O:

- `$ go test -parallel 16 .`  <sub>p. 708</sub>

Randomising the order exposes hidden dependencies between tests, such as shared state or ordering assumptions (Go 1.17+):

- `go test -shuffle=on -v .`  <sub>p. 709</sub>

With `-v`, the output prints the seed it used. Pass it back to reproduce a failure from CI:

- `go test -shuffle=1636399552801504000 -v .`  <sub>p. 710</sub>

### Table-driven tests (mistake 85)

Writing one test function per case repeats the same assertion over and over:

- `t.Errorf("got: %s", got)`  <sub>p. 712</sub>

Subtests let one test function hold many named cases:

```go
t.Run("subtest 2", func(t *testing.T) {
    if 2 != 2 {
        t.Error()
```
<sub>p. 715</sub>

A single subtest can be run by name. Spaces in the name become underscores:

- `go test -run=TestFoo/subtest_1 -v`  <sub>p. 716</sub>

The idiomatic table-driven form uses `map[string]struct{ input, expected string }`. Loop over the map and call `t.Run(name, …)` for each entry. Adding a case is then a single line.

### Don't sleep in tests (mistake 86)

A test that calls `time.Sleep` and then asserts is slow and flaky. It is better to retry the assertion with a bounded number of attempts:

```go
func assert(t *testing.T, assertion func() bool, maxRetry int, waitTime time.Duration) {
    for i := 0; i < maxRetry; i++ {
        if assertion() {
            return
        }
        time.Sleep(waitTime)
    }
    t.Fail()
}
```
<sub>p. 724</sub>

Better still, synchronise properly: have the code under test signal on a channel and wait for that. (Testify's `assert.Eventually` implements the retry pattern.)

### Make time injectable (mistake 87)

A test built on `time.Now()` with millisecond offsets fails at random on a slow CI machine:

- `t.Fatalf("expected %d, got %d", expected, len(got))`  <sub>p. 731</sub>

The fix is to give the type an unexported clock dependency (`now func() time.Time`), set to `time.Now` in the constructor. Tests then inject a fixed time:

- `return parseTime(t, "2020-01-01T12:00:00.06Z")`  <sub>p. 733</sub>

Passing the reference time as a parameter is an even simpler alternative. Avoid a package-level clock variable, because it breaks parallel tests.

### Testing utility packages (mistake 88)

**`httptest` for handlers.** Build a fake request, record the response, and assert on it:

- `req := httptest.NewRequest(http.MethodGet, "http://localhost", strings.NewReader("foo"))`  <sub>p. 739</sub>

```go
w := httptest.NewRecorder()
Handler(w, req)
```
<sub>p. 739</sub>

- `if got := w.Result().Header.Get("X-API-VERSION"); got != "1.0" {`  <sub>p. 739</sub>
- `body, _ := ioutil.ReadAll(wordy)`  <sub>p. 739</sub> *(the book's typo; it should read `w.Body`, and `io.ReadAll` replaces `ioutil.ReadAll` in modern Go)*
- `t.FailNow()`  <sub>p. 739</sub> *(stops the test when the status code isn't 200)*

**`httptest` for clients.** Start a real local HTTP server with a canned response, so no Docker mock is needed:

```go
srv := httptest.NewServer(
    http.HandlerFunc(
        func(w http.ResponseWriter, r *http.Request) {
            _, _ = w.Write([]byte(`{"duration": 314}`))
```
<sub>p. 741</sub>

- `defer srv.Close()`  <sub>p. 742</sub>
- `client.GetDuration(srv.URL, 51.551261, -0.1221146, 51.57, -0.13)`  <sub>p. 742</sub>

`srv.URL` is the server's local address. Your client code makes real HTTP calls to it.

**`iotest` for custom readers.** `iotest.TestReader` checks that an `io.Reader` implementation follows the interface contract (partial reads, EOF handling, …) and produces the expected bytes:

```go
iotest.TestReader(
    &LowerCaseReader{reader: strings.NewReader("aBcDeFgHiJ")},
    []byte("acegi"),
```
<sub>p. 744</sub>

The package also has readers for fault injection: `iotest.TimeoutReader`, `HalfReader`, `OneByteReader` and `ErrReader`.

### Other testing features (mistake 90)

**Coverage.**

- `$ go test -coverprofile=coverage.out ./...`  <sub>p. 771</sub>
- `go tool cover -html=coverage.out`  <sub>p. 771</sub>

By default, coverage counts only the package under test. To include code exercised by tests in *other* packages:

- `go test -coverpkg=./... -coverprofile=coverage.out ./...`  <sub>p. 772</sub>

**Black-box tests in a separate package.**

> In Go, all the files in a folder should belong to the same package, with only one exception: a test file can belong to a _test package.  <sub>p. 773</sub>

A test file in `package counter_test` can only use the exported API, so the tests check behaviour rather than internals and survive refactoring.

**Setup and teardown.** For per-test cleanup that a helper registers for you:

```go
t.Cleanup(func() {
    _ = db.Close()
})
```
<sub>p. 778</sub>

For per-package setup, define `TestMain`:

- `func TestMain(m *testing.M)`  <sub>p. 778</sub>
- `os.Exit(m.Run())`  <sub>p. 779</sub>

```go
func TestMain(m *testing.M) {
    setupMySQL()
    code := m.Run()
    teardownMySQL()
    os.Exit(code)
}
```
<sub>p. 779</sub>

---

## 29. Benchmarks (mistake 89)

### Anatomy of a benchmark

The signature is `func BenchmarkXxx(b *testing.B)`:

- `b *testing.B) {`  <sub>p. 749</sub>

Inside, the code under test runs in a loop:

- `< b.N`  <sub>p. 750</sub> *(i.e. `for i := 0; i < b.N; i++ { foo() }`)*

`b.N` starts at 1 and keeps growing until the benchmark runs for the target time, which defaults to 1 second:

- `go test -bench=.`  <sub>p. 750</sub>
- `$ go test -bench=. -benchtime=2s`  <sub>p. 751</sub>

(Go 1.24 added `for b.Loop() { … }`, which replaces the `b.N` loop and avoids several of the traps below.)

### Keep setup out of the measurement

Expensive setup *before* the loop:

- `b.ResetTimer()`  <sub>p. 752</sub>

`ResetTimer` zeroes the elapsed time and the allocation counters. For setup *inside* each iteration, pause the timer around it:

```go
b.StopTimer()
expensiveSetup()
b.StartTimer()
```
<sub>p. 753</sub>

### Don't trust a single run

Micro-benchmarks are noisy: CPU frequency scaling, caches, other processes. Run each benchmark several times:

- `$ go test -bench=. -count=10`  <sub>p. 757</sub>

Save the output to a file and analyse it with `benchstat` (`golang.org/x/perf/cmd/benchstat`). It reports the mean and the variation (for example `5.10ns ± 1%`) and can compare two runs.

Other traps from the same section: the compiler may optimise away a result that is never used (assign it to a package-level sink variable), and the [[#30. Performance and runtime internals|observer effect]], where CPU caches favour a benchmark that reuses the same data.

---

## 30. Performance and runtime internals

### CPU cache lines (mistake 91)

> A cache line is a contiguous memory segment of a fixed size, usually 64 bytes (8 int64 variables).  <sub>p. 788</sub>

When the CPU fetches one variable, it loads the whole 64-byte line around it (*spatial locality*). Practical consequences:
- iterating over contiguous memory, like a slice of values, is much faster than chasing pointers;
- a struct of slices can beat a slice of structs if you only read one field;
- *false sharing*: two goroutines writing to different variables on the **same** line slow each other down, which you fix with padding.

### Stack vs heap and escape analysis (mistake 95)

Each goroutine has its own stack, which grows as needed and is cleaned up automatically. Heap memory is shared and must be freed by the GC. Allocating on the stack is therefore far cheaper. The book stops the compiler from inlining a function so that its stack frame is visible in the example:

- `/go:noinline`  <sub>p. 843</sub> *(the `//go:noinline` directive)*

Benchmarks show heap allocations when you call:

- `d b.ReportAllocs(),`  <sub>p. 853</sub> *(i.e. `b.ReportAllocs()`, which reports B/op and allocs/op; only heap allocations are counted)*

A key insight from this section: passing a pointer to avoid a copy is **not** automatically faster. If the pointer makes the value escape to the heap, the allocation and the GC work can cost more than the copy. Choose values or pointers for what they *mean* (sharing vs copying) first, and only optimise after measuring.

To see the compiler's decisions about what escapes to the heap:

- `$ go build -gcflags "-m=2"`  <sub>p. 857</sub>

The typical causes of escape: a pointer returned up the call stack (sharing up), a value stored in a global or captured by a closure that outlives the function, a value too large for the stack, or a size unknown at compile time (for example `make([]T, n)` with a non-constant `n`).

### Reusing allocations with sync.Pool

From my notes. When a hot path keeps allocating the same kind of temporary object, such as a byte buffer per request, a `sync.Pool` can hand out recycled ones instead:

```go
var pool = sync.Pool{
	New: func() any {
		return make([]byte, 1024)
	},
}

func write(w io.Writer) {
	buffer := pool.Get().([]byte)
	buffer = buffer[:0] // important - resets the buffer
	defer pool.Put(buffer)

	getResponse(buffer)
	_, _ = w.Write(buffer)
}
```
<sub>my notes</sub>

(I added the comma after `New`'s closing brace, which the composite literal needs.) Things to know:
- The pool may drop objects at any GC. It's a cache of spare objects, not a fixed-size pool, so it can't hold connections or anything that needs closing.
- **Reset** an object before reusing it (`buffer[:0]`, `buf.Reset()`), because it still holds the previous user's data.
- Putting a plain `[]byte` into the pool allocates a small header each time it's stored as `any`, and `staticcheck` (SA6002) warns about this. Storing a pointer (`*[]byte`) or a `*bytes.Buffer` avoids it.
- Don't keep a reference after `Put`. Here `defer pool.Put(buffer)` runs after the write, which is correct, but if `getResponse` appends past the capacity, the grown slice is a different array from the one returned to the pool.
- Only use a pool where a profiler shows that allocation actually matters (see [[#29. Benchmarks (mistake 89)|benchmarks]] and `b.ReportAllocs()`).

### Profiling with pprof

From my notes. Importing `net/http/pprof` for its side effects ([[#The blank identifier|blank import]]) registers profiling handlers under `/debug/pprof/` on the default mux:

```go
import (
	// ...
	_ "net/http/pprof"
)
```
<sub>my notes</sub>

(Corrected from my original snippet: `import` takes parentheses, not braces.) Then serve the default mux, for example `go http.ListenAndServe("localhost:6060", nil)`, and inspect it with `go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30` for CPU or `…/heap` for memory. Other profiles: `goroutine` (handy for finding [[#Tickers and goroutines that never stop|leaked goroutines]]), `block`, `mutex` and `trace`. **Never expose these endpoints publicly.** They reveal internals and can be used to overload the server, so bind them to localhost or a separate admin port, not your main router. For tests and benchmarks, `go test -cpuprofile cpu.out -memprofile mem.out` gives the same data without a server.

---

## 31. Appendix — asides and exercises from *Cloud Native Go*

Highlights that don't fit a topic, kept for completeness.

> Isaac Gouy, The Computer Language Benchmarks Game website, June 20, 2023.  <sub>CNG p. 68</sub>

The source the book cites for its claim that Go's performance is close to C++ and Java and far ahead of interpreted languages.

> We'll leave the actual integration as an exercise for the reader.  <sub>CNG p. 315</sub>

Wiring the [[#The transaction log — an interface with two implementations|file transaction log]] into the PUT and DELETE handlers: call `WritePut`/`WriteDelete` after each successful change, and replay `ReadEvents` at startup.

> All of these would be impediments in production. I encourage you to take the time to consider—or even implement—solutions to one or more of these points.  <sub>CNG p. 316</sub>

The file logger's open issues: no `Close` and graceful flush, an unbounded log with no compaction, keys and values containing whitespace, and no encoding or versioning.

> As an exercise, you're encouraged to dive into the database/sql docs and think about how you might go about doing that.  <sub>CNG p. 326</sub>

Implementing `verifyTableExists` and `createTable`: a `SELECT` against `information_schema.tables` (or `to_regclass`), and a `CREATE TABLE IF NOT EXISTS` run with `db.Exec`.

> All of these would be (major) impediments in production. I encourage you to take the time to consider—or even implement—solutions to one or more of these points.  <sub>CNG p. 333</sub>

The Postgres logger's open issues include the same compaction and close concerns, plus connection credentials, schema migrations, and the fact that `Run` hides insert failures behind an error channel nobody may be reading.
