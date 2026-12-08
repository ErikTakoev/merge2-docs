# Chip (Base Chip)

[← На Головну](../Main.md)

Інтерфейс [`IChip`](../../../../MergeCore/Scripts/Chips/IChip.cs) та базовий клас `Chip` є контрактом і візуальним представленням / компонентом взаємодії для об'єктів на ігровому полі. Вони відповідають за відображення стану, ефектів та обробку Unity подій (Input).

Сама логіка злиття (Merge) та переміщення винесена у відповідні логічні класи.

## Architecture and Responsibility

### 1. `IChip` & `Chip.cs` (Base Contract & Component)
Клас `Chip` реалізує інтерфейс [`IChip`](../../../../MergeCore/Scripts/Chips/IChip.cs) (включно з `IsDestroyed` для безпечної перевірки стану знищеного Unity-об'єкта) і є візуальним представленням та базовим компонентом, а спавн виконується через контракт [`IChipFactory`](../../../../MergeCore/Scripts/VContainer/Chips/IChipFactory.cs) (`ChipFactory`). Тригери аніматора винесені в окремий enum [`ChipAnimatorTrigger`](../../../../MergeCore/Scripts/Chips/ChipAnimatorTrigger.cs).
- **Data (Configuration - `ChipData`)**: Зберігає посилання на `ChipData`, який містить налаштування:
  - **PrefabLink**: Посилання на префаб фішки.
  - **Size**: Розмір фішки в клітинках (Vector2Int).
  - **Merge2Data (`ChipMerge2Data`)**: Конфігурація злиття (`MergeCombination[]`), яку кешує `Merge2Module` під час `Init(IChip, IChipData, IChipRuntimeData)` через `data?.GetModuleData<ChipMerge2Data>()`.
  - **moduleDatas**: Поліморфна колекція для додаткових типізованих налаштувань чіпа.

- **Module Data**:
  - **ModuleDatas**: Властивість тільки для читання (`IReadOnlyList<IChipModuleData>`), що надає доступ до списку налаштувань модулів фішки.
  - **GetModuleData<T>()**: Типізований доступ до елемента `moduleDatas`.
  - **HasModuleData<T>()** / **HasModuleData(Type)**: Перевірка наявності конфігураційних даних модуля вказаного типу в колекції `moduleDatas`.
  - **AddModuleData(IChipModuleData)** / **CreateModuleData<T>()**: Допоміжні методи для додавання готового або створення нового екземпляра даних модуля.
  - **IChipModuleData**: Базовий контракт для даних модулів. Реалізації: `ChipMerge2Data`, `ChipGeneratorData`, `ChipContainerData`, `ChipPowerBoosterData`, `ChipEffectsData`, `ChipTapEvolutionData`, `ChipWaitEvolutionData`, `ChipUnlockAreaData`, `ChipResourceData`.
  - **IChipEvolutionProvider**: Поліморфна стратегія вибору наступних чіпів для модулів еволюції та злиття (`ChipMerge2Data`, `ChipTapEvolutionData`, `ChipUnlockAreaData`, `ChipWaitEvolutionData`, `ChipContainerData`, `ChipGeneratorData`) (`[SerializeReference]`). Повертає список `ChipSpawnData` з підтримкою блокерів (`BlockerEffectIds`). Реалізації: `ConstantEvolutionProvider`, `RandomEvolutionProvider`. Для всіх модулів еволюції та `Merge2Module` валідація простору, релокація сусідів і виконання спавну централізовані через `IChipEvolutionService` (`EvolutionExecutionSettings`).
  - **IChipGenerationProvider**: Поліморфна стратегія вибору фішок для генерації в `GeneratorModule` (`ChipGeneratorData`) (`[SerializeReference]`). Повертає список `ChipSpawnData` з підтримкою блокерів (`BlockerEffectIds`). Реалізації: `ConstantGenerationProvider`, `RandomGenerationProvider`, `SequenceGenerationProvider`. Зберігає стан прогресу через `SequenceIndex` у `ChipGeneratorRuntimeData`.

- **Runtime**:
  - **CellPosition**: Поточна позиція фішки на сітці поля (Vector2Int). Оновлюється системою при переміщенні.
  - **RuntimeData** (`IChipRuntimeData`): Поточний стан (див. нижче).
  - **BlockingState** (`ICombinedBlockingState`): Агрегований стан дозволів (наприклад, `CanBeMoved`, `CanBeMergedAsSource`, `CanDestroyEffects`), що визначається активними ефектами.
  - **EffectOfPrioritizingDestroying**: (`IEffect`) посилання на поточний найвищий за пріоритетом ефект, що підлягає руйнуванню при сусідніх взаємодіях.
- **Visual Management**:
  - **SortingLayer** (`IChipSortingLayer`): Керує шарами сортування декількох рендерерів чіпа, забезпечуючи коректне відображення під час руху.
  - **AnimationNode** (`Transform`): Посилання на вузол анімації фішки, куди прикріплюються візуальні ефекти (типу `ParentChipAnimationNode`), що мають рухатися разом із фішкою.
  - **LiftController** (`IChipLiftController`): Об'єкт керування висотою підйому фішки (наприклад, під час перетягування). Отримує посилання через серіалізоване поле `liftControllerRef`.
  - **MaterialController** (`IChipMaterialController`): Об'єкт керування матеріалами та шейдерними параметрами рендерерів фішки через `MaterialPropertyBlock` для збереження динамічного й статичного батчингу. Отримує посилання через серіалізоване поле `materialControllerRef` та ініціалізується в `Chip.Init()` (`MaterialController.Init(this)`).
- **Others**:
  - **LogEnable**: Прапорець для ввімкнення логування подій чіпа в консоль.
- **Effects**: Керується централізованою системою на основі `Dictionary<int, IEffect>` з хеш-ключами від `EffectConsts`.
  Для повного каталогу див. [Visual Effects](../Visuals/Effects.md). Детальніше про логіку блокувань та руйнування див. [Chip Effect Blockers](../Features/ChipEffectBlockers.md).
- **Animations**: Має посилання на `Animator` для відтворення станів (наприклад, `Spawn`, `Merge`, `Generate`, `MoveLocked`, `TapEvolutionSpawn`, `TapEvolutionDestroy`). Виклик `SendTrigger(trigger)` надсилає тригер в `Animator` через `animator.SetTrigger(trigger)` та примусово оновлює перший кадр через `animator.Update(0f)` для уникнення 1-кадрової затримки Mecanim, після чого сповіщає `SortingLayer` та транслює тригер усім активним ефектам чіпа (`NotifyEffectsOnAnimationTrigger`). Підтримує паузу через `PauseAnimator(bool)` на час затримки польоту.

## Effect Management

Базовий клас `Chip` автоматично керує та розсилає сповіщення всім візуальним ефектам через централізовану систему на основі хеш-словника.

### Effect Storage & Access
- **`effects` (Dictionary<int, IEffect>)**: Словник всіх активних ефектів чіпа. Ключі — це хеш-коди з класу `EffectConsts`, що забезпечують типобезпечний доступ без необхідності пошуку по типу.
- **`GetEffect(int effectHash)`**: Отримує ефект за його EffectConsts ключем. Повертає `null` якщо не знайдено:
  ```csharp
  GetEffect(EffectConsts.MoveLocked)?.SendTrigger("MoveLocked", true);
  ```
- **`GetEffect<T>(int effectHash) where T : IEffect`**: Типізований доступ до ефекту з приведенням типу. Часто використовується для спеціалізованих інтерфейсів:
  ```csharp
  var containerEffect = GetEffect<IEffectContainerHint>(EffectConsts.ContainerRequirements);
  containerEffect?.UpdateElements(this, containers, false);
  ```

### Effect Initialization
- **`InitEffects()`**: Віртуальний метод, викликаний з `Init(...)` для ініціалізації всіх ефектів. Базова реалізація:
  1. Отримує конфігурацію `ChipEffectsData` через `Data.GetModuleData<ChipEffectsData>()`
  2. Інстантіює та реєструє `OtherEffects` із `ChipEffectsData` через `AddEffect` (зокрема `CellHighlight`, `MergeAvailable`, `ShadowEffect`, `MergeHint`, `MergeLight` тощо відповідно до префабу та конфігурації фішки)
  3. Ітерує `runtimeData.EffectEnables` — для кожного `EffectId` знаходить конфігурацію в `ChipEffectsData.BlockersDict`, інстантіює префаб і додає та активує ефект через `AddEffect`
  4. Реєструє додаткові ефекти з масиву `extraEffects` (`EffectRef[]`), налаштовані безпосередньо на префабі чіпа

  Цей метод може перекриватися в похідних класах або доповнюватися модулями через публічний метод `AddEffect`.

- **`AddEffect(IEffect effect, int effectHash, bool activate)`**: Додає ефект до словника та опціонально активує його:
  ```csharp
  var effect = InstantiateEffect<IEffect>(data.CellHighlightPrefab);
  AddEffect(effect, EffectConsts.CellHighlight, true);
  ```

### Effect Constants (EffectConsts)
Вся система ефектів використовує централізовані цілочисельні константи, що визначені у [EffectConsts.cs](../../../Features/Effects/Scripts/EffectConsts.cs) (`Expecto.MergeBase.Effects`) та модульних константах із атрибутом `[EffectDefinition]`:
- **Базові ефекти `EffectConsts` (1–10, 12–13)**: `MergeAvailable` (`1`), `CellHighlight` (`2`), `ContainerRequirements` (`3`), `GeneratorCharged` (`4`), `GeneratorCharging` (`5`), `PBoosterConnectorCells` (`6`), `PBoosterJoin` (`7`), `ShadowEffect` (`8`), `MergeLight` (`9`), `MergeHint` (`10`), `GlowEffect` (`12`), `SepiaEffect` (`13`).
- **Модульні ефекти (`MergeCommon`)**: `TapEvolutionEffectConsts.TapHint` (`11`), `LockedAreaEffectConsts.UnlockTapHint` (`14`), `ResourceEffectConsts.ResourceTapHint` (`15`).
- **Blocker-ефекти (`EffectConsts.Blockers`, 101+)**: `BoxEffect` (`101`), `WebEffect` (`102`), `MoveLockedEffect` (`103`), `BoxAndWebEffect` (`104`).
- **Реєстр редактора**: `MergeCore.Editor.EffectRegistry` автоматично збирає всі константи з `[EffectDefinition]` та `[EffectBlockerDefinition]` із усіх збірок.

### Effect Lifecycle
- Всі ефекти, додані до словника `effects`, автоматично отримують сповіщення через методи `OnChangedCell()`, `OnInteractionOverCellChanged()`, `OnInteractionUnderCellChanged()`, а також `OnChipAnimationTrigger(trigger)` при надсиланні анімаційних тригерів через `Chip.SendTrigger`.
- **Effect Destroying**: Ефекти з `DestroyingSettings` підтримують поступове руйнування при сусідніх злиттях (детальніше: [Chip Effect Blockers](../Features/ChipEffectBlockers.md#effect-destroying-system)):
  - `InitDestroyingEffectsData()` сканує ефекти і створює `EffectDestroyingRuntimeData` записи.
  - `UpdatePrioritizingDestroyingEffect()` обирає ефект з найвищим `Priority` як `effectOfPrioritizingDestroying` (доступний через публічну властивість `EffectOfPrioritizingDestroying`).
  - `HandleDestroyingEffects()` перевіряє `BlockingState.CanDestroyEffects` (якщо `false`, руйнування блокується), після чого інкрементує `NeighboringMergeCount` і викликає `TryDestroyEffect`.
  - `RemoveEffect(int effectId)` деактивує ефект, видаляє з словника та `EffectEnables`, прибирає блок з `BlockingState`, обирає наступний пріоритетний ефект, і оновлює візуал.
- Процес знищення чіпа підтримує анімації руйнування та є двохетапним:
  - **`Destroy(ICell mainCell, bool force, ChipAnimatorTrigger destroyTrigger = ChipAnimatorTrigger.Destroy)`**: Ініціює процес знищення.
    1. Перевіряє, чи чіп уже знищується (`IsDestroying`).
    2. Очищує occupancy в `FieldGrid` та `ChipCollections`.
    3. Викликає `ICellSubscriber.OnChipDestroy(mainCell)`.
    4. Якщо `force` є істиною або відсутній `Animator`, викликає `FinishDestroy()` негайно.
    5. Інакше деактивує активні ефекти через `DeactivateAllEffects()` та надсилає вказаний тригер аніматора `destroyTrigger` (наприклад, `ChipAnimatorTrigger.Destroy` чи `ChipAnimatorTrigger.TapEvolutionDestroy`).
  - **`FinishDestroy()`**: Завершує руйнування об'єкта. Може бути викликаний безпосередньо з `Destroy`, або через Unity Animation Event наприкінці анімації руйнування.
    1. Зупиняє активну корутину підйому через `LiftController.StopLiftCoroutine()`.
    2. Викликає `module.DestroyModule()` для кожного зареєстрованого модуля.
    3. Знищує та очищає всі прив'язані ефекти через `RemoveAllEffects()`.
    4. Знищує GameObject чіпа (`OnDestroy` також гарантує виклики `RemoveAllEffects()` та `DestroyModule()`). При форсованому знищенні (`force: true`) приховує `animationNode` і відкладає `Destroy(gameObject)` на 1 кадр через корутину `DeferredDestroyRoutine`, щоб слухачі подій (наприклад, `WaitForChipRemovedNode`) встигли коректно обробити посилання на фішку до її остаточного видалення з пам'яті рушієм.

    Під час деактивації та видалення ефектів перевіряється властивість `IsSkipDestroy`. Якщо вона дорівнює `true`, цей ефект пропускається (наприклад, коли ефект відв'язано за допомогою `SkipDestroy()` і він має дограти анімацію).

## Modular Architecture and Composition (IChipModule)

Починаючи з версії Merge Toolkit, реалізовано перехід від успадкування спеціалізованих чіпів до композиційного підходу. Клас [Chip](../../../Scripts/Chips/Chip.cs) тепер виступає як контейнер (хост), а спеціалізована логіка винесена в окремі модулі, що реалізують інтерфейс [IChipModule](../../../../MergeCore/Scripts/Chips/Modules/IChipModule.cs):
- **`Merge2Module`**: Керує перевіркою сумісності та виконанням злиття двох фішок за конфігурацією `ChipMerge2Data` через `IChipEvolutionService` (збірка `MergeBase.Merge2`, умовний дефайн `MERGE_BASE_MERGE2`).
- **`ContainerModule`**: Керує контейнерами та вимогами заповнення; після заповнення делегує еволюцію в `IChipEvolutionService`.
- **`GeneratorModule`**: Керує логікою генерації, підсиленням швидкості та еволюцією після завершення циклів через `IChipEvolutionService`.
- **`PowerBoosterModule`**: Керує логікою підсилювачів та зв'язками з цілями.
- **`WaitEvolutionModule`**: Керує автоматичною еволюцією чіпа з часом через `IChipEvolutionService`, відстежуючи час очікування.
- **`TapEvolutionModule`**: Керує еволюцією чіпа при натисканні (тапі) через `IChipEvolutionService` за допомогою стратегій `IChipEvolutionProvider`.
- **`UnlockAreaModule`**: Керує послідовним розблокуванням зон `LockedArea` при натисканні (тапі) з налаштовуваними часовими затримками між кроками (`UnlockAreaStep`) та делегує еволюцію в `IChipEvolutionService`.
- **`ResourceModule`**: Керує фішками ресурсів (`MergeCommon.Resources`), миттєво зараховуючи налаштовану кількість ресурсу по тапу з відкладенням візуального оновлення HUD та `FinishDestroy` на час `Delay` або польоту через Visual Scripting.
- **`PauseAnimationOnDelay`**: Прапорець у `ChipFlightSettings`, що заморожує виконання анімації чіпа через `PauseAnimator(true)` під час активності затримки польоту (`flightDelay`).

### RequireModuleData Attribute
Для декларативного зв'язування компонентів `IChipModule` з їх конфігураційними даними використовується атрибут `[RequireModuleData(Type moduleDataType)]` ([RequireModuleDataAttribute.cs](../../../../MergeCore/Scripts/Attributes/RequireModuleDataAttribute.cs)):
- **Призначення**: Застосовується до класів модулів для вказівки типу даних конфігурації, який модуль вимагає в `ChipData.moduleDatas` (наприклад, `[RequireModuleData(typeof(ChipGeneratorData))]`).
- **Валідація в редакторі**: Використовується `MergeToolkitWindow` для відображення попередження (`HelpBox`), якщо на зв'язаному префабі фішки присутній модуль, але відповідний конфігураційний блок відсутній у списку `moduleDatas` асета `ChipData`.

### Lifecycle Delegation to Modules
Клас `Chip` під час `Init` кешує всі компоненти `IChipModule` на своєму GameObject (`modules = GetComponents<IChipModule>()`), надає до них доступ через `GetModules()` і делегує їм виклики у ключових точках життєвого циклу:
- **`Init`**: Ініціалізація кожного модуля з передачею посилань на `IChip`, `IChipData` та `IChipRuntimeData`.
- **`InitRuntimeData`**: Реєстрація спеціалізованих даних стану в модулях (`InitRuntimeData(IChipData, IChipRuntimeData)`).
- **`OnTap`**: Передача події тапу користувача.
- **`OnDragStart`, `OnDrag`, `OnDragEnd`**: Передача подій перетягування.
- **`OnChangedCell`**: Передача подій зміни поточної клітинки на полі.
- **`CanInteract(sourceCell, targetCell)`**: Опитує підключені модулі у порядку компонентів; повертає `true`, якщо хоча б один модуль може обробити взаємодію.
- **`OnInteract(sourceCell, targetCell, out result)`**: Виконує взаємодію через перший модуль у порядку компонентів, для якого `CanInteract` та `OnInteract` повертають `true`.
- **`CanFinishDestroy`**: Перевірка готовності модулів до завершення знищення чіпа. Якщо хоча б один модуль повертає `false`, `FinishDestroy` відкладається (`isFinishDestroyPending = true`). При `force: true` перевірка пропускається.
- **`FinishDestroy`**: Очищення ресурсів модуля перед повним видаленням GameObject чіпа (метод `DestroyModule`).

### Module Effects Management
Методи `AddEffect` та `RemoveEffect` класу `Chip` тепер мають область видимості `public virtual` (замість `protected virtual`), що дозволяє модулям керувати власними ефектами.
- При виклику `UpdateVisual` на чіпі, він додатково викликає `module.UpdateVisual()` для кожного зареєстрованого модуля.
- При видаленні ефекту через `RemoveEffect` викликається `module.OnEffectRemoved(effectId)`.

### Module Runtime Data (IChipModuleRuntimeData)
Клас `ChipRuntimeData` зберігає поточний стан фішки та містить список поліморфних даних:
- **`EffectEnables`** (`List<int>`): Список ідентифікаторів активних ефектів-блокерів для збереження та завантаження стану.
- **`EffectDestroyingData`** (`Dictionary<int, EffectDestroyingRuntimeData>`): Відстеження прогресу руйнування ефектів при сусідніх злиттях.
- **`moduleRuntimeDatas`** (`List<IChipModuleRuntimeData>` з атрибутом `[SerializeReference]`): Список рантайм-даних для модулів.
- **`GetModuleRuntimeData<T>()`**: Допоміжний метод для отримання конкретного типу даних стану для модуля (наприклад, `ChipGeneratorRuntimeData` або `ChipContainerRuntimeData`).

### Movement State Management
Система розрізняє **стан перетягування користувачем** та **візуальний стан переміщення**:

#### User Drag State
- **`SetDragging(bool)`**: Встановлює стан перетягування користувачем. Викликається `DraggableChipLogic` при початку/завершенні перетягування. Автоматично викликає `SetMoving(true)` при необхідності.
- **`IsDragging()`**: Перевіряє, чи перетягується чіп користувачем. Відстежує саме взаємодію з користувачем, а не лише візуальне переміщення.

#### Visual Movement State
- **`SetMoving(bool)`**: Керує візуальним станом переміщення.
  - Оновлює стан `IChipSortingLayer` (`SetMoving(value)`) для коригування шарів сортування рендерерів на величину `MovingOrderOffset` (під час руху зміщення руху має пріоритет над ефектами).
  - Сповіщає всі ефекти через метод `OnMovingStateChanged(chip, isMoving)`.
  - На старті руху (`true`) додає в `IChipChangeNotifier` тимчасову подію `NewChip=null` для поточної клітинки, щоб observer-системи одразу відреагували на "тимчасовий вихід" чіпа; при завершенні (`false`) викликає `UpdateVisual()`.
- **`IsMoving()`**: Перевіряє візуальний стан переміщення. Повертає `true` як для перетягування користувачем, так і для системного переміщення.

### Sorting Layer and Visual Depth Management
Компонент `ChipSortingLayer` ([ChipSortingLayer.cs](../../../Scripts/Chips/Components/ChipSortingLayer.cs)), що реалізує контракт `IChipSortingLayer` ([IChipSortingLayer.cs](../../../../MergeCore/Scripts/Chips/Components/IChipSortingLayer.cs)), керує порядком сортування (`sortingOrder`) усіх рендерерів чіпа. Він гарантує збереження відносного порядку глибини між різними спрайтами однієї фішки при змінах висоти, руху, активних ефектів, анімацій або ручних оверрайдів.

#### Initialization and Base Order Caching
- При виклику `Chip.Init` викликається `sortingLayer.Init()`.
- Кешуються вихідні значення `CachedOrder` для кожного рендерера зі списку `SortingLayers` (`List<SortingLayerData>`).
- Заповнюються словники швидкого пошуку зсувів для активних ефектів (`effectOffsets`) та анімаційних тригерів (`animationOffsets`).
- Скидаються будь-які активні корутини анімацій, анімаційний оффсет та прапорець оверрайду (`sortingOrderOverride = null`).

#### Dynamic Sorting Layer Registration
Компонент підтримує динамічну реєстрацію додаткових спрайт-рендерерів (наприклад, візуальних елементів ефектів чи додаткових шарів), які з'являються під час життєвого циклу:
- **`AddSortingLayer(SpriteRenderer renderer)`**: Додає `SpriteRenderer` до керованого списку `SortingLayers`, кешує його поточний `sortingOrder` у `CachedOrder` і миттєво синхронізує його порядок з поточним активним зсувом сортування фішки. Ігнорує дублікати та `null`.
- **`RemoveSortingLayer(SpriteRenderer renderer)`**: Видаляє `SpriteRenderer` зі списку керованих рендерерів та повертає його `sortingOrder` до початкового збереженого значення `CachedOrder`. Безпечний до `null`.

#### Movement Sorting
- **`MovingOrderOffset`** (за замовчуванням `110`): однаковий зсув, що додається до `CachedOrder` усіх рендерерів під час переміщення фішки (`isMoving == true`).

#### Effects Sorting
- **`EffectsSortingData`** (`EffectSortingData[]`): конфігурація зсувів для конкретних ефектів (`[EffectSelector] EffectId` та `AdditionalOrder`).
- При активації ефекту (`Effect.Activate`) викликається `SetEffectActive(effectId, true)`, при деактивації — `SetEffectActive(effectId, false)`. Якщо активні кілька ефектів, використовується зсув останнього зареєстрованого ефекту.

#### Animation Sorting (AnimationsSortingData)
Функціонал **Animation Sorting** забезпечує динамічне тимчасове підвищення шару сортування фішки під час виконання конкретних анімацій (наприклад, під час спавну, підйому, зарядки або спеціальних дій), щоб фішка візуально перекривала сусідні елементи поля на час програвання кліпу.
- **Структура `AnimationSortingData`**:
  - `string TriggerName`: назва тригера / стану в `Animator`.
  - `int AdditionalOrder`: додатковий зсув сортування, який додається до базового порядку всіх рендерерів на час анімації.
- **Механізм роботи (`OnAnimationTrigger`)**:
  1. Коли `Chip.SendTrigger(trigger)` надсилає тригер в `Animator`, він автоматично сповіщає `sortingLayer?.OnAnimationTrigger(trigger)` та викликає `NotifyEffectsOnAnimationTrigger(trigger)` для трансляції тригера активним ефектам.
  2. Якщо для `trigger` налаштовано зсув у `AnimationsSortingData`:
     - Негайно зупиняється будь-яка попередня активна корутина анімаційного сортування та скидається попередній оффсет.
     - Компонент автоматично визначає точну тривалість анімації (`duration`): перевіряє поточний стан `animator.GetCurrentAnimatorStateInfo(0)` та наступний стан `animator.GetNextAnimatorStateInfo(0)`, знаходить стан з іменем `triggerName` і зчитує `state.length`.
     - Застосовує `currentAnimationOffset = offset` та перераховує сортінг усіх рендерерів фішки.
     - Запускає корутину `AnimationSortingCoroutine(duration)`.
  3. По закінченню тривалості анімації корутина скидає `currentAnimationOffset = 0`, деактивує анімаційний стан і автоматично повертає сортінг рендерерів до базового рівня.
- **Переривання та безпека (Interruption & Safety)**:
  - Будь-який наступний виклик `OnAnimationTrigger` (навіть для тригера без налаштованого зсуву) негайно зупиняє поточну корутину анімаційного сортингу та скидає або замінює анімаційний зсув.
  - При деактивації об'єкта (`OnDisable`) активна корутина зупиняється, а анімаційний зсув скидається.

#### Manual Sorting Override
- **`SetSortingOrderOverride(int offset)`**: дозволяє примусово встановити довільний зсув сортування для фішки (наприклад, при показі в модальних діалогах, фокусуванні в туторіалі або спеціальних катсценах).
- **`ClearSortingOrderOverride()`**: скидає примусовий оверрайд та перераховує сортінг згідно з поточними динамічними станами.
- **Властивості стану**: `IsSortingOrderOverridden` (`bool`) та `SortingOrderOverride` (`int?`).

#### Priority Hierarchy
При одночасній наявності декількох факторів застосовується сувора ієрархія пріоритетів:
```
sortingOrderOverride > isMoving > activeEffects > animationOffset > baseOrder
```
1. **`sortingOrderOverride`**: має абсолютний найвищий пріоритет. Якщо задано, перекриває рух, ефекти та анімації.
2. **`isMoving` (`MovingOrderOffset`)**: діє під час перетягування або польоту фішки, перекриває активні ефекти та анімаційні зсуви.
3. **`activeEffects` (`EffectsSortingData`)**: діє при спокої фішки за наявності активних візуальних ефектів зі зсувом сортування.
4. **`animationOffset` (`AnimationsSortingData`)**: діє, коли фішка не рухається, немає оверрайду та активних ефектів зі зсувом.
5. **Базовий порядок (`baseOrder`)**: відновлює вихідні `CachedOrder` рендерерів, коли всі вищезазначені стани неактивні.

#### Spawning State
- **`IsSpawning`**: Властивість, що перевіряє, чи знаходиться фішка у процесі програвання анімації спавну (`Spawn`, `TapEvolutionSpawn`, `WaitEvolutionSpawn`, `EvolutionSpawn`).

#### Chip Lift Management
Висота підйому фішки над полем делегується окремому компоненту `IChipLiftController`:
- При початку перетягування у `DraggableChipLogic` викликається `Chip.LiftController?.StartFastLiftHeight()`, що плавно піднімає фішку.
- При завершенні перетягування викликається `Chip.LiftController?.StopLiftCoroutine()`.
- Під час польоту фішки (наприклад, snap back або релокація) висота підйому розраховується в `ChipFlyAnimation` і передається напряму: `chip.LiftController.LiftHeight = height`.
- Зміна висоти підйому автоматично транслюється ефекту тіні через метод `IShadowEffect.OnHeightChanged(height)`.

##### Blending Lift Height into Flight Animation
Коли фішка починає летіти, її поточна висота підйому (`chip.LiftController?.LiftHeight ?? 0f`) передається у `ChipFlyAnimation.StartAnimation` як параметр `initialLiftHeight`. Це забезпечує плавний перехід між висотою, на яку фішку підняв гравець під час drag, і дуговою траєкторією польоту:
- **Linear**: висота плавно зменшується від `initialLiftHeight` до `0` через `Mathf.Lerp`.
- **ArcBounce / HalfArcHalfBounce / HalfArc**: у фазі дуги поточна висота = `Mathf.Max(arcCurve, fadeLine)`, де `fadeLine = Mathf.Lerp(initialLiftHeight, 0f, tArc)`. Це не дає фішці "провалитися" нижче вихідного підйому.

Якщо фішка не була підняти (наприклад, при автоматичній релокації), `initialLiftHeight = 0f` і поведінка не відрізняється від базової.

### Flight Settings
Кожен чіп містить налаштування польоту `FlightSettings` типу `ChipFlightSettings` (структура), що визначає параметри переміщення фішки по сітці поля:
- **`Duration`**: Тривалість польоту в секундах.
- **`FlightDelay`**: Затримка перед початком польоту.
- **`Type`**: Тип траєкторії польоту (`FlightType`):
  - `Linear` — лінійний рух.
  - `ArcBounce` — параболічний рух із відскоками при приземленні (за замовчуванням).
  - `HalfArcHalfBounce` — рух з меншою висотою дуги та меншим відскоком (наприклад, при звичайному переміщенні або зміні місць).
  - `HalfArc` — рух по низькій дузі без відскоків.
- **`PauseAnimationOnDelay`**: Вказує, чи потрібно призупиняти аніматор чіпа під час затримки перед початком польоту.
- **`SetFlightSettings(ChipFlightSettings settings)`**: Оновлює налаштування польоту для наступного переміщення чіпа.

### Other Methods
- **`OnDraggingChipWithMoveLocked()`**: Віртуальний метод, що викликається при спробі перетягнути заблокований чіп. Спочатку намагається відправити тригер `"MoveLocked"` у `effectOfPrioritizingDestroying` (ефект з найвищим пріоритетом руйнування); якщо його немає — у ефект з ключем `EffectConsts.Blockers.MoveLockedEffect`. Використовує `allowRepeat=true` для забезпечення візуального відгуку на кожну спробу.

### Merge System
Реалізує логіку сумісності та процес злиття двох фішок через модуль `Merge2Module` (`IChipModule`) і конфігурацію `ChipMerge2Data` (`IChipEvolutionProvider`) з делегуванням планування, релокації сусідів і спавну результатів у `IChipEvolutionService`.
Для повного опису (CanInteract, OnInteract, Weighted Random через `RandomEvolutionProvider`, мульти-спавн, Relocation) див. [Merge2Module](Merge2Module.md).

