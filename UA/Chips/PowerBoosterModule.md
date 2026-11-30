# PowerBoosterModule

[← На Головну](../Main.md)

Чіп-підсилювач (Power Booster) — логіка підсилення сусідніх чіпів реалізована за допомогою модульного компонента [PowerBoosterModule](../../../ChipModules/PowerBooster/Scripts/PowerBoosterModule.cs), який прикріплюється до GameObject базової фішки `Chip`. Наприклад, він прискорює зарядку генераторів (модулів `GeneratorModule`), що знаходяться поруч.

Модуль розміщено у папці `ChipModules/PowerBooster/` під простором імен `Expecto.MergeBase.PowerBooster` та окремою збіркою `MergeBase.PowerBooster` (`defineConstraints: ["MERGE_BASE_POWER_BOOSTER"]`), яка залежить від `MergeCore`, `MergeBase.Effects` та `MergeBase.CellSubscriber`.

## Architecture and Responsibility

### 1. `PowerBoosterModule.cs`
Реалізує інтерфейс `IChipModule`. Основний клас бустера.
- **Дані (Configuration)**: Зберігає `ChipPowerBoosterData` з параметром `Power` (множник підсилення), читаючи його через `data.GetModuleData<ChipPowerBoosterData>()`.
- **Вимоги (RequireModuleData)**: Помічений атрибутом `[RequireModuleData(typeof(ChipPowerBoosterData))]` для декларативного зв'язування з налаштуваннями бустера.
- **Підписки**: Вимагає компонент `PowerBoosterCellSubscriber` (`[RequireComponent]`), який відстежує сусідні клітинки та збирає активні модифікатори.
- **BoostedTargets**: Делегує колекцію `HashSet<IPowerBoosterTarget>` до `PowerBoosterCellSubscriber.BoostedTargets`.
- **Fail-fast перевірки**: В `Init(IChip, IChipData, IChipRuntimeData)` перевіряє наявність `PowerBoosterCellSubscriber` і `ChipPowerBoosterData`; при відсутності логіка бустера зупиняється з `Debug.LogError`.
- **Ефекти**: Підтримує два опційні ефекти: `connectorCellsHighlightEffect` (підсвітка зони, див. [Visual Effects § 6](../Visuals/Effects.md#6-power-booster-connector-highlight)) і `joinEffect` (`EffectPowerBoosterJoinRef`) для лінків між бустером та цілями (див. [Visual Effects § 7](../Visuals/Effects.md#7-power-booster-join-links)).
- **Apply/Remove API**: `ApplyPowerBooster(IPowerBoosterTarget, bool reapply)` і `RemovePowerBooster(IPowerBoosterTarget)` оновлюють геймплейний вплив та викликають `joinEffect.Value.OnJoin(...)` / `OnLeave(...)`. При застосуванні перевіряється `BlockingState.CanApplyModifiers`.
- **`OnEffectRemoved(int effectId)`** (IChipModule): Перевіряє, чи `CanApplyModifiers` змінився після видалення ефекту на чіпі — якщо так, викликає `OnChipChangedCell` для re-subscribe і reapply бустерів до сусідів.
- **`OnTargetChipEffectRemoved(IPowerBoosterTarget, int effectId)`**: Викликається через `IPowerBoosterTarget.NotifyEffectRemoved`, коли у цілі видаляється ефект. Якщо `chipTarget.BlockingState.CanReceiveModifiers` стає `true`, reapply бустер і join-ефект.
- **`OnTargetChipMoved(IPowerBoosterTarget, bool value)`**: Реле-callback від цілей, розсилає рух-нотифікацію в `joinEffect.Value.OnTargetChipMoved(...)`. Дозволяє join-візуалізації приховуватись під час переміщення цілі.
- **Destroy lifecycle**: Метод `DestroyModule()` очищує та знімає підписку `cellSubscriber.OnChipDestroy(null)`.

### 2. `ChipPowerBoosterData`
Серіалізований об'єкт налаштувань бустера.
- Реалізує `IChipModuleData` і зберігається в `ChipData.moduleDatas`.
- **`Power`** (`float`): Множник підсилення, який передається через `IPowerBoosterTarget.ApplyPowerBooster`.

### 3. `IPowerBoosterTarget` (Interface)
Інтерфейс для чіпів, які можуть отримувати підсилення від бустера.
- **`JoinPoints`** (`IReadOnlyList<Transform>`): Якірні точки для join-візуалізації бустера.
- **`AppliedBoosters`** (`HashSet<PowerBoosterModule>`): Колекція активних бустерів.
- **`BlockingState`** (`ICombinedBlockingState`): Агрегований стан блокувань цілі. Перевіряється бустером через `CanReceiveModifiers` перед застосуванням/reapply.
- **`ApplyPowerBooster(PowerBoosterModule, bool reapply = false)`**: Застосувати підсилення. Повертає `false`, якщо бустер вже активний (без `reapply`). При `reapply = true` перераховує множник з уврахуванням поточного `BlockingState`.
- **`RemovePowerBooster(PowerBoosterModule)`**: Зняти підсилення.
- **`NotifyEffectRemoved(int effectId)`**: Сповіщає всі активні бустери про видалення ефекту. Викликається з `RemoveEffect` цілі (або `OnEffectRemoved` її модулів), щоб бустери могли reapply, якщо `CanReceiveModifiers` став `true`.

### 4. `IPowerBoosterTarget` Implementations (`GeneratorModule` & `WaitEvolutionModule`)
Інтерфейс `IPowerBoosterTarget` реалізується через окремі `partial`-файли модулями, швидкість роботи яких може масштабуватися бустерами: [GeneratorModule.PowerBooster.cs](../../../ChipModules/Generator/Scripts/GeneratorModule.PowerBooster.cs) та [WaitEvolutionModule.PowerBooster.cs](../../../../MergeCommon/ChipModules/WaitEvolution/Scripts/WaitEvolutionModule.PowerBooster.cs) (обидва під умовним дефайном `#if MERGE_BASE_POWER_BOOSTER`). Деталі другого модуля див. у [WaitEvolutionModule.md](../../../../MergeCommon/Docs/UA/Chips/WaitEvolutionModule.md).
- **`powerMultiplier`** (`float`): Runtime-множник швидкості зарядки або перебігу таймера еволюції (`Update()` використовує `Time.deltaTime * powerMultiplier`).
- **`joinPoints`** (`Transform[]`): Серіалізовані точки прив'язки на цілі для join-лінків бустера.
- **`AppliedBoosters`** (`HashSet<PowerBoosterModule>`): Набір активних бустерів для цієї цілі.
- **Логіка**: `ApplyPowerBooster` перевіряє `BlockingState.CanReceiveModifiers` (якщо `reapply == false`). `RecalculatePowerMultiplier` при кількох бустерах вибирає максимальне значення `Power` (`appliedBoosters.Max(x => x.Power)`), а при відсутності бустерів (або вимкненому `IsAffectedByBoosters` у `WaitEvolutionModule`) скидає `powerMultiplier` до `1f`.
- **`OnEffectRemoved(int effectId)`**: Основні класи модулів через `partial void OnEffectRemovedPowerBooster(int effectId)` делегують сповіщення в `NotifyEffectRemoved(effectId)`, яке інформує всі активні бустери через `booster.OnTargetChipEffectRemoved(this, effectId)` для повторного застосування прискорення (`reapply`), якщо `CanReceiveModifiers` став `true`.

### 5. `IEffectPowerBoosterJoin` + `PowerBoosterJoinEffect.cs`
- **`IEffectPowerBoosterJoin`**: Контракт для join-візуалізації (`OnJoin`, `OnLeave`, `OnTargetChipMoved`) з серіалізованою обгорткою `EffectPowerBoosterJoinRef`.
- **`PowerBoosterJoinEffect`**: Реалізація, яка спавнить particle-лінки між бустером і кожним активним `IPowerBoosterTarget`.
- **Відкладений spawn**: `OnJoin` не спавнить ефекти одразу — запускає корутіну `WaitStopMovingAndShowEffects`, яка чекає зупинки руху бустера **і** цілі. Якщо `OnLeave` викликається раніше, корутіна скасовується через `pendingWaitCoroutines` — race condition виключений.
- **`pendingWaitCoroutines`**: Словник `Dictionary<IPowerBoosterTarget, Coroutine>` — захист від дублювання та від `OnLeave`-скасування in-flight spawn-coroutine. Null-запис (coroutine завершилась синхронно або ще не збережена ref) безпечно обробляється.
- **`OnTargetChipMoved`**: Вмикає/вимикає loop particle systems для конкретної цілі під час її руху — прибирає візуальний «дребезг».
- **Вибір точок**: `GetTopClosest` фільтрує N найближчих anchor-точок з обох сторін; `ShowEffect` або спавнить нову `ParticleSystem`, або переприв'язує існуючу до нового join point.
- **Cleanup**: `OnLeave` і `Deactivate` зупиняють particle systems, планують їх знищення по lifetime і очищують внутрішний словник активних лінків.

## Subscriber System

Бустер використовує систему [CellSubscriber](../Features/CellObserverSystem.md#cellsubscriber) для спостереження за сусідніми клітинками.

Спеціалізована реалізація `PowerBoosterCellSubscriber`:
- Трекає набір `boostedTargets: HashSet<IPowerBoosterTarget>` — усі сусідні чіпи, що реалізують `IPowerBoosterTarget`.
- При появі нового чіпа (`OnObservedCellChipChanged`) — додає до `boostedTargets` і викликає `ApplyPowerBooster` тільки якщо `HashSet.Add(...)` повернув `true` (idempotent захист від дублювання).
- При зникненні чіпа — видаляє з `boostedTargets` і викликає `RemovePowerBooster` тільки якщо `HashSet.Remove(...)` повернув `true`.
- При переміщенні бустера (`OnChipChangedCell`) — спочатку знімає всі бустери, перепідписується на нові клітинки, заповнює наявний `boostedTargets` через `GetAllChipsByType<IPowerBoosterTarget>(..., ref boostedTargets)` (без додаткових алокацій) та повторно застосовує підсилення.
- При знищенні (`OnChipDestroy`) — гарантовано знімає всі бустери, очищує `boostedTargets`, після чого викликає базову відписку від `CellObserverManager`.

## Effect Management

Бустер керує двома ефектами, які зберігаються в `effects` словнику з ключами від `EffectConsts`:

- **`EffectConsts.PBoosterConnectorCells`**: Звертання через `GetEffect(EffectConsts.PBoosterConnectorCells)`
  - Ефект: `PowerBoosterConnectorCellsHighlightEffect` (див. [Visual Effects § 6](../Visuals/Effects.md#6-power-booster-connector-highlight))
  - Підсвічує клітинки, за якими спостерігає бустер. Показує гравцеві зону впливу.
  - Ініціалізується в `InitEffects()` і деактивується під час руху чіпа.

- **`EffectConsts.PBoosterJoin`**: Звертання через `GetEffect<IEffectPowerBoosterJoin>(EffectConsts.PBoosterJoin)`
  - Ефект: `PowerBoosterJoinEffect` (реалізує `IEffectPowerBoosterJoin`)
  - Візуалізує динамічні лінії між бустером та активними цілями.
  - Викликає `OnJoin(IPowerBoosterTarget)` / `OnLeave(IPowerBoosterTarget)` при apply/remove.
  - Деактивується при переміщенні чіпа.

- **Visual State**:
  - `UpdateVisual()` — деактивує обидва ефекти під час руху (`IsMoving()`), активує коли бустер стоїть.
  - `SetMoving(true)` — негайно деактивує обидва ефекти на початку перетягування.
  - `ApplyPowerBooster/RemovePowerBooster` — синхронізують gameplay-вплив з join-візуалізацією через `GetEffect<IEffectPowerBoosterJoin>(...)?OnJoin/OnLeave`.

Детальніше: [Visual Effects § 6](../Visuals/Effects.md#6-power-booster-connector-highlight) і [Visual Effects § 7](../Visuals/Effects.md#7-power-booster-join-links).

1. **Init**: `IChipFactory` (`ChipFactory`) створює чіп → `IChip.Init(IChipData, IChipRuntimeData)` → опитує та викликає `PowerBoosterModule.Init()` → додає ефекти з ключами `EffectConsts.PBoosterConnectorCells` та `EffectConsts.PBoosterJoin` до словника ефектів чіпа `effects`.
2. **Placement**: `FieldGrid.SetChipInCell` → `CellSubscriber.OnChipChangedCell` → `SubscribeToNeighbors` (обчислення bounding box + neighbors).
3. **Observation**: `CellObserverManager` нотифікує `PowerBoosterCellSubscriber.OnObservedCellChipChanged` → idempotent Apply/Remove бустерів через `PowerBoosterModule` + `GetEffect<IEffectPowerBoosterJoin>(...)?OnJoin/OnLeave`.
4. **Move**: `SetMoving(true)` на чіпі → обидва booster-ефекти деактивуються через `GetEffect(EffectConsts.PBoosterConnectorCells)?.Deactivate(...)` та `GetEffect(EffectConsts.PBoosterJoin)?.Deactivate(...)` → після drop: `OnChipChangedCell` → re-subscribe → новий набір цілей і join-лінків.
5. **Destroy**: 
   - Викликається `Chip.Destroy(Cell mainCell)`.
   - При виклику `FinishDestroy()` на чіпі викликається метод `DestroyModule()` модуля `PowerBoosterModule`.
   - `cellSubscriber.OnChipDestroy(null)` викликає `RemovePowerBooster()` для **всіх** елементів в `boostedTargets` та зупиняє пов'язані join-ефекти через `GetEffect<IEffectPowerBoosterJoin>(...)?OnLeave`.
   - Базовий чіп очищає occupancy на полі, викликає базовий `ICellSubscriber` cleanup і видаляє об'єкти ефектів.
   - **Результат**: Всі пов'язані цілі отримують очищення підсилення перед знищенням бустера, без "завислих" join-лінків або застарілих станів при merge/еволюції.
