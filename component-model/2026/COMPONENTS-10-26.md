![WebAssembly logo](/images/WebAssembly.png)

## Agenda for the October 26th, 2026 video call of WebAssembly's Component Model Subgroup

- **Where**: Zoom
- **When**: October 26, 4pm-5pm UTC (October 26, 9am-10am Pacific Time)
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
    1. How do we want to operate and what do we want to cover first? (Ryan Hunt/Luke Wagner, 15 minutes)
    1. Open discussion of problem statement and scope (Ryan Hunt/Luke Wagner, 45 minutes)
1. Closure

## Meeting Notes

### Attendees

- Sébastien Doeraene
- Francis McCabe
- Brian Sletten
- Victor Adossi
- Rikito Taniguchi
- Ben Visness
- Joel Dice
- Alex Crichton
- Chris Ching
- Jim Teichgraber
- Alex Shefer
- Roman Volosatovs
- Zalim Bashorov
- Thomas Lively
- Dan Gohman
- Brendan Dahl
- Derek Schuff
- Deepti Gandluri
- Luke Wagner
- Ryan Hunt
- Mendy Berger
- Michiel Van Kenhove
- Andreas Rossberg

### Discussions

- RH: Hello everyone, welcome to the first Component Model Subgroup meeting. I'm Ryan, and I work at Mozilla. Luke is my co-host.

- RH: I think we have a two-part agenda for today. First, how do we want to operate, and what do we want from the subgroup? That's the meta-meta of the Component Model Subgroup. Second, we'll talk about the problem statement and scope for the Component Model. That's the meta. Once we have some agreement on that, we can get into the proposal. A couple layers of meta to get through.

- RH: Luke and I were talking last week about how we could operate here. I think the most important thing is for everyone to understand the problem statement and scope. What problems are we trying to address, and which ones are outside our scope? Luke and I worked on a document listing concrete problems we think components can address. Luke did most of the work. I'd like to spend most of today going through it and having an open discussion. If there's a lot more to discuss, we could do that again in two weeks.

- RH: Once we get through that, Luke wrote an incremental walkthrough of the Component Model up to the async parts, and it's up in a pull request. I think a lot of people here have already looked at it, but it would be useful to go through it together.

- RH: It's a good opportunity to ask both small questions and larger discussion questions. I've found it helpful to keep a queue to track questions. When a big discussion topic comes up, we can add it to the queue instead of going depth-first into it. We can keep going until the queue is empty or we've run out of things worth discussing, then reconsider the next step. I think it'll take quite a few sessions to get through the walkthrough and the questions it raises.

- RH: Does that seem reasonable? Does anyone have other ideas?

- RH: We're ahead of schedule. Luke, do you want to start talking about the problem statement?

- LW: I think it was Francis' idea at the last CG meeting to start with some motivation and problem statements. We tried to collect problem statements that felt evocative. There were a lot of choices and groups of related problems, so we narrowed them down to five and put them in an outline. For each problem statement, I listed consequences, which are more general and downstream of the problem, and causes, which are more technical and focused. I also listed challenging requirements. What keeps us from solving this easily on its own or whenever we want to? That's how I organized the document.

- LW: I'll share my screen and walk through the top-level problem statements first, then we can discuss each one. Number one: WebAssembly Web API performance is slower than JS. Theoretically, WebAssembly should be faster.

- LW: Number two: WebAssembly has a worse developer experience than other native platforms for most languages, tools, packages, and frameworks most of the time. The experience we're looking for is “my existing tools just work with Wasm.”

- LW: Number three: There's no easy, standard, portable way to package a reusable library using WebAssembly for cross-language reuse.

- LW: Number four: If you want to dynamically link multiple WebAssembly modules that share memory, for all the usual reasons native platforms use DLLs, you can't do it in a standard, portable, upstreamable way.

- LW: Number five: If you want to dynamically link multiple WebAssembly modules that don't share memory, for all the usual reasons native platforms use multiple processes or containers, you can't do it in a standard, portable, upstreamable way.

