## Problem statement

We want queries, sampling, and counts to be faster across a range of distributions of properties, especially when they are hot paths (run on every iteration). Right now [baseline transmission model benchmarks](https://github.com/k88hudson-cfa/sir-bench) suggest some serious slowness (x40 v.s. a static implementation)

## Success conditions

We will know this work is successful if:

* We see big improvements in the SIR large-population benchmark 
* We can use these APIs in ixa-epi and other new ixa models
* We have benchmarks in place in the Ixa codebase that cover the use cases described below

## Requirements

### Dimensions 
For the following use-cases, we need to cover the following **dimensions** (ideally our benchmarks should cover these):

- Indexed, un-indexed
- All people,  single property match, multi property match

### COUNTS

Get the *current* count of matching people

#### Use case examples

- Scaling a rate (you need the total count of all infectious people at the current time)

#### Work to be done

- Optimize `query_people_count` for indexes (the counts of values are free)
- New API for the un-indexed case (e.g. `.add_counter<Q: Query>(q: Q)`) : There is a second use case for situations that a full index is unnecessary that our API doesn't cover. Track only value counts when all we care about are counts and we never need to realize (or sample from) the set of people having those values.

```rs
context.add_counter((InfectionStatus, AgeGroup))

let count = context.query_people_count((InfectionStatus, Status:I), (AgeGroup, AgeGroupValue:Adult));
// Maybe later?
let counts: DVector<f64> = context.query_people_count((InfectionStatus, Status:I), AgeGroup)
```

### PERIODIC COUNTS

Record the count of matching people over a period

#### Use case examples

- Record daily or weekly incidence (number of infections) for each age group
- Write to CSV file
- Write to some data table object in Rust to apply some post-processing / aggregation

#### Work to be done

- Replace tabulator with `add_periodic_counter` API
- Uses the same underlying infrastructure for COUNTS
- Writing to some accumulator for the current period, flushing to a report or object

```rs
// Add an index
context.index_property((HomeId))

// Or, add a counter if we ONLY need to count; i.e., we don't need the overhead of an index
// This replaces part of the book-keeping part of tabulator
context.add_counter((InfectionStatus, AgeGroup))
context.add_periodic_counter("daily_incidence",  1.0, (InfectionStatus, AgeGroup))
context.add_periodic_counter("weekly_incidence", 7.0, (InfectionStatus, AgeGroup))

// query_people_count works for any of the counting usage cases
let count = context.query_people_count((InfectionStatus, InfectionStatusValue:I), (AgeGroup, AgeGroupValue:Adult));

// TODO LATER: return a Matrix?
let counts: DVector<f64> = context.query_people_count((InfectionStatus, InfectionStatusValue:I), AgeGroup)
```

### GET FULL SET OF IDS

Get ALL people matching a query

#### Use case examples

- Get all people in a setting, for some edge in a Network
- Get all people matching some properties to apply a policy
- Fine-grained debugging
- In tests

#### Work to be done

- Deprecate `query_people` (it's a footgun!)
- New API `with_query_results` method that takes a closure or function pointer that is given an
  immutable reference to an index set. This obviates the need for a `Cow`-like type, prevents the
  immutable reference from escaping its scope, and encourages the reference to be dropped before
  any mutable operations on `context` are performed. Client code can create an owned copy if they want it.

```rs
context.with_query_results(((Region, Region:A), (AgeGroup, AgeGroupValue:Senior)), |people: &HashSet<PersonId>| {
   for person in people {
     context.set_property(person, IsolationPolicyEnabled, true);
   }
});
```

### SAMPLE N PEOPLE

Get `n` random people matching a query

#### Use cases

- Get a contact in a setting
- Schedule next recovery event for a random infectious person

#### Work to be done

- For indexed or very small query sizes, we will optimize `sample_person` and `sample_people`, no API changes for now
- **`Context::sample_people`:** In the indexed case, we know the total size of the set, so we can just pick a random index in the range `0..index_set.len()`. Unfortunately, `HashSet<T>` is not a random access data structure, so `index_set.iter().nth(n)` is O(n) (the constant depending on the load factor). But it's still faster than reservoir sampling.

- New `get_query_iterator` iterator API for the *unindexed* case (i.e., for a property that can't be indexed easily or is expensive to index)

#### Examples

```rs
// Indexed case
context.index_property((Region))
context.index_property((HomeId))

let contacts = context.sample_people((Region, RegionId:A, 10));
let contact = context.sample_person((HomeId, 42); // This is a convenience method

// In this case, CurrentLocation is not easily indexed
for next_person in context.get_query_iterator((Region, RegionId:A)) {
  if context.is_close(infector, context.get_person_property(next_person, CurrentLocation)) {
    // Do stuff
    break;
  }
}
```

## Open questions

- Returning a matrix from a counter?
- Exposing an API for the sampling algorithm?

## Roadmap

### In progress

- [X] Multi-properties: [#518](https://github.com/CDCgov/ixa/pull/518)
- [X] Optimize `sample_people`& `sample_person` [#534](https://github.com/CDCgov/ixa/issues/534) &larr; PR [#548](https://github.com/CDCgov/ixa/pull/548) under review
  - Sampling algorithms implementation
  - Add sampling benches from old fast paths PR [#530](https://github.com/CDCgov/ixa/pull/530)
- [ ] New `with_query_results` API [#540](https://github.com/CDCgov/ixa/issues/540) &larr; PR [#556](https://github.com/CDCgov/ixa/pull/556)
  - Also deprecate `query_people`

### New work

- [ ] New `get_query_iterator` API [#541](https://github.com/CDCgov/ixa/issues/541)
- [ ] The counting feature `add_counter`
  - Lighter weight alternative to index, counter data structure + API
  - Integrate checks for add_counter into `query_people_count`
- [ ] New `add_period_counter` API replaces tabulator
  - Depends on `add_counter` being added first

### Out of scope for now

- `TypeId`'s `Hash` implementation just writes its lower 64 bits to the hasher, `hasher.write_u64(..)`,
   which works because it's value is derived from a hash already. Thus, we can use `nosh-hasher`
   (or a variant thereof) for type maps.

- For other types `T: PersonProperty` with `size_of::<T>() <= 64`,
  we can use  `nosh-hasher` (or a variant thereof) for the implementation of
  `PersonProperty::hash_property_value()`.
