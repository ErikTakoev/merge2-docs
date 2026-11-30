# Technical Design

[← Back to Main](../Main.md)


Architecture is built on principles of modularity, Dependency Injection, and clear separation of responsibilities.

## Dependency Injection (VContainer)
We use **VContainer** for dependency management.
- **LifetimeScope**: `MergeClassicLifetimeScope` and `IsoMergeLifetimeScope` implement the `IMergeLifetimeScope` interface and act as configuration points for their respective MergeClassic and IsoMerge scenes. Static level data (`FieldData`, `ChipDataCollection`) along with cell type (`CellType`) are configured here. `FieldData` can be assigned dynamically (for example, in tests).
- **Initialization**: `MergeClassicInitializer` and `IsoMergeInitializer` act as Entry Points. They receive key interfaces through constructor (`IFieldGrid`, `IFieldEventHandler`, `ChipFactory`, `IInputManager`) and initialize field through `IFieldInitializeCommand` (`CreateField<Cell>()` / `CreateField<IsoCell>()`).
- **Component Injection**: All gameplay services and logic classes receive dependencies through `[Inject]` or constructor.

## Core Interfaces & Implementations
Main system abstractions and their implementations:

### Grid & Data
- **`ICell`** (Interface)
  - **Purpose**: Game cell abstraction.
  - **Responsibility**: Providing coordinates (`CellPosition`), access to placed chip and visual state management (e.g., highlighting). Allows implementing different field types (rectangular, isometric, etc.) without changing core logic.

- **`IFieldGrid`** -> `FieldGrid`
  - **Purpose**: Manages grid state (2D `ICell` array).
  - **Responsibility**: Cell creation, coordinate validation, checking blocked zones (`HasBlockedCells`), low-level chip placement operations (`SetChipInCell`).
  - **`SetChipInCell` detail**: When setting chip, `FieldGrid` assigns `chip.CellPosition` before `IChipChangeNotifier.Enqueue(...)` so subscribers receive event with already up-to-date coordinates. During cleanup, it first clears occupancy (`ClearCells`), then enqueues `oldChip -> null` event.

- **`IMergeLifetimeScope`** (Interface)
  - **Purpose**: Unified access to LifetimeScope configurations in MergeClassic and IsoMerge scenes.
  - **Responsibility**: Allows Editor and Runtime tools to dynamically query and set properties like `FieldData`, retrieve `CellType`, safely check object lifecycle and mark dirty via `UnityObject` (`UnityEngine.Object`), and retrieve the container (`IObjectResolver`) without tight coupling to concrete LifetimeScope implementations.

- **`IFieldInitializeCommand`** -> `FieldInitializeCommand`
  - **Purpose**: Level initialization command.
  - **Responsibility**: Creating visual grid and loading initial chips. Receives `FieldData` and `ChipDataCollection` through Injection.

- **`IChipChangeNotifier`** -> `DeferredChipChangeNotifier`
  - **Purpose**: Aggregating cell changes (implementations of `ICell`) during frame and a single `Flush` in `LateUpdate`.
  - **Responsibility**: `FieldGrid` adds events through `Enqueue`, `FieldEventHandler` calls `Flush`, and subscribers receive a consistent set of `ChipChangedEvent`.
  - **Details**: [Cell Observer System](../Features/CellObserverSystem.md).

- **`ICellSubscriber`** -> `CellSubscriber`, `PowerBoosterCellSubscriber`
  - **Purpose**: Contract for components reacting to changes in neighboring cells (`ICell`).
  - **Responsibility**: `OnChipChangedCell` rebinds subscriptions after movement, `OnChipDestroy` performs cleanup before chip destruction, `OnObservedCellChipChanged` handles batch events through [Cell Observer System](../Features/CellObserverSystem.md).

- **`ILockedAreaManager`** -> `LockedAreaManager`
  - **Purpose**: Manages the state of locked areas at the level.
  - **Responsibility**: Initialization of locked areas, cell blocking, visual effect registration, unlocking areas, and spawning deferred chips. Described in detail in [Locked Areas](../Features/LockedAreas.md).

### Logic & Interaction
- **`IInputManager`** -> `InputManager`
  - **Purpose**: Input system abstraction for Dependency Injection.
  - **Responsibility**: Defining input events (OnTap, OnDragStart, OnDrag, OnDragEnd) and simulation methods for testing. `InputManager` implementation handles Unity Input System and transforms input events into C# events.

- **`IFieldEventHandler`** -> `FieldEventHandler`
  - **Purpose**: Entry point for input system events.
  - **Responsibility**: Handling Tap/Drag events, coordinating interaction between IInputManager and field logic.