- LW: Why these five? They're distinct problems and could hypothetically be addressed by distinct solutions, features, or additions to WebAssembly. However, they overlap enough to allow a smaller set of shared solutions.

- LW: I think you can boil these down to two things: ABI and linking. One solution is to standardize a mechanism for making efficient calls across Wasm–host and shared-nothing Wasm–Wasm boundaries. It would use a high-level typed function interface that supports relatively idiomatic bindings to many languages and provides an efficient core WebAssembly API. This would address problems 1, 2, 3, and 5.

- LW: The second is to standardize a mechanism for linking Wasm modules that's flexible enough to fully control the sharing of imported and exported core WebAssembly definitions and doesn't require file system emulation. This addresses problems 2, 3, 4, and 5. The overlap with these two solutions is why we grouped these five problems together.

- LW: Let's look at each one in more detail. Would it help if I shared the link so people can look at the document themselves, or is screen sharing better? If you're talking, I can't hear you.

- RH: I saw a thumbs-up, so I think people would like it.

- LW: I'll put it in the document.

- LW: The first problem is that WebAssembly Web API performance is slower than JS. Theoretically, WebAssembly should be faster.

- LW: One consequence is that you have to architect your web app around WebAssembly Web API performance cliffs.

- LW: WebAssembly can add existential risk to your project. In these two public postmortems, the teams tried WebAssembly, ran into DOM or other Web API performance problems, and wrote about why those problems led them to move away from WebAssembly.

- LW: More generally, WebAssembly feels second-class on the web if it doesn't have access to the same APIs at the same speed as JS.

- LW: One technical cause is that WebAssembly doesn't have an efficient way to call high-level Web IDL functions from a low-level Wasm import. Calls mostly have to go through JS.

- LW: Some requirements make the problem challenging. We need to support 32-bit Wasm, 64-bit Wasm, multi-memory, and Wasm GC. We can't just say “the memory.”

- LW: We need to parameterize by various ABI options, including which types to use and which functions might be involved in callbacks. This makes it hard to specify these as simple built-ins with names and fixed types, as we've done with JS built-ins so far.

- LW: We need to keep core WebAssembly minimal, low-level, and language- and host-agnostic. Any discussion on this problem statement?

- FM: Is there any evidence that it's slower?

- LW: I think it's pretty well demonstrated now. These are real-world examples that people spent a lot of time on. As for whether JS glue code is slow, Ryan and Ben's experiments show that it is for some workloads. It depends on the workload.

- RH: If you take existing bindings generators and do straightforward translations between JS snippets and Wasm snippets in different languages, it's anywhere from 2× to 3× slower on the Wasm side. It's workload-dependent. You can go to great lengths to structure the application to minimize crossings. You might define a serialization format in an ArrayBuffer, then interpret it and make the API calls on the JS side. It takes a lot of effort. For these two projects, I think it's usually hard to justify that effort for Wasm, especially if you need a lot of interaction with the browser.

- TL: It's a lot of effort either way. You put a lot of effort into finding the optimal way to do interop for your app or into the Component Model. Once we have the Component Model, it may no longer be a lot of effort for the app, but we're moving the effort around. It's a hard problem.

- RH: It's a question of who's doing the work. Do we put the effort into a shared, standardized solution, or do individuals redo the work for each application?

- TL: We recently revisited our old benchmarks, this time with WebGPU. We looked at whether using our fast API calls to go more directly from Wasm to WebGPU was any faster than going through glue code. The picture hasn't changed. Glue code overhead is negligible for that workload. It depends on the workload, but this is a data point where there isn't a serious issue.

- RH: Ben, do you want to go?

- BV: In the WebGPU case, aren't most of the parameters already numeric? My understanding is that it mirrors typical native graphics data, so you aren't passing a lot of strings, objects, or records.

- TL: That's fair. WebGPU is the best possible case. It uses low-level numerics, so the ABI problems aren't that bad. There aren't a lot of conversions at the boundary, and the API does a lot of nontrivial work that swamps the boundary-crossing cost. It's not an adversarial benchmark.

- LW: GPUs are also designed to batch aggressively, so they're already trying to minimize the number of calls.

