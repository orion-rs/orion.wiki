This section explains some design related topics of Orion and how Orion is built.


### Types
The types that Orion uses have mostly been based upon
how [sodiumoxide](https://github.com/sodiumoxide/sodiumoxide) and [Mundane](https://github.com/google/mundane) use types.

Types are used extensively in the high-level API and this section gives an overview of how a type that could hold sensitive data might be implemented.

#### Opaque types
Orion uses the same approach to opaque types as those [described by Mundane](https://github.com/google/mundane/blob/master/DESIGN.md#opaque-types). Types are represented through a struct, where data is kept in a private field to limit access.

Specifically, throughout the entire crate, a type `SecretKey = Secret<T>` is implemented generically over algorithm-specific marker types. These hold internal and generic `data`-types, which are only accessible from the methods and traits that `Secret<T>` implements.

#### Traits
Several traits are important to implement when a type is holding sensitive data or otherwise needs extra protection, to avoid a user accidentally misusing it. These are the traits that the `SecretKey` in the high-level API implements:

- `Drop`: This trait is the `Secret`'s destructor. As soon as it goes out of scope, `Drop` zeroes out the sensitive data located in the field `value` of `SecretKey`. Relevant information on this [in the Security section](https://github.com/orion-rs/orion/wiki/Security). Due to missings guarantees in zeroing stack-value, the zeroization is default (opt-out) feature, but the `Drop` impl remains regardless.

- `PartialEq`: This trait is implemented for `Secret` to ensure that, whenever `Secret` is compared with another object of that type, the comparison will happen in constant-time. As such, if someone were to unknowingly try to insecurely compare, for example, two authentication tags: `A == B`, this would not result in a timing vulnerability. This is mainly implemented for misuse-resistance, as most modules already provide a secure verification function.

- `Debug`: This trait is implemented in a way that makes it much harder for sensitive data in `Secret` to be leaked into logs. Should someone try to print the data contained in `Secret`, it would display `Secret {***OMITTED***}` instead of the actual data in the `data` field.


#### Functions and interfaces

The functions presented here are what aim to give the minimum amount of access to `Secret`, while still offering all the functionality one might need.

These are the functions that the `Secret` in the high-level API implements:

- `try_from()`: This lets the user initialize a `Secret<T>` object from a slice passed to this function. Orion does not zero out the source slice, and a user of Orion would have to take care of that themselves.

- `unprotected_as_ref::<V>()`: This function returns the data in the `data` field of `Secret<T>` as a reference of `V`. It is called unprotected because a user could copy the returned byte slice and save it elsewhere, without any of the protections that `Secret` offers. The documentation warns about the use of this and the name has been selected to hopefully nudge users towards not using this function, unless strictly necessary.

- `len()`: A simple function that returns the length of the data contained in the `data` field of `Secret`.

- `generate()`: This lets a user initialize a `Secret<T>` object by generating it using a CSPRNG. This is implemented both for `Secret<T>` and `Public<T>`, where it is safe to do so. That is, any type implementing `GenerateSecret`/`GeneratePublic`.

### Errors

Orion's approach to error-handling has been taken directly from [*ring*](https://github.com/briansmith/ring). By using an opaque error type we avoid leaking sensitive information as much as possible.

Most of the time an error is returned, the cause of this will also be rather obvious to the user. Situations like trying to finalize a streaming state twice without resetting it first, using invalid key sizes, etc. This is another reason as to why a single error type approach is used.

Extensive documentation of error-cases and doc-examples are prioritized to make up for the opaque errors.