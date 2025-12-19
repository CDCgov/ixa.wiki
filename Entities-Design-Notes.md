# Notes about `Entity` Implementation

## ToDo

A few chores have been kicked down the street.

- [ ] Check whether processing property change events in `Context::set_property` justifies use of `small_vec` or similar to prevent allocation of a `Vec`.
- [ ] Add `Property<E: Entity>::hash_value()`  in preparation for indexes
- [ ] Make a decision either way about `unsafe` in `entity::entity_store::get_entity_metadata_static`.
- [ ] Make a decision either way about `unsafe` in `entity::property_store::get_property_metadata_static`.
- [ ] `define_derived_property!` Macro rough edges:
  - [ ] allow omitting empty global properties list
  - [ ] Minimize or eliminate "type annotations needed"; rustc isn't good at inferring types for closures, which is how we supply function implementation to the macro. There are alternative patterns (e.g. [passing name to macro](https://stackoverflow.com/questions/50318744/creating-environment-for-closure-in-a-macro-in-rust))
  - [ ] `define_property` macro in case of no default AND not required, link to docs, more descriptive error message—also, emit generated code so there isn't a long list of unrelated errors.

## Updating dependents during `set_property`

When a non-derived property is updated, all (derived) properties that depend on it need to be updated:

1. Their index needs to be updated
2. A property change event needs to be emitted

The property being set is completely known, while the dependents are completely type erased (represented by their index).

Several things make this process annoying:

- The entity type is known unambiguously, but we store properties with the entity type erased, which makes passing the `EntityId<Entity>` to the dependent annoying.
- The both the old value and the new value of the dependent need to be computed, which involves looking up the values of their dependencies, which requires (immutable) access to not just the `PropertyStore` but the `Context` (in order to fetch global properties as well).
  - ...which means we need immutable access to some parts of the `PropertyStore` (to look up dependencies) while we mutate other parts of the `PropertyStore` (to update the index)
  - ...which means we need to do potentially a lot of potentially redundant property lookups of values

Mechanism to update



## `smallbox` Optimization Opportunities

