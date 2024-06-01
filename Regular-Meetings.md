# Anklang Weekly Meetings

Welcome to the Anklang Weekly Meetings Wiki page.
Whether you're a seasoned developer, an audio enthusiast, or simply curious about the project, you are invited to join and contribute to our (mostly) weekly video chats about ongoing Anklang developments.

## Meeting Details

Meetings are usually held every Friday around 16:00 CEST/CET via Jitsi.
Related Links:

* **Anklang Jitsi Room**:	[Anklang2020](https://meet.jit.si/anklang2020) - audio required, video recommended
* **IRC channel #Anklang**:	[#Anklang](https://web.libera.chat/#Anklang) - often used to share links and context during meetings
- **Issue Tracker**:		[Issue Tracker](https://github.com/tim-janik/anklang/issues) - milestones are used to focus and prioritize
- **Pull Requests**:		[Pull Requests](https://github.com/tim-janik/anklang/pulls) - PRs may see partial reviews during meetings

## Meeting Summaries

The meetings have been going on for a few years.
Then, recent advancements in LLMs have allowed us to transcribe audio recordings and produce summaries in a partly automated fashion.
The recordings are discarded after the summarization has been finalized.
The summaries are listed here in chronological order.

### 2024-04-18

- **Attendees**: Stefan and Tim

* **JavaScript Signal Proposal:**
  - The IPC binding now uses the [JavaScript Signal Proposal](https://github.com/tc39/proposal-signals) polyfill, which allows for reactive programming by tracking changes in state and updating dependencies accordingly.
  - A limitation exists where `Signal.Computed()` caches the result of callbacks, which is not ideal for functions with side effects or those that need to be called at specific times.
  - A workaround involves adding additional state to invalidate the cache and ensure synchronous callback execution, but this also requires modifications to the Watcher implementation to prevent infinite loops.

* **Anklang Codebase and Lit Elements:**
  - The porting to use Lit elements continued, most of the Vue components have been ported except for the dialog and tree components, which are more complex due to their interaction with the remote C++ backend.

* **SpecMorph and Phoneme Labeling:**
  - Stefan is working on [SpecMorph](https://www.spectmorph.org/), dealing with the phonetic structure of the German language, which involves more nuanced sounds than the standard alphabet suggests.
  - Sven provided a list of 44 distinct phonemes in German, which Stefan plans to use for generating synthetic words to cover all possible sound transitions.
  - They discussed manual labeling of these phonemes in audio recordings as a feasible approach, with Sven capable of labeling at a rate of approximately one label per second.
  - The idea of using AI to automatically label phonemes has been considered, but manual labeling is currently seen as more reliable and less time-consuming than delving into AI based labeling.

### 2024-04-12

- **Attendees**: Stefan and Tim

- **Properties, Notifications, Signals:**
  The Anklang C++ properties emit notifications upon changes. Currently, the JavaScript UI explicitly subscribes to notifications (via the `AseObejct.on()` method) with lots of boilerplate to handle async property value fetching.
  It would be nice to instead make use of [JS Signal](https://github.com/tc39/proposal-signals), a proposed mechanism for state change notification in JavaScript (stage 1). A polyfill is already available.

- **Audio Engine and Automation Lanes:**
  Instrument and effect parameters (Volume, Panning, BPM) are somewhat different from the Object properties exposed in the IPC API. Audio parameters change over time, not just instantaneously, aside from interactive user input. The parameters require frame-accurate processing, changes have to be applied in real time, so those are best handled via automation lanes.

- **FileCrawler:** Once the C++ and JS properties are properly implemented and connected, the FileCrawler API needs to be rewritten to make use of the properties and get rid of custom notifications.

- **Release Schedule:**
  The release is postponed until the current infrastructure work and outstanding bug reports are resolved.

### 2024-04-05

- **Attendees**: Stefan and Tim

- **Jitsi**: First meeting on Jitsi, we will give audio recording via OBS a try (after some fighting with Pipewire). Transcription should be possible, e.g. via Whisper and GGML. LLMs can be used for translation (in case meetings have only German participants) and for summarization. Jitsi internal functionality for recording of meetings is limited and seems to be available only in Chrome, not Firefox.

* **C++ Properties Implementation:**
  - The C++ classes in `ase/` now have a Member<> template for implementing properties on C++ classes. These map really well through the IPC layer onto properties on JavaScript.
  - Tim delves into a detailed explanation of implementing properties in C++, referencing a 2005 standardization paper that initially discouraged property syntax in C++ due to its unconventional nature and the principle of encapsulating state in object-oriented programming.
  - He describes how modern C++ (C++20) allows for the implementation of properties without allocating additional space for each property, using member function pointers as template arguments.
  - Tim has successfully refactored the BPM and Numerator/Denominator properties to use this new approach, which includes automatic registration with the base class and support for notifications upon value changes.
  - Related: "C++ Properties - a Library Solution", 2005, by Lois Goldthwaite https://accu.org/journals/overload/13/65/goldthwaite_255/#d0e143 https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2004/n1615.pdf

- **Vue2Lit**:
  Work on porting the remaining Vue components to LitElement is ongoing.
  The number of Vue components has been reduced to less than ten, with two more set to be merged soon.
  The new FileCrawler involves porting the old FileDialog and FolderView Vue components to LitElement.

* **Tailwind CSS**: Some UI parts make use of Tailwind now. The jury is still out on whether that simplifies things. The Tailwind Dev docs server does not properly support search when used fully offline (during trips/ravel).

- **FileCrawler**: Work on a generic file crawler continues, so the UI supports file selections beyond project load/save. The implementation will benefit from a unified property API in the IPC layer.

- **C++ Properties**: The C++ implementation of the preferences and related properties have been moved to a global internal preference table, simplifying the old system.
- **Releases**: The current cycle is being delayed, but finishing the current work will be worth it.
- **Problems**:
  Undefined behaviors (UB) in C++ is a recurring topic.
  There was criticism of the C++ committee for not prioritizing elimination of undefined behavior (UB) and memory safety issues, instead of focusing on new features.
  Rust and Swift do not seem to have this problem.
  Interestingly, Swift is designed to support local reasoning (in functions) and have safe defaults.
  Also, Swift offers an incremental migration strategy that allows continued use of older versions until the developer decides to update their codebase.
  Related: [Introducing a Memory-Safe Successor Language in Large C++ Code Bases - John McCall - CppNow 2023 - YouTube](https://www.youtube.com/watch?v=lgivCGdmFrw)
- **Future Work:** Plans for the next merge window involve the arranger, two open PRs and LV2 work.

- **Open Issues**:
  - Implement SFZ file loading, needs the new FileCrawler.
  - Fix the bug with menus hanging when closed.
  - Resolve issues with device insertion order.
