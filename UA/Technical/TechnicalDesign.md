# Technical Design

[← На Головну](../Main.md)


Архітектура побудована на принципах модульності, Dependency Injection та чіткого розділення відповідальності між рівнем контрактів (`MergeCore`) і рівнем реалізацій (`MergeBase` та модулі).

## Assembly Architecture
Проєкт розділено на кілька ізольованих збірок (Assembly Definitions) для зменшення зв'язності та можливості розширення модулями без циклічних залежностей:
- **`MergeCore` (`Assets/Expecto/MergeCore/Scripts`) та `MergeCore.Editor` (`Assets/Expecto/MergeCore/Editor`)**: Чисті інтерфейси, контракти, атрибути та легковагові структури ядра без прив'язки до конкретних реалізацій. Містить інтерфейси даних (`IChipData`, `IChipDataCollection`, `IChipRuntimeData`, `IFieldData`, `IFieldModuleData`, `CellData`, `ChipSpawnData`), контракти фішки та модулів (`IChip`, `IChipModule`, `IChipModuleData`, `IChipModuleRuntimeData`), контракти ефектів і блокувань (`IEffect`, `ISubEffect`, `ISubEffectOwner`, `IChargingEffect`, `IEffectHint`, `IEffectMergeLight`, `IShadowEffect`, `ICombinedBlockingState`, `IEffectBlockingSettings`, `IEffectDestroyingSettings`, `EffectDestroyingRuntimeData`), структури переміщення (`ChipMoveAction`, `ChipFlightSettings`, `DragInteractionResult`), налаштування (`IMergeProjectSettings`, `ITestSettings`), усі `VContainer`-інтерфейси (`MergeCore/Scripts/VContainer/*`), атрибути (`[EffectDefinition]`, `[EffectBlockerDefinition]`, `[EffectSelector]`, `[EffectBlockerSelector]`, `[ChipSelector]`, `[RequireModuleData]`) та редакторський реєстр ефектів `MergeCore.Editor.EffectRegistry`.
- **`MergeBase.Effects` (`Assets/Expecto/MergeBase/Features/Effects/Scripts`, простір імен `Expecto.MergeBase.Effects`)**: Реалізація базової системи ефектів на базі контрактів `MergeCore` (`Effect`, `SubEffect`, `EffectConsts`, `EffectBlockingSettings`, `CombinedBlockingState`, `EffectDestroyingSettings`, `CellHighlightEffect`, `ChargingEffect`, `ChipMaterialEffect`, `HintEffect`, `MergeHintEffect`, `MergeLightEffect`, `SepiaEffect`, `ShadowEffect`). Залежить лише від `MergeCore`, що дозволяє модулям (напр. `MergeBase.Merge2`) наслідуватися від `Effect` без залежності від `MergeBase`.
- **`MergeBase.CellSubscriber` (`Assets/Expecto/MergeBase/Features/CellSubscriber/Scripts`, простір імен `Expecto.MergeBase.CellSubscriber`)**: Реалізація системи спостереження за сусідніми клітинками на базі контрактів `MergeCore` (`CellSubscriber`, `CellObserverManager`, `DeferredChipChangeNotifier`). Залежить лише від `MergeCore`, що дозволяє модулям (зокрема `MergeBase.PowerBooster`) наслідуватися від `CellSubscriber` без залежності від `MergeBase`.
- **`MergeBase` (`Assets/Expecto/MergeBase/Scripts`) та `MergeBase.Editor` (`Assets/Expecto/MergeBase/Editor`)**: Базова реалізація контрактів `MergeCore` (`Chip`, `ChipData`, `ChipDataCollection`, `ChipRuntimeData`, `FieldData`, `FieldGrid`, `ChipFactory`, `ChipMovingLogic`, `FreeCellFinder`, `ChipEvolutionService`, `ChipCollections`, `HintService`, `InputManager`, `FieldEventHandler`, `MergeEventHandler`, `MergeProjectSettings`, `MergeTemplateSettings`, `IMergeTemplateSettings`, `LevelEditorWindow`, `MergeToolkitWindow`, `NewMergeProjectWindow`).
- **Модулі `MergeBase.*` (`ChipModules/`, `FieldModules/`)**: Опційні модулі з власними збірками й умовними дефайнами (`MergeBase.Merge2`, `MergeBase.Container`, `MergeBase.Generator`, `MergeBase.Generator.VScripting`, `MergeBase.PowerBooster`, `MergeBase.VisualField`).
- **`MergeCommon` та `MergeClassic`**: Повторно використовувані ігрові модулі (`TapEvolution`, `WaitEvolution`, `LockedArea`, `Resources` зі збірками `MergeCommon.Resources` / `MergeCommon.Resources.Editor` / `MergeCommon.Resources.VScripting`, `VScripting`) та готова 2D-реалізація класичної сцени (`MergeClassicLifetimeScope`, `MergeClassicInitializer`, `FieldInitializeCommand`, `EnergyGenerationAccessService`).

