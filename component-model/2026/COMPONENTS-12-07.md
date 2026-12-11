![WebAssembly logo](/images/WebAssembly.png)

## Agenda for the December 7th, 2026 video call of WebAssembly's Component Model Subgroup

- **Where**: Zoom
- **When**: December 7th, 4pm-5pm UTC (December 7th, 9am-10am Pacific Time)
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
    1. Testimonial on Wasm logic reuse (Colin Murphy)

1. Closure

## Meeting Notes

### Attendees

 * Ryan Hunt (RH)
 * Luke Wagner (LW)
 * Ben Visness (BV)
 * Kevin Moore (KMo)
 * Francis McCabe (FM)
 * Alex Crichton (AC)
 * Joel Dice (JD)
 * Roman Volosatovs (RV)
 * Sébastien Doeraene (SD)
 * Andreas Rossberg (AR)
 * Keith Miller (KM)
 * Thomas Lively (TL)
 * Zalim Bashorov (ZB)
 * Brendan Dahl (BD)
 * Victor Adossi (VA)
 * Colin Murphy (CM)
 * Bailey Hayes (BH)

### Discussions

#### Opening and scheduling

- RH: All right, everyone, welcome to the next Component Model Subgroup meeting. For the agenda today, we just have a continued walkthrough of `Explainer.md`. I think one thing to talk about before then is scheduling. The next meeting is December 21st, which is pretty close to the holidays. I'm assuming we probably should cancel and meet sometime in the new year, which would be January 4th. Are enough people back by January 4th that it's worth doing? Otherwise, we could push it back to the 18th. All right, sounds good.

#### Explainer walkthrough

- LW: All right. Last time, we went from receiving and returning dynamically sized values with `realloc`, and then imports and module linking, and we covered all the value types, including these specializations and their bindings. But that was Thanksgiving week, and there were fewer people than usual. Given that the goal is to get everyone on the same page, is there anyone who didn't attend last time who would like to re-cover these topics? Because I'm totally game for that if they'd like, or otherwise we can pick up and start with importing resource types. Would anyone like to return to the previous topics?

- RH: How quickly could you do a recap? Because I do see there's quite a few people who weren't here last time.

- LW: I could do it quickly, but it would be of poor quality. Thomas, you came off mute. Do you have an opinion?

- TL: Yeah, speaking as someone who was not here last time, I would love to do it again. But I don't want to force anybody to sit through things they've already been through, so it's a bit awkward.

- LW: Well, the goal is to get everyone on the same page and let people slowly, carefully pick apart all the details, so I think people are totally welcome to drop off if they don't want to see it a second time. So, happy to go back over it.

##### Receiving and returning dynamically sized values

- LW: All right, let me make this smaller. So, receiving and returning dynamically sized values. The previous example had static memory, and I guess I'll show that one because it was smaller. We had a string in memory at just a constant offset, and we just took pointers to that, and we wrote them to a struct in memory and returned a pointer to that struct because we don't have multi-value yet. And then, when we specified `canon lift`, we got to say what's the encoding, how to interpret these bytes. But they just sat in memory, so there was no need to allocate them or free them. That's what we showed last time.

- LW: Let's say we want to do something a little more complicated. Let's find the function signature here. This function, a `greeting` function that takes a name as a string and returns a string. So we're going to have incoming and outgoing dynamically sized values. Let's say we've got a memory. The use case is we want to take this incoming name string, and we want to say “hello, name,” and compute that string and return it. So here's our “hello.” That part's gonna be fixed. And let's say we've got an implementation, like a traditional libc, with `malloc`, `realloc`, and `free`, with their traditional signatures here.

- LW: At the point in time when the string is incoming for this `name` parameter, it's coming from the outside world into our component. We need to find a place to put it, and the Component Model doesn't know where that is, so it just lets the core Wasm decide by running an allocation routine. The name actually is arbitrary. This is just any arbitrary string. It gets supplied when we are lifting our `greeting` function, which comes from core Wasm. When we're lifting it, we also get to specify a `realloc` function. This is an immediate, and then this is an alias that says take the `realloc` export of the `$main` instance. That's what this whole thing is, the `$main` instance. This name is whatever we want. Sometimes we call it “cabi realloc,” and you'll see `cabi_realloc`. That's the toolchain convention that we have, but that's not baked into the Component Model.

- RH: CABI?

- LW: Oh, yeah, that's short for Canonical ABI. That is a name we came up with maybe some years ago, because before that there was this whole custom adapter thing, which was more expressive, and then we're like, whoa, this is a little too computer science. Can we just do something kind of really basic and something more canonical, where you just have a small fixed set of options? And that was the “canonical.”

- RH: As a very quick bikeshed, would you ever consider acronyming it to Component ABI? You keep the CABI, but then it just is…

