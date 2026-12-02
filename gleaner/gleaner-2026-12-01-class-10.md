# Gleaner - 2026-12-01-class-10

The 2026-12-01 class teaches how to plan Engine changes as a spoken ask-mode conversation, with built-in compaction, replay opt-out, and a Workshop environment Plugin as worked cases, and how Gemini and the Tidy Rust prompt removed 24,000 lines of duplicated Rust.

- Source: 2026-12-01-class-10.md
- Span: 0:28 to 53:45
- Chunks: 2
- Items: 65 (29 design points, 18 teachable, 8 principles, 2 open questions, 8 to do)
- Gaps: None

## Design Points

1. **Guide title from writings** [8:08] - Run on a person, the guide-writing tool ingests all of that person's public statements and titles the guide after the most teachable subject the person writes about.
2. **Workshop as networked IDE** [9:26] - Runvil Workshop [Runville Workshop] should eventually build tools into the IDE for sharing work and getting it reviewed, becoming a networked development environment that works the way the team works.
3. **Built-in compaction** [10:15] - The customizable compaction parameter would be removed and compaction built into the Engine, because keeping compaction logic in Lua [lia] forces every prompt to carry or include that code.
4. **Compaction metadata on messages** [12:17] - Prompts would steer built-in compaction by attaching metadata to messages, such as marking image-generator output discardable or keeping a loaded rulebook whole in context across compactions.
5. **Ask mode enforcement** [14:12] - Ask mode works three ways: a system-context message, a notice on the first prompt after switching, and a flag making built-in tools refuse edits and denying the shell tool, whose edits the harness cannot see.
6. **Prompts seeing their environment** [16:10] - Prompts with an environment, like an agent window, need an interface to see open windows, files, and terminals, while a command-line tool such as Papergate [paperweight] has none.
7. **Environment state versus replay** [16:27] - Live environment state breaks replay, because a reloaded prompt may see different windows and replay needs largely stateless tools, so prompts must take over their own replay before Workshop injects UI state.
8. **Replay opt-out** [16:58] - A prompt could opt out of replay by adding `replay false` to its front matter and restore itself, which suits a single-section prompt that needs only its messages array.
9. **Replay opt-out constraints** [17:32] - Replay opt-out fits the existing architecture, under two known constraints: no yielding across C/Rust frames [sea rust frames], and file contents stay in the virtual file system.
10. **Rust compactor** [18:58] - The compactor would move from a Lua function in the tool loop into Rust and must be async, because summarization may need inference, an HTTP request to the Gateway.
11. **Yielding through Lua** [19:40] - Because Lua calls the Rust compactor, each await must yield back through the Lua interpreter, the prompt's Lua, and Lua coroutines, which the discussion found possible.
12. **Chip design** [22:41] - Chips in an agent window should render as filled rounded-rectangle lozenges with an icon and a distinct color, giving hover feedback and an X button to remove them.
13. **Workshop chip UI** [23:23] - Runvil Workshop [Runville Workshop] cannot yet add files or run prompts through chips; some architecture exists, but finishing it needs a UI person, likely one who understands TypeScript.
14. **Unified tool description** [23:55] - The tool info struct has many slightly different copies across ad hoc tools, Pack-installed tools, and MCP functions; since MCP functions, tool calls, and prompts share one API, one struct should describe all three.
15. **Workshop environment Plugin** [27:34] - Workshop would provide a Plugin offering prompts a Lua table of functions reporting windows, their names and paths, mounted directories, git repositories, and open terminals, so the prompt can enrich context.
16. **Environment data channel** [28:03] - The current Plugin architecture centers on tool calls offered to the model, but environment data is offered to the prompt's Lua, which injects it as context, so tool calls do not fit.
17. **Lua prelude limit** [28:27] - A Pack's Lua prelude is put into every section, but objects it defines can only make tool calls, so Lua objects attached to Rust code need another mechanism.
18. **Native prelude** [29:22] - A native prelude is Rust code running in a Plugin with direct access to the Lua engine, so it can create objects in the Lua virtual machine.
19. **Exporting mlua** [29:40] - Supporting native preludes requires exporting all of mlua [M lua], the crate that wraps the Lua engine, through the Plugin API.
20. **Enrichment point** [30:16] - In Workshop's agent window prompt, open-window context would be added inside the loop just before each message from the user.
21. **Gemini crate cleanup** [32:48] - A Gemini cleanup of the crates, from a microphone-narrated prompt, cut needless clones and duplicate functions, then recombined structs the size rules had split, removing 24,000 lines in two pull requests.
22. **Layered Engine call stack** [34:04] - The Engine's code forms a stack of layers, with public API functions at the top calling non-public working functions, down to leaf functions that call nothing else within the crate.
23. **Engine lifecycle phases** [37:10] - Gemini's lifecycle angle groups the Engine's functions by when they run: Host startup, parsing, preflighting a run, step in effect, stop, cancel, and teardown.
24. **Size caps caused splits** [37:46] - Gemini's analysis found that the workspace's size-cap rules forced functions, modules, and types to be split, so the rules themselves created some of the code problems.
25. **Tidy Rust prompt** [39:48] - Tidy Rust is a reusable prompt, kept with the planning tools in tools-public [Tools public], that turns the rules and steps of the cleanup session into a tool to run on any codebase.
26. **Tidy Rust on Vibelight** [40:49] - Running Tidy Rust on Vibelight removed 1,500 lines, including needless copies of objects that Vibelight's code had been making.
27. **Tidy Rust on Workshop** [41:41] - Running Tidy Rust on Workshop produced a pull request that removes the structural limits and numeric ratchets, cutting 5,000 lines.
28. **Subagent instruction file** [45:46] - Tidy Rust dispatches its subagent through XML tags and a file of instructions, so the subagent loses nothing to summarization.
29. **Workshop tab restoration** [52:17] - Workshop now restores its tabs, though not the whole agent window, from a database it keeps for each thread.