## Dependency Injection (VContainer)
Ми використовуємо **VContainer** для керування залежностями.
- **LifetimeScope**: `MergeClassicLifetimeScope` та `IsoMergeLifetimeScope` реалізують інтерфейс `IMergeLifetimeScope` і є точками конфігурації для відповідних сцен MergeClassic та IsoMerge. Тут реєструються дані рівня (`IFieldData` / `FieldData`, `IChipDataCollection` / `ChipDataCollection`), конфігурація ресурсів (`ResourcesConfig`), а також визначається тип клітинки (`CellType`). `FieldData` може бути призначено динамічно (наприклад, у тестах).
- **Initialization**: `MergeClassicInitializer` та `IsoMergeInitializer` виступають як Entry Point. Вони отримують через конструктор ключові інтерфейси (`IFieldGrid`, `IFieldEventHandler`, `IChipFactory`, `IInputManager`) та ініціалізують поле через послідовність викликів `IFieldInitializeCommand` (`CreateField<Cell>()` або `CreateField<IsoCell>()`, `lockedAreaManager.Initialize()`, `CreateLevelVisual()`, `CreateVScripting()`, `CreateHud()`, `LoadChips()`, `InitCamera()`).
- **Component Injection**: Всі ігрові сервіси та логічні класи отримують залежності через `[Inject]` або конструктор.

## Core Interfaces & Implementations
Основні абстракції системи (папка `MergeCore/Scripts/VContainer` та базові контракти `MergeCore`) та їх реалізації:

### Grid & Data
- **`ICell`** -> `Cell`, `BlockedCell`
  - **Призначення**: Абстракція ігрової клітинки.
  - **Відповідальність**: Надання координат (`CellPosition`), доступ до розміщеного чіпа та управління візуальним станом (наприклад, підсвітка). Дозволяє реалізувати різні типи полів (прямокутні, ізометричні тощо), не змінюючи логіку ядра.

- **`IFieldData`** -> `FieldData` (`MergeCore/Scripts/Field/Data/IFieldData.cs`)
  - **Призначення**: Контракт конфігурації рівня/поля (`FieldSize`, `Cells`, `ChipDataCollection`, `BlockedCells`, `ModuleDatas`), що дозволяє модулям і редактору працювати з полем без прив'язки до `ScriptableObject`-реалізації `MergeBase.FieldData`.

- **`IChipData` / `IChipDataCollection` / `IChipRuntimeData`** -> `ChipData`, `ChipDataCollection`, `ChipRuntimeData` (`MergeCore/Scripts/Chips/Data/`)
  - **Призначення**: Контракти статичної конфігурації фішки (`PrefabLink`, `Size`, `ModuleDatas`, `Clone`), каталогу фішок (`GetChipData(string)`) та рантайм-стану (`EffectEnables`, `EffectDestroyingData`, `ModuleRuntimeDatas`).

- **`IMergeProjectSettings` / `ITestSettings`** -> `MergeProjectSettings`, `TestSettings` (`MergeCore/Scripts/Settings/`)
  - **Призначення**: Контракти налаштувань проєкту (`ChipDataBase`, `DefaultModuleDatas`, шляхи шаблонів) та конфігурації інтеграційних тестів (`TestScenePrefab`, `DebugModeNotFinished`).