- LW: Yeah, honestly, I've been thinking, particularly once we do this next ABI iteration and do lazy lowering and lazy lifting, it's expressive enough that, particularly when you consider inlining of these built-ins, I don't imagine there's ever going to be a role for a custom allocator function in the original thing. I think it'll have achieved most of the expressivity we originally wanted. So in that case, maybe just drop the “canonical” and just call it the ABI. This whole thing will be the Component Model's ABI, and then maybe instead of seeing `canon` here, you see `abi`. So that's another option, but that's totally bikeshedding. That's open for group discussion.

- RH: Yeah, I don't want to derail it too much, but I just thought I'd mention it. And a little bit, too, with “canonical,” I know there are options that you can specify, like different memory types.

- LW: As seen right here.

- RH: It is a little bit of a question of how canonical is it? Because there's many different versions of it.

- LW: True. I think you're exactly right. It was sort of chosen originally before knowing how things were gonna unfold, but this is not set in stone, so it's totally open for renaming. And yeah, maybe just call it ABI, the ABI. And it's parameterized. We have a parameterized ABI.

- TL: Question about the `realloc`. You mentioned that's an alias. Just as an understanding check, do I guess correctly that this is syntax sugar in the WAT, that you have the `(core func $main "realloc")` right there, and in the binary format this would be a top-level alias definition, introducing this thing into an index space, and then `realloc` would just have an index there?

- LW: That is exactly right. It's injecting right in front of this little alias export, and the previous section kind of showed the two equivalent versions, the sugar and then the expanded version, and so here we're using it.

- TL: Okay, got it. So you could just write `realloc` with, like, 3 there, if that were the index of your… Oh, yeah.

- LW: That's right, yeah. If you know the index is 3, just put a 3 right here.

- TL: Okay, great.

- LW: All right, so we've specified at the ABI level, this is the allocator to use when somebody calls in on this exported `greeting` function, passing a string. So we're in that situation, and now we call `realloc`. To provide maximal information that is useful to the allocator, we pass the old size, the alignment, which has to be the same between the old and the new size, and then the new size. We specify `realloc` because, specifically for strings, in some cases we have to perform a reallocation. We try to optimistically allocate one size, assuming certain things that are commonly the case, and if that's not the case, then we realloc to a bigger size for the worst case. And then if that is an over-allocation, we perform a final shrinking realloc. That is when we do transcoding with strings. If one side's lifting UTF-16 and the other one's lowering UTF-8, there's a transcoding that happens in the Component Model layer that specifies, in a well-defined, at the moment fully deterministic way, what the allocation order is, and there occasionally are reallocs. When there is not a realloc and it's just an allocation, then the old pointer is zero. So it's just like in libc's `realloc`: you pass a null, and you can treat it as a `malloc`.

- LW: With the lazy ABI changes, a lot of that ad hoc policy stuff that's a little gross when you look at it in the spec will go away. That's one of the many advantages of the lazy approach. That becomes guest code policy, as opposed to Component Model-level lifting and lowering stuff. Overall, this lazy ABI will kill this `realloc` function. This whole thing is on the chopping block, but that particular detail will go away. But just to explain what we have now, which is fully fleshed out and implemented and works: we have a `realloc` function that gets those four things. If you have a libc `realloc` already implemented, you just pass the old pointer and new size, and that's the right behavior, and you can ignore the other information. So the Component Model will call this function, which will then call this function, which will allocate memory where to put the string. The component will then copy the string into that location at that offset using the string encoding that you specified. The default is UTF-8, so we didn't specify it here. But it will come in as UTF-8, and then it will finally call this `greeting` function, passing the pointer, which was returned previously by `realloc`, so it kind of gets fed back to you, and then the length in bytes, the encoded length. So that stuff comes in.

- LW: And then I think what we do here is we `strlen` it, and then we `malloc` a buffer for the whole concatenation, and then we copy in the fixed portion, and then we copy in the name portion, and then we free the name string that got passed in because we don't need it anymore. And then, just to be regular here, we allocated the return pair. We maybe could've gone to static memory, but we allocated the return pair, and then in the two fields of the struct we put the pointer and the length, and return that. With multi-return, we wouldn't need this last allocation. So that is us passing back a pointer to a pair, the pointer and length for where the string lives. So the Canonical ABI will then copy that out to whoever wants the string on the other side. And then we're like, okay, well, I just did some of these allocations that are hanging out now. When do I get to free them? For that, we have a `post-return` immediate, where we also get to specify a post-return function. The post-return function is whatever we want to name it, but the parameters are fixed to be exactly the same as the return value. So whatever you returned, you get it back, and you can then trawl through that to find your dynamic allocations and free them. In our case, we're going to load the pointer field and free that, and then free the pair. Those are the two remaining allocations. That allows us to free it, so that if we're called multiple times in a row we're not accumulating leaks. That, I think, covers that example. Any questions?

- LW: Right. Then we could say, what's the type of this final component? It exports a `greeting` function, takes and returns the same thing we saw, and mainly we're just seeing here also that there's no core module, there's no memory size, there's no `i32`s. Those are encapsulated details of the component.