- FM: I have another question. Is there any hope that we could make it faster?

- RH: I did a little prototyping and presented it at the last in-person CG meeting. In the benchmarks I mentioned, with straightforward transliterations of DOM API calls to Wasm, direct calls through a Component Model prototype can reach parity with JS or even be slightly faster. That's significantly faster than going through existing bindings generators. Sebastien?

- SD: I think the cause can be reworded. The problem is that going through JS is slow. Calling JS apparently isn't going to become much faster. If Wasm-to-JS calls were fast, having to go through JS wouldn't be a problem.

- RH: That makes sense.

- LW: They're already pretty fast, and there's still overhead. They used to be really slow and got a lot faster.

- SD: Even if you're calling JS without calling the DOM, it still shows up every time. If it's in a loop, it comes out on top of the profile every time.

- TL: It seems like a small wording tweak, but I think it's an important reframing. If you say calling DOM is the problem, all your solutions have to remove JS. If the problem is that calling JS is slow, another possible solution is to make it faster. That may or may not work or satisfy other design goals. If we're isolating the individual problems, I agree that it makes more sense to call out the current overhead of calling through JS.

- LW: Is that the user's end goal? If I want to call a Web API, I'd like that call to be fast. I may not care how it works under the hood. If calling through JS is fast, that's fine. If you can remove the JS call, that's fine too.

- TL: The top-level item, “WebAssembly Web API performance is slower than JS,” sounds good. I agree with Sebastien about how the cause is worded.

- LW: Calling JS is slow?

- TL: Yep.

- RH: From an engine perspective, there's overhead when going from Wasm JIT code to JS JIT code. There's also the cost of converting data types. If your goal is to call a Web API, you want to elide the intermediate conversion from Wasm values to JS values before converting to internal browser values. If your goal is to call JS, you want to make the conversion to a JS value as fast as possible. You get different solutions depending on your goal. Making the conversion to JS values fast only gets you partway. Eliding that conversion in as many cases as possible is where you get the biggest win for Web API performance. Francis?

- FM: Web IDL calls are designed to be called from JavaScript, and there are more than 10,000 of them. Depending on what you're trying to do, one could suggest refactoring the IDL itself to make it more WebAssembly-friendly. Floating-point values are one example. There's an allocation for a floating-point value when we go from WebAssembly to JavaScript. Dictionaries are another. Web IDL itself isn't very friendly to WebAssembly.

- RH: I'm not sure what changes you're thinking of. How could we make dictionaries more friendly to Wasm? When there's a Web IDL dictionary value, there's a conversion routine from JS values to a dictionary, but there isn't one from a Wasm value, so you have to go through JS. If you mean adding a path from Wasm values to Web IDL values, that's in the realm of what we're talking about here. Ben?

- BV: Francis, as I've looked into this, I've been surprised. I expected more of a mismatch between WebAssembly and Web IDL because they took JavaScript APIs and plastered some types on them. In practice, Web IDL was written with browser implementation in mind, so it imposes enough regularity on the APIs that mapping from WebAssembly constructs to Web IDL isn't much of a problem. By WebAssembly constructs, I mean whether you can come up with a coherent lowering of a function or operation into a core WebAssembly function.

- FM: It could be worse.

- LW: Any more discussion on the first problem statement?

- RH: Thomas, what sort of evidence would Google like to see that this is a problem? How could we help motivate this more strongly?

- TL: Your presentation at the CG meeting had some good data. Ideally, we'd see profiles of real-world applications where this is a problem. It's easy to create microbenchmarks that highlight the overhead, and there's no doubt it exists. Does it matter in practice? I'll read the postmortems Luke linked. We'd like to see real-world programs where the overhead makes the end result worse for the user or prevents a team from using WebAssembly as planned, like in those postmortems.

- TL: We've also seen a React-like framework written in Dart that's faster than JS despite the boundary crossings because everything else is faster. If we made the crossings faster, it might be even faster than JS. That would be nice, but for that use case, the Dart team is already faster than JS and has accomplished its goal.

- LW: They'd probably want a 20% performance improvement, though.

