![WebAssembly logo](/images/WebAssembly.png)

## Agenda for the November 9th, 2026 video call of WebAssembly's Component Model Subgroup

- **Where**: Zoom
- **When**: November 9th, 4pm-5pm UTC (November 9th, 9am-10am Pacific Time)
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
    1. Open discussion of problem statement and scope (Ryan Hunt/Luke Wagner, 60 minutes)
1. Closure

## Meeting Notes

### Attendees

- Kevin Moore
- Sébastien Doeraene
- Ben Visness
- Francis McCabe
- Roman Volosatovs
- Brendan Dahl
- Victor Adossi
- Rikito Taniguchi
- Jason Kurian
- Thomas Lively
- Alex Crichton
- Dantin
- Zalim Bashorov
- Ryan Hunt
- Luke Wagner

### Discussions

- RH: Hello everyone, welcome to the Component Subgroup meeting. Today we're planning to continue the discussion on the problem statement. Before we get started, does anyone want to add anything to the agenda?

- RH: Luke, do you want to take it from here and share the problem statement?

- LW: I've shared my screen. We discussed problems 1 and 2 last time, and since then there have been some comments on the Google Doc.

- LW: Thomas Lively checked the links for the two examples from last time. The Zaplib example wasn't really an example of slow boundary crossing.

- LW: In the OpenUI example, there was a string copy we could optimize in several ways. When that approach didn't work, they fell back to a lighter-weight, handle-based wrapper and said frequent boundary crossing was also a problem. That one remains an example.

- LW: In looking for more examples, I found lots of cases where there isn't enough evidence to say that boundary crossing was the problem, but there's a general sentiment. If you ask Gemini for reasons to use or avoid WebAssembly, it says heavy DOM manipulation might make your app slower. We added the word “generally” because not everyone feels WebAssembly is second-class on the web. Those are the two tweaks to the first problem statement, which is about web API performance. The rest mostly stayed the same.

- LW: Any comments on that?

- LW: For problem 2, Francis pointed out that the previous statement was too general and didn't describe something we could solve as a discrete problem. We rearranged it so the problem statement is that WebAssembly on the web isn't available in standard compiler and language distributions. We can observe that directly and make a meaningful dent in it. The old problem statement is now a downstream consequence. Code often doesn't just work when compiled for WebAssembly the way it does when compiled for major platforms.

- LW: A lot of things add up to a “just works” experience, and one of them is having a target that can go upstream.

- LW: There are two parts to the cause. Core WebAssembly imports usually can't call web APIs except through generated JavaScript glue code, and upstreaming that glue code into non-JavaScript projects is often a non-starter. So support doesn't go upstream and we need bespoke downstream tools. The result is that things often don't just work.

- LW: Developers end up locked out of WebAssembly because of toolchain complexity. We simplified the wording since last time. That complexity slows ecosystem growth because developers need a combination of low-level, WebAssembly, and web expertise.

- LW: The challenging requirements haven't changed. We need to support a diverse WebAssembly landscape across many dimensions. The solution needs to be upstreamable and run both inside the browser, where too much JavaScript emulation code can make it a non-starter, and outside the browser without JavaScript, since there may be no JavaScript engine.

- LW: That's the revised problem statement for number 2. Any feedback?

- RH: Sébastien?

- SD: I've been reflecting on this for the past two weeks but didn't get a chance to write down my thoughts. I think it's an improvement, and I'd go further. The problem is about hosts in general and the APIs they provide.

- SD: On the web, the API is JavaScript, so you have to talk JavaScript. Other hosts may provide their own specific WebAssembly APIs. If your language doesn't emit what the API expects, you can't use it from that language. I think that also speaks to toolchains not working out of the box and the difficulty of upstreaming WebAssembly support.

- SD: We can generalize from the web to every host that requires you to use a specific API. It's difficult to upstream support because toolchains don't want to have code for every host.

- SD: The Component Model can solve this by having hosts provide a Component Model API for whatever feature they're proposing. That generalizes the problem statement and captures what I think the Component Model will be good for.

- LW: We wondered whether to put “on the web” in here because it makes the problem more specific.

- LW: A lot of this meeting is about motivating browser support, so we're prioritizing the web. You're right that it's a more general problem. We could say “WebAssembly on many hosts.”

- SD: The web is an important example that captures the essence of the problem, but it generalizes.