##### Subtyping and API evolution

- TL: Question about that, maybe it's a bit of a tangent, but I know the plan was to do subtyping on component types as a method for backwards-compatible extension of APIs. Is that still the plan of record? Do you have any experience of how that works out in practice? My sense was that was always maybe kind of limiting, and I wasn't totally sure that would actually work out. Do we have more experience with that now?

- LW: Yeah, so I guess one technical clarification is we have a little bit of subtyping at the instance and component level. Imports and exports that are superfluous can be ignored. So we have basic subtyping, but at the function type level, it's certainly only equivalence, not subtyping. We initially had fairly flexible, permissive subtyping, but then the question is, all right, it's easy enough to specify at the raw semantic level what happens, but at the bindings level, what you don't want is, I make what seems like a subtype-compatible upgrade, like this is a subtype of the previous one, and then the bindings are just different in a way that breaks source code. So the requirement is not just that it makes sense at the abstract value level, but then when we map that component type signature that we say is a subtype into most languages, and this is where we have to be a little fuzzy, bindings generators are able to generate bindings that are actually compatible from the old thing to the new thing. Now, that sounds impossible, but actually, for like two years, we've been iterating and discussing what a design would be.

- LW: And I think we've come down to three things that we can relax, where each one has a fair story both in old-school languages like C and in dynamic languages like JS and Python and statically typed languages like the C++s and Javas of the world. It's adding extra function parameters, but not just willy-nilly, in a kind of careful way that works a little like property bags in JS and would literally translate to property bags. Adding extra optional fields to records in the way that they're both ignorable in the receiving direction and defaultable to `none` in the producing direction. And then extra cases on non-exhaustive variants, where you can produce the extra case, and if you don't understand it, it turns into the default case. Or you can receive an extra case, or you can just specify default and just ignore the extra case if you're producing it. So these three things are the things you often want to add, and I think we've got stories of how it will work even in C. Not everyone's gonna be optimally ergonomically beautiful, but there's a workable option. So I think we can pull it off in a way where we're source-language subtype compatible, and then we'll have the API evolution property we need.

- TL: And is that still expressed as subtyping on the types of components?

- LW: Yes, and recursively on the types of functions.

- TL: Yeah, okay, makes sense. Thanks.

- LW: The fun thing is, Andreas has done some work on this previously at DFINITY, and he's distinguished between spatial subtyping and temporal subtyping. Spatial is the kind we have in WasmGC, and that's the basis of most of our intuitions, because that's mostly what you see written up about. Temporal is this kind of API evolution. We're not trying to mix different things at the same time. We're trying to evolve an interface over time, and it actually tweaks some of the rules from what traditionally you expect, particularly the function subtyping rule and the usual co- and contravariance. You don't want that. You actually want double covariance in both positions because you're evolving over time.

- LW: This is a discussion for later, but it actually has a surprising tweak when you consider it as evolution over time versus different parts of a program being composed in a single program.

- LW: It's an interesting discussion there. It actually simplifies it in a good way. A little surprise, a few insights after exploring some of the tricky options here.

- TL: Okay, and so we're gonna have only this temporal subtyping that's double-covariant function types at the component level, or we're gonna have both somehow?

- LW: No, I think just the component subtyping with the double covariance.

- TL: And there are no component functions that return components, right?

- LW: Right.

- TL: Okay, cool.

- RH: I guess it's also an open question about what level of subtyping would be in an initial release, too.

- LW: Yes.

- RH: It doesn't seem like people need the full thing. But it's good to at least have a plan for it.

- LW: And what you've done, which I think we maybe want to cover next after this walkthrough, is the web binding. And in that one, I think you can skirt a lot of this issue because you frame everything in terms of the JS API, and then you just get JS coercions, which is highly permissive.

- RH: If you're using Web IDL APIs through components, Web IDL already has a good story for API evolution. I don't know how good of a story. It has a story for API evolution that spec authors do respect, and the intent with the JS API is that we will inherit that and not have to do anything extra or worry about any of that. I think it's more for component-to-component linking scenarios where this stuff would be more useful. Or a component to a non-web host that just has WIT, things like that.

- LW: Yes. Good question. All right.

##### Imports and module linking

- LW: Here's the next one, imports and module linking. In the previous one, we did exports, and we did a `canon lift` to produce an export. So let's do the same thing, but on the import side now. I think we want to import a `name` function that returns a string, so that's an incoming string, and then we want a `greet` function that takes a string, so that's the outgoing direction. And just for fun, just to be illustrative, we're not going to import the `greet` function. We're gonna import an instance that exports `greet`, so we get to show a little of how the instances work.

