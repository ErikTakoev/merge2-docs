# GeneratorModule (Generator)

[← На Головну](../Main.md)

Логіка генерації тепер реалізована за допомогою модульного компонента [GeneratorModule](../../../ChipModules/Generator/Scripts/GeneratorModule.cs), який прикріплюється до базового GameObject фішки `Chip`. Він працює як автомат станів (State Machine), що перемикається між заряджанням та готовністю до генерації.

Модуль розміщено у папці `ChipModules/Generator/` під простором імен `Expecto.MergeBase.Generator` та окремою збіркою `MergeBase.Generator` (`defineConstraints: ["MERGE_BASE_GENERATOR"]`), а інспекторний `ChipGenerationProviderDrawer` — у збірці `MergeBase.Generator.Editor`.

`GeneratorModule` також реалізує інтерфейс `IPowerBoosterTarget` у partial-файлі [GeneratorModule.PowerBooster.cs](../../../ChipModules/Generator/Scripts/GeneratorModule.PowerBooster.cs) під дефайном `#if MERGE_BASE_POWER_BOOSTER` (збірка `MergeBase.Generator` посилається на `MergeBase.PowerBooster`), що дозволяє прискорювати генерацію сусідніми бустерами.

## Architecture and Responsibility

### 1. `GeneratorModule.cs` (Main Component)
Клас `GeneratorModule` (partial-клас) керує життєвим циклом генератора на чіпі, реалізуючи інтерфейс `IChipModule` (та `IPowerBoosterTarget` у `GeneratorModule.PowerBooster.cs` при активному `MERGE_BASE_POWER_BOOSTER`). Помічений атрибутом `[RequireModuleData(typeof(ChipGeneratorData))]`.
- **Властивості та конфігурація**:
  - `rechargeEffect` (`ChargingEffectRef`): Ефект індикації перезарядки.
  - `chargedEffect` (`EffectRef`): Ефект готовності генератора.
  - `evolutionSettings` (`EvolutionExecutionSettings`): Серіалізовані налаштування еволюції при вичерпанні циклів генератора (`Triggers`, `SpawnFlight`, `Behavior`, включно з `Behavior.ForceDestroyOnEmpty`). Доступні публічно через властивість `EvolutionSettings`.
  - `generationSettings` (`GenerationExecutionSettings`): Налаштування анімації та затримки спавну фішок (`DelayBetweenSpawns`). Доступні публічно через властивість `GenerationSettings`.
- **Вхідні дані (Input)**:
  - **Manual**: Обробляє `OnTap` через делегування подій з `Chip` (перевіряє стан блокування `BlockingState.CanBeTaped` та `BlockingState.CanGenerate`).
  - **Auto**: Підписується на `field.OnChangeField`, щоб автоматично спавнити при появі вільного місця (перевіряє `BlockingState.CanGenerate`).
- **Ініціалізація даних**: У `Init(IChip, IChipData, IChipRuntimeData)` читає конфігурацію через `data.GetModuleData<ChipGeneratorData>()`. Якщо `ChipGeneratorData` відсутній, логіка генератора не запускається. Ініціалізує провайдери через `generatorData.GenerationProvider?.Init()` та `generatorData.EvolutionProvider?.Init()`.
- **Update Loop**: У методі `Update` перевіряє стан блокування чіпа (`chip.BlockingState.CanCharge`). Якщо зарядка заблокована, процес заряджання зупиняється; якщо дозволена і генератор розряджений, таймер `ChargingTimeLeft` інкрементується з урахуванням множника швидкості `powerMultiplier`.
- **Залежності**:
  - `IFreeCellFinder`: Логіка атомарного пошуку вільних клітинок (`FindFreeCellsForChips`).
  - `IChipFactory`: Фабрика для створення нових об'єктів.
  - `IChipDataCollection`: Колекція для резолву `IChipData` за ідентифікатором `ChipId`.
  - `IChipEvolutionService`: Сервіс для валідації та виконання еволюції після вичерпання зарядів/перезарядок.
  - `IMergeEventHandler`: Для сповіщень про нестачу вільного місця.
  - `IFieldGrid`: Для перевірки меж та отримання клітинок поля.
  - [`IGenerationAccessService`](../../../ChipModules/Generator/Scripts/Services/IGenerationAccessService.cs): Сервіс контролю доступу до ручної генерації (`TryAllowGeneration(chip, this)`), що може блокувати тап (наприклад, за нестачі енергії) та ініціювати подію `OnGenerationBlocked`.