- RH: It might be worth adding a separate bullet point because the causes differ. Each host might have its own bespoke ABI, whereas for the web the problem is JavaScript. The problems are similar, but some of the causes are different.

- SD: I see JavaScript as an ABI in that sense.

- LW: It's a special ABI in that it entails a JIT compiler. Although I suppose there's a trace JIT inside every x86 CPU.

- LW: I could make a comment. Do you have access to the document? I think it's public, so you could leave some comments and we can iterate on it over the next two weeks.

- SD: I'll do that after the meeting.

- LW: Thanks for the feedback. Anybody else?

- LW: Number 3. There's no easy, standard, portable way to package a reusable library using WebAssembly for cross-language reuse.

- LW: So is this actually something people want to do, or a theoretical use case? I say that it's actually common. People do it all the time using containers or runtime extensions in language VMs. Those mainstream options are costly. Containers have a lot of overhead if you only want to factor out a small library.

- LW: A lighter option is a language extension, such as a plugin that runs inside Node.js or CPython. It's widespread, but takes more effort and is more security-sensitive. An extension can corrupt the whole process and cause security problems. A lot of people have said over the years that WebAssembly should be good at this. It has many of the key ingredients, but we don't really see people doing it.

- LW: Some root causes are the same as in problem 2. You need JavaScript glue code, which is hard to upstream into a non-JavaScript ecosystem. On top of that, core WebAssembly function types are low-level and require custom per-language bindings to be usable from another language. Even if we solve the other problems, if all I have is `i32` values and ambient shared memory, or intentionally low-level GC types, I still need per-language adaptation. With containers, you can use sockets. With language runtimes, you have to do the per-language adaptation yourself, which is laborious.

- LW: Many requirements are the same as for number 2. We need to support a diverse WebAssembly landscape and run inside and outside the browser. We also need to keep WebAssembly language-agnostic. Baking in one language's idioms wouldn't work for cross-language support.

- LW: Any comments or thoughts on this problem statement?

- BV: Luke, do you know of examples of people asking for cross-language reuse or language-agnostic libraries? I agree it seems valuable and like something WebAssembly should be able to do. I haven't seen people asking for it specifically, so I'm curious where you've seen demand for it.

- LW: We do see it to a degree today. People compile C and C++ libraries, like a JPEG library, to WebAssembly and manually wrap them in JavaScript. People do it, but there's a big hurdle to doing it at all.

- LW: Outside the browser, Docker Hub is an example of cross-language reuse. People are usually reusing something bigger than a small library, but some containers are 100 megabytes and only one megabyte is the code people want. The rest is supporting material. There's a lot of demand outside the browser from people who want to reuse business logic without all the surrounding material. I've heard this from some startups too.

- LW: Victor, you had your hand up.

- VA: NAPI-RS and Neon are good examples from the JavaScript ecosystem.

- VA: There are examples in other ecosystems, but a lot of libraries get NAPI-RS wrappers primarily to bring them into Node.js. That's a server-side JavaScript context.

- VA: Large, well-known apps from companies like Figma and Adobe use this heavily and depend on it for critical business purposes.

- VA: On the server side, there's NAPI-RS and Neon. For the browser, we could ask Colin from Adobe to share some of what they do, since it's a big part of their workflow.

- VA: I'll post a link to Neon in the chat as well.

- LW: Francis, I think you're muted.

- FM: Speaking for myself and not for Google, this is the most important thing the Component Model addresses. It has the potential to foster an ecosystem of code exchange.

- FM: For Google, the critical success factor is the relationship between the Component Model and ESM, ECMAScript modules. That's my personal opinion.

- LW: Thanks. Thomas?

- TL: Adobe and Figma came up as potential users. I'd be curious to hear what representatives of either company, or of other companies already building large web apps on WebAssembly, see as the benefit. I don't think I've heard from Adobe directly. It would be interesting to know if this is something they want.

- LW: Maybe we can email Colin and ask him to join next time.

- VA: I'll reach out.

- LW: Thanks. Kevin?

- K: I'm commuting, so there may be road noise. I'm a product manager on the Dart team and don't represent the WebAssembly implementers at Google.

- K: As the scope of Dart and Flutter expands, we care about running on many platforms, and we spend a lot of time on FFI, JNI, and other extensibility mechanisms.