- TL: For sure. More real-world examples would help show that this is worth solving and worth putting a lot of resources into.

- RH: Would you say there's enough evidence to tentatively believe there could be a problem and keep looking at it?

- TL: Absolutely.

- LW: Zalim?

- ZB: Thomas, if we see performance improvements on Dart, Flutter, or Compose benchmarks, could that be convincing for Google?

- TL: Yes. I'm glad Ryan is prototyping this in Firefox so we can run those benchmarks on the web. If a benchmark shows a performance improvement outside the web, it's hard to say how that would translate into V8, for example. Performance wins on top of Ryan's Firefox prototype would be compelling for us.

- LW: Any more comments on the first problem?

- LW: Moving on to the second problem. WebAssembly has a worse developer experience than other native platforms for most languages, tools, packages, and frameworks most of the time. We're focusing specifically on the experience of “my existing tools just work with Wasm.”

- LW: One consequence is that developers with limited R&D budgets are unintentionally locked out of using WebAssembly. It takes too much effort to get started. It's great that about 5–6% of page views use WebAssembly, but its use still seems relatively limited and niche. Its growth may be slower than some of us would like, and each improvement takes a lot of effort.

- LW: One cause is that doing anything nontrivial requires JS glue code. That excludes otherwise valid WebAssembly embeddings that could have been part of the ecosystem. This leads to fragmentation, which makes it hard to coalesce efforts and grow an ecosystem. Ecosystems grow around common tools and standards. Having to pull in a little JS for almost anything prevents that broader ecosystem from emerging.

- LW: Even if you decide to use the JS glue code and only run where there's a JS engine, upstreaming that code is a nonstarter for many non-JS projects. If I'm a Python project, why would I want to commit JS code? That limits upstream support and leaves people building bespoke downstream tools from those upstream projects.

- LW: This is an effect we see across the ecosystem. To address it, we need to support the diversity of WebAssembly, from small to large hardware and from minimal to rich API surfaces. People want standard APIs as well as APIs tailored to their own embedding.

- LW: We need something upstreamable that can run in the browser, where some JS may be fine. Page load time and download size matter, so we don't want too much of it. We also want to run outside the browser without JS.

- LW: Any thoughts on the second problem?

- TL: How much do you see this as a problem strictly in the context of the web?

- LW: To Ryan's point about being second-class, you can't just use arbitrary tools right now. Even if use cases outside the browser motivate upstream Wasm support, web developers benefit when their tools already support Wasm upstream and just work in the browser. JS glue code may be fine in the browser, but if omitting it gets support upstream, the tools work in the browser too. I think it does matter. I'd welcome other opinions.

- TL: We'd love to see more toolchains support Wasm. If they're more likely to support it when they don't need JavaScript glue code, that's great.

- RH: It's nice to do normal platform development. In Rust, for example, you can pass the Linux target and more or less everything works, without having to find downstream tools to get support. We're developing a prototype in Firefox, and we've been able to get a Rust compiler target for `wasm32-web`, with Wasm32 as the instruction set and the web as the OS target. It'll be Tier 3 because this isn't standardized yet, and a lot of upstream compilers care about standards. That's part of why this matters, but it's a chicken-and-egg problem. As this becomes more concrete, toolchains can see that it could become a Tier 1 target they support. Francis?

- FM: In my opinion, incorporating this as a top-level goal for a standardization effort is too open-ended. It feels like boiling a couple of oceans. I don't disagree with the sentiment, but I don't think it belongs in a problem statement for a standardization effort.

- RH: Do you have an alternative that captures the feeling?

- FM: When I presented requirements, I separated three levels. First, what are you trying to do and what problem are you trying to solve? Second, what are the critical success factors? Third, what are the requirements? In those terms, this belongs more under critical success factors than as a top-level goal. It feels too big to address in one go, especially as a sub-goal of the WebAssembly standardization effort. The success factor would be that the developer experience doesn't get worse.