## Teachable Material

30. **Slop defined** [1:47] - Slop is the name for AI smell in model output: sentence structures and wording tics, common in earlier Anthropic models, that weaken the writing.
31. **Gemini as writer** [2:03] - Gemini, picked as the model in Cursor, writes well, handling long-form fiction and fact-based committee work without noticeable AI smells, and even at its highest settings has so far avoided bloated overthinking loops.
32. **Conversational book revision** [3:37] - Revising a Claude-written book in Gemini worked conversationally instead of through elaborate plans: discuss likes and dislikes, remove Claude [clod] anti-slop guardrails, review samples, then request a full rewrite.
33. **Claude's slop tells** [4:16] - Claude's slop tells include "It's not X, it's Y", three-adjective "X, Y, Z" sentences, negation as reference, appositive stacking [a positive stacking], and sentences that explain themselves twice; Gemini's output lacks them.
34. **Moat concept** [6:47] - A moat, like the water around a castle, is anything that keeps competitors from catching up, such as Apple's App Store, Google's search engine, or regulation that holds rivals back.
35. **What compaction does** [11:20] - Compaction, arguably a harness's most important algorithm, decides what context to keep, discard, or archive so the model can retrieve it when needed without overloading the context again.
36. **Image bytes in context** [12:17] - Every image-generator tool call puts the image bytes into the context, so generating 20 images triggers compaction; marking that output discardable trims the images without summarizing anything.
37. **Planning by conversation** [15:36] - Planning a change starts in ask mode with the relevant repositories in context and continues as a conversation spoken through a microphone, which can later become a plan to execute.
38. **Context enrichment example** [26:47] - When a user asks "what's wrong with this?" without naming a target, open-window information in the context lets the model infer the open file is meant and examine it.
39. **Ripple effect of changes** [34:49] - Refactoring a leaf function has no ripple effect on the functions above it, but changing a function near the top ripples down, and a function it stops calling may become dead code.
40. **Call-graph cleanup prompt** [35:28] - A code-reduction prompt can have the model view every function in a crate through what it calls, and end with questions on what to trim, shorten, or collapse, forcing answers.
41. **Three analysis angles** [36:49] - Gemini proposed three angles for finding removable code: the vertical call stack top to bottom, lifecycle phases grouped by time instead of crate [rate] boundaries, and horizontal slices following how data moves.
42. **Gemini on large refactors** [42:23] - Gemini can be prompted conversationally, holds its attention across a large refactoring, and delivers results quickly.
43. **Instructions survive compaction** [43:00] - After two compactions, the model building Tidy Rust still used instructions from the start of its context, through Cursor's harness and the model restoring information from what remained.
44. **Prompt from minimal input** [44:30] - Tidy Rust was built from minimal input, namely where to put it, two rulebooks to follow, and an instruction to adopt the surrounding tools' format, with the model producing its plan and four illustrations.
45. **Model choice by task** [47:01] - Hydrogen, fast and cheap like Sonnet or Haiku, serves for loading context and gathering information, Neon for generating code, Carbon for reports and blog posts, and Argon is to be tried for planning.
46. **Fable overthought code** [48:15] - Coding with Claude's Fable model overthought everything, took about three times longer than it should have, and produced unneeded extra code, the theory for why the cleanup tools removed so many lines.
47. **DeepSeek code and prose** [50:11] - A plan made with Carbon and executed by DeepSeek [Deepeek] gave pretty good code, but DeepSeek's prose tries to please and reads simply, and a model writes code differently from prose.