- K: A common model would make a lot of our work easier, even on the web. We're dealing with SSL and trying to get BoringSSL running everywhere. The Web Crypto API makes things easier, but wiring it up efficiently has been tricky.

- K: We still pay the cost of going back and forth between WebAssembly and the JavaScript API. Standardizing these things and having a language runtime that can run in many places would make a lot of things easier.

- LW: Thanks. Thomas, your hand is still up, but I may have forgotten to put it down. Anybody else before we move on?

- LW: Number 4. If you want to dynamically link multiple WebAssembly modules that share memory, for the usual reasons you'd use a DLL or a shared object on a native system, you can't do it in a standard, portable, streamable way.

- LW: That makes it hard to optimize code sharing in large, versioned applications or multi-tenant platforms without being platform-specific. Those are some of the reasons you'd use DLLs in a high-performance environment.

- LW: Core WebAssembly doesn't let you do the linking. You need JavaScript or something else platform-specific. We also need to avoid assuming an ambient file system, which browsers won't implement natively.

- LW: The next one is about modules that don't share memory. Any comments on number 4?

- TL: I wonder how easily this could be fixed in isolation if we're talking about linear memory and not WasmGC. There's already a toolchain convention for DLLs that mimics ELF shared libraries. So if people need WebAssembly DLLs, those already exist. From the phrasing here, it's unclear to me what the Component Model adds.

- LW: If this were the only problem we cared about, could we adopt the current toolchain convention, which bakes in linear memory, have non-browser Wasm runtimes implement it natively, and use JavaScript glue code in the browser?

- TL: Yes. If we're already asking hosts to support the Component Model for interoperability, it's a much lower bar to ask hosts to support relocating WebAssembly shared objects to solve this particular use case.

- LW: If this were the only problem and there were no overlapping benefits, that might be an alternative to consider.

- TL: Perhaps there should be a WASI API for relocating shared objects, if there isn't already.

- LW: An API?

- TL: Something like a WASI `dlopen`?

- LW: That gets to the issue of the ambient file system. We can't simply use `dlopen`.

- TL: If we're standardizing something new, it can be a `dlopen` that doesn't assume there's a file system.

- LW: That's an option, depending on what we think of the other problem statements and the benefits of a common set of features.

- TL: My stance is stronger. I think you could delete this point from the document and have just as strong a case for the Component Model, because we already have DLLs.

- LW: They don't just work outside the browser today. You need JavaScript glue code, and I don't think it's a trivial amount, so it's still a problem.

- LW: Any other thoughts? Ben, you have your hand up and you're muted.

- BV: This point is about being standard, portable, and upstreamable, similar to asking why the web isn't supported as an operating system in compilers. Whose lives do you see getting easier if this is standardized as part of the Component Model? Toolchain authors, host authors, or developers? That relates to Thomas's question. It sounds like toolchain authors haven't had much difficulty handling part of dynamic linking. A C compiler can use conventions for its output that cover some of it, though there's still JavaScript involved.

- LW: Ultimately, it's the end user who wants to use their language's toolchain and have common code factored out without having to think about it. Standards let toolchains emit things that just work. A lot is possible with enough work, but for many DLL use cases you don't want developers to think about it. When I compile a C program that uses a shared `libc.so` on my system, it just works. We'd like that same experience inside and outside the browser.

- RH: Dantin asks what we mean by “upstreamable” here.

- LW: Ideally, it means getting support into each source language's toolchain, as far upstream as possible. That includes Clang, LLVM, CPython, Node.js, and other popular tools people already use. They can support it in whatever way makes sense for the toolchain. It also includes things downstream of the languages, like the frameworks people use to build web apps. Those are technically libraries, but they're more foundational to the ecosystem. A standard makes it easier to get support into those shared tools.

- D: Got it. Thank you.

- LW: Any other thoughts before we move on?

- TL: The existing DLL system is a toolchain convention rather than a standard, but it's upstream in LLVM. I believe CPython uses it, and I believe you can create a DLL with Rust's Emscripten target. I don't think you need a standard in the W3C sense for this kind of functionality to go upstream.

- LW: Ben?