- RH: These are user-focused problem statements. In the tradition of web explainers, before you set out to do something, you capture what the problem is from a user's perspective. It isn't something we typically capture in our proposals, but it comes from the user's experience. A worse developer experience is motivating. I'm open to other ways of phrasing it. I think this wording keeps it tied to users. If we added precise goals or critical success factors to the repo, I don't know if this is what we'd put there. The intention here is to state a user-facing problem that motivates work in this area.

- FM: I don't disagree with the sentiment.

- RH: Ben had his hand up next.

- BV: I think the worse developer experience is worth thinking about, even if it's vague. There are many ways the WebAssembly developer experience could be better. One large but more concrete part of that is what it would take for WebAssembly to show up in compilers as a real target, the same way existing operating systems do. Today you can compile an application for macOS, Linux, or Windows, but not for the web. From the point of view of many applications, the web can be treated as another operating system. What's preventing WebAssembly from being added to compilers that way today? That specific problem covers a large part of the broader developer experience question and is perhaps more fun.

- RH: That makes sense.

- LW: Makes sense to me.

- RH: Thomas?

- TL: My question is for toolchain developers who've experimented with or shipped Component Model support in their compilers. It takes a lot of resources to grow the WebAssembly ecosystem, from both library and compiler developers. How easy was it to add Component Model support to the toolchain, and what was the return on that investment?

- TL: How much does the developer experience improve? “My existing tools just work with Wasm” is the goal here. How achievable is that? You can have a Rust target or the equivalent in another toolchain. What do you do with it? There are extra tools you have to learn to compose, deploy, or package components. How close can the developer experience get to what you already do by default?

- RH: Jim, do you want to go?

- JT: Can you hear me?

- RH: I can hear you.

- JT: On the Kotlin Wasm side, we've been working on Component Model support for roughly nine months. It's natural for a proposal that isn't standardized yet, at least as part of the core WebAssembly standard, to have a much worse developer experience at first. You need specialized tools to read components. A lot of existing tools either notice the different magic number and tell you they don't support components, or fail an assertion somewhere, which is always fun.

- JT: It's hard to use the current Component Model implementation as a benchmark for whether the goal makes sense. It's hard to measure that goal with our current implementation. It should guide us as we go. It's natural with new technology, and the Component Model does add complexity. The binary format gets more complex, and tools will take time to respond. It makes sense to help that along as we go. How can we say in advance how much the developer experience will improve when we don't have the tools yet? There isn't much incentive to build them while it isn't standardized. It's a chicken-and-egg problem.

- TL: That makes sense. We see those all the time. Thanks.

- RH: Sebastien?

- SD: When you say the developer experience is worse than usual, you need to define what's usual. In Scala, targeting WebAssembly or JS is a worse developer experience than targeting the JVM. But targeting the web with Scala.js or Scala Wasm is one config change in the build file, so the developer experience is exactly the same for Wasm and JS in our toolchain.

- SD: Our biggest difficulty with the Component Model, both for the compiler and for developers using it, is GC. We have a GC-based language, and the Component Model is currently hostile to a GC approach. It makes the APIs awkward because you suddenly have to care about things you wouldn't normally have to care about in a GC language. For targeting the web, that gives us a worse developer experience than standard WebAssembly with the JS API.

- SD: For other operating systems and environments we'd like to target, we're currently tied to a JS host. The Component Model gives us hope that we can target other environments. The web and JS on the web may be too difficult a benchmark, but we're looking forward to reusing the ecosystem with non-web components. We'd take the Component Model on the web too, but that's not our biggest developer experience problem.

- RH: Zalim?

- ZB: The Component Model is at an early stage, especially for GC languages, and there are developer experience problems. For us, the main promise has been delivered. There's one language-agnostic way to define APIs, and if your toolchains support the Component Model, you get the API definitions for free. If a service or Web API has Component Model definitions, we can integrate with those APIs easily, and it works.

- LW: I liked Ben's comment. One way to make this more specific is to focus on compiler targets that make Wasm like an OS. I won't try to write that live, but I'll capture the idea and work it in for next time.

