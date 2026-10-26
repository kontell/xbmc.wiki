With `reuselanguageinvoker`, Kodi can keep one Python interpreter parked after a run, and reuse it for a later run of the same script. When a skin refreshes several widgets of one add-on at once, two listings can take it together ([xbmc/xbmc#21653](https://github.com/xbmc/xbmc/issues/21653)): Kodi crashes, or sits on the busy dialog for a listing that never comes back. #27, which re-raises the closed upstream draft [xbmc/xbmc#29039](https://github.com/xbmc/xbmc/pull/29039), makes the parked interpreter something a listing claims; #28 and #29 follow up on its review.

## Today

```mermaid
---
config:
  flowchart:
    wrappingWidth: 260
    nodeSpacing: 24
    rankSpacing: 36
    padding: 10
---
flowchart TB
  subgraph KEY["Key"]
    direction LR
    KE["Kodi as it is"] ~~~ KG["Where it goes wrong"] ~~~ KK["Skin or add-on"]
  end

  subgraph R0["Listings arrive together"]
    direction LR
    s1["A skin refreshes several<br/>plugin:// widgets of<br/>one add-on at once"] --> s2["Each listing calls<br/>CRunningScriptsHandler::<br/>RunScript() on a job worker"]
  end

  subgraph R1["1 · Find an interpreter"]
    direction LR
    f1["GetReusablePluginHandle:<br/>is the parked interpreter<br/>reusable? Its last run finished,<br/>same script, not stopping"]
    f2["Yes: take its<br/>plugin handle"]
    f3["No: Release() it,<br/>and take a new handle;<br/>the new run becomes<br/>the slot"]
    f1 -->|yes| f2
    f1 -->|no| f3
    f2 & f3 --> f4["GetLanguageInvoker<br/>checks reusable again"]
    subgraph G1[" "]
      direction TB
      gA["Checked, never claimed:<br/>two listings arriving together<br/>both take the interpreter<br/>and its handle"]
      gB["Reusable is the run's state:<br/>the interpreter is handed out<br/>as its run ends, and its thread<br/>can still retire it under the<br/>new listing: Kodi crashes"]
      gE["Data races too: m_script is<br/>shared with no lock, and the<br/>invoker's state is a plain enum<br/>read while the run writes it"]
      gA ~~~ gB ~~~ gE
    end
    f4 --- G1
  end

  subgraph R2["2 · Run"]
    direction LR
    r1["Reused: execute() sets<br/>the script and wakes<br/>the parked thread"]
    r2["New: a CLanguageInvokerThread,<br/>published as the slot<br/>with this listing's handle"]
    r1 & r2 --> r3["The thread's loop holds<br/>m_mutex across the run"]
    r3 --- gC["A job worker that hands the<br/>thread a script waits for that<br/>lock: loading Home can<br/>stall on the splash"]
  end

  subgraph R3["3 · Finish"]
    direction LR
    e1["The script calls<br/>endOfDirectory(handle)"] --> e2["The listing's<br/>waiter returns"]
    e2 --> e3["RemoveScriptHandle(handle)"]
    e3 --- gD["Two listings on one handle:<br/>the first removal erases the<br/>second's, and it never<br/>comes back"]
  end

  KEY ~~~ R0
  R0 --> R1 --> R2 --> R3

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef gap fill:#fff5f5,stroke:#e03131,stroke-dasharray:4 3,color:#5c0f0f
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,f1,f2,f3,f4,r1,r2,r3,e2,e3 existing
  class KG,gA,gB,gC,gD,gE gap
  class KK,s1,s2,e1 neutral
  class KEY,R0,R1,R2,R3 row
  class G1 group
```

## With #27–#29

```mermaid
---
config:
  flowchart:
    wrappingWidth: 260
    nodeSpacing: 24
    rankSpacing: 36
    padding: 10
---
flowchart TB
  subgraph KEY["Key"]
    direction LR
    KE["Kodi as it is"] ~~~ KA["Added or changed by #n"] ~~~ KK["Skin or add-on"]
  end

  subgraph R0["Listings arrive together"]
    direction LR
    s1["A skin refreshes several<br/>plugin:// widgets of<br/>one add-on at once"] --> s2["Each listing calls<br/>CRunningScriptsHandler::<br/>RunScript() on a job worker"]
  end

  subgraph R1["1 · Claim the slot"]
    direction LR
    c1["ClaimReusableInvoker:<br/>reusable, and claimed by<br/>compare-exchange · #27"]
    c2["Reuse the interpreter<br/>and its handle"]
    c3["A slot left by a handle-less<br/>run, such as RunPlugin():<br/>a new handle, bound to the<br/>slot at the hand-off · #28"]
    c4["A new handle; the empty<br/>claim goes down with<br/>the run · #27"]
    c1 -->|"claimed"| c2
    c1 -->|"claimed, no handle"| c3
    c1 -->|"not claimed"| c4
    c4 --> c5["No holder, or one parked,<br/>done or still running: a<br/>fresh interpreter takes the<br/>slot and is attached to the<br/>claim. A running holder exits<br/>after its script · #27"]
    c4 --> c6["Holder claimed, or handed a<br/>script it has not started:<br/>a fresh interpreter that is<br/>never reused · #27"]
  end

  subgraph R2["2 · Run"]
    direction LR
    x1["The claim goes down through<br/>ExecuteScript to ExecuteAsync;<br/>GetLanguageInvoker resolves it<br/>to its interpreter · #27"] --> x2["execute() hands over the<br/>script under m_mutex. If the<br/>thread is stopping or Done it<br/>refuses; the claim lets it go<br/>and a new interpreter takes<br/>the slot under it · #27 #29"]
    x2 --> x3["The script runs with<br/>m_mutex released; its state<br/>only moves forward · #27"]
    x3 --> x4["endOfDirectory(handle):<br/>the listing's waiter returns,<br/>though the script may run on"]
  end

  subgraph R3["3 · Hand back"]
    direction LR
    h1["RemoveScriptHandle(handle)"] --> h2["The claim's destructor<br/>releases the interpreter · #27"]
    h2 --> h3["Once the interpreter is<br/>Parked too, another<br/>listing can claim it"]
  end

  subgraph R4["The interpreter thread's phases · #29"]
    direction TB
    p1["Starting"] --> p2["Running"]
    p2 --> p3{"Clean finish, reuse<br/>enabled, no stop<br/>requested?"}
    p3 -->|yes| p4["Parked"]
    p3 -->|"no (failed, stopped, or never<br/>started: Execute() returned<br/>false), even while claimed · #27:<br/>the listing holding the claim<br/>may be waiting for the run<br/>to exit"| p5["Done: takes no more<br/>scripts; OnExit() and<br/>cleanup follow"]
    p4 -->|"claimed, given a script"| p6["Queued"]
    p6 --> p2
    p4 -->|stop| p5
    p2 -->|"C++ exception: the catch<br/>retires the thread and<br/>OnExit() cleans up · #27"| p5
  end

  subgraph R5["What the manager reads, under m_mutex · #29"]
    direction LR
    q1["IsSpokenFor(): claimed,<br/>Starting or Queued"] ~~~ q2["Reuseable(): Parked, unclaimed,<br/>not stopping, same script"]
  end

  KEY ~~~ R0
  R0 --> R1 --> R2 --> R3
  R3 ~~~ R4 ~~~ R5

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE,c2,x4,h1 existing
  class KA,c1,c3,c4,c5,c6,x1,x2,x3,h2,p1,p2,p3,p4,p5,p6,q1,q2 added
  class KK,s1,s2,h3 neutral
  class KEY,R0,R1,R2,R3,R4,R5 row
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#27](https://github.com/kontell/xbmc/pull/27) | \[python\] Fix LanguageInvoker reuse races with concurrent plugin scripts |  | Drafted on kontell/xbmc |
| [#28](https://github.com/kontell/xbmc/pull/28) | \[python\] Reuse a reusable invoker left by a handle-less run | #27 | Drafted on kontell/xbmc |
| [#29](https://github.com/kontell/xbmc/pull/29) | \[python\] Drive the invoker thread's lifecycle from one phase enum | #28 | Drafted on kontell/xbmc |