- BV: In my view, the part of dynamic linking the Component Model affects most isn't producing the artifact. Compilers already produce artifacts set up for relocation and loading. There's still the significant work of loading those libraries at runtime. Is that the part the Component Model affects? The JavaScript glue seems most affected, because the host could have a better understanding of what it means to load one of these. In the web context, would that be something like asynchronous imports, with fetching, getting the exports, and hooking them up more tightly integrated into the host instead of relying on bespoke JavaScript glue? Or is that out of scope too?

- LW: With ESM integration, a component can import a core module and it gets fetched asynchronously like any ESM dependency. It can fetch shared core modules asynchronously even without top-level `await`.

- LW: There's also a problem you only have at scale. If everything in an app shares one memory, a lot of things just work. If you have multiple independent uses of WebAssembly, maybe in JavaScript packages installed separately, you don't want them accidentally sharing memory. I don't know what Emscripten does by default, but it can be challenging to say which modules share memory and which don't. They might all share a core module like `libc`, even if I have two different memories.

- LW: It's a subtle problem that I think components give a clean answer to. It's hard to articulate, but global namespaces tend to be a problem there.

- TL: There's a web API in development called COS, Cross-Origin Storage. It's a content-addressable cache that can store WebAssembly modules, among other things.

- TL: So far there hasn't been much use of WebAssembly DLLs because they aren't shared between sites. If I'm packaging a site, I have to download all my DLLs. They aren't already on the machine, so I might as well link statically.

- TL: With COS, popular libraries like `libc` could be shared and already present on the machine. That could give application developers a reason to use DLLs. We expect DLLs to become more common.

- LW: I know there are a lot of questions, but I'm excited about that. Sorry to interrupt, Kevin.

- K: The other Thomas wired this up for our Flutter rendering engine. We ship the engine using this approach now. Large sites like Google Earth use our engine, and we expect people to be able to share the code because it's a big engine and not everyone has it downloaded. We're living the dream already.

- LW: Sharing core modules across origins seems hugely important for WebAssembly, independent of the Component Model, however it's implemented.

- TL: I agree. It's mostly orthogonal to the Component Model, but people interested in one might be interested in the other.

- LW: I think it would complement Component Model ESM integration. Any other comments on number 4?

- LW: Number 5 is the version without shared memory. If you want to dynamically link multiple WebAssembly modules that don't share memory, for the usual reasons native platforms use multiple processes or containers that communicate over sockets or pipes, you can't do it in a standard, portable, upstreamable way. The lack of shared memory is the operative difference. This is also a mainstream use case. One consequence of limited support is that it's hard to apply the principle of least authority or other sandboxing principles to systems built with WebAssembly. That's increasingly important in this age of robots. Fine-grained sandboxing is part of what WebAssembly promises, but it's hard in practice. Static linking is the easiest option, followed by platform-specific dynamic linking. How do I break up my app, and how do the pieces communicate? The cause is the same as for number 4. Core WebAssembly doesn't provide this kind of linking. We need to avoid baking in a full Docker, Linux, or POSIX environment, which browsers won't implement natively and which would require significant emulation if browsers polyfilled it. We also need an efficient way for WebAssembly modules to communicate when they don't share memory. You can imagine schemes that use only existing core WebAssembly primitives, but they wouldn't be efficient. Any thoughts or questions?

- LW: Kevin, I don't know if your hand is still up from last time. Victor, I see your hand. You might be muted.

- VA: Kevin left. Thanks, I was muted. Is it worth expanding on what we mean by efficiency? There's ecosystem efficiency as well as runtime performance.

- VA: I think it's difficult to do this interoperably. This has come up before, but if everyone writes their own bindings and their own way of doing async, it might be worth spelling that out here. Maybe it's been repeated enough already.

- LW: There may be more to say about efficiency. It's relative and hard to state as a yes-or-no question. I've seen a lot of ways to do this. If you're fine with two, three, four, or five copies and everything serializing and deserializing to strings or socket buffers, it's easy enough to make everything talk over sockets or send strings. That would be a small solution. It's harder to do it with fewer copies and less marshaling overhead. I think the Component Model does that well within the constraints of not sharing linear memory or immutable GC memory.

- VA: With code becoming cheap or close to free, it's easy for an ecosystem to go in ten directions at once. The way efficiency was mentioned sounded almost like a challenge. I know that wasn't the intent. You might come up with something more efficient, but you probably won't cover all the edge cases. There's value in a shared, high-quality base that gives the ecosystem that efficiency instead of everyone doing it themselves.