- **`IFieldGrid`** -> `FieldGrid`
  - **Призначення**: Управління станом сітки (2D масив `ICell`).
  - **Відповідальність**: Динамічне створення комірок через `CreateCells<TCell>(IFieldData)` (`AddComponent<TCell>()` із VContainer-ін'єкцією замість інстанціювання префабу, та `BlockedCell` для заблокованих клітинок), валідація координат, перевірка заблокованих зон (`HasBlockedCells`), низькорівневі операції розміщення чіпів (`SetChipInCell`), надання посилання на кореневий `Transform` сітки (`transform`), обчислення світових координат клітини чи чіпа (`GetCellWorldPosition`) з урахуванням розміру фішки та якоря `MainCell`, а також отримання клітинок прямокутної області (`GetCells`) у списки або хеш-сети без зайвих алокацій.
  - **Деталь `SetChipInCell`**: При встановленні чіпа `FieldGrid` призначає `chip.CellPosition` до `IChipChangeNotifier.Enqueue(...)`, щоб підписники отримували подію вже з актуальними координатами. При очищенні спочатку скидає occupancy (`ClearCells`), потім enqueue події `oldChip -> null`.

- **`IMergeLifetimeScope`** (Інтерфейс)
  - **Призначення**: Уніфікований доступ до конфігурації LifetimeScope в MergeClassic та IsoMerge.
  - **Відповідальність**: Дозволяє Editor- та Runtime-інструментам динамічно зчитувати та записувати `IFieldData`, отримувати тип клітинки `CellType`, безпечно перевіряти життєздатність об'єкта та позначати його як змінений через `UnityObject` (`UnityEngine.Object`), а також отримувати доступ до контейнера `IObjectResolver` без жорсткої залежності від конкретної реалізації LifetimeScope.

- **`IFieldInitializeCommand`** -> `FieldInitializeCommand`
  - **Призначення**: Команда ініціалізації рівня.
  - **Відповідальність**: Створення логічної сітки клітинок (`CreateField<TCell>()` → `fieldGrid.CreateCells<TCell>()`), створення візуальної сітки (`CreateLevelVisual`), інстанціювання префабу Visual Scripting (`CreateVScripting`), інстанціювання й реєстрація HUD (`CreateHud` із `ResourcesHudFieldData` у `IResourceHudProvider`), завантаження початкових чіпів (`LoadChips`) та ініціалізація камери (`InitCamera`). Отримує `IFieldData`, `IChipDataCollection`, `IMergeCamera`, а за наявності `MERGE_COMMON_RESOURCES` — `IResourceService` та `IResourceHudProvider` через Injection.

- **`IChipChangeNotifier`** -> `DeferredChipChangeNotifier`
  - **Призначення**: Агрегація змін клітинок (реалізацій `ICell`) протягом кадру та єдиний `Flush` у `LateUpdate`.
  - **Відповідальність**: `FieldGrid` додає події через `Enqueue`, `FieldEventHandler` викликає `Flush`, а підписники отримують консистентний набір `ChipChangedEvent`.
  - **Деталі**: [Cell Observer System](../Features/CellObserverSystem.md).

- **`ICellSubscriber`** -> `CellSubscriber`, `PowerBoosterCellSubscriber`
  - **Призначення**: Контракт для компонентів, що реагують на зміни в сусідніх клітинках (`ICell`).
  - **Відповідальність**: `OnChipChangedCell` перев'язує підписки після переміщення, `OnChipDestroy` виконує cleanup перед знищенням чіпа, `OnObservedCellChipChanged` обробляє батч-події через [Cell Observer System](../Features/CellObserverSystem.md).

- **`ILockedAreaManager`** -> `LockedAreaManager`
  - **Призначення**: Управління станом заблокованих ділянок на рівні.
  - **Відповідальність**: Ініціалізація заблокованих ділянок, блокування комірок, реєстрація візуальних ефектів, розблокування ділянок та спавн відкладених фішок. Детально описано у [Locked Areas](../../../../MergeCommon/Docs/UA/Features/LockedAreas.md).

- **`IChipCollections`** -> `ChipCollections`
  - **Призначення**: Централізований реєстр усіх активних фішок на полі, згрупованих за `IChipData`, а також надання високопродуктивних відфільтрованих індексів, точки розширення для модульних колекцій та агрегованого збору цілей підказок.
  - **Відповідальність**: Збереження `AllChipsByData`, а також підтримка актуальності словника `MovableChipsByData` (рухомі фішки з незаблокованими клітинками). Оновлюється при створенні/знищенні фішок та через події зміни блокувань (`OnChipBlockingChanged`). Дозволяє модулям реєструвати власні обробники подій (`RegisterHandler` / `UnregisterHandler` для `IChipCollectionHandler`) та кастомні колекції (`RegisterCollection` / `UnregisterCollection`). Надає методи `GetCollection(ChipCollectionType)` та `GetCollection(IChipData, ChipCollectionType)` для отримання відфільтрованих списків за `ChipCollectionType` enum (`All`, `Movable` або зареєстровані модулями типи, наприклад `Mergeable`, `Fillable`), а також `CollectHintTargets(IChip draggedChip, ICollection<IChip> targets)` для збору цілей підказок з усіх зареєстрованих обробників.

- **`IChipCollectionHandler`** -> `Merge2CollectionHandler` (у збірці `MergeBase.Merge2`), `ContainerCollectionHandler` (у збірці `MergeBase.Container`)
  - **Призначення**: Точка розширення `ChipCollections` для супроводження модульних колекцій фішок і пошуку цілей підказок без прямих залежностей ядра (`MergeCore` / `MergeBase`) від конкретних модулів.
  - **Відповідальність**: Реалізує синхронні колбеки життєвого циклу `OnChipAdded`, `OnChipRemoved`, `OnChipBlockingChanged` та опціональний метод `CollectHintTargets(IChip draggedChip, ICollection<IChip> targets)`. `Merge2CollectionHandler` підтримує `MergeableChipsByData` (`ChipCollectionType.Mergeable`), а `ContainerCollectionHandler` підтримує `FillableChipsByData` (`ChipCollectionType.Fillable`).

### Logic & Interaction
- **`IInputManager`** -> `InputManager`
  - **Призначення**: Абстракція системи вводу для Dependency Injection.
  - **Відповідальність**: Визначення подій вводу (OnTap, OnDragStart, OnDrag, OnDragEnd), надання джерела екшенів `ClickAction` та методу `Init()`, а також методів симуляції для тестування. Реалізація `InputManager` обробляє Unity Input System та трансформує події вводу в C# події.

- **`IFieldEventHandler`** -> `FieldEventHandler`
  - **Призначення**: Точка входу для подій системи вводу.
  - **Відповідальність**: Обробка Tap/Drag подій, координація взаємодії між IInputManager та логікою поля.

- **`IFreeCellFinder`** -> `FreeCellFinder`
  - **Призначення**: Алгоритмічний пошук вільного місця.
  - **Відповідальність**: Знаходження найближчої вільної комірки (спіральний пошук) для спавну або переміщення чіпів через `FindNearestFreeCell`. Підтримує режим `onlyAround` для обмеження пошуку тільки сусідніми комірками, а також атомарний батч-пошук вільних комірок для декількох чіпів через `FindFreeCellsForChips` без додаткових GC-алокацій із підтримкою списку клітинок, які будуть звільнені (`cellsToFree`).

- **`IChipEvolutionService`** -> `ChipEvolutionService`
  - **Призначення**: Централізований фасад для валідації та виконання еволюції фішок.
  - **Відповідальність**: Координує уніфікований двоетапний пайплайн еволюції для всіх чіп-модулів (`Merge2Module`, `TapEvolutionModule`, `UnlockAreaModule`, `WaitEvolutionModule`, `ContainerModule`, `GeneratorModule`) через двох внутрішніх колабораторів без додаткових DI-реєстрацій: `ChipEvolutionPlanner` (резолв `ChipSpawnData`, fast-path пошук через `IFreeCellFinder`, делегування `ClampCellToField` та `TryResolveCellPosition` у `IChipMovingLogic` при збільшенні розміру/зсуві/перетині з `cellsToExclude`, атомарний пошук місць для додаткових фішок з урахуванням `cellsToFree`, формування `EvolutionPlan`) та `ChipEvolutionExecutor` (знищення батьківського чіпа, передача `PlannedRelocations` у `IChipMovingLogic.ChipsRelocate`, уніфікований спавн основного та додаткових чіпів через `ResolveSpawnParameters`, активація `IEffectMergeLight` і `Confirm()`). Метод `CanEvolve` приймає `bool notifyNotEnoughSpace` замість повного `EvolutionExecutionSettings` і при нестачі місця викликає `RaiseNotEnoughSpaceForEvolution`, а `Evolve` використовує груповані налаштування `EvolutionExecutionSettings` (`Triggers`, `SpawnFlight`, `Behavior`).

- **`IChipEvolutionProvider`** (Інтерфейс)
  - **Призначення**: Стратегія вибору конфігурацій наступних фішок при еволюції.
  - **Відповідальність**: Поліморфна серіалізація через `[SerializeReference]`. Реалізації: `ConstantEvolutionProvider` (повертає фіксований список `ChipSpawnData`), `RandomEvolutionProvider` (зважений вибір серед дочірніх провайдерів із нульовими алокаціями при тапах завдяки попередньому розрахунку загальної ваги в `Init()`). Методи: `Init()`, `GetEvolutionChips()`, `Confirm()`, властивість `LastResult`.

- **`IChipGenerationProvider`** (Інтерфейс)
  - **Призначення**: Стратегія вибору конфігурацій фішок для створення генератором (`GeneratorModule`).
  - **Відповідальність**: Поліморфна серіалізація через `[SerializeReference]`. Реалізації: `ConstantGenerationProvider` (фіксований список `ChipSpawnData`), `RandomGenerationProvider` (зважений вибір серед дочірніх провайдерів із нульовими алокаціями при тапах), `SequenceGenerationProvider` (циклічне послідовне перемикання кроків на основі `SequenceIndex` з `ChipGeneratorRuntimeData`). Методи: `Init()`, `GetGenerationChips(runtimeData)`, `Confirm(runtimeData)`, властивість `LastResult`.

- **`IChipMovingLogic`** -> `ChipMovingLogic`
  - **Призначення**: Комплексна логіка переміщення та позиціювання з релокацією.
  - **Відповідальність**: Валідація переміщень, обробка колізій, обмеження координат у межах сітки (`ClampCellToField`), підбір найближчої позиції з мінімальною кількістю релокацій сусідів (`TryResolveCellPosition`) та виконання переміщень. Метод валідації `CanChipMoving` підтримує параметр ліміту релокацій (`maxRelocations`) для раннього відсікання зайвих перевірок, набір заборонених клітинок `cellsToExclude` і використовує перевикористовувані внутрішні буфери (повертаючи `null`, коли релокації не потрібні). Методи переміщення (`ChipMoving`, `ChipsRelocate`) приймають `IReadOnlyList<ChipMoveAction>` та `ChipFlightSettings` для налаштування траєкторії і тривалості польоту фішок.

- **`IPowerBoosterTarget`** -> `GeneratorModule`, `WaitEvolutionModule` (через partial-реалізації під дефайном `MERGE_BASE_POWER_BOOSTER`)
  - **Призначення**: Контракт для модулів фішок, швидкість роботи яких може бути посилена через `PowerBoosterModule` (збірка `MergeBase.PowerBooster`, простір імен `Expecto.MergeBase.PowerBooster`).
  - **Відповідальність**: Зберігання набору активних бустерів, реалізація apply/remove впливу, надання `JoinPoints` для join-візуалізації, експорт `BlockingState` для перевірки `CanReceiveModifiers`, та `NotifyEffectRemoved(int)` для сповіщення бустерів про зміни блокуючих ефектів.

- **`IChip`** -> `Chip`
  - **Призначення**: Контракт екземпляра фішки на ігровому полі.
  - **Відповідальність**: Надає доступ до даних (`Data`, `RuntimeData`), модулів (`GetModule<T>`), ефектів, взаємодій (`OnTap`, `OnDrag*`, `CanInteract`, `OnInteract`), блокувань (`BlockingState`), анімації (`SendTrigger(ChipAnimatorTrigger)`), стандартних `MonoBehaviour`-посилань (`transform`, `gameObject`, `name`, `GetComponent`, `TryGetComponent`) та `IsDestroyed`.

- **`IChipFactory`** -> `ChipFactory`
  - **Призначення**: Контракт фабрики спавну й початкового налаштування фішок на полі.

- **`IChipFinder`** -> `NeighborChipFinder`
  - **Призначення**: Пошук сусідніх чіпів навколо клітинки з урахуванням розміру чіпа.
  - **Відповідальність**: Allocation-free ітерація по 4 границях bounding box чіпа, збір унікальних сусідів через `HashSet<IChip>`. Використовується `DraggableChipLogic` для `NotifyNeighborsOfInteraction`.

- **`IInputBlocker`** -> `TutorialInputBlocker` (через `ITutorialInputBlocker` у збірці `MergeCommon.VScripting`)
  - **Призначення**: Контракт лише для читання (`MergeCore/Scripts/VContainer/Input/IInputBlocker.cs`), що обмежує тап і перетягування на полі під час активних сценаріїв або туторіалів.
  - **Відповідальність**: Надає властивості `IsBlocked`, `AllowedStart`, `AllowedEnd` та `IsTapMode`. Інжектується в `FieldEventHandler` та `DraggableChipLogic` для фільтрації допустимого вводу без залежності `MergeBase` від модулів туторіалу.

- **`IHintService`** -> `HintService`
  - **Призначення**: Централізований сервіс керування відображенням візуальних підказок (`MergeCore/Scripts/VContainer/Chips/IHintService.cs`).
  - **Відповідальність**: Підтримує набір активних джерел пригнічення (`AddSuppressor` / `RemoveSuppressor`) та надає метод `CanShowHint()`. Інжектується в `HintEffect`, `ContainerHintEffect` та `TutorialManager`, щоб приховувати підказки під час активного туторіала або модальних станів.

- **`IChipLiftController`** -> `ChipLiftController`
  - **Призначення**: Керування висотою підйому фішки (Lift Height) над полем.
  - **Відповідальність**: Запуск та зупинка корутин плавного підйому та опускання фішки, збереження поточного значення висоти та оновлення ефекту тіні (`IShadowEffect`). Використовується в `IChip`/`Chip`, `ICell`/`Cell` та `DraggableChipLogic`.

- **`IGenerationAccessService`** -> `EnergyGenerationAccessService` (`MergeClassic`), `DefaultGenerationAccessService` (`MergeBase.Generator`)
  - **Призначення**: Контракт контролю доступу до ручної генерації (`GeneratorModule.OnTap`), що дозволяє обмежувати спавн (наприклад, вимагати та списувати `Energy`) та сповіщати підписників через подію `OnGenerationBlocked`.
  - **Відповідальність**: `GeneratorModule` викликає `TryAllowGeneration(chip, this)` після валідації вільного місця та еволюції; `DefaultGenerationAccessService` завжди дозволяє генерацію, тоді як `EnergyGenerationAccessService` списує енергію через `IResourceService`.

- **`IResourceService` / `IResourceHudProvider`** -> `ResourceManager`, `ResourceHudProvider` (`MergeCommon.Resources`)
  - **Призначення**: Управління ігровими ресурсами, таймерами регенерації енергії, розділенням логічного та візуального балансу для анімацій перельоту та доступом до активного HUD у сцені. Детальніше у [Resources & HUD](../../../../MergeCommon/Docs/UA/Features/Resources.md).

### Camera & Visual Field
- **`IMergeCamera`** -> `MergeCamera` (2D) / `IsoMergeCamera` (Isometric)
  - **Призначення**: Абстракція камери для підтримки різних типів проекцій (2D та ізометрична).
  - **Відповідальність**: Ініціалізація ортографічного розміру/позиції камери, обробка перетягування (drag), зуму та керування обмеженнями (bounds) переміщення камери на ігровому полі.

- **`IVisualField`** -> `VisualField` (2D) / `IsoVisualField` (Isometric)
  - **Призначення**: Контракт для кореневого компонента візуального представлення ігрового поля (модуль [Visual Field](../Features/VisualField.md)).
  - **Відповідальність**: Ініціалізація візуального представлення поля, вирівнювання до `IFieldGrid`, підлаштування під розмір сітки, налаштування меж камери та ініціалізація дочірніх `IVisualFieldElement` (наприклад, заблокованих ділянок).

### Event System
- **`IMergeEventHandler`** -> `MergeEventHandler`
  - **Призначення**: Контракт для передачі подій життєвого циклу чіпів та поля.
  - **Відповідальність**: Трансляція життєвого циклу чіпів (створення чіпа, знищення, зняття блокуючого ефекту, відсутність вільного місця для генерації `OnNotEnoughSpace` та для еволюції `OnNotEnoughSpaceForEvolution`) у C# події. Виступає сполучною ланкою між ядром Merge та іншими системами (трансляція у події Unity Visual Scripting EventBus винесена в окремий адаптер `VScriptingEventBridge` в збірці `MergeCommon.VScripting`). Розблокування зон транслюється окремо через `ILockedAreaManager.OnAreaUnlocked` у збірці `MergeCommon.LockedArea.VScripting`, події ресурсів (`OnResourceChanged`, `OnResourceDisplayChanged`) — через `ResourcesVScriptingBridge` у `MergeCommon.Resources.VScripting`, а подія блокування ручної генерації (`OnGenerationBlocked`) — через `GeneratorVScriptingBridge` у `MergeBase.Generator.VScripting`.

## Visual Effects System
Візуальні ефекти для фішок реалізовані через систему інтерфейсів для гнучкості та розділення логіки.
- **`IEffect`**: Базовий інтерфейс для всіх ефектів фішок (активація, тригери, зміна комірок).
- **`IEffectHint`**: Спеціалізований інтерфейс для відтворення візуальних підказок (Hint) на фішках.
- **`IEffectContainerHint`**: Спеціалізований інтерфейс для візуалізації `ContainerModule`, розширює `IEffectHint` методом `UpdateElements`.
- **`IChargingEffect`**: Спеціалізований інтерфейс для візуалізації зарядки (`GeneratorModule`, `WaitEvolutionModule`), розширює `IEffect` методом `OnCharging(float progress)`.
- **`IEffectPowerBoosterJoin`**: Спеціалізований інтерфейс для join-візуалізації бустера (`OnJoin`, `OnLeave`, `Show`) між `PowerBoosterModule` та `IPowerBoosterTarget`.
- **`IShadowEffect`**: Спеціалізований інтерфейс для постійного ефекту тіні під фішкою, розширює `IEffect` методом `OnHeightChanged` для динамічної зміни зміщення та масштабу тіні.
- **`ICombinedBlockingState` / `IEffectBlockingSettings` / `IEffectDestroyingSettings`**: Контракти в `MergeCore/Scripts/Effects/Blocking` для агрегованого стану блокувань чіпа (`CombinedBlockingState`), налаштувань обмежень ефекту (`EffectBlockingSettings`) та правил поступового руйнування (`EffectDestroyingSettings`, прогрес у `EffectDestroyingRuntimeData`).
- **`IChipMaterialController`** -> `ChipMaterialController`: Інтерфейс та компонент для керування спільними матеріалами (`sharedMaterial`) та параметрами через `MaterialPropertyBlock` на рендерерах фішки, що забезпечує коректну роботу шейдерних ефектів зі збереженням статичного та динамічного батчингу.
- **`IChipSortingLayer`**: Контракт для управління шарами сортування (Sorting Layers) декількох рендерерів фішки. Дозволяє автоматично коригувати `sortingOrder` під час переміщення (`MovingOrderOffset`), під впливом активних візуальних ефектів (`EffectSortingData`), анімаційних тригерів (`AnimationsSortingData`), а також підтримує примусовий ручний оверрайд сортингу (`SetSortingOrderOverride`), зберігаючи відносний порядок рендерерів.
- **`InterfaceRef<T>`**: Ми використовуємо спеціальну серіалізовану обгортку (`EffectRef`, `EffectContainerHintRef`, `EffectHintRef`, `EffectPowerBoosterJoinRef`, `ChipLiftControllerRef`, `ChipMaterialControllerRef`, `ShadowEffectRef` тощо) для призначення MonoBehaviour, що реалізують інтерфейси, прямо в інспекторі Unity, забезпечуючи типізацію та модульність.

## Interaction Strategies
Логіка того, як фішки взаємодіють між собою під час перетягування, реалізована безпосередньо в модулях фішок на базі `IChipModule` (`CanInteract`, `OnInteract`):
- **Контракт**: Методи взаємодії інтерфейсу `IChipModule`, які кешує і делегує клас `Chip` через `GetModules()`.
- **Модулі фішок (`IChipModule`)**:
  - `Merge2Module` (збірка `MergeBase.Merge2`, дефайн `MERGE_BASE_MERGE2`) — логіка злиття сумісних фішок на основі `ChipMerge2Data` та `IChipEvolutionProvider` із делегуванням планування і спавну в `IChipEvolutionService`.
  - `ContainerModule` (збірка `MergeBase.Container`, дефайн `MERGE_BASE_CONTAINER`) — логіка додавання фішок у контейнери з поверненням `DragInteractionResult.Partial` або `Full`.
- **Особливості**:
  - Модулі розміщуються безпосередньо на префабі самої фішки (`Chip`), а `DraggableChipLogic` опитує їх через `Chip.CanInteract` та `currentInteractionChip.OnInteract`.
  - **Пріоритет**: Для кожної зайнятої клітинки під перетягуваною фішкою `DraggableChipLogic.UpdateInteractionState` спочатку перевіряє модулі перетягуваної фішки (`Chip.CanInteract`), а потім модулі цільової фішки (`targetChip.CanInteract`). Усередині самого `Chip.OnInteract` порядок компонентів в інспекторі Unity визначає перший модуль, який виконає взаємодію.
- Це дозволяє динамічно налаштовувати можливі взаємодії на фішках, просто додаючи або видаляючи відповідні модулі на префабах.

## Input System
Система вводу базується на **Unity Input System (New Package)**.
- **Asset**: `MergeInput.inputactions` — містить визначення Action Maps (Game, UI).
- **Architecture**:
  - **Інтерфейс**: `IInputManager` — визначає контракт для системи вводу, дозволяє Dependency Injection через VContainer.
  - **Реалізація**: `InputManager` — клас-адаптер, що ініціалізує Generated Class `MergeInput` та трансформує події вводу (Press, Drag) у C# події (`OnTap`, `OnDragStart`, `OnDrag`, `OnDragEnd`). Надає методи симуляції (`SimulateTap`, `SimulateDrag*`) для тестування в Unity Editor.
  - **Інтеграція**: `FieldEventHandler` підписується на події `IInputManager` і делегує їх обробку відповідним компонентам (фішкам або полю).

## Animation System
Анімації відокремлені від логіки даних.
- **Інтерфейс**: `IChipFlyAnimation`.
- **Призначення**: Керує візуальним переміщенням (Tweening) об'єктів.
- **Реалізація**: `ChipFlyAnimation` підтримує різні типи траєкторій польоту (`FlightType`: `Linear`, `ArcBounce`, `HalfArcHalfBounce`, `HalfArc`), які конфігуруються через `ChipFlightSettings` і передаються як параметр до методу `StartAnimation(...)`.
- **Перевага**: Логіка `Cell` або `Chip` каже "перемістись туди", а система анімації вирішує "як" це зробити (швидкість, крива, ефекти), не блокуючи логічний стан гри.

## State Management
Проект використовує ScriptableObjects для збереження стану рівнів та метаданих.

### ChipData & ModuleData
`ChipData` зберігає базові параметри чіпа (тип, префаб, розмір), а розширювані дані винесені в `moduleDatas` (`SerializeReference`).
- **Контракт**: `IChipModuleData` — базовий інтерфейс для конфігурацій модулів.
- **Merge як ModuleData**: `ChipMerge2Data` є одним із блоків `IChipModuleData` для конфігурації злиття чіпів через `IChipEvolutionProvider`.
- **Доступ**:
  - `GetModuleData<T>()` повертає типізований блок даних (`ChipMerge2Data`, `ChipGeneratorData`, `ChipContainerData`, `ChipPowerBoosterData`, `ChipEffectsData` тощо).
  - `CreateModuleData<T>()` — динамічно створює нову інстанцію даних модуля, додає її до колекції та повертає посилання. Зручний для тестів, коли потрібно клонувати `ChipData` та змінити його конфіг на льоту.
  - `AddModuleData(IChipModuleData)` — додає готовий екземпляр даних модуля у колекцію (використовується, зокрема, при клонуванні default-шаблонів у Merge Toolkit).
    ```csharp
    ChipData clonedData = originalData.Clone();
    ChipMerge2Data mergeData = clonedData.CreateModuleData<ChipMerge2Data>();
    mergeData.Combinations = new MergeCombination[]
    {
        new MergeCombination
        {
            TargetChip = clonedData,
            EvolutionProvider = new ConstantEvolutionProvider
            {
                Chips = new List<ChipSpawnData> { new ChipSpawnData { ChipId = "NextChip" } }
            }
        }
    };
    ```
- **Перевага**: Дозволяє додавати нові типи даних без розширення базового `ChipData` окремими полями.
- **Blocker Effects як ModuleData**: Налаштування blocker-ефектів винесені в `ChipEffectsData` (масив `BlockerEffectData[]` з `effectId` + `Prefab`), тому `Chip.InitEffects()` отримує конфігурацію через `GetModuleData<ChipEffectsData>()`.
- **Runtime доступ до merge**: Під час `Init` модуль `Merge2Module` кешує `data?.GetModuleData<ChipMerge2Data>()` та ініціалізує всі `EvolutionProvider` через `mergeData?.Init()`.

### FieldData & CellData
`FieldData` описує початковий стан поля. Кожна клітинка представлена структурою `CellData`:
- **ChipSpawnData**: Містить дані фішки (**ChipId**) та масив активних blocker-ефектів (**BlockerEffectIds**, наприклад `EffectConsts.Blockers.MoveLockedEffect`).
- **BlockedCells**: Масив координат (`Vector2Int[]`), які визначають заблоковані клітинки на рівні, що ініціалізуються як непрохідні.
- **IFieldModuleData**: Базовий інтерфейс для конфігурацій модулів поля (`FieldData.moduleDatas`). Підтримує поліморфну серіалізацію через `[SerializeReference] List<IFieldModuleData>`, методи `GetModuleData<T>()`, `HasModuleData<T>()`, `HasModuleData(Type)`, `AddModuleData` та `RemoveModuleData`. Модулі можуть реалізовувати валідацію через default interface method `Validate(IFieldData fieldData, List<string> errors)`, яка викликається у `FieldData.ValidateLevel`. Зокрема, візуальне оформлення поля підключається через модуль [`VisualFieldData`](../Features/VisualField.md), а префаб ресурсного HUD — через [`ResourcesHudFieldData`](../../../../MergeCommon/Docs/UA/Features/Resources.md).
- **Позиція**: Координати якоря (top-left) для розміщених фішок у `CellData`.
- **Розташування в коді**: `FieldData` знаходиться в `MergeBase/Scripts/Field/Data`, `IFieldData`, `CellData`, `IFieldModuleData` — у `MergeCore/Scripts/Field/Data`, `ChipSpawnData` — у `MergeCore/Scripts/Chips/Data`.

### Runtime State
У грі інформація про активні blocker-ефекти зберігається у `ChipRuntimeData.EffectEnables` (`List<int>`, контракт `IChipRuntimeData`). Цей список використовується як індикатор стану — `Chip.InitEffects()` та `UpdateVisual()` активують ефекти, чиї ID є в списку. А вже сам ефект, маючи `IEffectBlockingSettings`, передає конкретні заборони до загального `ICombinedBlockingState` чіпа (з яким вже працює ігрова логіка). Додатково, `EffectDestroyingData` (`Dictionary<int, EffectDestroyingRuntimeData>`) трекає прогрес руйнування ефектів при сусідніх злиттях. Це дозволяє динамічно змінювати стан фішок (наприклад, розблокувати після виконання певних умов), розмежовуючи візуальні ефекти та логіку блокування.

## Editor Tools
Ми надаємо інструменти редактора для полегшення процесу створення та налаштування контенту.
- **[Level Editor](../Editors.md)**: Візуальний редактор рівнів та Scene View Overlay toolbar (`LevelEditorOverlay`), що дозволяє налаштовувати сітку, малювати заблоковані зони та розміщувати фішки безпосередньо у Scene View.
- **EffectRegistry (`MergeCore.Editor`)**: Реєстр редактора, який автоматично збирає через `TypeCache` усі константи `[EffectDefinition]` та `[EffectBlockerDefinition]` із усіх збірок (без залежності модулів від `MergeBase`), валідує унікальність імен та ID і забезпечує роботу інспекторних списків.
- **Property Drawers**: Атрибути `[ChipSelector]`, `[EffectSelector]` та `[EffectBlockerSelector]` інтегровані в `ChipSpawnData` та модулі для зручного вибору ID фішок та ефектів прямо в інспекторі.
- **Merge Toolkit**: Редактор `ChipData` (`MergeToolkitWindow`), який підтримує редагування `moduleDatas` (включно з поліморфними типами `IChipModuleData`), налаштування проєкту (`MergeProjectSettings` / `IMergeProjectSettings`) та створення нових проєктів (`NewMergeProjectWindow` / `IMergeTemplateSettings`).
- **Undo/Redo (Command Pattern)**: Всі дії в редакторі інкапсульовані в об'єкти команд (`IEditorCommand`). Це дозволяє реалізувати надійну систему скасування та повторення дій, запобігаючи втраті прогресу при помилках редагування.
- **Validation**: Система автоматичної перевірки цілісності даних рівня перед збереженням.

## Context Awareness
Для полегшення розуміння коду (особливо для AI) використовується атрибут `[ContextCodeAnalyzer]`.
- **Поля**: `@purpose`, `@usage`, `@params`, `@notes`.
- **Використання**: Документування нетривіальної логіки прямо в коді. Це допомагає генерувати актуальну документацію та дає контекст при LLM-аналізі.
