![WebAssembly logo](/images/WebAssembly.png)

## Agenda for the November 23rd, 2026 video call of WebAssembly's Component Model Subgroup

- **Where**: Zoom
- **When**: November 23rd, 4pm-5pm UTC (November 23rd, 9am-10am Pacific Time)
- **Location**: *link on calendar invite*

### Registration

None required. Join the WebAssembly CG and view the joining instructions on the [W3C calendar](https://www.w3.org/events/meetings/d732ffb9-968c-47a7-a8ea-3cd3ce1c1572/).

## Logistics

The meeting will be on a Zoom video conference.
No installation is required.

**Please add discussion questions to this [queue](https://docs.google.com/document/d/1fJd6q__98Vv0GgwZMgEwy1gsT9niSV0h7LU3D9YO4Vw/edit?tab=t.0) for future meetings.**

## Agenda items

1. Opening, welcome and roll call
1. Adoption of the agenda
1. Proposals and discussion
    1. Continued walkthrough of the Explainer.md (Ryan Hunt/Luke Wagner, 60 minutes)
1. Closure

## Meeting Notes

### Attendees

 - Francis McCabe (FM)
 - Colin Murphy (CM)
 - Alex Crichton
 - Ben Visness (BV)
 - Aleksandr Shefer
 - Roman Volosatovs
 - Randolf Chung
 - Luke Wagner (LW)
 - Brendan Dahl
 - Sébastien Doeraene (SD)
 - Jim Teichgräber
 - Zalim Bashorov
 - Victor Adossi
 - Ryan Hunt (RH)

### Discussions

#### Opening

- RH: Welcome to the November 23 meeting of the WebAssembly Component Model Subgroup. Today we'll continue walking through Luke's new `Explainer.md`. Does anyone have anything to add to the agenda?

- CM: Victor asked me to discuss work I presented a couple of years ago on components and C2PA. He doesn't seem to be here, so I'll bring it up next time.

- RH: The next meeting should be in two weeks. You can open a pull request to add it to the agenda.

- CM: Sounds good.

- LW: I think Victor raised it in the context of Adobe's use cases for components on the web.

#### Problem statement

- LW: Last time, Sébastien asked whether the problem of upstreaming WebAssembly support needed to be web-specific. In discussing it with Ryan and Ben, we identified a JavaScript-specific issue. A project such as Python may be reluctant to incorporate JavaScript glue alongside its implementation and target languages, and that glue effectively serves as the web ABI. We kept that problem statement and added a separate one for hosts outside the browser. It's numbered three, bringing the total to six.

- LW: The browser provides a common target, while hosts outside it have a much wider variety of ABIs. Each WebAssembly host and language combination has to come up with its own conventions for ABI, linking, loading, bindings, concurrency, and more. A quick survey turned up several non-browser embeddings with bespoke SDKs. They solved many of the same problems independently and made different choices, sometimes for incidental reasons. As a result, code targeting those SDKs often can't interoperate.

- LW: A non-browser host can define an ABI that resembles a conventional C ABI and try to upstream it. The difficulty is that individual targets are often too niche to justify upstream support. That makes it harder to bring up new WebAssembly targets, even where WebAssembly would be a good fit. It also means less tool reuse and less concentrated effort on making portable tools polished.

- LW: Core WebAssembly leaves many of these technical choices open. An operating system normally supplies common conventions, but WebAssembly is often used to abstract over the operating system. The Component Model can fill that role, provided it supports a diverse ecosystem of hosts and languages.

- CM: This addresses a concern I've had for a long time.

- LW: The next step is to turn the problem-statement outline into a pull request for the explainer. For now, let's resume the walkthrough at Hello World.

#### Explainer walkthrough

- LW: A component consists of a sequence of definitions, including functions, imports, and exports. The first definition here embeds a core WebAssembly module directly, both in the text format and in the binary. A component decoder can hand the embedded binary to its core module decoder. In the text format, the `core` keyword signals a core construct. The module definition adds an entry to the core module index space, and its identifier lets us refer to it when we instantiate it.

- LW: The module puts `Hello World` at a static location in linear memory. The `greeting` function stores the string's pointer and length in a pair at address zero and returns a pointer to that pair. With multi-value returns, we could return the two `i32`s directly. We decided years ago to avoid depending on multi-value returns because of toolchain limitations. Work has started on opt-in multi-value return support in LLVM so a future Canonical ABI can take advantage of it.

- LW: A module is inert code. Instantiating it gives us a core instance with state and callable exports, much like `WebAssembly.Module` and `WebAssembly.Instance` in JavaScript. The module has no imports, so we provide none. We bind the instance as `$main` in the core instance index space.

- LW: An alias projects an export from an instance, like member access in a programming language. We alias `greeting` into the core function index space and alias the instance's memory as well. Linking uses export names because names are stable across revisions and avoid fragile base class problems when modules and components are published, upgraded, and semantically versioned.

- LW: The component's public type only says that `greeting` returns a `string`. The underlying memory and its address width are implementation details. Support for using GC memory is also being explored. `canon lift` wraps the core function with the information the Canonical ABI needs to expose it as a component function. The example uses syntax that looks like a function definition, but the definition belongs to the canonical section. Lowering goes in the opposite direction.

- LW: The lift specifies the core function, its memory, and a string encoding. The available encodings are UTF-8, UTF-16, and Latin-1 plus UTF-16. The last uses a tag to choose the representation at runtime. It supports compact strings, as in languages such as Java, JavaScript, and C#, by using one-byte code units when the string fits in Latin-1.

- LW: The result type, string encoding, and memory type determine the expected core signature. Validation checks that the core function returns an `i32` pointer for 32-bit memory, or an `i64` pointer for 64-bit memory. The lift adds a function to the component function index space. A core function can be lifted multiple times or left unlifted. Here, we export the lifted function as `greeting`. That's the component's only export, and it has no imports.

- FM: Does the string encoding refer to the function's return value? Can arguments use different encodings?

- LW: It applies to the return value here. Currently, one encoding applies to the entire function signature. With lazy lowering in a future ABI, individual strings become values we can lift or lower separately, which would allow an encoding choice per string.

- FM: So every string in this function uses UTF-8?

- LW: Yes, it applies across the whole signature.

- LW: The text format also supports inline aliases. Naming the instance and its export inline is like writing `main.greeting`, and the syntax expands into the same explicit aliases. You can chain projections through nested instances. The inline export syntax likewise expands into a separate export definition, as in core WebAssembly. The component type shown here can also be written as a type definition inside a component, which we'll use in later examples.

- LW: In the next example, `greeting` takes a name string, inserts it into the greeting, and returns a string. The lift specifies a core `postReturn` function and a `realloc` function in addition to the greeting function and memory. The host calls `realloc` to find space for the incoming string because the Component Model doesn't know how the guest manages its linear memory.

- LW: The guest defines `realloc` in core WebAssembly. It receives four `i32`s in this example: the old pointer, the old size, the alignment derived from the type, and the new size. Passing zero for the old pointer and size makes it an allocation. A guest can delegate to libc's `realloc` using the pointer and new size, or use the additional information for a custom allocator. It can also select a particular allocator for a particular lift to optimize the call.

- LW: The caller may be another component or the host. The value is abstractly a sequence of Unicode scalar values. The destination encoding defaults to UTF-8 in this example. The engine knows the source and destination encodings and transcodes if needed. For example, when going from UTF-16 to UTF-8, the current ABI can try an initial allocation, grow it to the worst-case size if necessary, and shrink it to fit after copying. The heuristics aim to minimize reallocations and wasted space. In a future ABI, some of that logic could move into guest code.

- LW: Currently, the engine calls `realloc` eagerly, copies the string into the returned address, and passes the pointer and encoded length to the core function. The length counts code units, which are bytes for UTF-8. In the compact Latin-1 plus UTF-16 encoding, the high bit of the length selects the representation.

- LW: The core function allocates an output buffer, copies in the greeting and the name, and frees the temporary input buffer. It also allocates a result pair to hold the output pointer and length and returns a pointer to that pair. The Canonical ABI reads the result using the specified type, memory, and encoding, then calls `postReturn`. At that point, the guest can free both the output buffer and the result pair. With multi-value returns, the pointer and length could be returned directly and passed to `postReturn`, saving the pair allocation.

- LW: The component type exposes `greeting` as a function that takes and returns a string. The memory and allocator are internal to the component, even though the core module exports them.

- LW: This component imports `name`, a function returning a string, and an `actions` instance whose `greet` export takes a message string. The direct function import is single-level. An instance groups exports and can contain other instances, so instance imports can express names at any depth. Core WebAssembly's two-level imports can be viewed as a single level of imported instances containing exports.

- LW: `canon lower` turns a component function into a core function that a core module can import. Lowering `name` requires a memory and `realloc` for the dynamically sized result. The main module needs the lowered function at instantiation, but the lowering already needs a memory and allocator. Components define things in sequence and are acyclic, so the example puts the memory and allocator in a separate core module with no imports. Instantiating it first breaks the cycle. An indirect call is another way to break it.

- LW: For `greet`, an inline alias selects the export from `actions`. Its dynamically sized value is an argument already in guest memory, so this lowering only needs the memory. The main module imports the two lowered functions and the shared memory and allocator.

- LW: Lifting and lowering can use different core signatures. In the export example, a function returning a string returns an `i32` pointing to a pointer-length pair. For the lowered `name` import, the caller supplies an out-parameter pointing to space for the pair. The Canonical ABI writes it there before returning. That's closer to a conventional C ABI. The lowered `greet` function can take the pointer and length as two flat parameters.

- LW: The main module's start function runs the example, which gets a name and uses it to greet. The component has no exports. Its type shows the two imports, and the start function is internal.

- LW: The final instantiation wires the imports with `with`, which serves a similar purpose to the import object in `WebAssembly.instantiate`. We pass the existing allocator instance and group the lowered `name` and `greet` functions into a core instance inline. This grouping is part of the format. Instantiation lets us control which modules get access to which exports and which share memory. Those linking choices are internal to the component. Here, two modules let us break a dependency cycle. Later, we'll also use multiple modules to share code.

- LW: So far we've only used `string`. Among the other primitive types, `char` represents a Unicode scalar value, which excludes isolated surrogates. Records have an ordered sequence of named fields. The field names are part of the type. Records currently need at least one field, and that restriction could be relaxed if needed.

- SD: Why does the Component Model distinguish signed and unsigned integers when core WebAssembly doesn't?

- LW: When those bits cross into a language such as JavaScript, the binding has to choose an interpretation. The core WebAssembly JavaScript API chose signed integers, so a large unsigned 32-bit value with the high bit set comes out negative unless you add glue code. The distinction improves bindings for APIs where the sign matters and lets an interface say that a value is nonnegative.

- SD: That makes sense for dynamic languages. Does it matter for statically typed languages?

- LW: It matters for generated bindings there too. If I generate C++ bindings from WIT, I want a `uint32_t` for an unsigned value instead of an `int32_t`.

- RH: How many NaN values are there?

- LW: We originally specified one NaN and required canonicalization. That could be expensive for something like a list of `f32`s, where canonicalization requires extra work beyond a memory copy. We now allow nondeterministic NaN canonicalization at each component boundary. That's roughly what JavaScript does, so a JavaScript implementation such as Jco can conform without extra work to preserve NaN bits. Unlike passing `f32` or `f64` values between core modules, code can't rely on the bits surviving a component boundary unchanged.

- LW: The compound types include records, variants, which work like discriminated unions, and lists. The fixed-length list syntax is an unreleased extension marked with an emoji in the explainer. It would let you write a fixed-length list of integers where you might otherwise repeat the element type in a tuple.

- LW: We can define a list of pairs as a list of records with fields `first` and `second`. The component type is abstract. The Canonical ABI uses C-like alignment and padding, so a `u8` followed by a `u32` has three padding bytes between the fields. The inline type syntax expands to a record definition with its own type index followed by a list definition that refers to that index.

- BV (chat): Doesn't the record need a name?

- RH: Ben asks whether the record needs a name.

- LW: When a function is imported or exported, certain compound types it uses must be externally visible. A type import or export gives the type a name. Otherwise, a bindings generator for a language without structural records or variants would have to invent a name, perhaps a number or a long expansion of the structure. With an explicit name, generators can use it for the struct or variant in the source bindings.

- BV (chat): I see that the record only needs a name if the list is exposed.

- BV (chat): The external visibility question was ahead of the current example.

- FM: Does the Component Model support nominal types, or do you plan to support them?

- LW: In a sense, we already support them. Resource types are abstract and generative, so they have to be named. Records, variants, enums, and flags follow similar naming rules when externally visible, for the benefit of bindings generators. When we check whether two components can be linked, types other than resources are compared structurally. The record in Ben's example is internal and can stay unnamed because it isn't imported, exported, or used in an imported or exported function.

- FM: A nominal type can be viewed as a quantified type. What's the stance on recursive type definitions?

- LW: Components are acyclic, so two components can't recursively import each other. We also don't currently support recursive value types. JSON is an example of a naturally recursive type that we can't express directly today. Efficient lifting and lowering relies on fusing operations, and recursion would make that significantly more complicated. Lazy lowering would simplify it to something closer to `struct.get` and `struct.set` in core WebAssembly. The plan is to support recursion for certain value types once lazy lowering is in place. Component types would likely stay acyclic.

- RH: How often do you have a type that stays internal to a component?

- LW: Lists themselves don't have the naming requirement, but records are a good example. A parent component can define private types for instantiating child components and for lifting and lowering, as we'll see in the donut-wrapping example. Imports and exports introduce type quantifiers, which is where the connection to nominal types comes from. Internal types can stay unnamed without any extra machinery, and that's occasionally helpful.

- LW: The `sum` example takes a list of pairs and returns a `u32`. The record definition creates a type index, but using that original index in the exported function's signature would fail validation. Exporting the record as `byte-word-pair` creates a second type index. It is structurally equal to the original and carries the external name, so the exported signature can use it and bindings can refer to it by name.

- BV (chat): The fact that names are assigned through imports or exports is a reason to keep naming optional for internal types.

- LW: The lift uses a memory and `realloc` to make space for the list. The core `sum` function receives a pointer and length, iterates through the elements, and accumulates the result. The loads use offsets that account for the padding between fields.

- LW: The expanded component type illustrates the same process. A component contains definitions, and a component type contains declarators. First we define the record, then export a type with an equality bound (`eq`) to that record. This gives us a new type index for the named record. We use that index to define the list, then use the list index in the exported function's type. Lists can stay unnamed because most languages already have a natural representation for them. The same component type can also be written compactly with inline syntax.

- LW: The specialized compound types give bindings generators more information and can sometimes improve the ABI. A tuple is like a record with integer labels and has the same ABI. In Python, it can map to a tuple rather than a dictionary. Flags are like a record of booleans and lower to a bit field. C# has a corresponding flags representation. I think the current limit is 32 flags so they fit in an `i32`.

- LW: An enum is a variant whose cases have no payloads. It can map to a C enum and uses the same ABI as the variant. An `option<T>` is a variant with `none` and `some(T)` cases, and can map to a specialized type in a language like Haskell. A `result` is a variant with `ok` and `error` cases, each with an optional payload. It can map to Rust's `Result`. In a language with exceptions, bindings could turn the error case of a top-level return value into an exception carrying the payload.

- SD: Has any statically typed language with exceptions made this work? Languages usually restrict which types can be thrown, but an exception of any allowed type can reach the boundary. Even Java, with checked exceptions, allows unchecked runtime exceptions. What happens if the exception doesn't fit the declared error case, or if an incoming error payload isn't a type the receiving language can throw? JavaScript can throw any value, so it has more flexibility.

- LW: Even in JavaScript, the proposal wraps the `E` value in an error object as a payload. The receiving side can unwrap that object to recover the value. A statically typed language could do something similar.

- SD: That answers what to do with an incoming error. What happens in the other direction if I throw something like Java's `IllegalArgumentException`?

- LW: That's a bindings-generator choice. I'd expect an uncaught exception to become a trap if the function's top-level return type isn't a `result`. If it is a `result` and the exception reaches the top of the core WebAssembly stack, the bindings could try to unwrap the exception and coerce its payload to the declared `E`, if there is one.

- LW: A related proposal adds an opaque `error-context` type for a stack trace and other debugging information. The runtime could control how much information it captures, and the context could be passed around by handle. You'd create it where you want to capture the stack trace and pair it with the typed payload. One idea is to specialize `result` so that its error case always carries an error context alongside the explicit payload. Bindings could then assemble an exception from both pieces or unpack an exception back into them. This is still a proposal and hasn't been implemented.

- SD: The wrapper and payload approach makes sense. I need to think about it more, but I can see how it might work now.

#### Closure

- LW: Let's pause the walkthrough here and pick up from this point next time.

- RH: The next meeting should be December 7.

- LW: See everyone in two weeks.
