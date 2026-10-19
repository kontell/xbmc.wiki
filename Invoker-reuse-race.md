With `reuselanguageinvoker`, Kodi parks the Python interpreter a plugin ran in and hands it to that add-on's next run. When a skin refreshes several of the add-on's widgets at once, two listings can take it together ([xbmc/xbmc#21653](https://github.com/xbmc/xbmc/issues/21653)): Kodi crashes, or sits on the busy dialog for a listing that never comes back. #27, which re-raises the closed upstream draft [xbmc/xbmc#29039](https://github.com/xbmc/xbmc/pull/29039), makes the parked interpreter something a listing claims; #28 and #29 follow up on its review.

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
    s1["A skin refreshes several<br/>plugin:// widgets of<br/>one add-on at once"] --> s2["Each listing runs<br/>RunScript on a job worker"]
  end

  subgraph R1["1 · Find an interpreter"]
    direction LR
    f1["GetReusablePluginHandle:<br/>is the parked interpreter<br/>reusable? Its last run finished,<br/>same script, not stopping"]
    f2["Yes: take its<br/>plugin handle"]
    f3["No: Release() it,<br/>and take a new handle"]
    f1 -->|yes| f2
    f1 -->|no| f3
    f2 & f3 --> f4["GetLanguageInvoker<br/>checks reusable again"]
    subgraph G1[" "]
      direction TB
      gA["Checked, never claimed:<br/>two listings arriving together<br/>both take the interpreter<br/>and its handle"]
      gB["Reusable is the run's state,<br/>read on another thread: the<br/>interpreter is handed out as<br/>its run ends, and Kodi crashes"]
      gA ~~~ gB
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
  class KG,gA,gB,gC,gD gap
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
    s1["A skin refreshes several<br/>plugin:// widgets of<br/>one add-on at once"] --> s2["Each listing runs<br/>RunScript on a job worker"]
  end

  subgraph R1["1 · Claim the slot"]
    direction LR
    c1["ClaimReusableInvoker:<br/>reusable, and claimed by<br/>compare-exchange · #27"]
    c2["Reuse the interpreter<br/>and its handle"]
    c3["A slot left by RunPlugin,<br/>a context item or RunScript:<br/>a new handle, rebound<br/>to the slot · #28"]
    c4["A new handle, reserved<br/>for the run · #27"]
    c1 -->|"claimed"| c2
    c1 -->|"claimed, no handle"| c3
    c1 -->|"not claimed"| c4
    c4 --> c5["A fresh interpreter, born<br/>claimed; a busy slot is not<br/>taken from its holder · #27"]
  end

  subgraph R2["2 · Run"]
    direction LR
    x1["GetLanguageInvoker gives<br/>the claim holder its<br/>interpreter · #27"] --> x2["execute() hands over<br/>the script, and refuses once<br/>the thread is stopping<br/>or Done · #27 #29"]
    x2 --> x3["The script runs<br/>with m_mutex<br/>released · #27"]
    x3 --> x4["endOfDirectory(handle):<br/>the listing's waiter returns"]
  end

  subgraph R3["3 · Hand back"]
    direction LR
    h1["RemoveScriptHandle(handle)"] --> h2["The claim's destructor<br/>releases the slot · #27"]
    h2 --> h3["The next listing<br/>can claim it"]
  end

  subgraph R4["The interpreter thread's phases · #29"]
    direction TB
    p1["Starting"] --> p2["Running"]
    p2 --> p3{"Clean finish,<br/>reusable thread?"}
    p3 -->|yes| p4["Parked"]
    p3 -->|"no, even while claimed"| p5["Done"]
    p4 -->|"claimed, given a script"| p6["Queued"]
    p6 --> p2
    p4 -->|stop| p5
  end

  subgraph R5["What the manager reads · #29"]
    direction LR
    q1["IsBusy(): claimed,<br/>or not Parked or Done"] ~~~ q2["Reuseable(): Parked, unclaimed,<br/>not stopping, same script"]
  end

  KEY ~~~ R0
  R0 --> R1 --> R2 --> R3
  R3 ~~~ R4 ~~~ R5

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE,c2,x4,h1 existing
  class KA,c1,c3,c4,c5,x1,x2,x3,h2,p1,p2,p3,p4,p5,p6,q1,q2 added
  class KK,s1,s2,h3 neutral
  class KEY,R0,R1,R2,R3,R4,R5 row
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#27](https://github.com/kontell/xbmc/pull/27) | \[python\] Fix LanguageInvoker reuse races with concurrent plugin scripts |  | Drafted on kontell/xbmc |
| [#28](https://github.com/kontell/xbmc/pull/28) | \[python\] Reuse a reusable invoker left by a handle-less run | #27 | Drafted on kontell/xbmc |
| [#29](https://github.com/kontell/xbmc/pull/29) | \[python\] Drive the invoker thread's lifecycle from one phase enum | #28 | Drafted on kontell/xbmc |