- LW: However, because we're doing things on the import side, we have what is traditionally a challenge for core Wasm, which is, I need memory to talk about things involving imports, but if I'm instantiating a module that is importing these things, I don't have the memory yet, so you have this kind of weird cycle. However, because we've got linking in the Component Model, we can just break that cycle and say, let's have a little core `$Alloc` module. And we can put as much or as little as we want in there using `call_indirect`s. The bare minimum is we want to put a memory in there. But we could also put a `realloc` function, which might be a good idea, because we can factor out this core module and share it between lots of different components, as we'll see near the end, how we can use core module imports to factor out shared code between lots of components. But if I didn't want to put the `realloc` function here, if I just wanted the memory, I can do a trick with `call_indirect` where I can just have a little dummy function that calls a table that then calls back to an element that's initialized later. Either way, but here I've said, imagine there's a `realloc` function inside of this `$Alloc` module. So we'll just make a little instance of that. So we've got one little core module instance.

- LW: And now that it's there, we can use this to lower our import. So again, we have a `name` function that returns a string, `actions`, which is an instance that exports a function that takes a string. So when I lower my `name` function, I say `canon lower`. It's just a function in the component-level function index space, so I just refer to it. I say this is the memory. So how do I get the memory? This is using inline alias sugar. I'm gonna project the `mem` export of the `$alloc` instance, and it's this `$alloc`. I'm gonna project that out so I get a memory in the memory index space, and then I pass that in to my lower. And then I do likewise for `realloc`.

- LW: So that's why I want to have two core modules in this thing, but we're going to call this one the main one because it's the meat of it, and this thing is maybe something that the toolchain is going to synthesize, maybe at the very end. This is the type of thing the linker can do, just by looking at what the core modules want and then synthesizing it. And that's currently, roughly, hand wave, what happens in `wasm-component-ld` today. So we lower these two imports. I guess the one extra thing here with `actions` is, in addition to using an alias for the memory, I'm aliasing out the `greet` function that was exported, so I can do it here too, at the component level. This would be the same as an alias export. It projects `greet`, and then I get a function index, and then that would be the same as this. So I've got two core functions now, our lowered `name` and lowered `greet`. And now how do these show up in the core module? Well, from `alloc`, I have `mem` and `realloc` that I've imported, and then I've got a lowered `name` and a lowered `greet`.

- LW: And `name` returns a string, but we only have a single return. Oh, right. For imports, we can do better than returning a pointer to a dynamically allocated pair. Instead, we can say you get passed as a parameter an out-param, which is a pointer to a struct that gets filled in. This shows that. Import signatures don't have to be the exact same as export ones. We can optimize based on the direction of the call, and we do, and this is an example of that. Otherwise, if we were the same as the export signature, this would be a result of `i32`, and we'd need an extra `malloc`. So that's what we do for `name`. For `greet`, pointer and length. And there's no `realloc`.

- LW: So how do we satisfy those? Well, for `alloc`, because these two exports are already provided by the instance, we just pass the instance directly. This is an instance that has these two on it, so we just pass it in. And then for `lowered`, because we just have two functions in our core function index space, we tuple them together to make an instance inline and pass them in directly. And this shows also that this name is arbitrary, it just needs to match that, and then these names are arbitrary, they just need to match that. So an optimizing compiler or linker would smash everything together and use, like, A, B, C, whatever. I'll pause and say, any thoughts or questions on this?

##### Compile-time imports

- KM: I'm assuming this is probably the case, but I want to ask, just to be doubly sure. I'm assuming you guys have thought about the integration here with possibly compile-time imports and stuff? I could imagine you'd want your `realloc` to be a compile-time import, potentially. I mean, in theory, an engine could optimize it, observe that every place you ever instantiated this always used the same function everywhere. It's more difficult, and probably you're gonna use some amount of memory to be tracking all of this and stuff. Seems like the kind of thing that would definitely be worth making sure works with compile-time imports.

- LW: Yeah, that's a good question. One thing that's nice is this component fully internally describes the linkage, so I know just by looking, and this whole thing is one binary, so all the stuff's nested inline, I can know very specifically that this `realloc` function is definitely passed in to this `realloc`, and so a call to `realloc` can definitely be inlined into this core module. So I have that kind of static linkage information.

- LW: And we'll see what we call ABI built-ins later, which are little functions that the Component Model generates that could be imported by core Wasm that kind of do instruction-level stuff, like allocate me this thing. Where core Wasm would have an instruction, we can have built-ins that can be imported by core Wasm. Those are known statically in the component binary, and I think that's the closest analog to a compile-time built-in, which is, here's a thing that the engine knows entirely what it does, and it's got parameters and immediates. And then it's imported directly by core Wasm here, and then all the calls now, I can statically say, call this thing and inline it. And already, Wasmtime does that for these built-ins. So the built-ins, I think, are the closest thing, and you can definitely know about them at compile time and inline them.

- TL: If we did add compile-time imports of some form to core Wasm, would there be a straightforward story for plumbing them through up here at the component level as well? Or would that be complicated?

- LW: I expect it would be straightforward. We kind of follow core Wasm's lead as much as we can in the general structure and framing of imports. It's just, we're trying to add extra types, or more types, so I expect it would, but I haven't looked at the compile-time imports for a while. I was looking at it a long time ago. So compile-time, this is like the staged…

