# Namespace: Expecto.MergeBase

## Table of Contents
- [BlockedCell](#blockedcell)
- [BlockerEffectData](#blockereffectdata)
- [Cell](#cell)
- [CellHighlightEffect](#cellhighlighteffect)
- [CellObserverManager](#cellobservermanager)
- [CellSubscriber](#cellsubscriber)
- [ChargingEffect](#chargingeffect)
- [Chip](#chip)
- [ChipCollections](#chipcollections)
- [ChipData](#chipdata)
- [ChipDataCollection](#chipdatacollection)
- [ChipEffectsData](#chipeffectsdata)
- [ChipEvolutionExecutor](#chipevolutionexecutor)
- [ChipEvolutionPlanner](#chipevolutionplanner)
- [ChipEvolutionService](#chipevolutionservice)
- [ChipFactory](#chipfactory)
- [ChipFlyAnimation](#chipflyanimation)
- [ChipLiftController](#chipliftcontroller)
- [ChipMaterialController](#chipmaterialcontroller)
- [ChipMaterialEffect](#chipmaterialeffect)
- [ChipMovingLogic](#chipmovinglogic)
- [ChipRuntimeData](#chipruntimedata)
- [ChipSelectorDrawer](#chipselectordrawer)
- [ChipSortingLayer](#chipsortinglayer)
- [CombinedBlockingState](#combinedblockingstate)
- [ConstantEvolutionProvider](#constantevolutionprovider)
- [DeferredChipChangeNotifier](#deferredchipchangenotifier)
- [DraggableChipLogic](#draggablechiplogic)
- [Effect](#effect)
- [EffectBlockingSettings](#effectblockingsettings)
- [EffectConsts](#effectconsts)
- [EffectData](#effectdata)
- [EffectDestroyingSettings](#effectdestroyingsettings)
- [EvolutionPlanResult](#evolutionplanresult)
- [FieldData](#fielddata)
- [FieldEventHandler](#fieldeventhandler)
- [FieldGrid](#fieldgrid)
- [FieldInitializeCommand](#fieldinitializecommand)
- [FreeCellFinder](#freecellfinder)
- [HintEffect](#hinteffect)
- [HintService](#hintservice)
- [MergeCamera](#mergecamera)
- [MergeEventHandler](#mergeeventhandler)
- [MergeHintDragFeedback](#mergehintdragfeedback)
- [MergeHintEffect](#mergehinteffect)
- [MergeLightDragFeedback](#mergelightdragfeedback)
- [MergeLightEffect](#mergelighteffect)
- [NeighborChipFinder](#neighborchipfinder)
- [RandomEvolutionProvider](#randomevolutionprovider)
- [SepiaEffect](#sepiaeffect)
- [ShadowEffect](#shadoweffect)
- [SubEffect](#subeffect)

---

## BlockedCell

> - **Purpose**: Sentinel ICell implementation representing a permanently blocked grid slot that cannot hold chips or accept input
> - **Usage**: Placed in FieldGrid.Cells at positions listed in FieldData.BlockedCells
> - **Notes**: Logs assertion errors if code attempts to assign a chip, MainCell, or unblock this cell
#### Fields
- `++ Chip: IChip`
- `++ IsBlocked: bool`
- `++ MainCell: ICell`
- `+- CellPosition: Vector2Int`
- `+- Transform: Transform`
#### Methods
- `+ GetColorForLevelEditor(): Nullable<Color>`
- `+ GetLocalPositionForChip(Vector2Int chipSize): Vector3`
- `+ Init(Vector2Int cellPos): void`
- `+ OnDrag(Vector2 position, bool isValidPosition): void`
- `+ OnDragEnd(Vector2 position): void`
- `+ OnDragStart(Vector2 position): void`
- `+ OnTap(Vector2 position): void`
---

## BlockerEffectData

> - **Purpose**: Serializable entry mapping an effect ID to its prefab for blocker/overlay effects
> - **Usage**: Configured in ChipEffectsData.blockers array
> - integrates directly with EffectConsts IDs
> - **Notes**: effectId is updated via inspector combobox using [EffectSelector]
#### Fields
- `+- EffectId: int`
- `+- Prefab: GameObject`
---

## Cell
**Inherits**: `MonoBehaviour`

> - **Purpose**: Represents a single cell in the game grid that can hold a chip.
> - **Usage**: Attach to grid cell GameObjects
> - used to manage chip placement and interaction.
> - **Notes**: Acts as a container for a chip and handles chip movement/interaction logic.
#### Fields
- `++ Chip: IChip`
- `++ IsBlocked: bool`
- `++ MainCell: ICell`
- `+- CellPosition: Vector2Int`
- `+- Transform: Transform`
- `~ field: IFieldEventHandler`
- `~ flyAnimation: IChipFlyAnimation`
- `~ logEnable: bool`
#### Methods
- `+ GetLocalPositionForChip(Vector2Int chipSize): Vector3`
    - **Purpose**: Gets the center position of the chip in this cell.
    - **Usage**: Call to determine where to place the chip inside the cell.
    - **Returns**: Vector3 representing the local center position for the chip.
- `+ Init(Vector2Int cellPos): void`
    - **Purpose**: Initializes the cell with its grid position.
    - **Usage**: Call once after instantiating the cell to set its logical position in the grid.
    - **Params**: cellPos - grid coordinates for this cell.
- `+ OnDrag(Vector2 position, bool isValidPosition): void`
    - **Purpose**: Handles chip movement during dragging from this cell.
    - **Usage**: Call continuously while a chip is being dragged from this cell.
    - **Params**: position - current drag position
    - isValidPosition - whether the position is valid for dropping.
- `+ OnDragEnd(Vector2 position): void`
    - **Purpose**: Handles the end of a drag interaction for the chip from this cell.
    - **Usage**: Call when the user releases a dragged chip from this cell.
    - **Params**: position - screen or world position where drag ended.
- `+ OnDragStart(Vector2 position): void`
    - **Purpose**: Handles the start of a drag interaction on the chip in this cell.
    - **Usage**: Call when the user begins dragging a chip from this cell.
    - **Params**: position - screen or world position where drag started.
- `+ OnTap(Vector2 position): void`
    - **Purpose**: Handles tap interaction on the chip in this cell.
    - **Usage**: Call when the user taps on this cell
    - delegates to the chip if present.
    - **Params**: position - screen or world position of the tap.
- `- Expecto.MergeCore.ICell.GetColorForLevelEditor(): Nullable<Color>`
- `- Update(): void`
- `- WaitAndStartFlyAnimation(IChip chip, Transform tr, Vector3 localTarget, float duration, FlightType flightType, float delay): IEnumerator`
---

## CellHighlightEffect
**Inherits**: `Effect`

> - **Purpose**: Visual effect that highlights the cells occupied by a chip
> - **Usage**: Configured on chip prefabs via ChipEffectsData and managed by Chip to show or hide cell highlights
> - **Notes**: Handles multiple cells if chip size > 1x1
> - updates position and visibility during drag interaction
#### Fields
- `~ alphaId: int`
- `~ chipSize: Vector2Int`
- `~ color: Color`
- `~ fieldGrid: IFieldGrid`
- `~ globalAlpha: float`
- `~ highlightPrefab: GameObject`
- `~ highlights: List<GameObject>`
- `~ order: float`
- `~ sharedMaterial: Material`
#### Methods
- `+ Activate(IChip chip): bool`
    - **Purpose**: Activates the cell highlight and spawns highlight visuals matching the chip's cell size
    - **Usage**: Called by Chip.UpdateVisual or effect lifecycle when highlights become active
    - **Params**: chip - owner chip component
    - **Returns**: True if activation succeeded
    - false otherwise
- `+ Deactivate(IChip chip, bool force): void`
    - **Purpose**: Deactivates the cell highlight and destroys all spawned highlight objects
    - **Usage**: Called when the effect is deactivated or hidden by blocking settings
    - **Params**: chip - owner chip component
    - force - if true, forces immediate deactivation
- `+ OnChangedCell(ICell sourceCell, ICell targetCell): void`
    - **Purpose**: Toggles highlight GameObject visibility and updates parent cell transform when the chip changes cell
    - **Usage**: Called via Chip.OnChangedCell or OnInteractionOverCellChanged
    - **Params**: sourceCell - previous cell (null if newly placed)
    - targetCell - destination cell (null if lifted off grid)
- `+ OnInteractionOverCellChanged(ICell sourceCell, ICell targetCell, ICell interactableCell): void`
    - **Purpose**: Repositions or hides cell highlights while dragging over candidate target cells
    - **Usage**: Called via Chip.OnInteractionOverCellChanged during drag operations
    - **Params**: sourceCell - previously hovered cell
    - targetCell - currently hovered anchor cell
    - interactableCell - current interactable target cell if any
    - **Notes**: Hides highlights whenever any cell in the chip's footprint under targetCell is blocked
- `~ CreateHighlight(Vector3 localPosition): GameObject`
    - **Purpose**: Instantiates a single highlight prefab at a local offset and assigns the shared material instance
    - **Usage**: Called by CreateHighlights for each cell in the highlight footprint
    - **Params**: localPosition - local coordinates relative to this effect transform
    - **Returns**: Newly instantiated highlight GameObject
- `~ CreateHighlights(): void`
    - **Purpose**: Instantiates highlight visuals across the chip's grid footprint and applies configured color
    - **Usage**: Called on Activate
    - override to customize highlight layout per cell
- `~ DestroyHighlights(): void`
    - **Purpose**: Destroys all instantiated highlight GameObjects and clears sharedMaterial reference
    - **Usage**: Called before rebuilding highlights and during Deactivate
- `- SetHighlightsVisible(bool value): void`
- `~ Update(): void`
    - **Purpose**: Synchronizes the _Alpha shader property on sharedMaterial with globalAlpha each frame
    - **Usage**: Unity Update callback
    - override while calling base to update additional shader parameters
---

## CellObserverManager
**Inherits**: `MonoBehaviour`

> - **Purpose**: Manages cell observation subscriptions with a physical-cell index.
> - **Usage**: Subscribers are stored per physical cell. On flush, notifications are expanded by old/new chip footprint so secondary-cell observers are notified without fold/promote state.
> - **Notes**: Optimized for low churn: no topology migration, O(1) subscribe/unsubscribe operations, and reusable snapshot list for callback-safe iteration.
#### Fields
- `- cellToSubscribers: Dictionary<ICell, HashSet<ICellSubscriber>>`
    - **Purpose**: Primary forward index: physical cell to subscribers.
    - **Usage**: Used by event-area notification for O(1) lookup of observers per cell.
    - **Notes**: HashSet prevents duplicate subscriptions for the same subscriber-cell pair.
- `- eventNotifiedSubscribers: HashSet<ICellSubscriber>`
    - **Purpose**: Per-event dedupe set reused across flush loop iterations.
    - **Usage**: Prevents duplicate callbacks when an event area touches multiple watched cells.
- `- fieldGrid: IFieldGrid`
- `- logEnable: bool`
- `- notifier: IChipChangeNotifier`
- `- subscriberSnapshot: List<ICellSubscriber>`
    - **Purpose**: Reusable snapshot list for safe callback iteration.
    - **Usage**: Copies current subscriber set before callbacks to avoid collection-modified issues when unsubscribe happens during callback.
- `- subscriberToCells: Dictionary<ICellSubscriber, HashSet<ICell>>`
    - **Purpose**: Reverse index: subscriber to all watched physical cells.
    - **Usage**: Used for O(k) unsubscribe and API data extraction without scanning all cells.
#### Methods
- `+ GetSubscriptionData(ICellSubscriber subscriber): List<SubscriptionData>`
    - **Purpose**: Returns subscription state for diagnostics/tests with backward-compatible direct/virtual representation.
    - **Usage**: Secondary watched cells are grouped under current MainCell as virtual positions to preserve old API contract.
    - **Params**: subscriber - observer whose active cell subscriptions should be summarized
    - **Returns**: List of SubscriptionData entries grouped by main watch cell
- `+ LogSubscriptions(): void`
    - **Purpose**: Logs all active physical cell subscriptions and their subscribers to the Unity Console
    - **Usage**: Triggered via Inspector logEnable toggle during Play Mode or called manually for debugging
- `+ Subscribe(ICellSubscriber subscriber, List<Vector2Int> cellPositions): void`
    - **Purpose**: Subscribes a cell observer to chip-change notifications for the specified grid coordinates
    - **Usage**: Called by CellSubscriber.SubscribeToNeighbors when a chip is placed or moves
    - **Params**: subscriber - observer to notify on flush
    - cellPositions - list of valid grid coordinates to watch
- `+ Unsubscribe(ICellSubscriber subscriber): void`
    - **Purpose**: Removes all active cell subscriptions for the specified observer from both forward and reverse indexes
    - **Usage**: Called by CellSubscriber before re-subscribing or when the owning chip is destroyed
    - **Params**: subscriber - observer to unsubscribe
- `- AddSubscription(ICellSubscriber subscriber, ICell cell): void`
    - **Purpose**: Adds a subscriber-cell relation to both forward and reverse indexes.
    - **Usage**: Used by Subscribe and internal resubscription flows.
    - **Notes**: Duplicate relations are ignored by HashSet.Add to avoid redundant reverse-index writes.
- `- HandleFlush(IReadOnlyList<ChipChangedEvent> events): void`
    - **Purpose**: Dispatches notifications for all events in the current flush batch.
    - **Usage**: Reuses one dedupe HashSet per event to minimize allocations.
- `- NotifySubscribersForEvent(ChipChangedEvent evt, HashSet<ICellSubscriber> alreadyNotified): void`
    - **Purpose**: Expands a single cell change event to old/new occupied areas and notifies affected subscribers once.
    - **Usage**: Fast path handles same-size replace in one area pass
    - fallback handles old-only/new-only and defensive empty-empty event.
- `- NotifySubscribersInArea(Vector2Int origin, Vector2Int size, ChipChangedEvent evt, HashSet<ICellSubscriber> alreadyNotified): void`
- `- OnDestroy(): void`
- `- OnValidate(): void`
- `- Start(): void`
---

## CellSubscriber
**Inherits**: `MonoBehaviour`

> - **Purpose**: Base component for chips that need batched notifications about changes in neighboring cells.
> - **Usage**: Inherit for domain-specific subscribers (for example boosters) and override virtual callbacks to react when observed chips appear, disappear, or the owner chip changes cell.
> - **Notes**: Computes a border around the chip occupied area (supports multi-cell chips), subscribes through CellObserverManager, and guarantees unsubscription on destroy.
#### Fields
- `+- ObservedCellPositions: IReadOnlyList<Vector2Int>`
- `~ cellObserverManager: CellObserverManager`
- `~ chip: IChip`
- `~ fieldGrid: IFieldGrid`
- `- NeighborOffsetsCache: Dictionary<Vector2Int, Vector2Int[]>`
#### Methods
- `+ OnChipChangedCell(ICell sourceCell, ICell targetCell): void`
    - **Purpose**: Re-subscribes to neighbors whenever the chip is placed or moved to a new cell.
    - **Usage**: Called by Cell.Chip setter
    - sourceCell == null means initial placement.
    - **Params**: sourceCell - previous cell (null on initial placement)
    - targetCell - new cell with correct CellPosition
    - **Notes**: Unsubscribes from old neighbors first to avoid stale subscriptions after a move.
- `+ OnChipDestroy(ICell mainCell): void`
    - **Purpose**: Unsubscribes from CellObserverManager and cleans up before the chip is removed.
    - **Usage**: Called by the base Destroy path or directly when the chip is cleared from the field.
    - **Params**: mainCell - the cell this chip occupies
- `+ OnObservedCellChipChanged(ChipChangedEvent evt): void`
    - **Purpose**: Receives chip-change notifications for any watched neighboring cell.
    - **Usage**: Invoked by CellObserverManager once per frame flush
    - base implementation only logs debug information when chip.LogEnable is true.
    - **Params**: evt - event payload containing the changed cell and old/new chip references
- `~ Awake(): void`
    - **Purpose**: Caches the parent IChip component attached to this GameObject
    - **Usage**: Unity Awake callback
    - override in subclasses while calling base to preserve chip caching
- `~ GetAllChipsByType(List<Vector2Int> cellPositions, HashSet`1& chips): void`
    - **Purpose**: Collects unique neighboring chips matching a target reference type into a reusable set.
    - **Usage**: Call from derived subscribers when recomputing tracked neighbors after movement or subscription changes.
    - **Params**: cellPositions - observed grid positions to scan
    - chips - destination set passed by ref and cleared before population
    - **Notes**: Uses caller-owned HashSet to avoid per-call allocations
    - only main chip references present on scanned cells are added.
- `- GetNeighborOffsets(Vector2Int size): Vector2Int[]`
    - **Purpose**: Computes and caches relative grid offsets for cells surrounding a chip of given dimensions
    - **Usage**: Called when subscribing to neighbor cells to avoid redundant offset calculations across chips of identical sizes
    - **Params**: size - dimensions of the chip in grid cells
    - **Returns**: Array of relative Vector2Int coordinate offsets for all perimeter neighbors
    - **Notes**: Caches results in static dictionary to eliminate allocations during gameplay
- `~ SubscribeToNeighbors(Vector2Int origin): void`
    - **Purpose**: Computes all cells that border the chip's occupied area and subscribes to them via CellObserverManager.
    - **Usage**: Called from OnChipChangedCell with the target cell position after previous subscriptions are removed.
    - **Params**: origin - top-left position of the chip on the grid
    - **Notes**: Supports multi-cell chips: iterates the expanded bounding box (origin-1 .. origin+size) and excludes cells owned by the chip itself. Skips out-of-bounds positions.
---

## ChargingEffect
**Inherits**: `Effect`

> - **Purpose**: Visual effect handler for chip charging progress, displaying a rotating stopwatch hand and updating material progress.
> - **Usage**: Attached to chip prefabs that support charging (generators, wait-evolution) and referenced via IChargingEffect contract.
> - **Notes**: Updates the stopwatch material property _GrayProgress and rotates the arrow transform based on the charging progress.
#### Fields
- `- arrowTransform: Transform`
- `- EraseLevelId: int`
- `- stopwatchMaterial: Material`
- `- stopwatchSpriteRenderer: SpriteRenderer`
#### Methods
- `+ Init(IChip chip, int effectHash): void`
    - **Purpose**: Initializes the charging effect and caches the stopwatch sprite material instance
    - **Usage**: Called via Chip.AddEffect during module initialization
    - **Params**: chip - owner chip component
    - effectHash - unique effect identifier
- `+ OnCharging(float progress): void`
    - **Purpose**: Updates the visual state of charging based on progress
    - **Usage**: Called via event from GeneratorModule or WaitEvolutionModule during update loop
    - **Params**: progress - value between 0 and 1 indicating charge percentage
- `- Expecto.MergeCore.IEffect.get_gameObject(): GameObject`
---

## Chip
**Inherits**: `MonoBehaviour`

> - **Purpose**: Base class for all chips in the game, handles core chip logic including dragging, highlighting, and effect management
> - **Usage**: Inherit for all chip types
> - provides virtual methods for interaction and effect handling
> - attach to chip GameObjects
> - **Notes**: Extend and override virtual methods for custom chip behavior
> - manages chip effects and animation triggers
#### Fields
- `++ CellPosition: Vector2Int`
- `++ LogEnable: bool`
- `+- AnimationNode: Transform`
- `+- Animator: Animator`
- `+- BlockingState: ICombinedBlockingState`
- `+- CellSubscriber: ICellSubscriber`
- `+- Data: IChipData`
- `+- EffectOfPrioritizingDestroying: IEffect`
- `+- FlightSettings: ChipFlightSettings`
- `+- IsAnimatorPaused: bool`
- `+- IsDestroyed: bool`
- `+- IsDestroying: bool`
- `+- IsFinishDestroyPending: bool`
- `+- IsMoving: bool`
- `+- IsSpawning: bool`
- `+- LiftController: IChipLiftController`
- `+- MaterialController: IChipMaterialController`
- `+- RuntimeData: IChipRuntimeData`
- `+- SortingLayer: IChipSortingLayer`
- `~ chipChangeNotifier: IChipChangeNotifier`
- `~ chipCollections: IChipCollections`
- `~ dontRepeatTrigger: bool`
- `~ effects: Dictionary<int, IEffect>`
- `~ effectsData: ChipEffectsData`
- `~ extraEffects: EffectRef[]`
- `~ fieldGrid: IFieldGrid`
- `~ invertTransformNode: Transform`
- `~ isDragging: bool`
    - **Purpose**: Tracks whether the chip is currently being dragged by the user
    - **Usage**: Set via SetDragging
    - queried via IsDragging
    - used to distinguish user drag from automated movement
    - **Notes**: Separate from IsMoving which tracks visual/sorting state
    - allows detection of user-initiated drag vs system movement
- `- lastTrigger: string`
- `~ lastTriggerName: string`
- `- liftControllerRef: ChipLiftControllerRef`
- `- materialControllerRef: ChipMaterialControllerRef`
- `~ mergeEventHandler: IMergeEventHandler`
- `~ modules: IChipModule[]`
- `~ resolver: IObjectResolver`
- `~ transformNode: Transform`
#### Methods
- `+ AddEffect(IEffect effect, int effectHash, bool activate, bool deactivate): void`
    - **Purpose**: Adds an effect to the effects dictionary and optionally activates or deactivates it
    - **Usage**: Call from InitEffects or from chip modules to register effects with their EffectConsts keys
    - **Params**: effect - The effect instance to add
    - effectHash - EffectConsts hash value
    - activate - Whether to immediately activate the effect
    - deactivate - Whether to immediately deactivate the effect with force
    - **Notes**: Null-safe: injects dependencies via resolver, calls Init, stores in effects dictionary, and applies activate/deactivate flags
- `+ CanInteract(ICell sourceCell, ICell targetCell): bool`
    - **Purpose**: Checks whether any attached module can handle an interaction between source and target cells.
    - **Usage**: Called by DraggableChipLogic during drag hover checks.
    - **Params**: sourceCell - cell of the dragged chip
    - targetCell - hovered destination cell
    - **Returns**: True if any attached module accepts the interaction
    - false otherwise.
- `+ CanMoving(): bool`
    - **Purpose**: Checks whether the chip can currently be moved by the player
    - **Usage**: Called by DraggableChipLogic before allowing drag operations
    - returns false if chip is locked
    - **Returns**: True if chip can be moved
    - false if movement is locked
    - **Notes**: Delegates to blockingState.CanBeMoved
    - prevents drag-and-drop when active blocker effects restrict movement
- `+ CollectHintTargets(IChipCollections collections, ICollection<IChip> targets): void`
    - **Purpose**: Collects compatible hint targets from all attached modules.
    - **Usage**: Called by MergeHintDragFeedback when a drag starts.
    - **Params**: collections - active chip collections on the field
    - targets - output collection of compatible target chips
- `+ Destroy(ICell mainCell, bool force, ChipAnimatorTrigger destroyTrigger): void`
    - **Purpose**: Initiates the destruction of the chip by clearing grid/collection references and starting the specified destruction animation trigger.
    - **Usage**: Call to remove the chip from the field grid. The actual GameObject destruction happens in FinishDestroy, either immediately or triggered by animator event.
    - **Params**: mainCell - the chip's main occupied cell
    - force - if true, bypasses animation and destroys immediately
    - destroyTrigger - the animator trigger to use for the destruction animation
    - **Notes**: Clears grid occupancy and collections first. If force is true or animator is missing, FinishDestroy is called immediately. Otherwise, sends the specified animator trigger.
- `+ FinishDestroy(): void`
    - **Purpose**: Completes the destruction process by destroying attached effects and the GameObject itself.
    - **Usage**: Called immediately if force is true, or triggered via a Unity Animation Event at the end of the destroy animation.
    - **Notes**: Stops active lift coroutine via LiftController
    - defers destruction and sets IsFinishDestroyPending to true if any attached IChipModule returns false from CanFinishDestroy().
- `+ GetEffect(int effectHash): IEffect`
    - **Purpose**: Retrieves an effect from the effects dictionary by its EffectConsts hash key
    - **Usage**: Call in methods that need to access a specific effect without type casting
    - **Params**: effectHash - One of EffectConsts values (e.g., EffectConsts.MoveLocked)
    - **Returns**: The IEffect instance or null if not found
    - **Notes**: Use GetEffect<T>() for type-safe access when specific interfaces are needed
- `+ GetEffect(int effectHash): T`
    - **Purpose**: Retrieves and casts an effect from the effects dictionary by its EffectConsts hash key
    - **Usage**: Call when you need a specific effect interface (e.g., IChargingEffect)
    - **Params**: effectHash - One of EffectConsts values (e.g., EffectConsts.GeneratorCharging)
    - T - Target effect interface type
    - **Returns**: The effect cast to type T, or null if not found or cannot be cast
    - **Notes**: Handles null safely with null-conditional operator (?.) at callsite
- `+ Init(IChipData data, IChipRuntimeData runtimeData): void`
    - **Purpose**: Initializes the chip with data and sets up all required components, effects, and attached modules
    - **Usage**: Call after creating a chip instance to assign data and prepare effects
    - override in derived classes for custom initialization
    - **Params**: data - static IChipData configuration
    - runtimeData - optional persisted runtime state
    - **Notes**: Initializes MaterialController, effects via InitEffects and PostInitEffects, LiftController, and caches and initializes all attached IChipModule components
    - logs errors if required components are missing
- `+ InitRuntimeData(IChipData data, IChipRuntimeData& runtimeData): void`
    - **Purpose**: Initializes or populates runtime state for the chip and all attached modules
    - **Usage**: Called from Init before module initialization
    - creates a new ChipRuntimeData when runtimeData is null
    - **Params**: data - static IChipData configuration
    - runtimeData - runtime state reference to store and populate
- `+ IsDragging(): bool`
    - **Purpose**: Checks if the chip is currently being dragged by the user
    - **Usage**: Use to determine if the chip is in a user-initiated drag state
    - **Returns**: True if the chip is being dragged by user input
    - **Notes**: Separate from IsMoving
    - tracks user drag state specifically, not just visual movement
- `+ OnChangedCell(ICell sourceCell, ICell targetCell): void`
    - **Purpose**: Called when the chip is moved to a new cell
    - updates all attached effects accordingly
    - **Usage**: Call after the chip's parent cell has changed
    - propagates cell change to all effects
    - **Params**: sourceCell - the cell the chip was previously in
    - targetCell - the cell the chip is moved to
- `+ OnDrag(Vector2 position, ICell anchorCell): void`
    - **Purpose**: Called during dragging to update chip's highlight or position
    - **Usage**: Override in derived classes to implement custom drag behavior
    - called continuously during drag
    - **Params**: position - current world position
    - anchorCell - the cell used as anchor during drag
- `+ OnDragEnd(Vector2 position): void`
    - **Purpose**: Called when drag ends on this chip
    - **Usage**: Override in derived classes to implement custom drag end behavior
    - receives drag end position in world coordinates and notifies all attached modules
    - **Params**: position - the world position where the drag ended
- `+ OnDraggingChipWithMoveLocked(): void`
    - **Purpose**: Provides visual feedback when user attempts to drag a chip that is locked and cannot be moved
    - **Usage**: Called by DraggableChipLogic.OnDragStart when CanMoving() returns false
    - triggers 'MoveLocked' animation on both chip and effect
    - **Notes**: First tries effectOfPrioritizingDestroying (highest-priority destroying effect), then falls back to EffectConsts.Blockers.MoveLockedEffect
    - uses allowRepeat=true to ensure feedback on every attempt
- `+ OnDragStart(Vector2 position): void`
    - **Purpose**: Called when drag starts on this chip
    - **Usage**: Override in derived classes to implement custom drag start behavior
    - receives drag start position in world coordinates
    - **Params**: position - the world position where the drag started
- `+ OnInteract(ICell sourceCell, ICell targetCell, DragInteractionResult& result): bool`
    - **Purpose**: Executes an interaction via the first matching attached module in component order.
    - **Usage**: Called by DraggableChipLogic on drag end when an interaction is pending.
    - **Params**: sourceCell - cell of the dragged chip
    - targetCell - destination cell
    - result - outcome reported by the handling module
    - **Returns**: True if interaction executed successfully
    - false otherwise.
- `+ OnInteractionOverCellChanged(ICell prevCell, ICell currentCell, ICell underCell): void`
    - **Purpose**: Notifies all chip effects when the dragged chip moves between cells
    - **Usage**: Called by DraggableChipLogic when chip position changes during drag to update visual effects
    - **Params**: prevCell - previous cell position
    - currentCell - new cell position
    - underCell - cell currently under the chip
    - **Notes**: Propagates cell change event to all attached effects like highlights, merge indicators, etc.
- `+ OnInteractionUnderCellChanged(ICell underCell, ICell overCell): void`
    - **Purpose**: Notifies all chip effects when the cell under the dragged chip changes
    - **Usage**: Called by DraggableChipLogic to update effects that react to being held over a specific cell (e.g., potential interaction targets)
    - **Params**: underCell - The cell currently directly under the chip
    - overCell - The cell above which the chip is currently positioned
    - **Notes**: Broadcasts event to all effects in the dictionary
- `+ OnNeighborsChipOfInteraction(): void`
    - **Purpose**: Called when a neighboring chip interacts with another chip, notifying this chip of the interaction event
    - **Usage**: Override in derived classes to react to neighboring interactions
    - default implementation handles effect destruction logic
    - **Notes**: Called from DraggableChipLogic.NotifyNeighborsOfInteraction after a successful interaction
- `+ OnTap(Vector2 position): void`
    - **Purpose**: Called when the chip is tapped by the user, invoking OnTap on all attached modules and effects.
    - **Usage**: Override in derived classes to implement custom tap behavior or call base to execute modules/effects
    - receives tap position in world coordinates
    - **Params**: position - the world position where the chip was tapped
- `+ PauseAnimator(bool pause): void`
    - **Purpose**: Pauses or resumes the animator by modifying animator.speed.
    - **Usage**: Called when flight delay requires freezing animation execution until flight starts.
    - **Params**: pause - if true, sets animator.speed to 0f
    - if false, resets animator.speed to 1f
    - **Notes**: Does nothing if animator reference is null.
- `+ RemoveEffect(int effectId): void`
    - **Purpose**: Removes a destroying effect from the chip after it reaches destruction threshold
    - **Usage**: Called from HandleDestroyingEffects when TryDestroyEffect returns true or from chip modules
    - **Params**: effectId - The unique hash/ID of the effect to remove
    - **Notes**: Removes the effect from dictionary and EffectEnables, clears its blocking settings, updates prioritizing effect and Little animator state, refreshes visuals, notifies chipCollections and mergeEventHandler, and calls OnEffectRemoved on all modules
- `+ ResetTrigger(string triggerName): void`
    - **Purpose**: Resets a named animator trigger if it exists on the chip's Animator controller
    - **Usage**: Call before sending an opposing trigger or clearing stale trigger state
    - **Params**: triggerName - name of the trigger parameter to reset
- `+ SendTrigger(ChipAnimatorTrigger trigger, bool allowRepeat): void`
- `+ SendTrigger(string trigger, bool allowRepeat): void`
    - **Purpose**: Sends a trigger to the animator and synchronizes the 'Little' state.
    - **Usage**: Called when a chip state change requires an animation trigger (e.g., Generate, Recharge, Spawn).
    - **Params**: trigger - the animator trigger name to fire
    - allowRepeat - if true, bypasses the dontRepeatTrigger check
    - **Notes**: Automatically updates the 'Little' boolean in the animator based on the chip's blocking state. Fires animator.SetTrigger and immediately forces animator.Update(0f) to apply the first animation frame without frame delay. Prevents redundant triggers if dontRepeatTrigger is enabled. Notifies sortingLayer and broadcasts the trigger to all attached effects via NotifyEffectsOnAnimationTrigger.
- `+ SetDragging(bool value): void`
    - **Purpose**: Sets the drag state of the chip and ensures visual consistency
    - **Usage**: Called by DraggableChipLogic when user drag starts (true) or ends (false)
    - **Params**: value - true when user starts dragging, false when drag ends
    - **Notes**: Automatically calls SetMoving(true) if chip is not already moving
    - separates user drag state from movement state
- `+ SetFlightSettings(ChipFlightSettings settings): void`
    - **Purpose**: Updates the flight animation configuration for the chip
    - **Usage**: Called when creating or relocating the chip to specify its next flight movement properties
    - **Params**: settings - the flight settings to apply
    - falls back to default settings if duration is invalid (<= 0)
- `+ SetMoving(bool value): void`
    - **Purpose**: Updates the chip movement state, sorting layer elevation, and effect notifications
    - **Usage**: Called when movement starts (true) or ends (false)
    - used for both user dragging and automated chip movement
    - **Params**: value - true if starting movement, false if ending movement
    - **Notes**: Updates isMoving, forwards state to sortingLayer.SetMoving and NotifyEffectsOnMovingStateChanged, and calls UpdateVisual when movement ends
- `+ SetRotationZ(float zAngle): void`
    - **Purpose**: Applies a Z-axis rotation to transformNode while applying the inverse rotation to invertTransformNode
    - **Usage**: Used during flight or visual tilt animations to keep counter-rotated overlays upright
    - **Params**: zAngle - rotation angle in degrees around the Z axis
- `+ StopSpawning(): void`
    - **Purpose**: Marks spawn completion by clearing the spawning flag and triggering a visual state refresh
    - **Usage**: Call after completing chip spawn or flight setup where visual updates were deferred while spawning
    - **Notes**: Sets isSpawning to false and immediately calls UpdateVisual
- `+ UpdateVisual(): void`
    - **Purpose**: Updates the visual state of the chip and its attached modules
    - **Usage**: Call after spawning finishes or after modifying effects or module state to synchronize visuals
    - **Notes**: Skips while isSpawning is true
    - activates CellHighlight unless hidden by BlockingState.HideEffectIds, then invokes UpdateVisual on all attached modules
- `~ DeactivateAllEffects(): void`
    - **Purpose**: Deactivates all attached visual effects except those marked with IsSkipDestroy
    - **Usage**: Called from Destroy() to trigger visual deactivation effects before playing the chip destruction animation
- `- DeferredDestroyRoutine(): IEnumerator`
    - **Purpose**: Defers GameObject destruction by one frame to allow coroutines and event listeners to process before the object is destroyed.
    - **Usage**: Started by FinishDestroy when force destruction is requested.
- `- Expecto.MergeCore.IChip.get_gameObject(): GameObject`
- `- Expecto.MergeCore.IChip.get_name(): string`
- `- Expecto.MergeCore.IChip.get_transform(): Transform`
- `- Expecto.MergeCore.IChip.GetComponent(): T`
- `- Expecto.MergeCore.IChip.GetComponent(Type type): Component`
- `- Expecto.MergeCore.IChip.set_name(string value): void`
- `- Expecto.MergeCore.IChip.TryGetComponent(T& component): bool`
- `- Expecto.MergeCore.IChip.TryGetComponent(Type type, Component& component): bool`
- `~ GetModules(): IChipModule[]`
- `- HandleDestroyingEffects(): void`
    - **Purpose**: Processes damage/destruction progress on the highest-priority blocker effect when a neighboring interaction occurs
    - **Usage**: Called internally when neighboring chip interactions are handled, provided CanDestroyEffects is true
    - **Notes**: Skips processing if blockingState.CanDestroyEffects is false or if no prioritizing effect is present
    - increments NeighboringMergeCount and removes the effect if TryDestroyEffect returns true
- `~ HasState(string name): bool`
    - **Purpose**: Checks whether the animator contains a state with the specified name across any of its layers
    - **Usage**: Call before animator.Play to avoid 'State could not be found' warnings or errors
    - **Params**: name - name of the animator state to verify
    - **Returns**: True if state exists in any animator layer, false otherwise
- `~ HasTrigger(string name): bool`
    - **Purpose**: Checks whether the animator controller defines a trigger parameter with the specified name
    - **Usage**: Called before resetting triggers to avoid Animator parameter warnings
    - **Params**: name - trigger parameter name to look up
    - **Returns**: True if a trigger parameter with that name exists
    - false otherwise
- `~ InitDestroyingEffectsData(): void`
    - **Purpose**: Scans all registered effects for DestroyingSettings and initializes their runtime destroying data
    - **Usage**: Called from PostInitEffects after all effects are added to the dictionary
    - **Notes**: Creates EffectDestroyingRuntimeData entries in runtimeData.EffectDestroyingData for effects with non-null DestroyingSettings
    - then selects the highest-priority destroying effect via UpdatePrioritizingDestroyingEffect
- `~ InitEffects(): void`
    - **Purpose**: Initializes all effects for the chip by instantiating effect prefabs and adding them to the effects dictionary
    - **Usage**: Called from Init
    - override in derived classes to add custom effects while maintaining base effect initialization
    - **Notes**: Iterates runtimeData.EffectEnables and instantiates matching blocker effects from effectsData.BlockersDict
    - then instantiates OtherEffects and activates all enabled blocker effects
- `~ InstantiateEffect(GameObject prefab): T`
    - **Purpose**: Instantiates an effect prefab parented under this chip and retrieves the requested effect component
    - **Usage**: Call during InitEffects or whenever a new visual effect prefab needs to be instantiated on the chip
    - **Params**: prefab - The GameObject prefab containing the effect component
    - T - The type of the effect component (must implement IEffect)
    - **Returns**: The instantiated effect component of type T, or null if prefab is null
    - **Notes**: Does not initialize or register the effect
    - pass the returned instance to AddEffect to inject, initialize, and store it
- `~ NotifyEffectsOnAnimationTrigger(string trigger): void`
    - **Purpose**: Broadcasts chip animation trigger events to all attached effects
    - **Usage**: Called from Chip.SendTrigger when an animation trigger is fired on the chip
    - **Params**: trigger - name of the trigger being fired on the chip
- `~ NotifyEffectsOnChangedCell(ICell sourceCell, ICell targetCell): void`
    - **Purpose**: Broadcasts chip cell changes to all attached effects
    - **Usage**: Called from Chip.OnChangedCell after cellSubscriber notification
    - **Params**: sourceCell - cell the chip moved from
    - targetCell - cell the chip moved to
- `~ NotifyEffectsOnMovingStateChanged(bool isMoving): void`
    - **Purpose**: Broadcasts movement state changes to all attached effects
    - **Usage**: Called from SetMoving when a chip starts or ends visual movement
    - **Params**: isMoving - true if movement started, false if it ended
- `~ PostInitEffects(): void`
    - **Purpose**: Performs post-initialization setup for chip effects such as initializing destroying effect tracking
    - **Usage**: Called from Init right after InitEffects
    - override in subclasses to run logic after all effects are registered
- `~ RemoveAllEffects(): void`
    - **Purpose**: Destroys GameObject instances of all attached effects except those marked with IsSkipDestroy and clears the effects collection
    - **Usage**: Called from FinishDestroy() to ensure effect GameObjects are cleaned up before the chip GameObject is destroyed
- `- UpdatePrioritizingDestroyingEffect(): void`
    - **Purpose**: Selects the effect with the highest DestroyingSettings.Priority as the active destroying target
    - **Usage**: Called after InitDestroyingEffectsData and after RemoveEffect to reselect the next priority
    - **Notes**: Sets effectOfPrioritizingDestroying to null if no effects with DestroyingSettings remain
---

## ChipCollections

> - **Purpose**: Provides a centralized collection of all active chips on the field, categorized by their data type. Also maintains filtered sub-collections for fast merge-target and movable chip lookups. Module-specific collections (e.g. FillableChipsByData for ContainerModule) are maintained by registered IChipCollectionHandlers.
> - **Usage**: Injected as IChipCollections
> - used to find all chips of a specific type or to iterate over all active chips. Call OnChipBlockingChanged when a chip's BlockingState or its cell's IsBlocked flag changes. Module handlers register themselves via RegisterHandler().
> - **Notes**: Updated by IChipFactory during creation and by Chip during destruction. MergeableChipsByData and MovableChipsByData are kept in sync via invalidation callbacks
> - never stale-read by polling. Registered IChipCollectionHandlers receive the same lifecycle events and maintain their own collections.
#### Fields
- `+- AllChipsByData: Dictionary<IChipData, List<IChip>>`
- `+- MergeableChipsByData: Dictionary<IChipData, List<IChip>>`
- `+- MovableChipsByData: Dictionary<IChipData, List<IChip>>`
- `- customCollections: Dictionary<ChipCollectionType, Dictionary<IChipData, List<IChip>>>`
- `- fieldGrid: IFieldGrid`
- `- handlers: List<IChipCollectionHandler>`
#### Methods
- `+ AddChip(IChip chip): void`
    - **Purpose**: Adds a chip to the collection, grouping it by its ChipData. Also inserts it into filtered sub-collections if it passes the merge/movable criteria. Notifies all registered handlers.
    - **Usage**: Called by IChipFactory immediately after a new chip is initialized
    - **Params**: chip - the chip instance to add
- `+ GetCollection(ChipCollectionType collectionType): Dictionary<IChipData, List<IChip>>`
    - **Purpose**: Returns the dictionary of active chips corresponding to the specified ChipCollectionType.
    - **Usage**: Called by UVS nodes like FindAnyChipNode or query logic to retrieve a chip sub-collection by enum.
    - **Params**: collectionType - enum value selecting All, Mergeable, Movable, or a module-registered collection
- `+ GetCollection(IChipData chipData, ChipCollectionType collectionType): List<IChip>`
    - **Purpose**: Returns the list of active chips matching the given ChipData from the specified collection, or null if none are present.
    - **Usage**: Called when querying chips by ChipData and collection type directly without manual dictionary lookups.
    - **Params**: chipData - key to search for
    - collectionType - enum value selecting the target collection
- `+ OnChipBlockingChanged(IChip chip): void`
    - **Purpose**: Re-evaluates a chip's presence in MergeableChipsByData and MovableChipsByData after its BlockingState or cell's IsBlocked flag changes. Notifies all registered handlers.
    - **Usage**: Called by Chip.RemoveEffect after a blocker effect is destroyed, and by LockedAreaManager when a cell's IsBlocked flag changes.
    - **Params**: chip - the chip whose eligibility may have changed
- `+ RegisterCollection(ChipCollectionType collectionType, Dictionary<IChipData, List<IChip>> collection): void`
    - **Purpose**: Registers a custom chip collection dictionary under the specified ChipCollectionType.
    - **Usage**: Called from IInitializable.Initialize() of a ChipModule's collection handler.
    - **Params**: collectionType - enum key for the collection
    - collection - dictionary maintained by the module
- `+ RegisterHandler(IChipCollectionHandler handler): void`
    - **Purpose**: Registers a module-level handler that receives chip lifecycle events.
    - **Usage**: Called from IInitializable.Initialize() of a ChipModule's collection handler.
    - **Params**: handler - the handler to add
    - must not be null
- `+ RemoveChip(IChip chip): void`
    - **Purpose**: Removes a chip from the collection and cleans up empty data entries. Also removes it from all filtered sub-collections. Notifies all registered handlers.
    - **Usage**: Called by Chip.Destroy just before the chip GameObject is destroyed
    - **Params**: chip - the chip instance to remove
- `+ UnregisterCollection(ChipCollectionType collectionType): void`
    - **Purpose**: Unregisters a previously registered custom collection.
    - **Usage**: Called from IDisposable.Dispose() of a ChipModule's collection handler.
- `+ UnregisterHandler(IChipCollectionHandler handler): void`
    - **Purpose**: Unregisters a previously registered handler.
    - **Usage**: Called from IDisposable.Dispose() of a ChipModule's collection handler.
- `- AddToDict(Dictionary<IChipData, List<IChip>> dict, IChipData key, IChip chip): void`
- `- IsChipMergeable(IChip chip): bool`
- `- IsChipMovable(IChip chip): bool`
- `- RemoveFromDict(Dictionary<IChipData, List<IChip>> dict, IChipData key, IChip chip): void`
---

## ChipData
**Inherits**: `ScriptableObject`

> - **Purpose**: ScriptableObject defining static chip configuration including prefab link, grid size, and modular IChipModuleData entries
> - **Usage**: Created via CreateAssetMenu or Merge Toolkit and referenced in ChipDataCollection and IChipData consumers
> - **Notes**: Enforces minimum 1x1 cell dimensions in OnEnable and Size setter
#### Fields
- `++ DestroyDuration: Nullable<float>`
- `++ Size: Vector2Int`
- `+ PrefabLink: GameObject`
- `+- ModuleDatas: IReadOnlyList<IChipModuleData>`
- `-- Expecto.MergeCore.IChipData.PrefabLink: GameObject`
#### Methods
- `+ AddModuleData(IChipModuleData moduleData): void`
    - **Purpose**: Appends an existing IChipModuleData instance to moduleDatas if non-null
    - **Usage**: Used when duplicating chips or applying default module templates in Merge Toolkit
    - **Params**: moduleData - module configuration instance to add
- `+ Clone(): ChipData`
    - **Purpose**: Creates a deep copy of this ChipData asset
    - **Usage**: Call at runtime to create a unique instance of ChipData that can be modified without affecting the original asset
    - **Returns**: A new ChipData instance with identical field values
- `+ CreateModuleData(): T`
    - **Purpose**: Instantiates and appends a new module data entry of type T to moduleDatas
    - **Usage**: Used by editor tooling or programmatic setup to attach a new module configuration
    - **Returns**: Newly created module data instance of type T
- `+ GetModuleData(): T`
    - **Purpose**: Retrieves the first module data instance matching type T from moduleDatas
    - **Usage**: Called by chip modules during Init and InitRuntimeData to read static module settings
    - **Returns**: Matching module data instance of type T, or default if not present
- `+ HasModuleData(): bool`
    - **Purpose**: Checks whether a module data entry of type T is present in moduleDatas
    - **Usage**: Call to query feature support on this chip without retrieving the instance
    - **Returns**: True if matching module data exists
    - false otherwise
- `+ HasModuleData(Type type): bool`
    - **Purpose**: Checks whether a module data entry assignable to the given Type exists in moduleDatas
    - **Usage**: Used by editor tooling and reflection queries to test module presence by runtime Type
    - **Params**: type - module data Type to search for
    - **Returns**: True if a non-null entry assignable to type is found
    - false otherwise
- `- Expecto.MergeCore.IChipData.Clone(): IChipData`
- `- Expecto.MergeCore.IChipData.get_name(): string`
- `- Expecto.MergeCore.IChipData.get_PrefabLink(): GameObject`
- `- OnEnable(): void`
---

## ChipDataCollection
**Inherits**: `ScriptableObject`

> - **Purpose**: ScriptableObject catalog holding all ChipData references, with name-based dictionary caching for fast O(1) lookups at runtime
> - **Usage**: Injected or referenced by ChipFactory, ContainerModule, FieldInitializeCommand to retrieve ChipData by name
> - **Notes**: Cache is invalidated in Editor playmode changes and OnValidate to prevent stale data
#### Fields
- `++ Data: ChipData[]`
- `-- Expecto.MergeCore.IChipDataCollection.Data: IReadOnlyList<IChipData>`
- `- cache: Dictionary<string, ChipData>`
#### Methods
- `+ ClearCache(): void`
    - **Purpose**: Clears and resets the internal dictionary lookup cache
    - **Usage**: Called on OnDisable and when exiting play mode
- `+ GetChipData(string chipName): ChipData`
    - **Purpose**: Retrieves ChipData by chipName from internal cache in O(1) time
    - **Usage**: Called by ChipSpawnData.GetChipData and various field/container logics to locate ChipData
    - **Params**: chipName - string key matching ChipData asset name
    - **Returns**: ChipData instance if found
    - null otherwise
- `+ RebuildCache(): void`
    - **Purpose**: Rebuilds internal dictionary cache mapping ChipData.name to ChipData instances
    - **Usage**: Called automatically on OnEnable, OnValidate, or when cache is null
- `- Expecto.MergeCore.IChipDataCollection.get_Data(): IReadOnlyList<IChipData>`
- `- Expecto.MergeCore.IChipDataCollection.GetChipData(string chipName): IChipData`
- `- OnDisable(): void`
- `- OnEnable(): void`
- `- OnPlayModeStateChanged(PlayModeStateChange state): void`
- `- OnValidate(): void`
---

## ChipEffectsData

> - **Purpose**: Configures available blocker/overlay effects for a chip type via name-to-prefab mappings
> - **Usage**: Added to ChipData.moduleDatas
> - Chip.InitEffects iterates Blockers and instantiates only those whose EffectId is in runtimeData.EffectEnables
> - **Notes**: BlockersDict provides O(1) lookup by EffectId
> - built during serialization callbacks
#### Fields
- `+- Blockers: BlockerEffectData[]`
- `+- BlockersDict: Dictionary<int, BlockerEffectData>`
- `+- OtherEffects: EffectData[]`
- `+- OtherEffectsDict: Dictionary<int, EffectData>`
#### Methods
- `+ OnAfterDeserialize(): void`
- `+ OnBeforeSerialize(): void`
- `- UpdateDict(): void`
---

## ChipEvolutionExecutor

> - **Purpose**: Executes a pre-calculated EvolutionPlan: parent destruction, neighbor relocations, unified chip spawning, VFX, and provider confirmation.
> - **Usage**: Owned and invoked by ChipEvolutionService.Evolve after ChipEvolutionPlanner succeeds.
> - **Notes**: Stateless collaborator
> - passes EvolutionPlan.PlannedRelocations directly as IReadOnlyList without buffer copying.
#### Fields
- `- chipFactory: IChipFactory`
- `- chipMovingLogic: IChipMovingLogic`
- `- fieldGrid: IFieldGrid`
#### Methods
- `+ Execute(IChip chip, EvolutionPlan plan, EvolutionExecutionSettings settings): void`
    - **Purpose**: Executes parent destruction, neighbor relocations, result chip instantiation, MergeLight activation, and provider confirmation.
    - **Usage**: Called by ChipEvolutionService.Evolve on a valid non-destroying chip.
    - **Params**: chip - evolving parent chip
    - plan - pre-calculated EvolutionPlan
    - settings - grouped execution configuration
- `- CreateRuntimeDataInitializer(int[] blockerEffectIds): Action<IChipRuntimeData>`
- `- ResolveMultiChipFlightSettings(EvolutionSpawnFlightSettings spawnFlight, int delayIndex): ChipFlightSettings`
    - **Purpose**: Computes flight animation settings for an extra or delayed evolved chip.
    - **Usage**: Called by ResolveSpawnParameters for flying spawned chips using module flight settings.
    - **Params**: spawnFlight - module spawn flight settings
    - delayIndex - zero-based index used to stagger consecutive spawns
    - **Returns**: Configured ChipFlightSettings combining base flight parameters with initial and per-chip spawn delays.
    - **Notes**: Falls back to default flight duration and type with pauseAnimationOnDelay enabled when MultiChipFlightSettings duration is non-positive.
- `- ResolveSpawnParameters(int index, IChipData nextChipData, Vector2Int parentSize, bool isMultiChip, Vector3 parentCenter, Vector3 extraSpawnOrigin, EvolutionExecutionSettings settings): SpawnParameters`
    - **Purpose**: Unifies origin, flight settings, and animator trigger selection across growing, in-place, and flying spawned chips.
    - **Usage**: Called once per item in EvolutionPlan.Placements during SpawnPlacements.
    - **Params**: index - placement index
    - nextChipData - spawned chip configuration
    - parentSize - parent grid dimensions
    - isMultiChip - whether plan contains multiple chips
    - parentCenter - origin for primary or unified flight
    - extraSpawnOrigin - origin for secondary chips
    - settings - grouped execution configuration
    - **Returns**: Resolved SpawnParameters struct for IChipFactory.CreateChip and SendTrigger.
- `- SpawnPlacements(EvolutionPlan plan, Vector2Int parentSize, Vector3 chipWorldPos, Vector3 parentCenter, EvolutionExecutionSettings settings): void`
    - **Purpose**: Instantiates all planned result chips with resolved flight origins, staggered delays, initial blockers, and animator triggers.
    - **Usage**: Called by Execute after parent destruction and neighbor relocations.
    - **Params**: plan - pre-calculated non-empty EvolutionPlan
    - parentSize - parent chip grid size
    - chipWorldPos - parent chip world position
    - parentCenter - primary flight origin
    - settings - grouped execution configuration
    - **Notes**: Uses TargetCell of primary placement as extraSpawnOrigin when EvolutionPoint is null and KeepPrimaryChipInPlace is enabled.
- `- TryPlayMergeLight(IChip chip, bool playMergeLight): void`
---

## ChipEvolutionPlanner

> - **Purpose**: Plans chip evolution placements and neighbor relocations atomically without mutating field state.
> - **Usage**: Owned and invoked by ChipEvolutionService.CanEvolve to validate space and construct an EvolutionPlan.
> - **Notes**: Encapsulates all planning scratch buffers and clears them on exit
> - preserves the fast-path via IFreeCellFinder when no size growth, clamping, or exclusion overlap occurs.
#### Fields
- `- batchResultsBuffer: List<ValueTuple<IChipData, ICell>>`
- `- chipDataCollection: IChipDataCollection`
- `- chipDataListBuffer: List<IChipData>`
- `- chipMovingLogic: IChipMovingLogic`
- `- chipsToExcludeBuffer: List<IChip>`
- `- extraCellsToExcludeBuffer: HashSet<ICell>`
- `- extraCellsToFreeBuffer: HashSet<ICell>`
- `- fieldGrid: IFieldGrid`
- `- freeCellFinder: IFreeCellFinder`
#### Methods
- `+ TryCreatePlan(IChip chip, IChipEvolutionProvider provider, EvolutionPlan& plan, HashSet<ICell> cellsToExclude, HashSet<ICell> cellsToFree): EvolutionPlanResult`
    - **Purpose**: Evaluates whether a chip can evolve and constructs an EvolutionPlan with placements and optional relocations.
    - **Usage**: Called by ChipEvolutionService.CanEvolve before any parent or partner chips are destroyed.
    - **Params**: chip - evolving parent chip
    - provider - strategy yielding next chip configurations
    - plan - output EvolutionPlan
    - cellsToExclude - optional cells forbidden for placement and relocations
    - cellsToFree - optional external cells treated as freed
    - **Returns**: EvolutionPlanResult indicating Success, InvalidInput (no space notification), or NotEnoughSpace.
- `- ClearBuffers(): void`
- `- CollectChipsToExclude(IChip parentChip, HashSet<ICell> cellsToFree): void`
    - **Purpose**: Populates the exclusion list with the evolving parent chip and any chips occupying cells about to be freed.
    - **Usage**: Called before TryResolveCellPosition so absorbed or consumed chips do not block placement.
    - **Params**: parentChip - chip undergoing evolution
    - cellsToFree - optional set of external cells whose occupying chips will be destroyed
- `- OverlapsSet(Vector2Int cellPos, Vector2Int size, HashSet<ICell> cellSet): bool`
    - **Purpose**: Checks whether a rectangular footprint starting at cellPos overlaps any cell in the given set.
    - **Usage**: Called to detect whether preferred primary placement intersects cellsToExclude and requires relocation resolution.
    - **Params**: cellPos - top-left grid coordinates
    - size - footprint dimensions in cells
    - cellSet - set of cells to test against
    - **Returns**: True if at least one cell in the footprint belongs to cellSet
    - false otherwise.
- `- TryFindExtraChipPlacements(IChip parentChip, ICell parentMainCell, ICell primaryCell, Vector2Int primaryChipSize, List<ChipMoveAction> plannedRelocations, HashSet<ICell> cellsToExclude, HashSet<ICell> cellsToFree): bool`
    - **Purpose**: Plans atomic free-cell placements for secondary evolved chips while accounting for parent cleanup and neighbor relocations.
    - **Usage**: Called after resolving the primary chip cell whenever the provider yields multiple chips under relocation.
    - **Params**: parentChip - evolving parent chip
    - parentMainCell - parent anchor cell
    - primaryCell - resolved cell for primary result
    - primaryChipSize - footprint of primary result
    - plannedRelocations - neighbor moves already scheduled
    - cellsToExclude - external forbidden cells
    - cellsToFree - external freed cells
    - **Returns**: True if all extra chips fit into free cells
    - false otherwise.
    - **Notes**: Marks parent cells, cellsToFree, and relocation origin cells as freed while excluding primary result cells, cellsToExclude, and relocation destination cells.
- `- TryPlanStandard(IChip chip, IChipEvolutionProvider provider, List<ChipSpawnData> nextChips, HashSet<ICell> cellsToExclude, HashSet<ICell> cellsToFree, EvolutionPlan& plan): EvolutionPlanResult`
    - **Purpose**: Executes the fast-path planning branch via IFreeCellFinder without invoking neighbor relocation logic.
    - **Usage**: Called by TryCreatePlan when primary chip size fits without growth, clamping, or exclusion overlap.
    - **Params**: chip - parent chip
    - provider - evolution provider
    - nextChips - resolved spawn configs
    - cellsToExclude - forbidden cells
    - cellsToFree - external freed cells
    - plan - output EvolutionPlan without relocations
    - **Returns**: Success if all chips fit atomically via FindFreeCellsForChips, or NotEnoughSpace otherwise.
- `- TryPlanWithRelocation(IChip chip, ICell mainCell, ICell clampedCell, IChipEvolutionProvider provider, List<ChipSpawnData> nextChips, HashSet<ICell> cellsToExclude, HashSet<ICell> cellsToFree, EvolutionPlan& plan): EvolutionPlanResult`
    - **Purpose**: Plans primary placement via IChipMovingLogic relocation resolution and atomically places any extra chips around the resolved cell.
    - **Usage**: Called by TryCreatePlan when the primary evolved chip grows, is clamped to grid bounds, or overlaps cellsToExclude.
    - **Params**: chip - parent chip
    - mainCell - original parent anchor cell
    - clampedCell - bounds-clamped preferred cell
    - provider - evolution provider
    - nextChips - resolved spawn configs
    - cellsToExclude - forbidden cells
    - cellsToFree - external cells freed by caller
    - plan - output EvolutionPlan
    - **Returns**: Success with placements and planned relocations, or NotEnoughSpace if placement or extra-chip search fails.
    - **Notes**: Excludes parent chip and chips in cellsToFree from blocking relocation via chipsToExcludeBuffer
    - reads extra placements from batchResultsBuffer.
- `- TryResolveChipDatas(List<ChipSpawnData> nextChips): bool`
---

## ChipEvolutionService

> - **Purpose**: Centralized facade implementing IChipEvolutionService to coordinate evolution planning, execution, and space failure notifications across all chip modules.
> - **Usage**: Injected as singleton via VContainer into Merge2Module, TapEvolutionModule, UnlockAreaModule, WaitEvolutionModule, ContainerModule, and GeneratorModule.
> - **Notes**: Delegates spatial planning to ChipEvolutionPlanner and spawning/relocations to ChipEvolutionExecutor while keeping the DI surface unchanged.
#### Fields
- `- executor: ChipEvolutionExecutor`
- `- mergeEventHandler: IMergeEventHandler`
- `- planner: ChipEvolutionPlanner`
#### Methods
- `+ CanEvolve(IChip chip, IChipEvolutionProvider provider, EvolutionPlan& plan, bool notifyNotEnoughSpace, HashSet<ICell> cellsToExclude, HashSet<ICell> cellsToFree): bool`
    - **Purpose**: Checks whether the chip can evolve using the given evolution provider and available field space, pre-calculating placements and relocations.
    - **Usage**: Call to test if evolution can be performed
    - populates plan with pre-allocated cells and planned relocations, and raises space failure notification when enabled.
    - **Params**: chip - target parent chip
    - provider - evolution strategy provider
    - plan - out parameter populated with pre-calculated evolution plan
    - notifyNotEnoughSpace - whether to notify IMergeEventHandler when space is insufficient
    - cellsToExclude - optional cells to exclude from free cell and relocation search
    - cellsToFree - optional external cells to consider freed despite existing chips
    - **Returns**: True if evolution can proceed
    - false otherwise.
- `+ Evolve(IChip chip, EvolutionPlan plan, EvolutionExecutionSettings settings): void`
    - **Purpose**: Executes the full evolution pipeline using a pre-calculated EvolutionPlan via ChipEvolutionExecutor.
    - **Usage**: Called by chip modules only after a successful CanEvolve check.
    - **Params**: chip - evolving parent chip
    - plan - pre-calculated evolution plan from CanEvolve
    - settings - grouped execution configuration parameters
---

## ChipFactory

> - **Purpose**: Factory for creating and placing Chip instances on the field grid.
> - **Usage**: Call Init once during scene initialization (Merge2Initializer) then call CreateChip to instantiate chips from ChipData
> - pass runtimeDataInitializer to override runtime data before Init.
> - **Notes**: After SetChipInCell, fires IMergeEventHandler.RaiseChipCreated so scenario listeners and UVS nodes receive the creation event. Requires ChipData with a valid PrefabLink.
#### Fields
- `~ chipCollections: IChipCollections`
- `~ fieldGrid: IFieldGrid`
- `~ mergeEventHandler: IMergeEventHandler`
- `- OnChipCreatedBeforeNotify: Action<IChip, ICell>`
- `~ resolver: IObjectResolver`
#### Methods
- `+ CreateChip(ICell cell, IChipData chipData, Nullable<Vector3> parentWorldPosition, Action<IChipRuntimeData> runtimeDataInitializer, ChipFlightSettings flightSettings): IChip`
    - **Purpose**: Instantiates and initializes a new chip on the specified cell
    - **Usage**: Call when spawning a new chip on the field (e.g., from container, generator, or initialization)
    - **Params**: cell - target cell to place the chip on
    - chipData - configuration settings for the new chip
    - parentWorldPosition - optional start position for flight animation
    - runtimeDataInitializer - optional delegate to modify runtime state before initialization
    - flightSettings - flight animation configuration
    - **Returns**: The initialized IChip instance, or null if creation failed
    - **Notes**: Fires OnChipCreatedBeforeNotify before grid placement and IMergeEventHandler.RaiseChipCreated after placement.
- `+ CreateChip(Vector2Int cellPosition, IChipData chipData, Nullable<Vector3> parentWorldPosition, Action<IChipRuntimeData> runtimeDataInitializer, ChipFlightSettings flightSettings): IChip`
    - **Purpose**: Instantiates and initializes a new chip at the specified grid coordinates
    - **Usage**: Convenience wrapper around the cell-based CreateChip method
    - **Params**: cellPosition - target grid coordinates
    - chipData - configuration settings
    - parentWorldPosition - optional start position
    - runtimeDataInitializer - optional delegate
    - flightSettings - flight animation configuration
    - **Returns**: The initialized Chip instance
- `+ Init(IObjectResolver resolver, IFieldGrid fieldGrid, IChipCollections chipCollections, IMergeEventHandler mergeEventHandler): void`
    - **Purpose**: Wires all dependencies required by the factory before any chip can be created.
    - **Usage**: Called once by Merge2Initializer / IsoMergeInitializer at scene start. Must be called before CreateChip.
    - **Params**: resolver - VContainer object resolver for prefab instantiation
    - fieldGrid - grid for cell placement
    - chipCollections - registry of active chips
    - mergeEventHandler - optional
    - when null, merge events are silently skipped
    - **Notes**: mergeEventHandler defaults to null to stay backward-compatible with tests that build ChipFactory without a full lifetime scope.
---

## ChipFlyAnimation

> - **Purpose**: Handles the logic for animating a chip flying to a target position
> - **Usage**: Instance per animation context. Call Update per frame.
> - **Notes**: Supports Linear, ArcBounce, HalfArcHalfBounce, HalfArc flight types. Each type is handled in its own private method.
#### Fields
- `+- IsAnimating: bool`
- `- animationDuration: float`
- `- ARC_PATH_RATIO: float`
- `- ARC_PHASE: float`
- `- currentFlightType: FlightType`
- `- elapsedTime: float`
- `- initialLiftHeight: float`
- `- onCompleteCallback: Action`
- `- startPosition: Vector3`
- `- targetPosition: Vector3`
- `- targetTransform: Transform`
#### Methods
- `+ StartAnimation(Transform target, Vector3 startPos, Vector3 endPos, float duration, FlightType flightType, float initialLiftHeight, Action onComplete): void`
    - **Purpose**: Starts the fly animation for a chip
    - **Usage**: Call when a chip needs to fly back to its cell (e.g. after invalid drag or swap)
    - **Params**: target - the transform to animate
    - startPos - local start position
    - endPos - local target position
    - duration - time in seconds
    - flightType - type of flight animation
    - initialLiftHeight - current lift height at animation start used to smoothly blend into arc curve without exceeding arcHeight
    - onComplete - callback when finished
- `+ StopAnimation(): void`
- `+ Update(float deltaTime): float`
    - **Purpose**: Updates the animation state and applies movement to the target transform, returning flight height offset
    - **Usage**: Call in Update loop with deltaTime
    - **Params**: deltaTime - time since last frame
    - **Returns**: The current height offset of the flight animation for this frame
- `- ApplyArcBounce(float t): float`
- `- ApplyHalfArc(float t): float`
- `- ApplyHalfArcHalfBounce(float t): float`
- `- ApplyLinear(float t): float`
---

## ChipLiftController
**Inherits**: `MonoBehaviour`

> - **Purpose**: Manages chip lift height animations using coroutines as a separate MonoBehaviour component
> - **Usage**: Attach to chip prefab
> - handles fast lift height transitions and updates the shadow effect directly
#### Fields
- `++ LiftHeight: float`
- `- liftCoroutine: Coroutine`
- `- shadowEffect: IShadowEffect`
#### Methods
- `+ Init(IChip chip): void`
    - **Purpose**: Caches the chip's shadow effect reference so lift height changes can update shadow offset
    - **Usage**: Called during Chip.Init after effects are initialized
    - **Params**: chip - owner chip instance
- `+ StartFastLiftHeight(): void`
    - **Purpose**: Triggers a quick upward lift transition when player drag starts
    - **Usage**: Called by DraggableChipLogic.OnDragStart
- `+ StartFastLowerLiftHeight(): void`
    - **Purpose**: Triggers a quick downward lift transition back to ground height
    - **Usage**: Called when lowering a chip back onto the grid
- `+ StartLiftCoroutine(float fromValue, float toValue, float duration): void`
    - **Purpose**: Animates chip lift height smoothly between two values over a duration
    - **Usage**: Called when starting drag or flight height transitions
    - cancels any prior lift coroutine
    - **Params**: fromValue - starting lift height
    - toValue - target lift height
    - duration - transition duration in seconds
- `+ StopLiftCoroutine(): void`
    - **Purpose**: Stops any active lift height interpolation coroutine
    - **Usage**: Called on drag end, chip destruction, and OnDestroy
- `- LiftCoroutine(float fromValue, float toValue, float duration): IEnumerator`
- `- OnDestroy(): void`
---

## ChipMaterialController
**Inherits**: `MonoBehaviour`

> - **Purpose**: Manages chip materials and MaterialPropertyBlock parameters for visual effects with batching preservation
> - **Usage**: Attach to chip prefab
> - initialized by Chip.Init
> - manipulated by ChipMaterialEffect instances
> - **Notes**: Uses sharedMaterial and MaterialPropertyBlock to prevent runtime material instancing leaks and restore dynamic batching
#### Fields
- `+- CurrentMaterial: Material`
- `+- DefaultMaterial: Material`
- `- activeEffectId: int`
- `- effectMaterials: Dictionary<int, Material>`
- `- propertyBlock: MaterialPropertyBlock`
- `- renderers: SpriteRenderer[]`
#### Methods
- `+ ApplyEffectMaterial(int effectId): void`
    - **Purpose**: Applies the registered shared material for the specified effect to all target renderers
    - **Usage**: Called when a ChipMaterialEffect activates
    - **Params**: effectId - unique effect hash/ID
- `+ ClearPropertyBlock(): void`
    - **Purpose**: Clears MaterialPropertyBlock on renderers to re-enable static batching
    - **Usage**: Called after animations complete or upon effect deactivation
- `+ Init(IChip chip): void`
    - **Purpose**: Initializes the controller with the chip reference and caches default materials
    - **Usage**: Called from Chip.Init
    - **Params**: chip - the parent Chip component
- `+ RegisterEffectMaterial(int effectId, Material material): void`
    - **Purpose**: Registers a custom shared material for a specific effect ID
    - **Usage**: Called from ChipMaterialEffect.Init during chip setup
    - **Params**: effectId - unique effect hash/ID
    - material - shared material instance for the effect
    - **Notes**: Null materials are ignored
- `+ RestoreDefaultMaterial(int effectId): void`
    - **Purpose**: Restores the default shared material when an active effect deactivates
    - **Usage**: Called when a ChipMaterialEffect deactivates
    - **Params**: effectId - unique effect hash/ID being deactivated
    - **Notes**: Only resets if the deactivated effect was the currently active material effect
    - clears property block
- `+ SetPropertyColor(int propertyId, Color value): void`
    - **Purpose**: Updates a Color shader property via MaterialPropertyBlock on all renderers
    - **Usage**: Called during color animations
    - **Params**: propertyId - shader property ID
    - value - Color value to set
- `+ SetPropertyFloat(int propertyId, float value): void`
    - **Purpose**: Updates a float shader property via MaterialPropertyBlock on all renderers
    - **Usage**: Called during parameter animations
    - **Params**: propertyId - shader property ID
    - value - float value to set
- `+ SetPropertyVector(int propertyId, Vector4 value): void`
    - **Purpose**: Updates a Vector4 shader property via MaterialPropertyBlock on all renderers
    - **Usage**: Called during vector/offset animations
    - **Params**: propertyId - shader property ID
    - value - Vector4 value to set
- `- ApplyPropertyBlock(): void`
- `- SetSharedMaterial(Material mat): void`
---

## ChipMaterialEffect
**Inherits**: `Effect`

> - **Purpose**: Base class for chip visual effects that modify chip materials and shader parameters via MaterialPropertyBlock
> - **Usage**: Inherit from this class for effects that apply custom materials or animate shader properties on chips
> - **Notes**: Registers material with ChipMaterialController in Init, applies on Activate, restores default on Deactivate, and provides MPB helpers
#### Fields
- `+- EffectMaterial: Material`
- `~ isMaterialAnimating: bool`
#### Methods
- `+ Activate(IChip chip): bool`
    - **Purpose**: Activates the effect and switches the chip renderer material to the custom effect material
    - **Usage**: Called to activate this visual effect on the chip
    - **Params**: chip - target Chip component
    - **Returns**: True if activation succeeded and was not hidden by blocking state
- `+ Deactivate(IChip chip, bool force): void`
    - **Purpose**: Deactivates the effect and restores the chip's default material
    - **Usage**: Called to disable this visual effect
    - **Params**: chip - target Chip component
    - force - whether to force immediate state transition
- `+ Init(IChip chip, int effectId): void`
    - **Purpose**: Initializes the effect and registers its custom material with the chip's material controller
    - **Usage**: Called when the effect is initialized on a chip
    - **Params**: chip - parent Chip component
    - effectId - unique effect hash/ID
- `+ OnAnimationEnd(): void`
    - **Purpose**: Called via Unity Animation Event when activate or deactivate animation finishes
    - **Usage**: Hook as an Animation Event at the end of activate/deactivate animation clips
    - **Notes**: When active: stops animating and clears MaterialPropertyBlock for batching
    - **When inactive**: stops animating and restores default material
- `~ Update(): void`
    - **Purpose**: Drives per-frame material property updates while a material transition animation is active
    - **Usage**: Unity Update callback
    - calls UpdateMaterialProperties with frame delta time when isMaterialAnimating is true
- `~ UpdateMaterialProperties(float dt): void`
    - **Purpose**: Updates material and shader properties on each frame or on activation
    - **Usage**: Override in derived classes to animate shader parameters via MaterialPropertyBlock
    - **Params**: dt - delta time since last update (0f on initial activation)
---

## ChipMovingLogic

> - **Purpose**: Handles logic for moving chips, clamping multi-cell footprints to field bounds, and relocating conflicting chips.
> - **Usage**: Called when a chip is dragged or when an evolved/merged chip grows and needs more space.
> - **Notes**: Reuses internal scratch buffers to avoid allocations during CanChipMoving and TryResolveCellPosition checks.
#### Fields
- `- excludeChipSetBuffer: HashSet<IChip>`
- `- fieldGrid: IFieldGrid`
- `- freeCellFinder: IFreeCellFinder`
- `- movingChipsSetBuffer: HashSet<IChip>`
- `- NeighborOffsets: Vector2Int[]`
- `- occupiedCellsBuffer: List<ICell>`
- `- singleChipExcludeBuffer: IChip[]`
- `- unavailableCellsBuffer: HashSet<ICell>`
#### Methods
- `+ CanChipMoving(ICell leftTopCell, IReadOnlyList<IChip> chipsToExclude, Vector2Int chipSize, List`1& plannedRelocations, int maxRelocations, HashSet<ICell> cellsToExclude): bool`
    - **Purpose**: Checks if a chip can move to a target and if conflicting chips can be relocated.
    - **Usage**: Internal check before performing actual relocation
    - also used by evolution, merge, and scenario logic.
    - **Params**: leftTopCell - target top-left cell
    - chipsToExclude - chips to ignore during collision checks
    - chipSize - dimensions of the chip
    - plannedRelocations - output list of moves to perform or null if none needed
    - maxRelocations - maximum allowed relocations
    - cellsToExclude - optional cells forbidden for both target placement and relocated chips
    - **Returns**: True if a valid state is possible for all chips involved.
    - **Notes**: Uses reusable scratch buffers to avoid allocations
    - skips allocating plannedRelocations when no conflicting chips occupy the area
    - clears scratch buffers before returning.
- `+ ChipMoving(ICell overCell, ICell leftTopCell, ICell sourceCell, ChipFlightSettings flightSettings): void`
    - **Purpose**: Orchestrates the move of a chip to a new position, potentially relocating others
    - **Usage**: Call when a drag operation ends at a specific cell
    - **Params**: overCell - the cell the mouse is over
    - leftTopCell - the target top-left cell for the chip
    - sourceCell - the original cell of the chip
    - flightSettings - flight animation configuration for the movement
    - **Notes**: If relocation is impossible, the chip snaps back to its source position
- `+ ChipsRelocate(ICell leftTopCell, ICell sourceCell, IReadOnlyList<ChipMoveAction> plannedRelocations, ChipFlightSettings flightSettings): void`
    - **Purpose**: Executes the planned relocations of chips on the field
    - **Usage**: Final step of the relocation process
    - performs atomic field updates
    - **Params**: leftTopCell - destination for the primary chip
    - sourceCell - original spot of the primary chip
    - plannedRelocations - read-only list of pre-calculated chip moves (may be null or empty)
    - flightSettings - flight animation configuration for the relocations
    - **Notes**: Uses indexed loops over IReadOnlyList to avoid enumerator boxing.
- `+ ClampCellToField(ICell preferredCell, Vector2Int chipSize): ICell`
    - **Purpose**: Clamps an anchor cell so a chip footprint of chipSize stays within field grid bounds.
    - **Usage**: Called before TryResolveCellPosition when a chip grows or spawns near field edges.
    - **Params**: preferredCell - desired top-left anchor cell
    - chipSize - target dimensions in cells
    - **Returns**: Valid clamped anchor cell within field bounds, or null if preferredCell is null or the footprint does not fit in the field.
- `+ TryResolveCellPosition(ICell preferredCell, IReadOnlyList<IChip> chipsToExclude, Vector2Int chipSize, ICell& resolvedCell, List`1& plannedRelocations, HashSet<ICell> cellsToExclude): bool`
    - **Purpose**: Finds the best valid cell for a chip around preferredCell, prioritizing zero neighbor relocations and otherwise minimizing relocation count.
    - **Usage**: Called when a chip grows, was clamped to grid bounds, or overlaps excluded cells.
    - **Params**: preferredCell - preferred anchor cell
    - chipsToExclude - chips ignored during collision checks
    - chipSize - target dimensions
    - resolvedCell - chosen anchor cell
    - plannedRelocations - calculated neighbor moves or null when zero relocations are needed
    - cellsToExclude - optional forbidden cells for target and relocated chips
    - **Returns**: True if a valid placement and relocation plan was found
    - false otherwise.
    - **Notes**: Tests preferredCell first, then 8 NeighborOffsets (orthogonal before diagonal), skipping blocked cells and returning early on zero relocations.
- `- ClearCheckBuffers(): void`
- `- PopulateOccupiedCellsInArea(Vector2Int cellPos, Vector2Int chipSize, IReadOnlyList<IChip> chipsToExclude): void`
---

## ChipRuntimeData

> - **Purpose**: Stores runtime state for chips during gameplay, including dynamic properties that change during game execution
> - **Usage**: Base class for all chip runtime data
> - extend for specific chip types
> - initialized in Chip.Init and updated during gameplay
> - **Notes**: Serializable for save/load support
> - contains only runtime state, not configuration data
#### Fields
- `+ EffectDestroyingData: Dictionary<int, EffectDestroyingRuntimeData>`
    - **Purpose**: Tracks per-effect destruction progress for effects that have DestroyingSettings configured
    - **Usage**: Key is EffectId
    - value contains neighboring merge count that increments each merge event
    - initialized by Chip.InitDestroyingEffectsData
    - **Notes**: When NeighboringMergeCount reaches threshold, the effect is removed via Chip.RemoveEffect
- `+ EffectEnables: List<int>`
    - **Purpose**: List of blocker effect IDs (from EffectConsts/EffectConsts.Blockers) that should be active on this chip
    - **Usage**: Populated from ChipSpawnData.BlockerEffectIds during level load or at runtime
    - queried by Chip.InitEffects and UpdateVisual to determine which blocker effects to instantiate and activate
    - **Notes**: Serialized directly for save/load support
- `+- ModuleRuntimeDatas: List<IChipModuleRuntimeData>`
- `-- Expecto.MergeCore.IChipRuntimeData.EffectDestroyingData: Dictionary<int, EffectDestroyingRuntimeData>`
- `-- Expecto.MergeCore.IChipRuntimeData.EffectEnables: List<int>`
- `- effectDestroyingDataArray: EffectDestroyingRuntimeData[]`
#### Methods
- `+ GetModuleRuntimeData(): T`
    - **Purpose**: Finds the first module runtime data instance of type T in moduleRuntimeDatas
    - **Usage**: Called by chip modules during Init and visual updates to retrieve per-module state
    - **Returns**: The matching module runtime data instance, or null if not found
- `+ OnAfterDeserialize(): void`
    - **Purpose**: Rebuilds EffectEnables and EffectDestroyingData dictionary from serialized array data
    - **Usage**: Called automatically by Unity after deserialization
- `+ OnBeforeSerialize(): void`
    - **Purpose**: Serializes EffectDestroyingData dictionary entries into effectDestroyingDataArray for Unity serialization
    - **Usage**: Called automatically by Unity before serialization
- `- Expecto.MergeCore.IChipRuntimeData.get_EffectDestroyingData(): Dictionary<int, EffectDestroyingRuntimeData>`
- `- Expecto.MergeCore.IChipRuntimeData.get_EffectEnables(): List<int>`
---

## ChipSelectorDrawer
**Inherits**: `PropertyDrawer`

> - **Purpose**: Custom PropertyDrawer for fields decorated with [ChipSelector], rendering a searchable dropdown or text field to pick chips from the active ChipDataCollection.
> - **Usage**: Applied automatically in Inspector for string or ChipSpawnData fields marked with [ChipSelector].
> - **Notes**: Queries EditorContext.ActiveChipDataCollection to populate available chip options.
#### Fields
- `- s_dropdownState: AdvancedDropdownState`
#### Methods
- `+ OnGUI(Rect position, SerializedProperty property, GUIContent label): void`
    - **Purpose**: Renders a searchable chip picker dropdown, drag-and-drop target, or fallback text field for [ChipSelector] string fields
    - **Usage**: Called by Unity Editor IMGUI when drawing a [ChipSelector] property in Inspector or Merge Toolkit
    - **Params**: position - screen rect allocated for the field
    - property - serialized string property holding the chip ID
    - label - display label
    - **Notes**: Falls back to a text field plus search button when the stored ID is not found in ActiveChipDataCollection
- `- HandleDragAndDrop(Rect dropRect, SerializedProperty property): void`
- `- OpenSearchDropdown(Rect buttonRect, ChipDataCollection collection, SerializedProperty property): void`
---

## ChipSortingLayer
**Inherits**: `MonoBehaviour`

> - **Purpose**: Implements movement-based, effect-based, animation-based, and manual override sorting order adjustments for chip renderers
> - **Usage**: Attach to chip prefab
> - initialized by Chip.Init
> - handles visual depth changes during dragging, active effects, animation playback, or manual overrides
> - **Notes**: Supports multiple renderers, ensuring each one maintains its relative depth while moving, reacting to active effects, playing animations, or when overridden
#### Fields
- `+- AnimationsSortingData: AnimationSortingData[]`
- `+- EffectsSortingData: EffectSortingData[]`
- `+- IsSortingOrderOverridden: bool`
- `+- MovingOrderOffset: int`
- `+- SortingLayers: List<SortingLayerData>`
- `+- SortingOrderOverride: Nullable<int>`
- `- activeEffects: List<int>`
- `- animationCoroutine: Coroutine`
- `- animationOffsets: Dictionary<string, int>`
- `- animator: Animator`
- `- currentAnimationOffset: int`
- `- effectOffsets: Dictionary<int, int>`
- `- isAnimationActive: bool`
- `- isMoving: bool`
#### Methods
- `+ AddSortingLayer(SpriteRenderer renderer): void`
    - **Purpose**: Adds a SpriteRenderer to dynamically managed sorting layers, caching its current sorting order and applying active offsets
    - **Usage**: Called by effects during Init to register their visual renderers with the chip sorting hierarchy
    - **Params**: renderer - The SpriteRenderer to register and manage
    - **Notes**: Null-safe
    - ignores duplicates
    - immediately synchronizes renderer sorting order to current chip sorting offset
- `+ ClearSortingOrderOverride(): void`
    - **Purpose**: Clears any active sorting order offset override and recalculates sorting order based on current states
    - **Usage**: Call when returning chip to standard sorting behavior after override was applied
    - **Notes**: Restores order based on isMoving, activeEffects, or animation states
- `+ Init(): void`
    - **Purpose**: Caches the initial sorting orders of all renderers and prepares effect and animation offset lookups
    - **Usage**: Called from Chip.Init before any movement or effect activation occurs
    - **Notes**: Required for restoring correct sorting order after movement ends, effects deactivate, or animations complete
- `+ OnAnimationTrigger(string triggerName): void`
    - **Purpose**: Handles sorting order adjustment during animation playback triggered by SendTrigger
    - **Usage**: Called from Chip.SendTrigger when an animation trigger is fired
    - **Params**: triggerName - name of the animation trigger/state
    - **Notes**: Stops any active animation sorting coroutine and resets offset
    - inspects current and next AnimatorStateInfo for matching state to retrieve animation duration
    - applies offset and restores order when animation completes
- `+ RemoveSortingLayer(SpriteRenderer renderer): void`
    - **Purpose**: Removes a SpriteRenderer from managed sorting layers and restores its cached sorting order
    - **Usage**: Called by effects during OnDestroy to unregister their visual renderers from the chip sorting hierarchy
    - **Params**: renderer - The SpriteRenderer to unregister
    - **Notes**: Restores CachedOrder before removing
    - null-safe
- `+ SetEffectActive(int effectId, bool value): void`
    - **Purpose**: Updates the active state of an effect for sorting order adjustments
    - **Usage**: Called when an effect is activated or deactivated on the chip
    - **Params**: effectId - ID of the effect
    - value - true if active, false if deactivated
    - **Notes**: Logs a warning if multiple configured effects are active simultaneously
    - applies last activated effect
- `+ SetMoving(bool value): void`
    - **Purpose**: Adjusts sorting orders of all renderers based on movement state
    - **Usage**: Called from Chip.SetMoving(true/false) when movement starts or ends
    - **Params**: value - true if starting movement (increases order), false if stopping (restores order)
    - **Notes**: Uses MovingOrderOffset
    - when moving, movement offset takes priority over active effects and animations
- `+ SetSortingOrderOverride(int offset): void`
    - **Purpose**: Sets a custom sorting order offset override that takes highest priority over all other sorting states
    - **Usage**: Call when a chip needs forced visual depth elevation, e.g. custom sequences or modal display
    - **Params**: offset - additional order offset added to CachedOrder for each renderer
    - **Notes**: Overrides moving, effect, and animation offsets until ClearSortingOrderOverride is called
- `- AnimationSortingCoroutine(float duration): IEnumerator`
- `- ApplySortingOrder(): void`
- `- OnDisable(): void`
---

## CombinedBlockingState

> - **Purpose**: Runtime aggregate of all active effect blocking settings on a chip
> - **Usage**: Accessed via Chip.BlockingState
> - game systems check flags (CanBeMoved, CanBeMergedAsSource, etc.) before allowing actions
> - **Notes**: ApplyBlock uses AND logic for boolean flags and OR for IsLittleChip
> - RemoveBlock triggers full Recalculate from remaining blocks
> - HideEffectIds is the union of all active blocks
#### Fields
- `+~ CanApplyModifiers: bool`
- `+~ CanBeFilled: bool`
- `+~ CanBeMergedAsSource: bool`
- `+~ CanBeMergedAsTarget: bool`
- `+~ CanBeMoved: bool`
- `+~ CanBeTaped: bool`
- `+~ CanCharge: bool`
- `+~ CanDestroyEffects: bool`
- `+~ CanGenerate: bool`
- `+~ CanReceiveModifiers: bool`
- `+- HideEffectIds: HashSet<int>`
- `+~ IsLittleChip: bool`
- `- appliedBlocks: HashSet<IEffectBlockingSettings>`
#### Methods
- `+ ApplyBlock(IEffectBlockingSettings blockSettings): void`
    - **Purpose**: Combines an effect blocking configuration into the aggregate state and tracks it for future recalculation
    - **Usage**: Called when an effect or area blocker activates on a chip
    - **Params**: blockSettings - blocking configuration to apply
    - ignored when null
- `+ RemoveBlock(IEffectBlockingSettings blockSettings): bool`
    - **Purpose**: Removes an active block setting from this aggregate and recalculates the combined state
    - **Usage**: Called when an effect or locked area is deactivated or removed from a chip
    - **Params**: blockSettings - the blocking settings instance to remove
    - **Returns**: True if the blocking settings were successfully removed from applied blocks
    - false otherwise
- `- Recalculate(): void`
- `~ Reset(): void`
    - **Purpose**: Resets all blocking flags to their default unblocked state and clears hidden effect IDs
    - **Usage**: Called on construction and before recalculating combined state in Recalculate
---

## ConstantEvolutionProvider

> - **Purpose**: Chip evolution provider strategy that always returns a fixed constant list of chips.
> - **Usage**: Configured inside ChipTapEvolutionData or ChipUnlockAreaData via SerializeReference selector.
> - **Notes**: Zero allocation strategy returning the internal list directly without caching overhead.
#### Fields
- `+ Chips: List<ChipSpawnData>`
- `+- LastResult: List<ChipSpawnData>`
#### Methods
- `+ Confirm(): void`
- `+ GetEvolutionChips(): List<ChipSpawnData>`
- `+ Init(): void`
---

## DeferredChipChangeNotifier

> - **Purpose**: Plain-class implementation of IChipChangeNotifier.
> - **Usage**: Register as Singleton in VContainer
> - no MonoBehaviour needed.
#### Fields
- `- OnFlush: Action<IReadOnlyList<ChipChangedEvent>>`
- `- pending: List<ChipChangedEvent>`
    - **Purpose**: Stores pending per-frame chip change events in insertion order.
    - **Usage**: Read by Flush and then cleared.
- `- pendingIndexByCell: Dictionary<ICell, int>`
    - **Purpose**: Maps changed cell to its index in pending list.
    - **Usage**: Allows O(1) collapse of repeated updates for the same cell within one frame.
#### Methods
- `+ Enqueue(ICell cell, IChip oldChip, IChip newChip): void`
    - **Purpose**: Enqueues or merges chip change for a cell.
    - **Usage**: If the same cell changed earlier in the frame, keeps the first OldChip and updates only NewChip.
    - **Params**: cell - cell whose chip changed
    - oldChip - chip previously occupying the cell
    - newChip - chip now occupying the cell
    - **Notes**: Uses pendingIndexByCell for O(1) merge instead of linear scan.
- `+ Flush(): void`
    - **Purpose**: Dispatches all pending per-frame chip change events to OnFlush subscribers and clears buffers
    - **Usage**: Called from FieldEventHandler.LateUpdate before OnChangeField fires
---

## DraggableChipLogic
**Inherits**: `MonoBehaviour`

> - **Purpose**: Handles the logic for dragging, merging, and swapping chips on the field.
> - **Usage**: Attach to a GameObject that manages chip drag-and-drop interactions.
> - **Notes**: Coordinates chip movement, merge checks, and swap logic using IFieldGrid, IChipMovingLogic, IChipFinder, and optional IInputBlocker.
#### Fields
- `+- Chip: IChip`
- `+- IsDragging: bool`
- `- cellsToCheckBuffer: List<ICell>`
- `~ chipFinder: IChipFinder`
- `~ chipMovingLogic: IChipMovingLogic`
- `~ currentInteractionChip: IChip`
- `~ currentMergableCell: ICell`
- `~ dragFeedbacks: List<IDragFeedback>`
- `~ draggableTransform: Transform`
    - **Purpose**: Cached transform of the chip being dragged
    - **Usage**: Internal field
    - cached for performance during drag operations
    - **Notes**: Set in OnDragStart for performance optimization during drag
- `~ fieldGrid: IFieldGrid`
- `- filterCellsBuffer: List<ICell>`
- `~ inputBlocker: IInputBlocker`
- `~ prevCell: ICell`
- `~ sourceCell: ICell`
    - **Purpose**: Stores the cell from which the chip was originally dragged
    - **Usage**: Internal field
    - automatically set in OnDragStart and used throughout drag operations
    - **Notes**: Set in OnDragStart
    - used to track the chip's origin during drag operations
- `~ sourceCellTransform: Transform`
    - **Purpose**: Cached transform of the source cell
    - **Usage**: Internal field
    - used for coordinate transformations during drag
    - **Notes**: Used for coordinate transformations during drag
    - set in OnDragStart
#### Methods
- `+ GetAnchorPosition(Vector2 originalPosition): Vector2`
    - **Purpose**: Calculates anchor position for chip placement based on its size.
    - **Usage**: Call to get the correct anchor for multi-cell chips.
    - **Params**: originalPosition - initial position of the chip
    - **Returns**: Adjusted anchor position for the chip.
- `+ OnDrag(Vector3 worldPosition, ICell anchorCell): void`
    - **Purpose**: Handles chip movement and interaction state updates during drag.
    - **Usage**: Call continuously while dragging, passing current mouse/cell info.
    - **Params**: worldPosition - mouse position
    - anchorCell - cell under chip
    - **Notes**: Updates transform position, notifies Chip.OnDrag, and when anchorCell changes updates interaction state, over/under cell notifications, and IDragFeedback listeners.
- `+ OnDragEnd(ICell overCell, ICell targetAnchorCell): void`
    - **Purpose**: Handles logic when drag ends, including merge, swap, and cleanup.
    - **Usage**: Call when drag operation finishes, passing the cell under the chip and the anchor cell.
    - **Params**: overCell - cell under chip on drop
    - targetAnchorCell - anchor cell for placement
    - **Notes**: Cleans up visual interaction indicators
    - invokes merge handlers, performs swap if not handled, resets state.
- `+ OnDragStart(ICell sourceCell, Vector3 worldPosition): void`
    - **Purpose**: Initializes drag state for a chip.
    - **Usage**: Call when drag starts, passing the source cell and mouse position.
    - **Params**: sourceCell - cell chip is dragged from
    - worldPosition - mouse position in world space
    - **Notes**: Sets up internal references and marks chip as dragging.
- `~ Awake(): void`
    - **Purpose**: Collects all attached IDragFeedback components on this GameObject
    - **Usage**: Unity Awake lifecycle callback
    - override in subclasses while calling base to preserve feedback discovery
- `- GetFilterCells(ICell targetCell): List<ICell>`
    - **Purpose**: Collects unique non-empty cells overlapping with the dragged chip's target area.
    - **Usage**: Internal helper called by UpdateInteractionState during chip dragging to find potential interaction targets.
    - **Params**: targetCell - the top-left/anchor cell of the candidate placement area
    - **Returns**: A reference to the shared filterCellsBuffer list populated with relevant cells.
    - **Notes**: Uses pre-allocated internal buffers to avoid per-frame GC allocations in the drag interaction loop.
- `- InjectInputBlocker(IObjectResolver resolver): void`
- `- MoveToWorldPosition(Vector3 worldPosition): void`
- `~ NotifyNeighborsOfInteraction(ICell targetCell, Vector2Int targetChipSize): void`
    - **Purpose**: Notifies neighboring chips that an interaction has occurred on the target cell.
    - **Usage**: Called from OnDragEnd after a successful chip interaction.
    - **Params**: targetCell - main target cell of the interaction
    - targetChipSize - size of target chip prior to interaction
- `- ResetCurrentMergable(): void`
- `- ResetDragState(): void`
- `- UpdateInteractionState(ICell sourceCell, ICell targetCell): void`
    - **Purpose**: Checks if any chip module can handle interaction between sourceCell and target area.
    - **Usage**: Call before attempting interaction on drag end.
    - **Params**: sourceCell - cell chip is dragged from
    - targetCell - cell chip is hovered over
---

## Effect
**Inherits**: `MonoBehaviour`

> - **Purpose**: Base class for all effects that can be activated or deactivated on chips
> - **Usage**: Attach to chip GameObjects to provide reusable effect logic
> - provides virtual methods for activation, deactivation, and cell change handling
> - intended to be inherited by specific effect implementations
> - **Notes**: Designed for extension
> - override virtual methods to implement custom effect behavior
> - supports both chip-based and cell-based effects
#### Fields
- `+- BlockingSettings: IEffectBlockingSettings`
- `+- Chip: IChip`
- `+- DestroyingSettings: IEffectDestroyingSettings`
- `+~ IsActive: bool`
- `+- IsSkipDestroy: bool`
- `+- Owners: HashSet<ISubEffectOwner>`
- `+- SortingSpriteRenderers: IReadOnlyList<SpriteRenderer>`
- `+- SubEffects: ISubEffect[]`
- `~ animator: Animator`
- `~ autoSize: AutoSizeType`
- `~ cellSpacing: Vector2`
- `~ deactivateOnMove: bool`
- `~ delayCoroutines: Dictionary<int, Coroutine>`
- `~ destroyAfterActivate: bool`
- `~ destroyDelayAfterActivate: float`
- `~ dontRepeatTrigger: bool`
- `~ durationMovePositionDependingOnSize: Vector2`
- `~ effectId: int`
- `~ lastTriggerName: string`
- `~ movePositionDependingOnSize: Transform`
- `~ parentType: EffectParentType`
- `~ restoreStateAfterMove: bool`
    - **Purpose**: Tracks whether this effect was active before movement or had activation deferred during movement, so it can be restored when movement finishes
    - **Usage**: Set in Activate (if moving) or OnMovingStateChanged (if active when movement starts)
    - cleared and queried in OnMovingStateChanged when movement stops
- `~ sendAnimatorTrigger: bool`
#### Methods
- `+ Activate(IChip chip): bool`
    - **Purpose**: Activates the effect on the specified chip
    - **Usage**: Call when the chip or non-chip visual owner is activated
    - trigger 'Activate' animation if configured
    - **Params**: chip - the chip this effect belongs to
    - **Returns**: True if the effect was activated
    - false if skipped because effectId is in chip.BlockingState.HideEffectIds or if activation is deferred due to chip movement with deactivateOnMove enabled
    - **Notes**: Pass null only for non-chip visuals
    - when chip is provided, applies BlockingSettings and respects HideEffectIds. If deactivateOnMove is true and chip is moving, activation is deferred until movement finishes (restoreStateAfterMove set to true).
- `+ ActivateByOwner(IChip chip, ISubEffectOwner owner): bool`
    - **Purpose**: Activates the effect on the specified chip with an owner reference
    - **Usage**: Called by sub-effect owners during ActivateSubEffects to track active owners
    - activates effect if not already active
    - **Params**: chip - the chip this effect belongs to
    - owner - the owner initiating activation
    - **Returns**: True if the effect is or became active
- `+ Deactivate(IChip chip, bool force): void`
    - **Purpose**: Deactivates the effect on the specified chip
    - **Usage**: Call when the chip is deactivated or disabled
    - trigger 'Deactivate' animation if configured
    - **Params**: chip - the chip this effect belongs to
    - force - if true, forces immediate animation state change (plays 'Deactivate' state at end time)
- `+ DeactivateByOwner(IChip chip, ISubEffectOwner owner, bool force): void`
    - **Purpose**: Deactivates the effect on the specified chip with an owner reference
    - **Usage**: Called by sub-effect owners during DeactivateSubEffects
    - deactivates effect only when all owners have deactivated
    - **Params**: chip - the chip this effect belongs to
    - owner - the owner initiating deactivation
    - force - whether to force immediate deactivation
- `+ GetId(): int`
    - **Purpose**: Returns the unique hash/ID of this effect for identification in the chip's effects dictionary
    - **Usage**: Called by external code to retrieve the effect's ID for lookup or removal
    - **Returns**: The hash code that identifies this effect
- `+ Init(IChip chip, int effectId): void`
    - **Purpose**: Initializes the effect with chip reference and its effect hash ID
    - **Usage**: Called from Chip.AddEffect after instantiation to set up the effect's runtime state
    - **Params**: chip - the chip this effect belongs to
    - effectId - unique hash for identifying this effect
- `+ OnChangedCell(ICell sourceCell, ICell targetCell): void`
    - **Purpose**: Handles logic when a chip is moved from one cell to another
    - **Usage**: Called after the chip's parent cell has changed
    - reparents the effect to targetCell when parentType is ParentCell or ParentCellWithoutRotation
    - override in derived classes for custom behavior
    - **Params**: sourceCell - the cell the chip was previously in
    - targetCell - the cell the chip is moved to
    - **Notes**: Restores local position after changing parent transform and resets local rotation unless parentType is ParentCellWithoutRotation
- `+ OnChipAnimationTrigger(string triggerName): void`
    - **Purpose**: Called on the effect when an animation trigger is sent to the owner chip
    - **Usage**: Override in derived effect classes to react to owner chip animation triggers
    - **Params**: triggerName - name of the trigger sent to the chip
- `+ OnInteractionOverCellChanged(ICell prevCell, ICell currentCell, ICell underCell): void`
    - **Purpose**: Called when the chip's cell changes during drag
    - **Usage**: Handle logic when a chip is dragged from one cell to another during drag-and-drop
    - Override in derived classes for custom behavior
    - **Params**: prevCell - the cell the chip was in before the drag cell change
    - currentCell - the cell the chip is currently over during drag
    - **Notes**: Should only be called as part of drag operations
    - no default implementation in base class
- `+ OnInteractionUnderCellChanged(ICell underCell, ICell overCell): void`
    - **Purpose**: Called when the cell under the chip changes
    - **Usage**: Override to handle logic when the chip moves over a different cell without changing parent
    - **Params**: underCell - the new cell under the chip
    - overCell - the previous cell under the chip
- `+ OnMovingStateChanged(IChip chip, bool isMoving): void`
    - **Purpose**: Called when the chip's movement state changes (e.g., starting or ending a drag, or system-initiated movement)
    - **Usage**: Override in derived classes to react to movement (e.g., stopping animations, hiding visuals)
    - **Params**: chip - the owner chip
    - isMoving - true if the chip started moving, false if it stopped
    - **Notes**: Supports automatic hiding of effects during drag/move to prevent visual noise
    - deactivates only active effects on move start and restores them when movement stops using restoreStateAfterMove
- `+ OnTap(): void`
    - **Purpose**: Called when the chip is tapped
    - **Usage**: Override in derived classes to implement custom tap reaction visual effects
- `+ SendTrigger(string triggerName, bool allowRepeat): void`
    - **Purpose**: Sends a custom animation trigger to the effect's animator
    - **Usage**: Call to trigger custom animations on the effect
    - used for custom interactions like move-locked feedback
    - **Params**: triggerName - name of the animator trigger to activate
    - allowRepeat - if true, bypasses the dontRepeatTrigger check for this call
    - **Notes**: Safely handles null animator
    - allows effects to respond to chip-specific events beyond standard Activate/Deactivate
- `+ SkipDestroy(): void`
    - **Purpose**: Marks the effect to skip automatic destruction when its owner chip is destroyed, and detaches it from the chip transform hierarchy
    - **Usage**: Called when an effect needs to outlive the chip, e.g. a merge visual effect played on a destroyed chip
- `+ TryDestroyEffect(IChip chip, IEffectDestroyingSettings settings, EffectDestroyingRuntimeData destroyingData): bool`
    - **Purpose**: Evaluates whether the effect has reached its destruction threshold based on neighboring merge count and transitions through additional states
    - **Usage**: Called from Chip.HandleDestroyingEffects when effectOfPrioritizingDestroying processes a neighboring merge event
    - **Params**: chip - owner chip
    - settings - destruction configuration (additional states, priority)
    - destroyingData - runtime counter tracking merge events
    - **Returns**: True if the effect should be removed (merge count exceeded additional states)
    - false if still alive
    - **Notes**: When not yet destroyed, sends a trigger from AdditionalStates to the effect animator
    - when all additional states are exhausted, deactivates the effect
- `- ActivateSubEffectCoroutine(IChip chip, ISubEffect se): IEnumerator`
- `~ ActivateSubEffects(IChip chip): void`
    - **Purpose**: Activates all configured sub-effects, either immediately or after their respective activation delays
    - **Usage**: Called when the parent effect successfully activates in Effect.Activate
    - **Params**: chip - The owner chip activating this effect
    - **Notes**: Passes this effect as owner
    - stops any running delay coroutine before activating
- `~ ApplyAutoSize(Vector2Int chipSize): void`
    - **Purpose**: Applies auto-sizing logic to the effect based on the autoSize setting and chip dimensions
    - **Usage**: Called internally during Init
    - scales the effect proportionally or non-proportionally
    - **Params**: chipSize - the grid dimensions of the chip (e.g., Data.Size)
- `- DeactivateSubEffectCoroutine(IChip chip, ISubEffect se): IEnumerator`
- `~ DeactivateSubEffects(IChip chip, bool force): void`
    - **Purpose**: Deactivates all configured sub-effects, either immediately or after their respective deactivation delays
    - **Usage**: Called when the parent effect deactivates in Effect.Deactivate
    - **Params**: chip - The owner chip deactivating this effect
    - force - Whether to force immediate deactivation ignoring delays
    - **Notes**: Passes this effect as owner
    - when force is true, delays are ignored and sub-effects are deactivated immediately with force
- `- Expecto.MergeCore.IEffect.get_gameObject(): GameObject`
- `~ HasState(string name): bool`
    - **Purpose**: Checks whether the animator contains a state with the specified name across any of its layers
    - **Usage**: Call before animator.Play to avoid 'State could not be found' warnings or errors
    - **Params**: name - name of the animator state to verify
    - **Returns**: True if state exists in any animator layer, false otherwise
- `~ HasTrigger(string name): bool`
    - **Purpose**: Checks whether the effect's Animator defines a trigger parameter with the specified name
    - **Usage**: Called by SendTrigger before firing SetTrigger to avoid Animator warnings
    - **Params**: name - trigger parameter name to check
    - **Returns**: True if a trigger parameter with that name exists
    - false otherwise
- `~ InitSubEffects(IChip chip): void`
    - **Purpose**: Initializes sub-effects configuration for the owner chip
    - **Usage**: Called during Effect.Init to set up sub-effects state
    - **Params**: chip - The owner chip that hosts the effects
- `~ OnDestroy(): void`
    - **Purpose**: Cleans up effect sub-effect coroutines and unregisters managed sorting sprite renderers from the owner chip's sorting layer
    - **Usage**: Called by Unity lifecycle when the effect GameObject or component is destroyed
- `~ ResetTrigger(string triggerName): void`
    - **Purpose**: Resets an animation trigger on the effect's animator
    - **Usage**: Internal helper to clear opposing triggers when switching states
    - **Params**: triggerName - name of the trigger to reset
    - **Notes**: Safely handles null animator
- `~ StopSubEffectsCoroutines(): void`
    - **Purpose**: Stops all currently running sub-effect delay coroutines
    - **Usage**: Called during cleanup and destruction to prevent orphan coroutines
---

## EffectBlockingSettings
**Inherits**: `ScriptableObject`

> - **Purpose**: ScriptableObject asset that configures which chip actions are blocked when an effect is active
> - **Usage**: Assigned to Effect.blockingSettings in Inspector
> - applied to CombinedBlockingState via ApplyBlock during Effect.Activate
> - **Notes**: hideEffects array is directly configured in the Inspector using integer [EffectSelector]. Cached to hideEffectIds HashSet during deserialization.
#### Fields
- `+- CanApplyModifiers: bool`
- `+- CanBeFilled: bool`
- `+- CanBeMergedAsSource: bool`
- `+- CanBeMergedAsTarget: bool`
- `+- CanBeMoved: bool`
- `+- CanBeTaped: bool`
- `+- CanCharge: bool`
- `+- CanDestroyEffects: bool`
- `+- CanGenerate: bool`
- `+- CanReceiveModifiers: bool`
- `+- HideEffectIds: HashSet<int>`
- `+- IsLittleChip: bool`
- `- cachedHideEffectIds: HashSet<int>`
---

## EffectConsts

> - **Purpose**: Centralized registry of built-in integer effect IDs used as keys in the chip effects dictionary
> - **Usage**: Reference these constants when adding, retrieving, or removing built-in effects via Chip.AddEffect/GetEffect/RemoveEffect
> - **Notes**: Base IDs are for built-in effects
> - Blockers subclass (101+) is for optional blocker/overlay effects configured through ChipEffectsData. Registered in MergeCore.Editor.EffectRegistry via EffectDefinitionAttribute.
#### Fields
- `+ CellHighlight: int`
- `+ ContainerRequirements: int`
- `+ GeneratorCharged: int`
- `+ GeneratorCharging: int`
- `+ GlowEffect: int`
- `+ MergeAvailable: int`
- `+ MergeHint: int`
- `+ MergeLight: int`
- `+ None: int`
- `+ PBoosterConnectorCells: int`
- `+ PBoosterJoin: int`
- `+ SepiaEffect: int`
- `+ ShadowEffect: int`
---

## EffectData

> - **Purpose**: Extended effect data include activation/deactivation triggers
> - **Usage**: Used in OtherEffects list for chips that need effects with specific lifecycle control
> - **Notes**: Supports custom activation/deactivation logic during chip initialization
#### Fields
- `+- ActivateOnStart: bool`
- `+- DeactivateOnStart: bool`
- `+- EffectId: int`
- `+- Prefab: GameObject`
---

## EffectDestroyingSettings
**Inherits**: `ScriptableObject`

> - **Purpose**: Configures destruction priority and progressive animation triggers for neighboring merge events on an effect
> - **Usage**: Assigned to Effect prefabs
> - processed by Effect.TryDestroyEffect during neighboring merge events
> - **Notes**: AdditionalStates contains sequential trigger names sent to the animator on each neighboring merge before final destruction
#### Fields
- `+- AdditionalStates: string[]`
- `+- Priority: int`
---

## EvolutionPlanResult
**Inherits**: `Enum`
#### Fields
- `+ InvalidInput: EvolutionPlanResult`
- `+ NotEnoughSpace: EvolutionPlanResult`
- `+ Success: EvolutionPlanResult`
- `+ value__: int`
---

## FieldData
**Inherits**: `ScriptableObject`

> - **Purpose**: ScriptableObject asset defining board dimensions, initial chip placements, blocked cells, chip catalog, and modular IFieldModuleData extensions
> - **Usage**: Assigned to IMergeLifetimeScope.FieldData and edited via the Level Editor Scene View tools
> - **Notes**: Supports editor-time validation via ValidateLevel and polymorphic module serialization via moduleDatas
#### Fields
- `+- BlockedCells: Vector2Int[]`
- `+- Cells: CellData[]`
- `+- ChipDataCollection: ChipDataCollection`
- `+- FieldSize: Vector2Int`
- `+- ModuleDatas: IReadOnlyList<IFieldModuleData>`
- `-- Expecto.MergeCore.IFieldData.Cells: IReadOnlyList<CellData>`
- `-- Expecto.MergeCore.IFieldData.ChipDataCollection: IChipDataCollection`
#### Methods
- `+ AddModuleData(IFieldModuleData moduleData): void`
    - **Purpose**: Adds a module data instance to moduleDatas collection
    - **Usage**: Called to attach configuration data for a new field feature
    - **Params**: moduleData - instance of IFieldModuleData to add
- `+ GetModuleData(): T`
    - **Purpose**: Finds and returns the first registered module data instance of type T
    - **Usage**: Call to retrieve typed configuration for a specific field feature
    - **Returns**: The module data instance if found
    - otherwise default (null)
- `+ HasModuleData(): bool`
    - **Purpose**: Checks whether a module data instance of type T is registered in moduleDatas
    - **Usage**: Call to check feature availability on this field before querying its configuration
    - **Returns**: True if a matching module data instance exists
    - false otherwise
- `+ HasModuleData(Type type): bool`
    - **Purpose**: Checks whether a module data instance matching the specified Type is registered in moduleDatas
    - **Usage**: Used by editors or reflection tools to check for specific module data types
    - **Params**: type - Type implementing IFieldModuleData to check for
    - **Returns**: True if a non-null module data instance assignable to type is registered
    - false otherwise
- `+ InsertModuleData(int index, IFieldModuleData moduleData): void`
    - **Purpose**: Inserts a module data instance at the specified index in moduleDatas
    - **Usage**: Called when restoring module data order during Undo
    - **Params**: index - insertion index
    - moduleData - instance to insert
- `+ RemoveModuleData(IFieldModuleData moduleData): bool`
    - **Purpose**: Removes a specific module data instance from moduleDatas
    - **Usage**: Called when detaching a module or deleting its configuration
    - **Params**: moduleData - instance of IFieldModuleData to remove
    - **Returns**: True if removed
    - false if not found or null
- `+ RemoveModuleData(): bool`
    - **Purpose**: Removes the first module data instance of type T from moduleDatas
    - **Usage**: Called when removing a module configuration by type
    - **Returns**: True if an instance of type T was found and removed
    - otherwise false
- `+ SetBlockedCells(Vector2Int[] newBlockedCells): void`
    - **Purpose**: Editor-only setter for blocked cells array
    - **Usage**: Called by LevelEditorWindow when saving level data to assign blocked cells array
    - **Params**: newBlockedCells - array of blocked cell positions to persist
- `+ SetCells(CellData[] newCells): void`
    - **Purpose**: Editor-only setter for cells array
    - **Usage**: Called by LevelEditorWindow when saving level data
    - **Params**: newCells - array of chip placements to save
- `+ SetChipDataCollection(IChipDataCollection collection): void`
    - **Purpose**: Editor-only setter for ChipDataCollection reference
    - **Usage**: Called by LevelEditorWindow to assign chip collection to level
    - **Params**: collection - IChipDataCollection asset (must be a ChipDataCollection) to assign
- `+ SetFieldSize(Vector2Int size): void`
    - **Purpose**: Editor-only setter for field grid dimensions
    - **Usage**: Called by LevelEditorWindow when resizing or saving level data
    - **Params**: size - new grid dimensions in cells
    - **Notes**: Only available in editor
    - allows modification of private serialized fields
- `+ ValidateLevel(List`1& errors): bool`
    - **Purpose**: Validates level data for errors and inconsistencies
    - **Usage**: Call before saving to check for overlapping chips and out-of-bounds placements
    - **Params**: errors - output list of validation error messages
    - **Returns**: True if level is valid, false if errors were found
- `- Expecto.MergeCore.IFieldData.get_Cells(): IReadOnlyList<CellData>`
- `- Expecto.MergeCore.IFieldData.get_ChipDataCollection(): IChipDataCollection`
---

## FieldEventHandler
**Inherits**: `MonoBehaviour`

> - **Purpose**: Main game field that manages cells, chips, and their interactions.
> - **Usage**: Attach to the main field GameObject
> - coordinates chip placement, movement, and merging.
> - **Notes**: Central controller for grid logic and chip management.
#### Fields
- `+- IsChipDragging: bool`
- `- chipChangeNotifier: IChipChangeNotifier`
- `~ draggableChip: DraggableChipLogic`
- `~ fieldGrid: IFieldGrid`
- `~ inputBlocker: IInputBlocker`
- `- OnChangeField: Action`
- `~ shouldNotifyFieldChanged: bool`
#### Methods
- `+ NotifyFieldChanged(): void`
    - **Purpose**: Notifies subscribers that the field state has changed.
    - **Usage**: Call after any change to the field (chip move, merge, etc.) to trigger update events.
- `+ OnDrag(Vector2 position, Vector3 worldPosition): void`
    - **Purpose**: Handles chip dragging with field boundary constraints
    - **Usage**: Called continuously during chip drag to update position and prevent overflow
    - **Params**: position - screen position
    - worldPosition - world position
    - **Notes**: Clamps chip position to field boundaries to prevent chips from going outside the field
- `+ OnDragEnd(Vector2 position, Vector3 worldPosition): void`
    - **Purpose**: Handles chip drop with the same boundary constraints as OnDrag
    - **Usage**: Called when drag ends to finalize chip placement
    - **Params**: position - screen position
    - worldPosition - world position
    - **Notes**: Uses identical clamping logic as OnDrag to ensure consistency between drag and drop positions
- `+ OnDragStart(Vector2 position, Vector3 worldPosition): void`
    - **Purpose**: Starts a drag operation on the cell and chip at the specified grid position
    - **Usage**: Called by input handlers when a drag gesture begins over the field
    - **Params**: position - grid-space pointer coordinates
    - worldPosition - world-space pointer coordinates
- `+ OnTap(Vector2 position, Vector3 worldPosition): void`
    - **Purpose**: Routes player tap input to the target grid cell while honoring optional IInputBlocker constraints
    - **Usage**: Called by input handlers when a tap gesture completes over the field
    - **Params**: position - grid-space tap coordinates
    - worldPosition - world-space tap coordinates
- `~ GetClampedAnchorPosition(Vector2 position): Vector2Int`
    - **Purpose**: Calculates clamped anchor position for dragged chip within field boundaries
    - **Usage**: Used by OnDrag and OnDragEnd to ensure consistent position clamping
    - **Params**: position - screen position to clamp
    - **Returns**: Clamped anchor position that keeps the chip within field boundaries
- `- InjectInputBlocker(IObjectResolver resolver): void`
---

## FieldGrid
**Inherits**: `MonoBehaviour`

> - **Purpose**: Manages the grid of cells for the game field.
> - **Usage**: Attach to field GameObject
> - handles cell creation, validation, and chip placement.
> - **Notes**: Implements IFieldGrid interface
> - central component for grid-based operations.
#### Fields
- `+- Cells: ICell[]`
- `+- FieldSize: Vector2Int`
- `- chipChangeNotifier: IChipChangeNotifier`
- `- resolver: IObjectResolver`
#### Methods
- `+ CreateCells(IFieldData fieldData): void`
    - **Purpose**: Creates and initializes the grid of cells dynamically for the requested ICell component type.
    - **Usage**: Call during field initialization to create all cells.
    - **Params**: fieldData - configuration for the field including size and blocked cell coordinates.
    - **Notes**: Centers cells around origin
    - creates Cell GameObjects with AddComponent<TCell>() and VContainer injection, assigning BlockedCell for blocked coordinates.
- `+ GetCells(Vector2Int cellPos, Vector2Int size): List<ICell>`
    - **Purpose**: Retrieves all cells in a rectangular area.
    - **Usage**: Call to get cells occupied by a multi-cell chip.
    - **Params**: cellPos - top-left position
    - size - area dimensions (width, height).
    - **Returns**: List of all cells in the specified area.
- `+ GetCells(Vector2Int cellPos, Vector2Int size, List<ICell> result): void`
    - **Purpose**: Non-allocating overload that fills a caller-provided list instead of creating a new one
    - **Usage**: Use in hot paths (e.g., drag loop) to avoid per-frame GC allocations
    - **Params**: cellPos - top-left position
    - size - area dimensions
    - result - pre-allocated list to fill (cleared internally)
- `+ GetCells(Vector2Int cellPos, Vector2Int size, HashSet<ICell> result, bool clear): void`
    - **Purpose**: Fills a caller-provided HashSet with cells in a rectangular area without clearing unless requested
    - **Usage**: Use to aggregate occupied or excluded cells for multi-cell chips into hash sets without allocations
    - **Params**: cellPos - top-left position
    - size - area dimensions
    - result - target hash set
    - clear - if true, clears the set first
- `+ GetCellWorldPosition(Vector2Int cellPos): Vector3`
    - **Purpose**: Calculates the world position of the cell or chip center at the given grid coordinates, handling multi-cell anchors and chip sizes
    - **Usage**: Called by tutorial components and UI helpers to snap finger/hand indicators to grid cells or chips
    - **Params**: cellPos - the grid position of the target cell
    - **Returns**: Vector3 world position of the cell or chip center, or Vector3.zero if invalid grid coordinates
- `+ HasBlockedCells(Vector2Int cellPos, Vector2Int size): bool`
    - **Purpose**: Checks whether a rectangular grid area contains cells that cannot receive chips
    - **Usage**: Use before movement, relocation, and drag highlight display for multi-cell chips
    - **Params**: cellPos - top-left position of the area
    - size - area dimensions
    - **Returns**: True if the area is outside the field or any covered cell is blocked
    - otherwise false
    - **Notes**: Runs the bounds check first to avoid invalid Cells indexing
- `+ IsValidCellPos(Vector2Int cellPos): bool`
    - **Purpose**: Validates if a single cell position is within field boundaries.
    - **Usage**: Call to check if coordinates are valid before accessing cells array.
    - **Params**: cellPos - cell position to validate.
    - **Returns**: True if position is within bounds
    - otherwise false.
- `+ IsValidCellPos(int x, int y): bool`
    - **Purpose**: High-performance bounds check using direct x, y coordinates (no Vector2Int allocation).
    - **Usage**: Use in tight loops to avoid temporary Vector2Int objects
    - preferred over IsValidCellPos(Vector2Int).
    - **Params**: x - column coordinate
    - y - row coordinate.
    - **Returns**: True if coordinates are within field bounds
    - otherwise false.
- `+ IsValidCellPos(Vector2Int cellPos, Vector2Int size): bool`
    - **Purpose**: Checks if the given cell position and size are valid within field boundaries.
    - **Usage**: Call to validate if a chip of given size can be placed at the specified position.
    - **Params**: cellPos - top-left cell position
    - size - chip size (width, height).
    - **Returns**: True if the area is fully within field bounds
    - otherwise false.
- `+ SetChipInCell(ICell cell, IChip chip): void`
    - **Purpose**: Places a chip into a target cell and updates observer-visible state for placement/removal.
    - **Usage**: Call to place, move, or remove a chip in grid coordinates while keeping chip-change notifications and multi-cell occupancy metadata in sync.
    - **Params**: cell - target main cell for placement or clearing
    - chip - chip instance to place (null means clear).
    - **Notes**: When placing, CellPosition is assigned before chipChangeNotifier.Enqueue so observers handling the event read the chip at its new logical coordinates
    - when clearing, all occupied cells are reset via ClearCells before enqueueing old/new chip state.
- `- ClearCells(ICell cell): void`
    - **Purpose**: Clears all chips from cells occupied by the specified cell's chip.
    - **Usage**: Call to remove a chip and its multi-cell occupancy from the field.
    - **Params**: cell - the main or secondary cell to clear.
- `- Expecto.MergeCore.IFieldGrid.get_transform(): Transform`
---

## FieldInitializeCommand
**Inherits**: `MonoBehaviour`

> - **Purpose**: Handles field initialization including cell creation and chip loading.
> - **Usage**: Attach to field GameObject
> - orchestrates field setup from FieldData.
> - **Notes**: Uses VContainer dependency injection
> - requires FieldData and ChipDataCollection.
#### Fields
- `- cameraBoundsMultiplier: float`
- `- chipDataCollection: IChipDataCollection`
- `- chipFactory: IChipFactory`
- `- fieldData: IFieldData`
- `- fieldGrid: IFieldGrid`
- `- mergeCamera: IMergeCamera`
- `- resolver: IObjectResolver`
- `- visualFieldInstance: GameObject`
- `- vScriptingFieldInstance: GameObject`
#### Methods
- `+ CreateField(): void`
    - **Purpose**: Creates the field grid cells based on field data.
    - **Usage**: Call first during initialization to create the field structure.
    - **Notes**: Validates FieldData before proceeding and delegates cell instantiation of the specified type to fieldGrid.
- `+ CreateLevelVisual(): void`
    - **Purpose**: Creates the level visual prefab and initializes field-wide visual components
    - **Usage**: Call after field and locked-area runtime state are initialized
    - **Notes**: Only initializes the root IVisualField
    - concrete visual fields are responsible for their child visual components
- `+ CreateVScripting(): void`
    - **Purpose**: Creates the VScripting field prefab if present in FieldData.
    - **Usage**: Called during initialization after visual field setup.
    - **Notes**: Instantiates VScriptingFieldData.VScriptingField under field parent and sets position/rotation to zero.
- `+ GetFieldData(): IFieldData`
    - **Purpose**: Returns the current FieldData used by this field.
    - **Usage**: Used in tests to access ChipDataCollection and other field configurations.
    - **Returns**: Injected IFieldData asset for this field
- `+ InitCamera(): void`
    - **Purpose**: Initializes the merge camera's orthographic size and position based on the field size.
    - **Usage**: Called during field initialization after field setup and chip loading to ensure correct camera framing.
    - **Notes**: Retrieves Camera component from the injected IMergeCamera and computes bounds multiplier.
- `+ LoadChips(): void`
    - **Purpose**: Loads and creates chips from field data.
    - **Usage**: Call after CreateField to populate the field with initial chips.
    - **Notes**: Validates data sources
    - looks up chip definitions from ChipDataCollection
    - triggers spawn animations.
- `- CreateChip(CellData cellData, IChipData chipData): void`
    - **Purpose**: Creates a chip at the specified position and triggers spawn animation.
    - **Usage**: Internal helper method called by LoadChips for each chip.
    - **Params**: cellData - cell data for the chip
    - chipData - chip configuration data.
---

## FreeCellFinder

> - **Purpose**: Searches the field grid for nearest available single-cell or multi-cell placement positions around an origin area
> - **Usage**: Registered as IFreeCellFinder in VContainer and used by generators, evolution, and relocation systems
> - **Notes**: Reuses internal scratch collections to minimize allocations during batch chip placement
#### Fields
- `- batchExcludedCellsBuffer: HashSet<ICell>`
- `- fieldGrid: IFieldGrid`
- `- priorityPositionsBuffer: List<Vector2Int>`
#### Methods
- `+ FindFreeCellsForChips(Vector2Int parentPos, Vector2Int parentSize, IReadOnlyList<IChipData> chipsToPlace, IChip chipToIgnore, List`1& resultsBuffer, HashSet<ICell> cellsToExclude, HashSet<IChip> chipsToPotentiallyMove, bool onlyAround, HashSet<ICell> cellsToFree, int startIndex): bool`
    - **Purpose**: Finds free cells for placing multiple chips atomically without GC allocations.
    - **Usage**: Call to locate valid free cells for a batch of chips (e.g. during tap evolution). Returns true if cells for all chips were successfully allocated into resultsBuffer.
    - **Params**: parentPos - origin area position
    - parentSize - origin area size
    - chipsToPlace - list of chip data
    - chipToIgnore - chip instance to ignore
    - resultsBuffer - ref list to receive (ChipData, ICell) pairs
    - cellsToExclude - optional external cells to exclude
    - chipsToPotentiallyMove - optional movable chips
    - onlyAround - whether to limit search around origin
    - cellsToFree - optional external cells treated as freed
    - startIndex - starting index in chipsToPlace.
    - **Returns**: True if placement is found for all chips from startIndex onward, false otherwise.
- `+ FindNearestFreeCell(Vector2Int parentPos, Vector2Int parentSize, Vector2Int childChipSize, IChip chipToPlace, HashSet<ICell> cellsToExclude, HashSet<IChip> chipsToPotentiallyMove, bool onlyAround, IReadOnlyList<Vector2Int> priorityPositions, HashSet<ICell> cellsToFree): ICell`
    - **Purpose**: Finds the nearest free cell for placing a chip, starting the search from a rectangular area.
    - **Usage**: Call to find a suitable cell for a chip, considering exclusions and movable chips. The search is performed first within priorityPositions and then spirally expands around the parent area.
    - **Params**: parentPos - area start
    - parentSize - area size
    - childChipSize - chip size
    - chipToPlace - chip to place
    - cellsToExclude - cells to skip
    - chipsToPotentiallyMove - chips allowed to move
    - onlyAround - if true, search only in the immediate neighborhood
    - priorityPositions - optional ordered positions checked before spiral expansion
    - cellsToFree - optional set of cells treated as freed
    - **Returns**: The nearest free Cell or null if none found.
- `- IsAreaCompletelyFree(Vector2Int cellPos, Vector2Int chipSize, IChip chipToPlace, HashSet<ICell> excludedCellsSet, HashSet<IChip> movingChipsSet, HashSet<ICell> cellsToFree): bool`
---

## HintEffect
**Inherits**: `Effect`

> - **Purpose**: Visual effect handler for displaying hints on chips.
> - **Usage**: Attached to chip prefabs and referenced via IEffectHint contract
> - plays a trigger 'Hint' on the animator.
> - **Notes**: Implements IEffectHint to provide a Hint method that fires a visual hint
> - suppresses visual hints when IHintService.CanShowHint() is false unless force=true.
#### Fields
- `- delay: float`
- `- hintCoroutine: Coroutine`
- `- hintService: IHintService`
#### Methods
- `+ Deactivate(IChip chip, bool force): void`
    - **Purpose**: Deactivates the hint effect and stops any scheduled hint coroutine
    - **Usage**: Called when the effect is deactivated or the chip begins destroying
    - **Params**: chip - owner chip component
    - force - if true, forces immediate deactivation
- `+ Hint(bool force): void`
    - **Purpose**: Triggers the 'Hint' animator trigger to show a visual hint, optionally forcing it to display immediately.
    - **Usage**: Called automatically when a chip is spawned or moved, or on demand to display hints. Pass force=true to trigger immediately.
    - **Params**: force - when true, bypasses delay and IHintService suppression to trigger immediately
    - **Notes**: Stops any active hint coroutine. If hints are suppressed and force is false, suppresses the hint. If force is true, triggers immediately
    - otherwise schedules HintCoroutine.
- `+ OnChangedCell(ICell sourceCell, ICell targetCell): void`
    - **Purpose**: Triggers a delayed visual hint whenever the chip moves to a new cell
    - **Usage**: Called via Chip.OnChangedCell after placement or relocation
    - **Params**: sourceCell - previous cell
    - targetCell - new cell
- `- Expecto.MergeCore.IEffect.get_gameObject(): GameObject`
- `- HintCoroutine(): IEnumerator`
---

## HintService

> - **Purpose**: Default implementation of IHintService that tracks active hint suppressors using a HashSet.
> - **Usage**: Registered as a Singleton in Merge2LifetimeScope.
> - **Notes**: CanShowHint() returns true only when the suppressor set is empty.
#### Fields
- `- suppressors: HashSet<object>`
#### Methods
- `+ AddSuppressor(object owner): void`
    - **Purpose**: Registers an active suppressor that prevents automatic visual hints from showing
    - **Usage**: Called by systems such as tutorials or modals while hints should be hidden
    - **Params**: owner - non-null reference identifying the suppressor
- `+ CanShowHint(): bool`
- `+ RemoveSuppressor(object owner): void`
    - **Purpose**: Unregisters a previously added hint suppressor
    - **Usage**: Called when the owning system finishes and hints may resume
    - **Params**: owner - reference previously passed to AddSuppressor
---

## MergeCamera
**Inherits**: `MonoBehaviour`

> - **Purpose**: Provides the default 2D orthographic camera implementation for the merge field, managing size and initial position.
> - **Usage**: Attach to the camera GameObject in 2D scenes and register as IMergeCamera in Merge2LifetimeScope.
#### Fields
- `+- Camera: Camera`
- `- cam: Camera`
#### Methods
- `+ Init(Vector3 startPosition, float orthographicSize): void`
    - **Purpose**: Sets the camera orthographic size and position based on the field constraints.
    - **Usage**: Called during initialization by FieldInitializeCommand.
    - **Params**: startPosition - the initial camera coordinates
    - orthographicSize - the calculated viewport scale.
- `+ OnDrag(Vector3 worldPosition, bool isChipDragging): Nullable<Vector3>`
- `+ OnDragEnd(bool wasChipDragging): void`
- `+ OnDragStart(Vector3 worldPosition, bool isChipDragging): void`
- `+ OnPointerMoved(Vector2 screenPosition): void`
- `+ OnZoom(float delta, Vector2 screenPosition): void`
- `+ SetBounds(Transform leftBottom, Transform rightTop): void`
---

## MergeEventHandler

> - **Purpose**: Dispatches core board-state transitions (chip created, removed, effect unlocked, space unavailable) to C# subscribers.
> - **Usage**: Registered as Singleton via VContainer
> - Raise* methods are called by IChipFactory (OnChipCreated), Chip.Destroy (OnChipRemoved), Chip.RemoveEffect (OnChipEffectUnlocked), GeneratorModule (OnNotEnoughSpace), and ChipEvolutionService (OnNotEnoughSpaceForEvolution).
> - **Notes**: Fires only C# events. Unity Visual Scripting EventBus forwarding is handled by event bridge in MergeBase.VScripting assembly (compiled only when com.unity.visualscripting is installed).
#### Fields
- `- OnChipCreated: Action<IChip>`
- `- OnChipEffectUnlocked: Action<IChip, int>`
- `- OnChipRemoved: Action<IChip>`
- `- OnChipTapped: Action<IChip>`
- `- OnNotEnoughSpace: Action<IChip>`
- `- OnNotEnoughSpaceForEvolution: Action<IChip>`
#### Methods
- `+ RaiseChipCreated(IChip chip, ICell cell): void`
- `+ RaiseChipEffectUnlocked(IChip chip, int effectId): void`
- `+ RaiseChipRemoved(IChip chip): void`
- `+ RaiseChipTapped(IChip chip): void`
- `+ RaiseNotEnoughSpace(IChip chip): void`
- `+ RaiseNotEnoughSpaceForEvolution(IChip chip): void`
---

## MergeHintDragFeedback
**Inherits**: `MonoBehaviour`

> - **Purpose**: Activates MergeHint effects on all compatible chips when a chip drag begins.
> - **Usage**: Attach to the same GameObject as DraggableChipLogic. Automatically collected via IDragFeedback.
> - **Notes**: Uses a coroutine to spread hint activation across frames (HintsPerFrame batch size) to avoid FPS spikes.
#### Fields
- `- chipCollections: IChipCollections`
- `- hintCoroutine: Coroutine`
- `- hintedChips: List<IChip>`
- `- HintsPerFrame: int`
- `- hintTargetChips: HashSet<IChip>`
#### Methods
- `+ OnDragEndFeedback(IChip chip, DragInteractionResult interaction): void`
    - **Purpose**: Stops any active hint activation coroutine and deactivates MergeHint on all hinted chips
    - **Usage**: Called by DraggableChipLogic.OnDragEnd via IDragFeedback
    - **Params**: chip - target chip before interaction if any
    - interaction - resulting drag interaction outcome
- `+ OnDragFeedback(IChip chip, ICell prevCell, ICell newCell): void`
- `+ OnDragStartFeedback(IChip chip): void`
    - **Purpose**: Starts gradual MergeHint effect activation on compatible chips when a drag begins
    - **Usage**: Called by DraggableChipLogic.OnDragStart via IDragFeedback
    - **Params**: chip - chip being dragged
- `- ActivateHintsGradually(IChip chip): IEnumerator`
    - **Purpose**: Gradually activates MergeHint effects on compatible targets gathered from chip modules and fillable containers to avoid FPS spikes.
    - **Usage**: Started as a coroutine from OnDragStartFeedback.
    - **Params**: chip - the chip being dragged
    - **Notes**: Collects module-provided targets via Chip.CollectHintTargets and checks ChipCollectionType.Fillable via chipCollections.GetCollection. All hinted chips are tracked in hintedChips for cleanup.
---

## MergeHintEffect
**Inherits**: `Effect`

> - **Purpose**: Optimized merge hint effect implementation that passes physical scale, aspect ratio, and normalized corner radius into shader via MaterialPropertyBlock
> - **Usage**: Attach to hint effect prefabs (e.g. HintEffect.prefab) and assign targetRenderer in Editor inspector.
> - **Notes**: Inherits directly from Effect
> - Zero-allocation O(1) renderer update without GetComponentsInChildren overhead.
#### Fields
- `- cornerRadius: float`
- `- ScalePropertyId: int`
- `- sharedPropertyBlock: MaterialPropertyBlock`
- `- targetRenderer: Renderer`
#### Methods
- `+ Init(IChip chip, int effectId): void`
    - **Purpose**: Initializes the merge hint effect and updates shader scale properties from the chip's cell size
    - **Usage**: Called via Chip.AddEffect when attaching the MergeHint effect to a chip
    - **Params**: chip - owner chip component
    - effectId - unique effect identifier
- `~ UpdateMaterialScale(Vector2Int chipSize): void`
    - **Purpose**: Computes physical dimensions, aspect ratio, and normalized corner radius and writes _Scale via MaterialPropertyBlock
    - **Usage**: Called in Init for size-aware rounded highlight rendering
    - override to customize shader scaling
    - **Params**: chipSize - chip dimensions in grid cells
---

## MergeLightDragFeedback
**Inherits**: `MonoBehaviour`

> - **Purpose**: Triggers the MergeLight effect on the target chip after a successful interaction.
> - **Usage**: Attach to the same GameObject as DraggableChipLogic. Automatically collected via IDragFeedback.
> - **Notes**: Uses the target chip passed via OnDragEndFeedback when interaction is Full.
#### Methods
- `+ OnDragEndFeedback(IChip chip, DragInteractionResult interaction): void`
- `+ OnDragFeedback(IChip chip, ICell prevCell, ICell newCell): void`
- `+ OnDragStartFeedback(IChip chip): void`
---

## MergeLightEffect
**Inherits**: `Effect`

> - **Purpose**: MergeLight visual effect that supports a 'little' small-flash variant via an Animator bool parameter.
> - **Usage**: Attach to MergeLightEffect prefab instead of the base Effect component. Set Little before calling Activate
> - Activate writes the 'Little' bool parameter to the Animator.
> - **Notes**: Overrides Activate to synchronize the Animator 'Little' bool before triggering base activation.
#### Fields
- `++ Little: bool`
#### Methods
- `+ Activate(IChip chip): bool`
    - **Purpose**: Applies the Little flag to the effect's Animator before activating the merge light effect
    - **Usage**: Called when spawning or evolving chips with PlayMergeLight enabled
    - **Params**: chip - target chip component or null for standalone visual
    - **Returns**: True if activation succeeded
    - false otherwise
- `- Expecto.MergeCore.IEffect.get_gameObject(): GameObject`
---

## NeighborChipFinder

> - **Purpose**: Finds all unique neighboring chips around a given cell, handling multi-cell chips correctly
> - **Usage**: Injected through VContainer with key 'Neighbors'
> - called from Merge2Module to identify chips affected by merges
> - **Notes**: Returns a HashSet to automatically handle duplicates
> - **correctly excludes cells occupied by the source chip itself. Optimized**: caches grid dimensions and uses direct x,y bounds checks to eliminate allocations
#### Fields
- `- cachedGridHeight: int`
- `- cachedGridWidth: int`
- `- fieldGrid: IFieldGrid`
- `- neighbors: HashSet<IChip>`
#### Methods
- `+ FindChips(ICell cell, Vector2Int chipSize): HashSet<IChip>`
    - **Purpose**: Retrieves all unique neighboring chips around a specific cell, accounting for chip size
    - **Usage**: Call when you need to find all unique chip neighbors for a given position and size
    - **Params**: cell - the main cell of the chip
    - chipSize - the size (width, height) of the chip occupying the cell
    - **Returns**: HashSet<IChip> containing all unique neighboring chips (no duplicates)
    - empty set if no neighbors found
    - **Notes**: Optimized: Uses 4-border iteration to skip own-cell checking entirely
    - employs direct coordinates (int x, y) to eliminate Vector2Int allocations
    - searches 1 cell outward from chip boundary in all directions
- `- AddNeighborChip(int x, int y): void`
---

## RandomEvolutionProvider

> - **Purpose**: Chip evolution provider strategy that selects a weighted random provider.
> - **Usage**: Configured inside ChipTapEvolutionData or ChipUnlockAreaData via SerializeReference selector.
> - **Notes**: Pre-computes total weight in Init to achieve zero per-tap allocations.
#### Fields
- `+ Entries: WeightedProviderEntry[]`
- `+- LastResult: List<ChipSpawnData>`
- `- cachedTotalWeight: int`
#### Methods
- `+ Confirm(): void`
    - **Purpose**: Clears the cached evolution result after evolution execution completes
    - **Usage**: Called by IChipEvolutionService.Evolve once chips have been spawned
- `+ GetEvolutionChips(): List<ChipSpawnData>`
    - **Purpose**: Selects a weighted random sub-provider and caches its evolution chips until Confirm is called
    - **Usage**: Called by IChipEvolutionService.CanEvolve to preview resulting chips
    - **Returns**: Cached list of ChipSpawnData from the selected sub-provider
    - **Notes**: Subsequent calls before Confirm return the cached lastResult so retries preserve the same roll
- `+ Init(): void`
    - **Purpose**: Pre-computes total probability weight and recursively initializes all evolution sub-providers
    - **Usage**: Called during module initialization before evolution is queried
- `- SelectWeightedRandom(): IChipEvolutionProvider`
---

## SepiaEffect
**Inherits**: `ChipMaterialEffect`

> - **Purpose**: Visual effect that applies a sepia material and animates the _Intensity shader parameter on chips
> - **Usage**: Attach to sepia effect prefabs, assign effectMaterial with a sepia shader, and animate the intensity property via Animation Clips
> - **Notes**: Inherits from ChipMaterialEffect
> - pushes intensity into ChipMaterialController via MaterialPropertyBlock during animations
#### Fields
- `++ Intensity: float`
- `- IntensityPropertyId: int`
#### Methods
- `~ UpdateMaterialProperties(float dt): void`
    - **Purpose**: Updates the _Intensity shader property on the chip material controller
    - **Usage**: Called automatically on each frame while isMaterialAnimating is true or during activation
    - **Params**: dt - delta time since last update (0f on initial activation)
---

## ShadowEffect
**Inherits**: `Effect`

> - **Purpose**: Provides a persistent shadow effect for chips that reacts to movement states
> - **Usage**: Instantiated by Chip.InitEffects
> - sends 'Move' and 'Stop' triggers to its animator when the chip starts or stops moving
> - **Notes**: Does not deactivate on move to ensure the shadow remains visible during dragging
#### Fields
- `- alphaFollowCoroutine: Coroutine`
- `- alphaFollowDuration: float`
    - **Purpose**: Duration in seconds to track and mirror the owner chip's alpha after activation and deactivation
    - **Usage**: Configured in inspector
    - controls the duration of FollowAlphaRoutine coroutine
- `- chipRenderer: SpriteRenderer`
- `- initialLocalPosition: Vector3`
- `- initialLocalScale: Vector3`
- `- isInitialized: bool`
- `- shadowOffsetPerOneHeight: Vector3`
- `- shadowRenderer: SpriteRenderer`
- `- shadowScalePerOneHeight: float`
#### Methods
- `+ Activate(IChip chip): bool`
    - **Purpose**: Activates the shadow effect and starts tracking the owner chip's alpha
    - **Usage**: Called when activating the effect on the chip
    - initiates smooth alpha tracking
    - **Params**: chip - owner chip
    - **Returns**: Always returns true to indicate successful activation
- `+ Deactivate(IChip chip, bool force): void`
    - **Purpose**: Deactivates the shadow effect, tracking alpha fade-out or instantly setting alpha to zero if forced
    - **Usage**: Called when deactivating the effect on the chip
    - sets alpha to 0 immediately when force is true, otherwise follows chip alpha fade-out
    - **Params**: chip - owner chip
    - force - whether to immediately set alpha to 0 without tracking
- `+ Init(IChip chip, int effectId): void`
    - **Purpose**: Initializes the shadow effect and records baseline transform values
    - **Usage**: Called by Chip during effect initialization
    - registers with base effect lifecycle
    - **Params**: chip - owner chip
    - effectId - unique effect identifier
- `+ OnChipAnimationTrigger(string triggerName): void`
    - **Purpose**: Reacts to owner chip animation triggers by immediately synchronizing shadow alpha for the current frame
    - **Usage**: Called by Chip.NotifyEffectsOnAnimationTrigger via IEffect.OnChipAnimationTrigger
    - **Params**: triggerName - name of the trigger sent to the chip
- `+ OnHeightChanged(float height): void`
    - **Purpose**: Updates the shadow sprite renderer's local position and scale to visually simulate height changes
    - **Usage**: Implements IShadowEffect.OnHeightChanged
    - modifies localPosition based on shadowOffsetPerOneHeight and localScale based on shadowScalePerOneHeight
    - **Params**: height - the current height value of the chip
- `+ OnMovingStateChanged(IChip chip, bool isMoving): void`
    - **Purpose**: Reacts to chip movement by delegating to base effect movement handling
    - **Usage**: Called by Chip.NotifyEffectsOnMovingStateChanged when movement starts or stops
    - **Params**: chip - owner chip
    - isMoving - current movement state
- `- Expecto.MergeCore.IEffect.get_gameObject(): GameObject`
- `- FollowAlphaRoutine(): IEnumerator`
    - **Purpose**: Coroutine that continuously copies the owner chip renderer's alpha to the shadow renderer over alphaFollowDuration
    - **Usage**: Started by StartAlphaFollow
    - yields each frame until alphaFollowDuration elapses
- `- OnDisable(): void`
- `- SetShadowAlpha(float alpha): void`
    - **Purpose**: Updates the shadow SpriteRenderer's color alpha component while preserving its RGB values
    - **Usage**: Called by FollowAlphaRoutine, StartAlphaFollow fallback, and Deactivate(force: true)
    - **Params**: alpha - the new alpha value to set
- `- StartAlphaFollow(): void`
    - **Purpose**: Initiates the coroutine to track the owner chip renderer's alpha over time
    - **Usage**: Called internally by Activate and Deactivate(force: false)
    - stops any existing tracking coroutine before starting
    - **Notes**: If the GameObject is inactive in hierarchy, falls back to snapping alpha directly
- `- StopAlphaFollow(): void`
    - **Purpose**: Stops the active alpha tracking coroutine if one is running
    - **Usage**: Called before starting a new tracking coroutine, during force deactivation, or on disable
---

## SubEffect

> - **Purpose**: Sub-effect configuration linked to an owner with configurable activation and deactivation delays
> - **Usage**: Configured in inspector of Effect and LockedAreaEffect prefabs
> - read via ISubEffect by owners
> - **Notes**: EffectId uses [EffectSelector] for inspector dropdown
> - delays <= 0 trigger immediately
#### Fields
- `+- ActivateDelay: float`
- `+- DeactivateDelay: float`
- `+- EffectId: int`
---