### 1.1. Generation Access & Visual Scripting
Доступ до ручної генерації (`!isAutoGeneration`) відокремлений від ядра `GeneratorModule` через контракт [`IGenerationAccessService`](../../../ChipModules/Generator/Scripts/Services/IGenerationAccessService.cs):
- **Момент перевірки**: `TryGenerateChip()` викликає `generationAccessService.TryAllowGeneration(chip, this)` **після** валідації вільного місця (`FindFreeCellsForChips`) та перевірки еволюції (`evolutionService.CanEvolve`), щоб не списувати вартість (напр. енергію), якщо спавн неможливий. Автогенерація (`isAutoGeneration == true`) цю перевірку пропускає.
- **[`DefaultGenerationAccessService.cs`](../../../ChipModules/Generator/Scripts/Services/DefaultGenerationAccessService.cs)**: Базова allow-all реалізація (`TryAllowGeneration` завжди повертає `true`), що реєструється в `LifetimeScope` за відсутності модулів обмеження (коли вимкнено `MERGE_COMMON_RESOURCES`).
- **[`EnergyGenerationAccessService.cs`](../../../../MergeClassic/Scripts/Generator/EnergyGenerationAccessService.cs)** (`MergeClassic`, активується при `MERGE_BASE_GENERATOR && MERGE_COMMON_RESOURCES`): Списує `1` `ResourceConsts.Energy` через [`IResourceService`](../../../../MergeCommon/Docs/UA/Features/Resources.md); при нестачі енергії повертає `false` та викликає `OnGenerationBlocked(chip)`.
- **Visual Scripting (`MergeBase.Generator.VScripting`)**: За наявності `MERGE_BASE_GENERATOR`, `MERGE_COMMON_VISUAL_SCRIPTING` та `VISUAL_SCRIPTING_ENABLED` [`GeneratorVScriptingBridge`](../../../ChipModules/Generator/VScripting/Bridge/GeneratorVScriptingBridge.cs) підписується на `IGenerationAccessService.OnGenerationBlocked` і транслює подію `"OnGenerationBlocked"` з payload [`GenerationBlockedEventArgs`](../../../ChipModules/Generator/VScripting/Events/GenerationBlockedEventArgs.cs) в `EventBus`. Для перехоплення у графах використовується корутинний вузол [`WaitForGenerationBlockedNode`](../../../ChipModules/Generator/VScripting/Nodes/WaitForGenerationBlockedNode.cs) (`Wait For Generation Blocked`, категорія `MergeBase\Generator\Wait`), який повертає `Chip`, `ChipData` та `CellPosition`.

### 2. `ChipGeneratorData.cs` (Configuration)
Дані з налаштуванням та алгоритмами вибору. Реалізує `IChipModuleData` та додається до `ChipData.moduleDatas`.
- **Параметри**: `ChargeCount`, `ChargingTime`, `GenerationInterval`, `TotalRecharges`, `EvolutionProvider`, `GenerationProvider`
- **Стратегії генерації (`IChipGenerationProvider`)**: Поліморфна стратегія (`[SerializeReference]`), що визначає результат генерації у вигляді списку `ChipSpawnData` (з опціональними блокерами `BlockerEffectIds`):
  - **`ConstantGenerationProvider`**: Повертає фіксований список `List<ChipSpawnData> Chips`.
  - **`RandomGenerationProvider`**: Обирає випадковий вкладений під-провайдер за зваженими коефіцієнтами (`WeightedProviderEntry[] Entries`).
  - **`SequenceGenerationProvider`**: Послідовно перемикає кроки (`[SerializeReference] IChipGenerationProvider[] Steps`) за формулою `SequenceIndex % Steps.Length`, циклічно повторюючи послідовність.
