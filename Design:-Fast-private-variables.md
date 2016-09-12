At the moment, private (statically scoped) variables are broken and not faster than dynamic variables (see https://github.com/gerdstolpmann/omake/issues/43 for a description of the problems). We sketch here a new implementation fixing the problems.

Currently, the private variables are a map of bindings of values to symbols, and this map is passed on with the execution context. Functions remember the map of the definition time, and reset the current map of private variables every time the function is entered. This is semantically wrong, and because we have to update the (functional) map for every assignment it is also slow.

# Mutable stacked frames

The suggestion is to switch to a stack of mutable frames, where every frame is an array of fixed size. The array maps the array position to the current value. Essentially, this is the "usual" compiler strategy.

We define

```
type frame =
  { dparent : frame;
    sparent : frame;
    content : value array
  }
```

A frame is allocated when a function is entered. The `dparent` is the dynamic parent, i.e. the frame of the caller of the function. The `sparent` is the static parent, i.e. the current frame when the function was defined.

Note that we avoid option types for `dparent` and `sparent`. The root frame is

```
let rec root_frame =
  { dparent = root_frame;
    sparent = root_frame;
    content = [| |];
  }
```

# How private variables are referenced

A reference to a private variable is a pair `(p,k)` where `p` says how many static levels to ascend (= follow `sparent`) and `k` is the index in `content`.

We change `var_info` as follows:

```
type var_info =
   VarPrivate        of Lm_location.t * var * (* p: *) int * (* k: *) int
 | VarThis           of Lm_location.t * var
 | VarVirtual        of Lm_location.t * var
 | VarGlobal         of Lm_location.t * var

```

In `Omake_ast_ir` there is already a static analysis of the scopes. The `VarPrivate` generated there calculates the right `p` and `k` parameters.

**Caveat:** Note that `var_info` is then only valid in a certain scope. When a private variable is copied to another scope the parameters need to be updated.

# How private variables are updated

All scopes of a function share the same frame, but the variables with the same names use different array indices. Example:

```
f() =
    private.x = foo               # index 0
    section
        x = bar                   # index 1
```

The `export` directive (which is still necessary) copies the variables within the same frame:

```
f() =
    private.x = foo               # index 0
    section
        x = bar                   # index 1
        export x                  # copy index 1 to index 0
```