The allocation within `Context::set_property` and related methods is really unfortunate. The [`smallbox`](https://crates.io/crates/smallbox) is like `Box` but stores small enough values inline. (Similarly for the `smallvec` crate.) We should check if it's worth doing.

Issue [#624](https://github.com/CDCgov/ixa/issues/624).

## Initialization / Registration of Properties

We still have a problem with initialization / registration of properties.

To store properties, we use a `Vec<OnceCell<Box<dyn Any>>>`; the `OnceCell` is used because we don't want to bother initializing anything for properties that are never used. Only when client code attempts to actually _use_ a property is the `OnceCell` initialized.

Except what if the property is derived? It might never be used by client code, but if its dependencies change, internally ixa needs to emit a change event for the property, which means (at minimum) computing the value of the property.

- Our current implementation calls `register_property` _everywhere_ we need the property to exist. This effectively initializes all _dependents_ of a property whenever a property is initialized.

What does it mean to "register" / "initialize" a property?

1. Creation of a `StoredPeopleProperties` object (but *not* allocation of backing vector)
2. Determination of `is_required` (by virtue of (1))
3. Determination of dependencies and dependents
4. Creation of `Index` object (but not allocation of storage for nor computation of index)
5. Determination of `is_indexed` (by virtue of (4))

Observations:

- Indexing is always deferred to the first query.
- Allocation of storage is always done on an as-needed basis.
- A property must be _explicitly_ set as indexed, so (5) only actually sets the default `is_indexed` to `false`. It doesn't actually do anything. In fact, (4) is just a convenience.
- (1) and (4) are partly about instantiating a mechanism that can perform functions on behalf of the (typed) property in a type-erased way.

Let's tease out registration/initialization that is independent of a particular `Context` instance vs. registration / initialization that is `Context`-specific.

Solution so far:

- We collect metadata via ctors before `main()`, computing
  - Property Dependents (NOT dependencies, which are known statically)
  - List of properties associated with each entity
  - List of _required_ properties associated with each entity
  - An `index` for each property which we use for fast lookup.
  - Storing a constructor (function pointer) that knows how to construct a `Box<PropertyValueStoreCore<E, P>>` type-erased as a `Box<dyn Any>`.

My strategy has been to put implementation that depends on knowledge of types in `Box<PropertyValueStore<E>>`. In `set_value` I can then look up the relevant `PropertyValueStore<E>` and call the method. So far this has made a lot of sense, because the implementation generally requires access to data stored in the underlying `PropertyValueStoreCore<E, P>`. But if it's implementation that doesn't depend on the data in the `PropertyValueStoreCore<E, P>`, maybe the function pointer should live somewhere else?



## Registry pattern

Should we replace all uses of `TypeId` with `RegisteredItem::index()`?

- `entity::entity_store::ENTITY_METADATA` maps `TypeId` to the typle `(Vec<TypeId>, Vec<TypeId>)`: the entity `TypeId` is mapped to lists of `Property<E>` `TypeId`s.

  This makes sense, because the use case is checking that a `PropertyList` contains all required properties, so we're checking equality of types.

- `entity::property_store::PROPERTY_METADATA` maps `usize` to `Vec<usize>`: the `Property::index()` is mapped to a vector containing the  `Property::index()`'s of all of that property's dependents.

  This makes sense, because the use case is looking up the properties in the property store, and they are addressable via the index.

## Integration with `Context`

### API on `Context`

Should `add_entity<E: Entity>` return a `Result<EntityId<E>, IxaError>`? Right now it fails only if `InitializationList` is invalid.

```rust
pub fn add_entity<E: Entity, PL: PropertyList<E>>(&mut self, property_list: PL) -> Result<EntityId<E>, IxaError>;
```

- Makes sense to return a `Result` if we let user add an entity, say, at debug console or via web API.
- Makes sense to just panic if we only care about calling the method from client code directly.


### Should `EntityStore` / `PropertyStore` be fields of `Context`?

Arguments for making the `EntityStore` and `PropertyStore` fields of `Context`:

- Not every subsystem cares about entities/properties, but a _lot_ of them do.
  (`PluginContext` defines the minimal interface all `DataPlugin`s can assume exists. Half
  of the trait extension constraints in `PluginContext` are related to `PeopleContext`.)
- Accesses to these stores are often in the hottest paths / tightest loops,
  which recommends minimizing indirection (one fewer pointer dereference)

Arguments against making the `EntityStore` and `PropertyStore` fields of `Context`:

- Historically the only intrinsic properties and functions of the concrete `Context` type is
  managing the timeline (events and plans). All other functionality is (was) provided by plugins.
  Adding entities (`EntityStore` and `PropertyStore`) to `Context` expands its responsibilities
  from "events that happen in time" to also include "state of the world". Philosophically, one
  could argue this violates the "separation of concerns" / "single responsibility" principle.
  (Counterargument: A good software engineer is not constrained by rules of thumb.)
- Is the indirection required for accessing a `DataPlugin` even measurable?


## Types

### `struct EntityId<E: Entity>(usize, PhantomData<E>)`

- The entity ID should know the `Entity` type so that a `PersonId` can't be used as a `SettingId`.
- The original `PersonId` type is opaque–it cannot be created or destructured outside of the `ixa` crate.  To achieve the same thing, we do this: `EntityId<E: Entity>(usize, PhantomData<E>)`
- `Entity` cannot store the entity count, because we don't want client code to be able to create a new entity (or modify the entity count), and the `Entity` types are implemented in client code. So we store the entity count in the `EntityStore`.

## Properties

### Visibility of fields

Right now I just make all fields of properties defined with `define_property` (and related macros) `pub` to simplify parsing. But we could instead let the user specify visibility of fields.

Related: Default visibility of synthesized types. Right now I make `Entity` and `Property<Entity>` types `pub`. We could let the user specify.

### What should the default display implementation be for synthesized property newtypes?

Right now, something like `define_property!(struct Age(u8), Person, is_required=true)` generates a default string implementation using `format!("{:?}", self)`. But we special-case new types that just wrap an `Option<T>`:

```rust
define_property!(struct Vaccine(Option<u32>), Person, default_const=None);
let no_vaccine = Vaccine(None);
no_vaccine.get_display(); // "None"
let some_vaccine = Vaccine(Some(11));
some_vaccine.get_display(); // "Vaccine(11)"
```

An alternative is to unwrap every type for display:

```rust
define_property!(struct Age(u8), Person, is_required=true);
let age = Age(14);
age.get_display(); // "14"
```

The wrapped `Option<T>` case becomes

```rust
define_property!(struct Vaccine(Option<u32>), Person, default_const=None);
let no_vaccine = Vaccine(None);
no_vaccine.get_display(); // "None"
let some_vaccine = Vaccine(Some(11));
some_vaccine.get_display(); // "11"
```

The downside to this scheme is that `Age(11)` prints the same as `Vaccine(Some(11))`.

As currently implemented, client code can supply their own `display_impl`:

```rust
define_property!(
  struct Height(u8),
  Person,
  is_required=true,
  display_impl = |val: &Height| {
    let feet = val.0 / 12;
    let inches = val.0 - 12*feet;
    format!("{}' {}\"", feet, inches)
  }
);
```



### Required versus Explicit

Originally it appears we assumed that it is not possible to have a non-required property without a default value. (I think we just let an internal `unwrap` fail.) Should we enforce this in the macro implementations? (Related to the next section as well.)

Right now we store: `Vec<Option<Property>>`

But maybe we should only store: `Vec<Property>`

If the value is allowed to be not set, it should be an `Option<Property>`. The difference is, do we enforce this at the API level, or do we make client code deal with it?

### Semantics of Property Change

- If you try to set a property to the value it already has, is a property change event emitted? (Previously, yes.)
- If you try to set an unset property to its default value, is a property change event emitted? (Previously, yes.)

I think we emit a property change even unconditionally, *because it was hard to keep track of whether derived properties actually changed value* due to type erasure.  And since we emit an event for derived properties, we also do so for non-derived properties.

EDIT: There doesn't seem to be strong opinions about this either way, but there's consensus that it's not much of a burden on client code to do a check. Because a change event already isn't reporting on the instantaneous state of the world but rather a report of a particular transaction, it's already incumbant on client code to check whether the event is actionable.

See `PropertyValueStore::replace()`.

Also: Previously, it appears we assumed that it is not possible to have a non-required property without a default
value.

## General Stuff

### Internal checks

There are several places in `ixa` internals where we have checks for
things that should never happen unless there's a bug _in ixa itself_. These
checks could be conditionally removed depending on the build profile:

```rust
#[inline(always)]
fn expect_debug_only<T>(opt: Option<T>, msg: &str) -> T {
    if cfg!(debug_assertions) {
        opt.expect(msg)
    } else {
        unsafe { opt.unwrap_unchecked() }
    }
}

// or the plain vanilla inline version:
let value = if cfg!(debug_assertions) {
  property_store
          .get(entity_id)
          .expect("getting a property value with \"constant\" initialization should never fail")
} else {
  unsafe { property_store.get(entity_id).unwrap_unchecked() }
};
```

The actual performance impact of this is probably negligible. It
might be worth running some experiments to see if it's worth it.

### `define_rng!` macro

We have this "`rng_name_duplication_guard_`" thing that I don't understand. Some research shows it was a pre-Rust 2018 hack to prevent global singletons with the same name.

- It doesn't work anymore (maybe?).
- Why not have RNGs with the same name?
- The macro makes the RNG private, so it's not accessible outside of the module anyway.

Alternatives (that I am also suspicious of):

1. Just remove it. We trust client code to know how to refer to the correct symbol in other places.
2. "private trait" trick:

```rust
$crate::paste::paste! {
    trait [<__rng_guard_ $random_id>] {}
    impl [<__rng_guard_ $random_id>] for () {}
}
```

3. unique `const` generic:

```rust
struct __RngNameDupGuard<const NAME: &'static str>;
type _ = __RngNameDupGuard<{ stringify!($random_id) }>;
```

### Visibility of Synthesized types

We synthesize these types with macros _without_ a `pub` visibility (or any other visibility).

- `DataPlugin`
- RNGs
- `Entity`
- `Property<E: Entity>`

### Floating point property values

Floating point property values are annoying, because the primitive `f64`  value does not implement `Hash` or `Eq`. We get around this by using the hash of the serialization of the value, `hash_serialized_128`, and we compare the 128 bit hash when we need equality.

But for most use cases we don't need—or even want—to use an `f64`. Instead, we want a finite real number. For these cases we should be using something like the [`decorum`](https://crates.io/crates/decorum) crate, which offers the [Real](https://docs.rs/decorum/0.4.0/decorum/type.Real.html) type and [ExtendedReal](https://docs.rs/decorum/0.4.0/decorum/type.ExtendedReal.html) type.

I still think we should use `hash_serialized_128`, because it gives us the power to compute the same hash for an array of serialized values and a tuple of those same values, which allows us to query multi-properties dynamically (potentially from the debug console or web API). The performance penalty seems to be not very high.