- TL: Because it's different.

- LW: …from the JS built-ins, which are compile-time-y, but at the JS API level, we're talking about.

- TL: Right. The context here is that with JS built-ins, we kind of escaped without having to do any kind of compile-time imports. They're still well-known, like the Component Model built-ins, but the engine has to have some fallback path when at instantiation time, oops, it turns out you imported something that wasn't the actual built-in. So there's that weird quirk. And then also, imported functions can't have immediates because they're functions, not instructions. And so for the text encoder and text decoder built-ins that we would like to have, there's no way to bind them to a memory. And so you end up, the current plan is to pass the memory in as an `externref`, which is terrible for several reasons. So there might be a future where we actually do some sort of compile-time imports, because maybe they would let you bind to memory at compile time or something like that.

- TL: And of course, we wouldn't want to be constrained by Component Model…

- LW: Yeah.

- TL: …concerns when we're trying to design that at the core Wasm level.

- LW: Yeah, my guess is whatever you find that actually works at a core Wasm level and satisfies Andreas, I expect that we could lift it up. I mean, those two problems you mentioned, actually, this is very much in the space of what `canon lower` is doing. Look, it's got immediates mentioning memory and even function parameters, and it's a thing that I can statically and without a fallback path know this thing feeds into this module for this import. So the question would be, are there any residual use cases? Some of these use cases are like, oh, this is if I've got core Wasm and want to do this with the JS API. Are there any residual use cases? But I believe there would be, for maybe high-level stuff.

- TL: Yep.

- LW: Not the memory issue, but maybe, I don't know, something with typed arrays or promises.

- RH: Ben had his hand up.

- BV: Does any of the compile-time import stuff relate to the optional imports and exports that we've discussed and that you recently put up a PR for, or are they really different concerns?

- LW: I think they're different. In some sense, optional's trying to be weaker than average, and compile-time's trying to be stronger than average. So they're kind of pushing in opposite directions. Optional imports are more like, how do I do feature testing in a statically typed setting?

- RH: All right, Keith?

- KM: Yeah, I think this all makes sense, and I just wanted to make sure we brought it up to talk about it. I think the other benefit of it, just to state my case, is that there's probably a lot of bookkeeping in modules that have collective bundles of modules, especially if we ever get into a world where we really want to start doing, like, native code, where we have lots of dynamic libraries that people load. All of that bookkeeping will probably actually be a substantial memory overhead without compile-time imports, which would just verify them and would structurally require that they're all the same everywhere. So it might be worth doing anyway. It's my passion project, I guess, to make sure that we don't block that off, but I agree that it doesn't seem likely it would break here. It's just worth thinking about.

- LW: Yeah, we'll definitely want to make sure whatever we design here is complementary to that. We will get to this factoring out shared code, where we'll see specifically how, in addition to being able to nest core modules, like I've shown above, I've got these two core modules just nested. With the factoring out, I can turn this core module into an import. And then this component is pulling it in from outside the binary in a way that, if I load it with ESM, could be a fetch that could be resolved by a compile-time cache or cross-origin storage, and then shared aggressively. We're definitely anticipating that sort of thing, lots of dynamically shared libraries, and I think the Component Model is actually really supportive of this, if you can do it without a bunch of JS glue code, which I think should improve the load time because a lot of stuff's static binary indices instead of very dynamic strings and hash table lookups. So, yeah, let's return to see what you think about it when we get to these later stages.

- LW: All right, I've lost my position. So, we covered this, and we walked through that. And the final type of this component, again, we just see the imports. We don't see the core modules, we don't see the memories, the `i32`s, so they're an encapsulated detail of this component. When we get to core module imports, they would show up here, and that's because they're imports. But at the moment, it's all encapsulated.

##### Value types

- LW: All right, so that covers that section. Now let's talk more about the value types, because up till now we've exclusively been using strings. It's very common and has all the hard cases. We also have several other scalar types, booleans, integers of various sizes and signednesses. Good question last time was, why have all these? And the answer is, of the various uses these types have, it's to do bindings generation. Knowing whether something is signed or unsigned changes whether the source-language value pops out as negative or positive and large. And so it's useful to be able to get that sign bit right, and this is a challenge we've had in core Wasm. We just pick signed, and sometimes you want it unsigned. So we can do that.

- LW: We just use the floats exactly, with the fuzziness, which is also the same decision JS made, which is when a `float32` or `float64` crosses a component boundary, incoming or outgoing, the NaN payload is allowed to be randomly scrambled. It's not required to be, but it might be. So we don't force canonicalization. We thought about forced canonicalization. That could have nontrivial performance overhead if you're bulk passing a bunch of `float32`s, `float64`s, maybe one day `float16`s around, in a place you wouldn't want it. So instead we just allow it to be nondeterministic, which is what the web would need and what Jco depends on, right? Because it's literally using JS, which has this property already. And so that's a little bit of intentional nondeterminism put in. There's also `char`. Yeah?

