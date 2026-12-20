# collections

Stack, queue, and set for [NEXA](https://github.com/NEXA-New-Language/nexa),
for Int and String elements, built on plain arrays.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
nexa add collections
```

```nexa
import collections

var s = stack_new()
s = stack_push(s, 10)
s = stack_push(s, 20)
print(stack_peek(s))   // 20
s = stack_pop(s)

var tags = set_new_string()
tags = set_add_string(tags, "ui")
print(set_contains_string(tags, "ui"))   // true
```

`import collections` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

Each collection is a plain array: `len(s)` is the size. Unsuffixed
actions take Int elements, `_string` actions take String elements.

**Operations return a new collection — reassign the result**
(`s = stack_push(s, v)`). In NEXA, `append`/`remove_at` on an array
parameter do not propagate back to the caller's array, so a mutating
push would silently do nothing; returning the new array is the honest
shape. `stack_pop` / `queue_dequeue` return the collection without
the removed element — read the value with `stack_peek` /
`queue_peek` first.

| Collection | Actions |
| --- | --- |
| Stack | `stack_new`, `stack_push`, `stack_pop`, `stack_peek` (+`_string`) |
| Queue | `queue_new`, `queue_enqueue`, `queue_dequeue`, `queue_peek` (+`_string`) |
| Set | `set_new`, `set_add`, `set_contains`, `set_remove`, `set_to_array` (+`_string`) |

`coll_self_check()` smoke-tests the package. `coll_copy` /
`coll_copy_string` are the array-copy helpers used internally.

## Failure behavior and honest limits

- **No encapsulation**: a collection is a plain array, so direct
  mutation (`s[0] = ...`, `append(s, ...)`) can break set invariants.
  NEXA has no classes or private fields yet.
- **O(n) per operation**: every operation copies the array (and set
  lookup is linear search). Fine for UI-sized data; not for large data.
- **Forgetting the reassignment does nothing**: `stack_push(s, 10)`
  alone leaves `s` unchanged.
- **No map/dictionary** and no Float elements (Float equality is
  exact, which makes Float sets a trap).
- Pop / dequeue / peek on an empty collection abort via assert.

## Development

```sh
nexa check   # type/syntax check of the library itself
nexa test    # assert-based tests in tests/test_collections.nexa
```

Verified against NEXA 1.7.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