- **`IFreeCellFinder`** -> `FreeCellFinder`
  - **Purpose**: Algorithmic free-space search.
  - **Responsibility**: Finding nearest free cell (spiral search) for chip spawn or movement. Supports `onlyAround` mode to restrict search to neighboring cells only.

- **`IChipMovingLogic`** -> `ChipMovingLogic`
  - **Purpose**: Complex movement logic.
  - **Responsibility**: Movement validation, collision handling, and calculation of chain movement (relocation) of other chips to free space.

- **`IPowerBoosterTarget`** -> `ChipGenerator` (`partial` in `ChipGenerator.PowerBoosterTarget.cs`)
  - **Purpose**: Contract for entities that can be boosted by `ChipPowerBooster`.
  - **Responsibility**: Storing active booster set, implementing apply/remove impact, providing `JoinPoints` for join visualization, exporting `BlockingState` to check `CanReceiveModifiers`, and `NotifyEffectRemoved(int)` to notify boosters about blocking effect changes.

- **`IChipFinder`** -> `NeighborChipFinder`
  - **Purpose**: Finding neighboring chips around a cell considering chip size.
  - **Responsibility**: Allocation-free iteration over 4 bounds of chip bounding box, collecting unique neighbors via `HashSet<Chip>`. Used by `MergeableChipLogic` for `NotifyNeighborsOfMerge`.

### Camera & Visual Field
- **`IMergeCamera`** -> `MergeCamera` (2D) / `IsoMergeCamera` (Isometric)
  - **Purpose**: Camera abstraction to support different projection types (2D and isometric).
  - **Responsibility**: Initializing camera orthographic size/position, handling drag, zoom, and managing movement bounds of the camera on the game field.
  
- **`IVisualField`** -> `VisualField` (2D) / `IsoVisualField` (Isometric)
  - **Purpose**: Contract for the root component of the visual game field representation.
  - **Responsibility**: Initializing the visual representation of the field, adjusting to the grid size, setting camera bounds, and initializing effects (e.g., locked areas).

## Visual Effects System
Visual chip effects are implemented through interface system for flexibility and logic separation.
- **`IEffect`**: Base interface for all chip effects (activation, triggers, cell change).
- **`IEffectContainer`**: Specialized interface for `ChipContainer` visualization, extends `IEffect` with `UpdateElements` method.
- **`IEffectGeneratorCharging`**: Specialized interface for `ChipGenerator` charge visualization, extends `IEffect` with `OnCharging` method.
- **`IEffectPowerBoosterJoin`**: Specialized interface for booster join visualization (`OnJoin`, `OnLeave`, `Show`) between `ChipPowerBooster` and `IPowerBoosterTarget`.
- **`IChipSortingLayer`**: Contract for sorting layer management of multiple chip renderers. Allows automatic `sortingOrder` adjustment during movement (drag), under active visual effects or animations, and supports manual sorting order overrides (`SetSortingOrderOverride`).
- **`InterfaceRef<T>`**: We use a special serialized wrapper (`EffectRef`, `EffectContainerRef`, `EffectPowerBoosterJoinRef`, etc.) for assigning MonoBehaviour implementations of interfaces directly in Unity inspector, ensuring typing and modularity.

## Interaction Strategies
We use the Strategy pattern. Logic of how chips interact during drag is extracted into separate components:
- **Interface**: `IChipInteractionLogic`.
- **Implementations** (components of `DraggableChipLogic`):
  - `MergeableChipLogic` — logic of merging compatible chips (according to `ChipMergeData` settings).
  - `FillContainerLogic` — logic of adding chips into containers.
- **Specifics**:
  - Strategy components must be placed on the same **GameObject** as `DraggableChipLogic`.
  - **Priority**: Component order in Unity inspector defines interaction check order. First strategy returning `true` in `CanInteract` is selected for execution.
- This allows dynamic setup of possible field interactions by simply adding or removing corresponding components.

## Input System
Input system is based on **Unity Input System (New Package)**.
- **Asset**: `Merge2Input.inputactions` — contains Action Maps definitions (Game, UI).
- **Architecture**:
  - **Interface**: `IInputManager` — defines input system contract, enables Dependency Injection through VContainer.
  - **Implementation**: `InputManager` — adapter class that initializes Generated Class `Merge2Input` and transforms input events (Press, Drag) into C# events (`OnTap`, `OnDragStart`, `OnDrag`, `OnDragEnd`). Provides simulation methods (`SimulateTap`, `SimulateDrag*`) for testing in Unity Editor.
  - **Integration**: `FieldEventHandler` subscribes to `IInputManager` events and delegates handling to corresponding components (chips or field).