- TL: So, having all the signed and unsigned interpretations for the integers makes sense to me. My question would be, why not also have just `i32` and `i64`? Why not also expose the unsigned variants, or sorry, the sign-agnostic variants? And that would have the nice property where then we'd get closer to the Component Model value types being a superset of the core Wasm value types.

- LW: Yeah, well, we may want to do that one day. We don't currently have the use cases, but we may want to do that. But I think the way to do that is, we still have the layering of there's component-level stuff and there's core-level stuff. And already today, component-level stuff can import and export core definitions, but only one of them, core module, because it's immutable and we have a use case for it. We could additionally say, if we wanted to extend and we had toolchains motivated to emit it, a component could import and export, like, a core function, or even a core memory if there was absolutely a need for it. We would just relax the restriction that the only core thing that could be imported and exported is a core module. Potentially other things could be. But we'd have to have a very strong motivating use case.

- TL: Yeah, sure, it would be nice to have a use case, absolutely. I think from a design perspective it would already be very attractive to have this property where the Component Model is sort of a superset of core Wasm because, for implementers, that totally changes the headspace. It's not, “Oh, I need to go implement the Component Model, which is this giant new thing that I don't already do.” It becomes, “Oh, I already implement some subset of the Component Model that happens to be core Wasm. I'll simply extend it with some more stuff.” Right? And I think there's a lot of value there, but it's separate from actually having real use cases, for sure.

- LW: Yeah, I think there's huge value in incremental adoption, and if a very large, progressive toolchain with a great pedigree were to say, “We're going to take the Component Model seriously if you give us this incremental adoption feature,” that would be a serious use case to consider. And I can see the value of incremental adoption. You have a thing that works, keep it working, and then just incrementally pull in component types.

- AR: Is it even realistic that it's a superset, given that core Wasm has types that you definitely don't want to show up here, like references and all that stuff, anything mutable? I don't know, SIMD perhaps, exceptions, all that stuff.

- LW: Hypothetically, I know how we could define it, and when you import and export these mutable types, you would lose the invariants you otherwise have. But it's sort of pay-as-you-go, or cost-as-you-go. Insofar as you import and export mutable, low-level memory, you give up on certain invariants that you otherwise have. But maybe that's the trade-off, that you're like, well, I was going to use core Wasm anyways. As long as you don't lose something if you exclusively use component-level types, you would still be shared-nothing. As long as that property didn't go away, I think that's the thing. When you don't import and export memory, you do have encapsulation. I think that's the thing to preserve. Kind of a high-level, fuzzy answer, but I think it would have to be a very strong motivating use case of why it was absolutely not possible otherwise. That's my opinion there. It'd be rather significant.

- SD: Yeah, I think that would be bad. Because one of the value propositions of the Component Model is that if you implement everything that is defined in the Component Model, then you can talk to any other module that talks about the Component Model. And for that, you need to have semantics attached to the types that you expose. If you start allowing importing and exporting core things really easily, and saying, oh, you can do a little bit more of that, and a little bit more of that, then you completely destroy this, right? You're back to a toolchain can only ever talk to itself across components.

- LW: Yeah.

- SD: It doesn't seem like a good idea to me.

- LW: It's a valid discussion to be had. The trade-off would be if there was a certain toolchain that was like, “Well, I just wouldn't adopt this at all because I just can't, because I just need to do X, Y, and Z.” Maybe it would be a valuable trade-off. All the tools we have today exclusively speak component types, and they have this property. And just because a feature exists doesn't mean they would be forced to adopt it or use it. Insofar as you use the high-level types, you get the composability and all the nice things, but if you want to Wild West it and just splatter your core guts out everywhere, then maybe you're gonna…

- SD: I'm just worried it's going to go back to a bunch of languages that happen to use linear memory wanting to expose some functionality that exposes the linear memory, and then if you have a language that is GC, you can't access it, and vice versa, right? You don't want that. The beauty of the Component Model is that if you expose something, everyone can use it, and you don't…

- LW: Gotcha.

- SD: Seriously, yeah.

- LW: Yeah, I am conflicted myself, but sometimes we have to make trade-offs. It's a valid discussion with lots of debate, later. At the moment, it's not being proposed, and the burden of proof is definitely on why would this actually be necessary. We'll see.

#### Testimonial on Wasm logic reuse

- RH: Victor?

- VA: Hey, yeah, I don't know if we're quite at the end of the section on value types we're going through right now, but regardless of that, I wanted to make sure we left a little bit of space at the end. I think it was maybe two meetings ago that, Thomas, you asked for an idea of people sharing functionality from, let's say, an internal codebase to something external, or the use case of, we've got this logic and we want to share it to multiple places. And I kind of begged Colin to come and talk to us about what they were doing over there at Adobe, to draw the boundaries around what they do there. So I wanted to make sure there was some space, because I assume there will be discussion, because we discuss almost everything. So I wanted to just note that before we…

