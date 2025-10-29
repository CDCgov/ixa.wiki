# Notes about entities

## `Entity` Registry (Specific) vs. Registered "Items" (Generic)

### Different ways to structure the data storage, API

1. We could have a single registry for all *widgets* that want to have the same semantics: ownership, plugin-style type discovery, initialization, and access control. This is basically what `DataPlugin`s are.
    - Everything that is lazily initialized and that has whatever the access semantics we decide entities have is stored in the same widget registry.
    - Unifies the storage and access for `DataPlugins`, `Entities`, possibly `Properties`--potentially lots of disparate categories of objects.
    - Minimizes lines of code, API
2. Have separate registries for each category of object.
    - Different public API for different categories of objects
    - If we want to change the storage / ownership / access semantics for a category of objects, it's already distinguished from other categories and has its own API.
    - Examples of different access/ownership/initialization:
        - `WidgetStore` can itself live in a `RefCell`
        - `GagetStore` holds a vector of `RefCell<Gadget>`s
        - `SprocketStore` holds a vector of `RefCell<OnceCell<Sprocket>>`s (instances are lazily initialized, each have their own `RefCell` for interior mutability)
        - `BlodgetStore` just holds a regular vector of `Blodget`s (instances all initialized when the `BlodgetStore` is created)

In my PoC implementation, I went with the second approach. Semantically, though, its the same thing as we already do with `DataPlugins`.

### Semantic Dimensions for `Widget`s and `WidgetStore`s

- **initialization time**
  - In a singleton at program start (a la "distributed slice", prototype style) 
  - Upon `WidgetStore` creation (an instance for each `Widget` types that exist is eagerly created)
  - Lazily, e.g. upon first access in `WidgetStore`. The "slots" in the owning `WidgetStore` are occupied by `OnceCell`s
  - Something else? E.g. super lazily: upon write access in `WidgetStore`.
- **Ownership semantics:** Specific to `WidgetStore`'s relationship to `Widget` values, _not_ to views client code has into the data.
  - A `WidgetStore` is either literally or essentially a singleton (possibly a naked "distributed slice"), only one instance of each `Widget` type is created globally.
  - `Widget`s are shared, stored in `Arc`/`Rc` or `Cow` types.
  - `Widget`s are owned by the `WidgetStore` which gives out regular mutable or immutable references
  - `Widget`s are `Copy` types
  - We exclude move semantics for our use case, because we don't have a use case for moving out of a `WidgetStore`
- **Interior mutability**
  - "default" semantics: `Widget`s are owned by the `WidgetStore`, which is in turn owned by the `Context` (say), and they are all mutable or immutable at once accordingly.
  - `WidgetStore` lives in a `RefCell`, so entire store is mutable at once or immutable at once
  - `WidgetStore` holds individual `Widget`s in `RefCell`s, so multiple distinct `Widget`s can be simultaneously mutated
  - `Widget`s are `Copy` types, so they can be copied around and mutated in place (possibly as atomic types)
  - `Widget`s implement their own interior mutability
- **Access control:** what "views" into the data are enabled
  - Client code get's "direct" access to a `&Widget` or `&mut Widget`
  - Client code passes a closure to a `with_widget` method, which closure is passed a `&Widget`; and similarly for mutable variant
  - `WidgetStore` provides rich API for interacting with `Widget`s, e.g. `WidgetStore::froculate_widget::<Sprocket>()` froculate's a widget on the caller's behalf. (We generally do this with `DataPlugin`s, for example.)
  - Pass out `Ref<'a, Widget>`s / `RefMut<'a, Widget>`s  to client code, which implement `Deref`/`DerefMut` to `&Widget`/`&mut Widget`
  - `Widget`s have `Copy` semantics, `WidgetStore::get()` returns a copy of the stored `Widget`. Have a corresponding `WidgetStore::set()` instead of `WidgetStore::get_mut()` with reference semantics.
  - YOLO raw pointers 🤣



For completeness, some other dimensions in which the design has already been fixed for some reason:

