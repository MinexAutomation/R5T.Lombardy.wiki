Taking two path parts and combining them into a single path part is the fundamental path operation. This operation is more difficult that it might appear at first glance. Combining two path parts might require:

* Determining an appropriate directory separator to use if none is specified.
* Resolving the resulting path.

The combine API has:

---
`CombineTwoUnresolvedUnchecked(string directorySeparator, string path1, string path2)`

This is literally just string concatenation. Useful as a base method to call after checking and manipulating (ensuring) has been done, and for conceptual clarity when required. Unchecked: 1) the directory separator is not checked for whether it is one of the valid directory separators, 2) the first path is not checked to be non-directory indicated, 3) the second path is not checked to be non root-indicated.

The resulting path is not resolved.

Note the method name is qualified with "-Two" to allow later params array methods to be the default. This naming complexity is required to allow distinguishing between different "stringly"-typed values, like directory separator and paths. Strongly-typed versions of these methods would not share this naming difficulty.

---
`CombineTwoUnresolvedSimple(string directorySeparator, string path1, string path2)`

This performs checks, but does not ensure that the checked conditions are met, and instead throws an exception. Checked: 1) the directory separator is checked to be an actual directory separator 2) the first path is checked to be non-directory indicated, 3) the second path is checked to be non root-indicated. Simple: 1) an exception is thrown if the directory separator is not one of the valid directory separators, 2) an exception is thrown if first path is not non-directory indicated, 3) an exception is thrown if the second path is non-root indicated.

The resulting path is not resolved.

Note the method name is qualified with "-Two" to allow later params array methods to be the default.

---
`CombineTwoUnresolved(string directorySeparator, string path1, string path2)`

This checks that the directory separator is one of the valid directory separator values, and throws an exception if not. This ensures (checks and manipulates in case of failure) that 1) the first path is not directory-indicated, and 2) the second path is not root-indicated. These properties are ensured to avoid creating paths with double- or triple-consecutive directory separators (corresponding to one or two empty directory name values).

The resulting path is not resolved.

Note the method name is qualified with "-Two" to allow later params array methods to be the default.

---
`CombineUnresolved(string directorySeparator, params string[] paths)`

Performs the same operation as `CombineUnresolved(...)`, but allows an expandable parameters array of paths.

---
`CombineTwo(string directorySeparator, string path1, string path2)`

The performs the same checks and manipulations as the `CombineUnresolved(...)` method, but then also resolves the output path.

Note the method name is qualified with "-Two" to allow later params array methods to be the default.

---
`Combine(string directorySeparator, params string[] paths)`

---
`CombineTwo(string path1, string path2)`

Note the method name is qualified with "-Two" to allow later params array methods to be the default.

---
`Combine(params string[] paths)`

This is the gold-standard method.