- TL: Fantastic, thanks.

- RH: Well, so we do have 15 minutes left. Do you think we can pivot to that?

- CM: That would be nice. I'm sure I don't fully understand what you guys want, so you can give me some feedback and I can come back with better information.

- VA: Thomas, do you want to maybe restate? Feel free. Because it's been, like, two meetings, so I'm not even sure I heard correctly, to be honest with you.

- TL: Yeah, so if I remember what I said myself correctly, I think I was saying, hey, from Chrome's perspective, we're being asked to decide to maybe invest in this stuff and experiment with the Component Model. And one thing that would really help us make that decision would be to hear from our big partners, like Adobe, “Hey, we really want the Component Model on the web, and here's why, and here's what problem it's gonna solve for us.” And so to help us see the value proposition, we'd love to hear from partners about what they want to see, why they want to see the Component Model on the web.

- CM: Yeah, okay. I'll present the problem we're trying to solve and why I think the Component Model on the web would help. So I'll go back to that here. And assuming you can see my screen here, I'm just gonna give a quick overview of C2PA. I think it's in every talk, but I haven't given one in a while. We call it content authenticity. It grew organically at Adobe. Photoshop was kind of the first thing, and some of our audio tools. It's around where things come from. That's the idea. It's all about provenance, because people would use Photoshop and, you know, Photoshop things, right? It was a verb. I guess it's still a verb. And we wanted to be able to allow the public to see what the sources were, if people wanted to show that in their work.

- CM: Within the last year, there have been two pieces of legislation. There's the EU AI Act and the California something similar. AI Use Act, I believe, something like that, California 942. They require, amongst other things, AI-generated content to be labeled as such by various social media and various editing tools. And also within organizations where they want to distribute something. So maybe a drug company wants to distribute their advertisements and things like that. If they use AI, it needs to be marked in there. So while maybe not the original purpose of C2PA, its use has become very much standardized and ingrained in meeting the requirements of those laws. So it's widely distributed. Essentially, it is the only standard for provenance. It can integrate with other watermarking standards. We have a watermarking standard ourselves, but there is another watermarking standard that a few people use, I think Google is one of them, that integrates with C2PA. But yeah, I just want to give you the impression this is a really massively used SDK, and it's only going to become more massively used. We produce SDKs for a number of different languages.

- CM: But I think the mess that we kind of get in is, we have a single Rust repository. That's where everything kind of flows from. And then we make bindings for that for the various languages. And then we also make internal versions of those SDKs for Adobe use. And other companies can, of course, do similar things. For instance, signing. We have an internal SDK that allows our various applications to sign an exported image, and it'll call Adobe's signing service, right? The manifest, these records, get stored in Adobe-specific manifest storage locations, things like that. So it'd just be an internal SDK that wraps things and also can do more complex tasks and internal product integrations.

- CM: And so we have to essentially duplicate a lot of logic because we have the external public SDKs and then the internal ones. And so what happens is we basically copy the functionality we do for the internal SDKs in Rust. We have to copy that directly into the various languages, especially for WebAssembly, JavaScript, and Node.js, web JS and Node.js. It's always a source of contention within the team, having to mirror all these various features from one SDK to another, rather than being able to just do it once in Rust and then just export that functionality within Rust and add functionality onto the WebAssembly modules and the Node.js bindings, or the FFI bindings for Emscripten, C++, that kind of thing. It gets kind of complicated, and that's what I asked the AI to do when it made this little chart.

- CM: To show the duplication, and what we'd like to be able to do is basically add the functionality and take a component, wrap it in another component, wrap it in another component, and optionally, well, componentize them and use those components in such a way that we are not writing code over and over, redundantly in different languages, the same functionality in different languages, and just have everything kind of flow nicely from within Rust to the various different languages. But yeah, that's the idea.

- CM: It's a problem we're hoping to solve. This is a pretty extensively used SDK, and we have a lot of partner companies that are really big companies that use this and have to use it. So I think everything from embedded, like Nikon, Canon, cameras, phones, Android phones, and now iOS phones. Those types of things, it's built into the hardware. So that's the idea.

- TL: Yeah. Okay.

- CM: That's the pitch.

- TL: A few questions. So obviously you're deploying as WebAssembly, I think you said also JavaScript, TypeScript, whatever, to the web. Are you using WebAssembly on these other platforms as well, or is it just sort of like a pure Rust SDK with bindings to other languages?

- CM: Yeah, it is one single Wasm that gets built, and it's an open-source Wasm. And then we have things that can run WebAssembly, right? Web browsers, Node can run WebAssembly. And Emscripten, right, through our C++ SDK. So it kind of comes in three different ways. We don't use WebAssembly for our Node SDK. We use Neon bindings. But potentially Node could run WebAssembly, right? So, yes, we build it once in open source. We don't build another WebAssembly module. We just do everything in [unclear] by hand, we do everything in native Node, native web, and then the C++ bindings, which come off of Rust, but then get built into a WebAssembly module.