- **Type Discovery:** We want "automatic" discovery, but some designs can get away with not using `ctor`/`linkme` tricks; see notes below.
- **Concurrency Model:** We haven't had to worry about concurrency yet.
- **Lifetime Model:** For our use case, once values are created they live until program end. (Note that the concept of a `'static` lifetime interacts in very subtle ways with _where_ a value lives, so I avoid that word here, but we don't need to worry about that.)


Note: Interior mutability and initialization are not entirely orthogonal.
- `OnceCell` has its own interior mutability mechanism; same with `inventory`, others; though they can be optimized for specific use cases (e.g. `OnceCell` is fast to access after initialization)
- If `WidgetStore` does not need to be immutable, or if it or its wrapped vector can live in a `RefCell`, then magic `ctor`/`linkme` mechanisms are not necessary, because we don't have to know the total count of all `Widget` types upon `WidgetStore` creation--we can grow the vector as needed.
- If `WidgetStore` needs to be immutable, then we need to know the total count of all `Widget` types upon `WidgetStore` creation in order to allocate enough "slots" for all the `Widget` type _even if we defer `Widget` creation by using `OnceCell`s_.
    - `OnceCell`s push (a fast form of) interior mutability out from the `Context` or `WidgetStore` level to the individual `Widget` level
    - Eager initialization is an alternative to `OnceCell` and isn't necessarily harder to implement, since you already pay the price of fancy linker tricks for the `OnceCell` solution.

In my PoC implementation:

- **Initialization:** `Entity`s are initialized lazily, upon first access, using `OnceCell`s, which means we use `ctor` magic to know how many "slots" `EntityStore` needs to allocate. `EntityStore` is owned by the `Context` and created during `Context` construction.
- **Ownership:** `Entity`s are owned by the `EntityStore` which gives out regular mutable or immutable references; `EntityStore` is presumably owned by the `Context`.
- **Interior mutability:** "default" semantics (modulo `OnceCell`'s internal mechanisms); Mutation requires mutable access to the `EntityStore`, which requires a mutable access to the `Context`.


## Is changing the syntax out of scope?

### `Property` vs. `PropertyValue` types

I would really like to have newtype `EntityProperty`s.  Right now we implement properties as a pair of types:

1. the `PersonProperty` tag type, to which we attach all of the functionality but none of the data, and
2. `PersonProperty::Value`, the type of the value held in the property. We either access it through the associated type `PersonProperty::Value`, or we just use a naked type.

This makes our API weird:

```rust
let property_value = context.get_person_property(person_id, property_tag);
```

It was thought that this was better than the turbo fish:

```rust
let property_value = context.get_person_property::<Age>(person_id);
```

But you end up needing to provide the tag in a bunch of places where the property could be inferred. For example:

```rust
// With explicit types on the LHS variable:
let age: Age = context.get_person_property(person_id, Age);
// ...or, if you don't want to have to unwrap to get to the inner value:
let Age(age) = context.get_person_property(person_id, Age);
// ...or any situation where the type can be established some other way.

// These go away entirely—no turbofish, either.
let age: Age = context.get_person_property(person_id);
let Age(age) = context.get_person_property(person_id);

```

Instead of supplying the explicit property type only when it can't be inferred, you have to supply it every single time, and you do it in a way that makes it look itself like a value (it's a ZST). Sometimes you need to supply both the value type and the tag type. 

It has led to an ugly ixa idiom of having both `MyProperty` and `MyPropertyValue` types:

```rust
pub enum InfectionStatusValue {
    S,
    I,
    R,
}
define_person_property!(
    InfectionStatus,
    InfectionStatusValue
);
```

#### Suggestion: Combine the value and tag types.

```rust
// Force clients to make newtypes, which have their own advantages
pub struct Age(u8);
// Macro implements the `Property` trait, which needs to know which 
// entity its being implemented for. As a bonus, you can reuse
// newtypes as properties for multiple entities.
make_property!(Person, Age); 
```

Inferrence makes method calls nice:

```rust
// The entity type itself is a callable that constructs an initializer list,
// which lets validation live in the `Entity` trait implementation for the type
context.add_entity(
  Person( Age(20), Name("Alice"), HomeId(home_id) ) 
);
// Queries with the wrong properties are not constructable.
let results = context.query(
  Person( Age(20), Name("Alice"), HomeId(home_id)) 
);
```

In situations where a single type has multiple `Property<Entity>` implementations (because it's the property type for more than one entity), you might have to specify which property type it should be interpreted as in a given situation when if can't be inferred.

```rust
pub struct Region(pub u64);
// Maybe `Region` is a property for the `Person` entity and for the `Setting` entity.
make_property!(Person, Region);
make_property!(Setting, Region);

// Which entity are we querying? 
let query_results = context.query(Region(72));
// Explicity specify in one of several possible ways:
let query_results = context.query(Region(72) as dyn Property<Person>);
let query_results = context.query::<Person>::(Region(72));
```

**Question: Does this solve the `OrderedFloat` problem?**

A: Unfortunately I don't think it does. We could supply a macro or something for wrapping float types automagically and implementing getters that automatically unwrap to the naken float type, but *I think* you'll always have situations where client code will need to know that floats need special treatment. 



## Can we still have opaque `EntityId`s?

Right now `PersonId` is an opaque type that cannot be created by client code. This is a nice feature:

- Client code can't just invent a `person_id` and attempt to set or interrogate its properties.
- Client code won't be tempted to iterate over `PersonId`s, instead using the API and primitives we designed to be efficient.
- Client code is forced to be explicity about what it means by arbitrary `person` (they have to sample for it)
- Only valid `PersonId`s can exist.

**Q: Can we still have opaque `EntityId`s for arbitrary entities?**

A: I think so. We still have an opaque type:

```rust
// Internal to ixa
pub struct EntityId<Entity>(usize);

// Then in client code:
pub type PersonId = EntityId<Person>(usize);
```

If this doesn't work, we can use "sealed traits" magic to have methods only callable from within Ixa.