## Principles

48. **Expert algorithms stay central** [11:43] - Algorithms that are state of the art and that users are unlikely to get right, such as compaction, belong with the engineers closest to the harness, with prompts given limited control.
49. **Plan in ask mode** [13:56] - Design conversations about code changes start in ask mode, where the model talks and explains back the request instead of editing, since eager-to-please models may start a change as soon as it is discussed.
50. **Involve other people** [18:09] - Design changes with many decisions should involve other people before they are made, since one person may have blind spots and others need to own the change too.
51. **Honest code reduction** [36:25] - Code reduction must be genuine and measured honestly, losing nothing, so deleting a whole directory to make the code smaller does not count.
52. **Leverage in top layers** [36:25] - In a codebase layered as a stack, the real leverage for reducing code sits in the top two layers, where one change can make the functions below unnecessary.
53. **Needless clones and splits** [41:07] - Cloning an object only to get around the borrow checker, or splitting a module for no good reason, is a defect that Tidy Rust's application of the Rust rulebook removes.
54. **Independent verification subagent** [46:08] - Checking that a cleanup broke nothing belongs in a separate subagent, as in Tidy Rust, so the check is not biased by the earlier work.
55. **Strong model for planning** [47:55] - Planning deserves the deepest reasoning model because the plan has the highest leverage over everything built from it, and a good plan lets a weaker, faster model do the coding.

## Open Questions

56. **Unifying tool structs** [24:57] - How to unify the separate tool info structs for ad hoc tools, Pack-installed tools, and MCP functions into one remains undecided and is complicated enough to need help.
57. **Plugin injection mechanism** [30:41] - How Workshop's Plugin should inject environment data into prompts, such as direct mlua [MLa] injection through a generic delivery mechanism, remains undecided.

## To Do

58. **Choose next plan** [32:11] - Decide as a team which planning conversation comes next, such as compaction, replay, tool info, or the Workshop Plugin, and pick one team member to develop it into a plan with Vinnie (owner: Vinnie, with the team)
59. **Review first cleanup PR** [38:25] - Review the cleanup pull request that drops size caps and recombines split modules and types, removing 12,000 lines across 374 files with all tests passing (owner: Cynthia)
60. **Review Workshop cleanup PR** [42:01] - Review the Tidy Rust pull request for Workshop, which spans 245 files (owner: Cynthia)
61. **Run Tidy Rust** [42:07] - Run the Tidy Rust prompt on one's own code to get similar line savings (owner: everyone)
62. **Gemini subscription coverage** [49:31] - Fix the gap that current Claude Code [clot code] and Cursor subscriptions do not cover Gemini models or Gemini CLI, so Gemini use would quickly run out of credits (owner not stated)
63. **Replay API session** [51:24] - Work together on an API for replay, so the replay features can be implemented in parallel while the existing replay work continues (owner: Vinnie and Kirill)
64. **Workshop databases doc** [52:48] - Write a short markdown file explaining every database Workshop uses, where each is located, when it is created, and what it represents (owner: Kirill)
65. **Write up the notes** [53:10] - Turn the meeting notes and transcript into a polished write-up worth rereading (owner: Andrew Rogers)