- TL: Okay, and so you have this Rust core, and then right now you have to add a bunch of functionality to it in all the different languages that you're binding to, and you'd like to move that functionality into Rust, and then compose the core with that extra functionality. And then that'll simplify your development model.

- CM: Right, so it already is written in Rust. We just can't use it for Wasm. Now, technically, we could stitch together WebAssembly modules, or run two WebAssembly modules, and maybe load them at different times and things like that, and have it just pass through JavaScript between them. It's just, that kind of stuff gets really, really complicated when you have an embedded use case versus an Android use case versus a web use case versus a Chromebook use case, different machines. So we just try to keep it simple and have one Wasm.

- TL: Okay, so you are deploying Wasm to things that are not the web here. You're also deploying it to Android, and you said embedded?

- CM: Oh, but that Rust code is deployed to those various things. I mean, there's Android browsers, right? I'm just saying that the build process itself would get very, very complicated if we were building multiple Wasms and having to load them differently and having them get bridged together.

- TL: Okay. So you want your toolchain and deployment on the web to look more like those native platforms, so that…

- CM: Yeah.

- TL: …there's less weird web-specific stuff in your build process, is that right?

- CM: Yeah, I mean, lack of redundancy. This is the big one, that mirroring for our internal SDKs, because we have that open-source Wasm, and that's it.

- TL: Yeah.

- CM: And that's what goes into our internal JS. And then we have a bunch of Rust code that writes the internal Rust wrappers on the open-source SDK, the additional functionality, but we can't take advantage of that for our internal JavaScript and Node and Emscripten builds.

- TL: Okay. And I think Victor in chat said Jco. Have you tried using Jco, which is the polyfill for the Component Model that runs in JavaScript, to verify that the Component Model can help simplify this stuff?

- CM: Yeah, I've done a few quick demos. I think we wouldn't probably use Jco in production based on just the additional memory footprint, I believe. Please, guys, help me if I'm wrong, but…

- VA: I can speak to that.

- CM: Yeah, I know, but we have Jco. I can do a demo. I was going to actually do it this week, but plans changed internally for me at Adobe. But yeah, we could definitely do a proof of concept for Jco and show it. I mean, it is many, many repositories of SDKs. That would be quite the proof of concept, but we could do it, especially in the days of AI.

- VA: Yeah, and just to speak to the Jco angle, Jco's gone through a bunch of phases, essentially. I think maybe the first time I'd heard about C2PA, we were basically only P2, right? There was only support for P2, and browsers were still experimental for a long time. I think this year, really, is when browser support became marked as essentially experimental. And also, performance and code size just haven't been a super front-of-mind focus until very, very recently. So I've been trying to sprint on that and merge a bunch of changes to really improve performance in the last three months or so. Because we've burned down so much that we actually can get around to the performance stuff.

- VA: And Ryan and Ben's exploration, when we were doing the presentation on what they found would work in the browser, helped motivate some of that. Because they made a small shim, and then they tested it against Jco, and Jco kind of hung in there for some of it, but then…

- CM: Yeah, I think I saw that. That was in Princeton, we saw that.

- VA: Yeah, and one of the tests was, like, 4,000× worse, and it was like, oh, okay, well, then we had to go dive in and do performance stuff, right? I say that to say that Jco's a lot more ready now, so that demo's gonna run a lot better now. I understand it's been a while since I think you've looked at Jco, and with those improvements, it's gotten a lot better this year. But you could run in Jco, and it would be nicer and faster if the browser did it.

- CM: Yeah, I mean, I think also…

- VA: Jco could work.

- CM: Right. Yeah, well, not only that, but we have those meetings, Thomas. We haven't had as many as we used to, but for Photoshop Web and Express. If we were to prove this out, and we have our meetings, I would think that Photoshop Web and Express would not want to… I don't know, I think it would be just a different conversation if it was, “Well, Jco will get you there,” versus, “Google will… the Chrome team, and we'll help you.” I don't know, just putting that out.

- TL: Yeah, Chrome's position of record is, if you're interested in the Component Model on the web, that's really great. Go try Jco, and see what works, and tell us about it, and help us see the value proposition for the web.

- CM: Happy to do it.

- TL: Yeah, not just for you guys, but for anyone. So we're definitely interested in hearing from folks who have tried that out and seen some benefit, and maybe they still see some performance issues that having a native implementation could help with, stuff like that. We're just really interested in hearing from users about the value here.

- CM: Right. I think one thing that's kind of unstated, but if we were to have a component that could fully do what the SDK demands, kind of a different topic, but we would also be able to do server-side WebAssembly as well, with that same component. Putting that plug in there, too.

#### Closure

- RH: Well, we're at time, so I think we'll have to end it here, but if anyone wants to continue this discussion, you can feel free to add agenda items to the next meeting, which will be in 2027, so January 4th. Good seeing you all. Have a good rest of your day.

- LW: See y'all next year!

- CM: Great, thanks.