- LW: I agree. Making something work at all is one thing. Making it standard, portable, and upstreamable so it can go into frameworks and language runtimes is another.

- LW: Anybody else?

- LW: These are distinct problems, and we could tackle just one, but there's significant overlap. That's why we're considering them together. Four of the five seem to need ABIs that bridge high-level and low-level types. A different four of the five seem to need linking. Considering them together could take less work and give us better results.

- LW: Any final thoughts on the whole set? People can leave more comments over the next two weeks, and we can do a final review next week. I'd like to try adding this to a Component Model document, maybe the explainer after the first walkthrough PR is merged. Francis?

- FM: The difficulty of upstreaming JavaScript has come up a few times. Do you have specific examples of language ecosystems that are allergic to JavaScript?

- LW: A language project might already test its compiler on its own runtime. Then you're asking its developers to learn another language and add Node.js, Electron, or Chromium to the test suite, CI, and automation. I think that explains why we don't see it happening as much. Ryan mentioned two weeks ago that a Rust web target is making its way through the tiers upstream. Rust cared about the web, and what let this target go upstream was that it's another backend. It imports and calls core functions and adds a linker step, which is already familiar from native platforms. It didn't change how people build or test Rust much beyond what they were already doing for `wasm32-unknown-unknown`. I think Rust is on the leading edge here, and that formula will let more languages put support upstream. If you already support WebAssembly, it feels closer to the normal workflow. Requiring a JavaScript runtime to test it and asking developers to learn and write JavaScript is a bigger change. I can't think of any patches rejected because a project was opposed to including JavaScript, but I haven't looked for examples.

- LW: I'll try to look for examples before next time.

- BV: Another reason the JavaScript route is harder to upstream is that it's more bespoke. There isn't a spec for what needs to be done, and how developers are expected to use the output is bespoke too. If you build Go for a native platform, you get an executable and everyone knows how to run it. If you target WebAssembly, you have to find the wiki page that explains the project's custom JavaScript and how to set it up. That adds documentation and support work.

- FM: Is that because it's WebAssembly, or because it's the web?

- BV: The JavaScript glue part is about the web. I also think it's partly about WebAssembly, because it lacks a standard executable or library format beyond a core module.

- LW: We have 14 minutes left. We could switch to the walkthrough. I have it open. Ryan, does that make sense, or has anyone added anything else to the agenda?

- RH: Sounds good. The plan was to cover the problem statement and then go through the walkthrough. Luke, is the action item to put a version of the problem statement in the Component Model repo through a PR?

- LW: There'll be a PR we can look at, and we'll probably mention it in the subgroup.

- RH: Should we start reading through the walkthrough? We also have a question queue, though I haven't checked it recently.

- LW: Maybe we can take questions as soon as we see the relevant syntax in the walkthrough. That might give people better context. We can take those questions as we go, like eager work stealing, and queue up the rest for a depth-first or breadth-first pass. Let's start with Hello World and see how far we get.

- LW: Here's a Hello World component. I'll make it bigger and go through each definition, which is what the rest of this section does. A component, like a module, is a sequence of definitions.

- LW: For a core definition, the convention is to put a `core` token after the opening parenthesis. The rest is core WebAssembly. That token tells you to switch to your existing core WebAssembly parser or decoder. It's nested in the text format and inline in the binary format, so you can recurse into the core WebAssembly decoder.

- LW: You can already bind an identifier at the top level of a module, so we'll use that to refer to the module later. Embedding the core module declares it. We have to instantiate it explicitly before it can run. This is `$main`, which is index 0 in the core module index space.

- LW: For Hello World, we have a memory with the greeting in it and a greeting function with a return value. Skipping ahead to the type of the whole thing, it's a component that exports a greeting function that returns a string. This is WAT syntax extended to components. We'll talk more about the string type.

- LW: Back in the core module, the greeting function returns an `i32`.

- LW: We need to communicate a pointer and a length to refer to the string in memory. We aren't using multiple return values because of toolchain limitations. We want to address that in the next ABI iteration, and work recently started on fixing multiple-return bugs and getting LLVM and Clang into a state where we can use it. Hopefully that'll be ready in time. For now, we return a single `i32` pointing to a pointer-length pair in memory. For simplicity, we'll store the pair at offset 0, which I'll call the return pointer. The pointer stored there is 16, the address of the segment containing the string. The length is the length of “Hello World,” with no null terminator. Then we return the pointer to the pair.

