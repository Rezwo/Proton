# Proton

A small reactive-state and UI utility library for Roblox, written in strict Luau.

Proton provides signals and derived values, automatically tracked effects, batching, spring-based animation, collection helpers, and scopes for organizing cleanup.

## Core features

- **Signals** with `Get` and `Set` operations.
- **Derived values** that track dependencies and recompute when their inputs change.
- **Effects** that automatically track the signals read during execution.
- **Batching** to coordinate multiple state changes.
- **Springs** for reactive, time-based animation.
- **Collections and list helpers** for working with changing data.
- **UI builder utilities** for constructing interface elements.
- **Scopes** for grouping resources and cleaning them up together.
- **Diagnostics** through runtime statistics.

## Reactive state example

```lua
local Proton = require(path.to.Proton)

local count = Proton.CreateSignal(0)
local doubled = Proton.CreateDerived(function()
    return count:Get() * 2
end)

local stop = Proton.CreateEffect(function()
    print("Count:", count:Get(), "Doubled:", doubled:Get())
end)

count:Set(1)
count:Set(2)

-- Stop the effect when it is no longer needed.
stop()
```

Effects track signal reads made while the callback runs. When a dependency changes, the effect is scheduled to run again. Effects may return a cleanup function, which Proton runs before the next execution.

## Lifecycle and cleanup

The core signal API exposes manual destruction. Derived values also retain a disconnect function for their internal effect. For larger groups of reactive resources, Proton provides scopes and helpers such as `WithScope`.

Prefer explicit cleanup when UI components or gameplay systems are removed. Unreleased effects can retain dependencies and continue doing work.

## Additional modules

The package is split into focused modules:

- `State` — signals, derived values, effects, and batching;
- `Engine` — dependency tracking and effect scheduling;
- `Spring` — spring-based values;
- `Collection` and `List` — collection and list helpers;
- `Builder` — UI construction helpers;
- `Scope` — resource lifetime management;
- `Types` — shared type definitions.

## Status

Proton is an evolving library. Its API and scheduling behaviour may change as the implementation develops. Validate cleanup, update ordering, and performance in the target experience before adopting it as a foundational dependency.

## Repository

[Source code](https://github.com/Rezwo/Proton)