- RH: It's a chicken-and-egg problem. The lack of a standard is a big blocker for WebAssembly becoming a normal target in many places. It's hard to evaluate how much simpler things would be before we get closer to having a standard. We normally deal with this by making prototypes and a proposal available and meeting in the middle. With the Tier 3 Rust target and the Firefox prototype, hopefully we can see whether it makes the experience better and by how much. We don't need to fully standardize it to find out, but we do have to get partway there.

- TL: One note on that. A lot of GC languages are meant to be “write once, run anywhere” in their native versions. The OS isn't supposed to matter. As you work on the wording, I'd encourage you to make it inclusive of toolchains where the OS isn't supposed to matter. What's the goal for a toolchain like that? Is it one extra flag?

- LW: We share the goal of avoiding too much emphasis on a particular OS. But Wasm32 is raw, like saying x86. If I generate an ELF binary, it isn't just x86. It's x86 plus a wrapper like ELF or Mach-O, enough of the OS to create a whole executable. Wasm32 on its own tends to be just raw instructions.

- TL: That's a Rust, C, and C++-centric way to look at it. If you're coming from the Java ecosystem, it's different.

- LW: Go, too.

- TL: Sure, and Go. But there are still plenty of languages where you're not thinking about that.

- LW: What about Java or GraalVM Native Image? I'd expect you to target an OS when compiling Java to a native image.

- TL: I've never used it myself, but how does the developer experience compare to normal Java? Maybe that's also a step down. The developer experience we're aiming for doesn't have to be identical to doing what Oracle's Java documentation says. That sets the bar too high. We've heard from several people that this isn't working well for GC languages so far. I hope we can state the goal in a way that's inclusive of GC languages.

- LW: Are there limitations for GC beyond the lack of a GC ABI? A GC ABI is a matter of time and resources.

- SD: The more fundamental issue is the requirement to explicitly drop resources. Compiling to a linear memory ABI is an engineering task for a compiler author. Even with a GC ABI, if we have to explicitly drop resources, the experience is still worse than with a regular API in the Java Development Kit, for example. You know you have to do some things explicitly, like closing a file. But if the resources are internal and memory-like, you shouldn't have to track them or know who owns them. There isn't supposed to be an owner.

- LW: Would post-mortem finalization at the ABI level address that?

- SD: Yes, if we could somehow...

- FM: I think this discussion is a bit in the weeds.

- LW: I wasn't aware of a GC issue beyond the lack of a GC ABI, which I think would have to include post-mortem finalization to be complete. That's a known to-do and a source of tension, but it's fixable. I wouldn't see it as inherent to the developer experience.

- SD: The developer experience isn't affected by the ABI itself. That's a compiler author's problem, and it's solvable.

- LW: I agree. There's work to be done, and the GC ABI is very important.

- FM: Languages like Java have challenging features. At the moment, flavors of Java have been ported to WebAssembly, but Java itself hasn't. Supporting all of Java requires supporting reflection and class loaders, which we don't have a way to handle in WebAssembly at the moment.

- LW: Some of that can't be fixed at the Component Model level. We'll have to evolve. But if we provide a clear, language-agnostic target that doesn't require upstreaming JS glue code into the JVM, that might make it easier for them to target Wasm and do work that would otherwise have been harder. The browser is a clear target, but if Java wanted to produce Wasm to run outside the browser, what would the target be today?

- FM: Running the JVM is the simple answer, I think.

- LW: Maybe they don't care about Wasm. But we've talked to people who want to run Java as Wasm in AOT mode in environments where they can't use JVMs today. It's a real use case. Whether it's mainstream is another question. Java is a whole discussion on its own.

- RH: We've got about two minutes left and three more bullet points. We can continue the discussion next session. I think we've reached the end of the developer experience point. Does anyone have anything else to say about it?

- RH: Next time we'll continue with the remaining points. The agenda in the meetings repo links to a Google Doc for the discussion queue. I'll include the link in the next agenda too. Anyone can add Component Model questions. We'll try to put them in a reasonable order. Please add your name so we know who asked and can make sure you're there when we discuss your question.

- RH: We'll give you an extra minute back. See you all in two weeks.

- TL: Thanks, see you in two weeks.