- LW: The Component Model specifies how this `i32`, which is 0 here, turns into a string. We'll get to how it knows to do that. For now, that's what the core module does.

- LW: The module is dead code until we instantiate it. A core instance definition puts a new instance in the core instance index space. There are several expressions you can use there, but the main one is `instantiate`, which instantiates the module. We'll see later where imports go. There are none here, so we say `instantiate $main`, creating an instance and binding it to `$main` in the core instance index space.

- LW: We have an instance, and now we want to project its functions out. We call these projections aliases because the functions already exist and we want to name them in a different index space. Here we create a core alias for the greeting export of the main instance and bind it to this identifier. Thomas?

- TL: One question I had about the design is to what extent aliases are nice to have. Could you simplify it by putting everything directly into the original index space and dropping aliases? I don't have all the index spaces in mind, so this might be a category error.

- LW: That came up early on. When you make an instance, should it immediately inject everything into the different index spaces?

- LW: It has its own complications. You could be putting a lot of things into the index spaces at once. Then there's the text format question of how to bind indices to all those things. You could imagine a complex syntax in `instantiate` that labels them all.

- LW: It's useful to have a single thing that's a bundle of other things. An instance is that bundle, and we can import it.

- LW: The general WebAssembly principle is that anything you can define, you can also import. We want to import instances for hierarchical naming, and the same core export alias lets you project from an imported instance. If we have aliases for imports, we'd want to use them for instantiation too. Removing export aliases would mean removing instances entirely.

- TL: I saw that imported instances give you arbitrarily nested namespaces, which is nice. Could you do a breadth-first search over the tree of imported things and insert them all into the top-level index spaces as you visit them? The indices would get large, but you wouldn't need aliases for instantiation or imports.

- LW: Some of these decisions were made so long ago that it's hard to remove one and say what breaks.

- FM: One thing is duplicate symbols. If you've imported more than one module that exports the same name, you have to distinguish them.

- TL: We already allow duplicate imports.

- FM: I'm talking about exports. I want the foo from this module and the bar from that module without having to distinguish duplicate symbols.

- LW: The argument would be that we're always appending indices, so you always get a fresh index and that's what matters. We'd ignore the symbol name. But that reminds me of a good reason for aliases. We want names to be the public contract of a component. If positional indices are the public interface, you get the fragile base class problem. Adding something in the middle breaks existing users of those indices, so you can only ever add things at the end. That's a problem in COM and some DLL-based code loading. I think name-based linking is a good reason for aliases.

- TL: What do you call these alias constructs?

- LW: Alias definitions.

- TL: So alias definitions translate from name-based linking to the index space used in the rest of the binary format.

- LW: That's right.

- TL: Let's add that to the explainer.

- LW: Good point. There are three minutes left, and I think I'll remember this. Next time I'll have a to-do document open. Name-based linking comes up repeatedly. We've aliased two things and now have an index into the core function index space and an index into the core memory index space. We got both from the core module. Next is lifting, where we say `canon lift`. I've wondered about “canon.” It goes back to when there were custom adapter functions and this was the simple, canonical way. This is where the ABI comes in. Lifting takes something from the core level to the component level, and we need to specify how. We specify which memory because there can be multiple memories, and they can be 32-bit or 64-bit. We also specify the string encoding. UTF-8 is the default. The other two options are UTF-16 and Latin-1 plus UTF-16. The latter is for engines such as Java, C#, and JavaScript that can use compact, one-byte Latin-1 strings or two-byte UTF-16 strings, with a bit to select between them. Lifting gives us a function in the component-level function index space. This greeting is distinct from the core module's greeting. It has a component-level type, so we can export it from the component.

- LW: There are only two minutes left, and I'm sure there are a lot of questions about lift. Should we pick up here next time?

- RH: That seems like a good stopping point. Thanks, everyone. I still have to post last week's notes, so I'll add these as well. I'll try to post the next agenda earlier. Today's went up an hour before the meeting. I expect we'll continue with the walkthrough.

- RH: The next meeting is on the 23rd, the week of Thanksgiving in the US. I'll be around, but if a significant number of people can't attend, we can consider postponing.

- RH: Sounds good. Thank you, everyone.

- LW: See you next time. Thanks, everyone.