- **Еволюція**: Поле `EvolutionProvider` типу `IChipEvolutionProvider` визначає фішки для створення після вичерпання всіх циклів перезарядок. Якщо поточна генерація остання перед еволюцією, виконується попередня перевірка вільного місця як під згенеровані фішки (будь-якого розміру), так і під еволюцію через `IChipEvolutionService.CanEvolve(..., evolutionSettings.Behavior.NotifyNotEnoughSpace, cellsToExclude)`. Лише при успішній перевірці обох умов спавняться фішки та викликається `Evolve(chip, plan, evolutionSettings)` з використанням налаштувань `evolutionSettings`.

### 3. `ChipGeneratorRuntimeData.cs` (Runtime State)
Реалізує маркерний інтерфейс `IChipModuleRuntimeData` для зберігання динамічного стану генератора всередині списку `moduleRuntimeDatas` у `ChipRuntimeData`.

**Власні властивості**:
- **`IsCharged`**: Чи готовий генератор до створення нової фішки. Коли `true`, генератор може спавнити чіп (вручну або автоматично).
- **`ChargeCount`**: Кількість фішок, які генератор може створити в поточному циклі зарядки. Зменшується при кожній генерації.
- **`ChargingTimeLeft`**: Поточний час зарядки (в секундах). Збільшується в `Update()` до досягнення `CurrentTargetChargingTime`.
- **`RechargesLeft`**: Кількість циклів перезарядки, що залишилися. Коли досягає 0, генератор еволюціонує через `EvolutionProvider` або знищується.
- **`IsWaitingForSpace`**: Стан очікування вільного місця (тільки для Auto режиму). Коли `true`, генератор чекає на появу вільної клітинки.
- **`SequenceIndex`**: Поточний індекс послідовності для `SequenceGenerationProvider`. Інкрементується тільки при успішному спавні та виклику `Confirm` на провайдері.
- **`CurrentTargetChargingTime`**: Поточний цільовий час для завершення зарядки. Може дорівнювати:
  - `ChargingTime` — при повній перезарядці (коли `ChargeCount` досяг 0).
  - `GenerationInterval` — при короткій затримці між генераціями в рамках одного циклу.

**Ініціалізація**: Створюється при ініціалізації рантайм-даних модуля через `InitRuntimeData` на основі `ChipGeneratorData` (отриманого через `GetModuleData<ChipGeneratorData>()`).

### Recharge
1. **Update**: У кожному кадрі збільшується `ChargingTimeLeft` до досягнення `CurrentTargetChargingTime`.
2. **Visuals**: Викликається подія `OnCharging` -> `ChipGeneratorEffect` оновлює маску прогресу.
3. **Complete**: Коли час вичерпано, відновлюється готовність (`IsCharged`). Якщо це був повний цикл, відновлюється кількість зарядів. Викликається `UpdateVisual()` (якщо чіп не перетягується).

## Effects and Visualization
Генератор керує двома ефектами, які зберігаються в `effects` словнику з ключами від `EffectConsts`:

- **`EffectConsts.GeneratorCharging`**: Звертання через `GetEffect<IChargingEffect>(EffectConsts.GeneratorCharging)`
  - Реалізація: [ChargingEffect](../Visuals/Effects.md#5-generator-charging)
  - Відображає прогрес перезарядки. Активний, коли `IsCharged` = `false`.
  - Реалізує інтерфейс `IChargingEffect`, його метод `OnCharging(float progress)` оновлює маску перезарядки та повертає стрілку.

- **`EffectConsts.GeneratorCharged`**: Звертання через `GetEffect(EffectConsts.GeneratorCharged)`
  - Реалізація: базовий `Effect`
  - Активний, коли `IsCharged` = `true` та чіп не перетягується.
  - Зазвичай це cyclic idle-анімація (світіння, пульсація), що показує гравцеві готовність об'єкта.

- **Animator**: Використовує тригери `Generate` (при спавні), `Recharge` (при завершенні зарядки), `EvolutionDestroy` (при руйнуванні генератора під час еволюції) та `EvolutionSpawn` (при створенні еволюційованого чіпа на місці зношеного генератора).