## Animation System
Animations are separated from data logic.
- **Interface**: `IChipFlyAnimation`.
- **Purpose**: Controls visual object movement (Tweening).
- **Benefit**: `Cell` or `Chip` logic says "move there", and animation system decides "how" to do it (speed, curve, effects), without blocking game logical state.

## State Management
Project uses ScriptableObjects for storing level state and metadata.

### ChipData & SpecialData
`ChipData` stores base chip parameters (type, prefab, size), and extendable data is moved to `specialDatas` (`SerializeReference`).
- **Contract**: `IChipSpecialData` — base interface for specialized configurations.
- **Merge as SpecialData**: `ChipMergeData` is one of `IChipSpecialData` blocks for chip merge configuration.
- **Access**: 
  - `GetSpecialData<T>()` returns typed data block (`ChipMergeData`, `ChipGeneratorData`, `ChipContainerData`, `ChipPowerBoosterData`, `ChipExtraEffectsData`, etc.).
  - `CreateSpecialData<T>()` dynamically creates a new special data instance, adds it to collection, and returns reference. Useful for tests when `ChipData` must be cloned and config changed on the fly.
  - `AddSpecialData(IChipSpecialData)` adds ready special data instance to collection (used, in particular, when cloning default templates in Chip Creator).
    ```csharp
    ChipData clonedData = originalData.Clone();
    ChipMergeData mergeData = clonedData.CreateSpecialData<ChipMergeData>();
    mergeData.Combinations = new MergeCombination[] { /* ... */ };
    ```
- **Benefit**: Allows adding new data types without extending base `ChipData` with separate fields.
- **Blocker Effects as SpecialData**: Blocker-effect settings are moved to `ChipExtraEffectsData` (`ExtraEffectData[]` array with `effectName` + `Prefab`), so `Chip.InitEffects()` gets configuration through `GetSpecialData<ChipExtraEffectsData>()`.
- **Runtime access to merge**: During `Chip.Init`, merge data is cached in `Chip.MergeData`; `MergeableChipLogic` uses this access.

### FieldData & CellData
`FieldData` describes initial field state. Each cell is represented by `CellData` structure:
- **FieldChipData**: Contains chip data (**ChipId**) and array of active blocker effects (**BlockerEffectIds**, for example `EffectConsts.Blockers.MoveLockedEffect`).
- **BlockedCells**: Array of coordinates (`Vector2Int[]`) defining blocked cells on the level, which are initialized as impassable cells.
- **Position**: Anchor coordinates (top-left) for placed chips within `CellData`.
- **Code location**: `FieldData` is located in `MergeBase/Scripts/Field/Data`, `ChipSpawnData` in `MergeCore/Scripts/Chips/Data`.

### Runtime State
In game, information about active blocker effects is stored in `ChipRuntimeData.EffectEnables` (`List<int>`). This list is used as state indicator — `Chip.InitEffects()` and `UpdateVisual()` activate effects whose IDs are in list. Then the effect itself, having `EffectBlockingSettings`, passes specific restrictions into chip global `CombinedBlockingState` (which gameplay logic already uses). Additionally, `EffectDestroyingData` (`Dictionary<int, EffectDestroyingRuntimeData>`) tracks effect destruction progress on neighboring merges. This allows dynamically changing chip states (for example, unlocking after specific conditions), separating visual effects and blocking logic.

## Editor Tools
We provide specialized tools to simplify content creation and setup.
- **Level Editor**: Visual level editor allowing designers to configure grid and place chips.
- **Property Drawers**: Specialized attributes `[ChipSelector]` and `[EffectBlockerSelector]` are integrated into `FieldChipData` for convenient selection of chip and effect IDs in the inspector drop-downs.
- **Merge Toolkit**: `ChipData` editor (`MergeToolkitWindow`) that supports editing `moduleDatas` (including polymorphic `IChipModuleData` types), configuring `Project Settings`, and launching `New Project`.
- **Undo/Redo (Command Pattern)**: All editor actions are encapsulated into command objects (`IEditorCommand`). This allows implementing a reliable undo/redo system, preventing progress loss on editing mistakes.
- **Validation**: Automatic system for checking level data integrity before saving.

## Context Awareness
For easier code understanding (especially for AI), `[ContextCodeAnalyzer]` attribute is used.
- **Fields**: `@purpose`, `@usage`, `@params`, `@notes`.
- **Usage**: Documenting non-trivial logic directly in code. This helps generate up-to-date documentation and gives context during LLM analysis.
