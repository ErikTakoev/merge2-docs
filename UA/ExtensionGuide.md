# Extension Guide

[← На Головну](Main.md)

Цей документ описує, як розширювати проєкт Merge Toolkit: від створення нової гри до додавання нових типів фішок, ефектів та взаємодій.

---

## 1. Creating a New Game

Перед розширенням рекомендується створити чисту структуру проєкту. Детальна інструкція знаходиться у [Quick Start → Create New Merge Game (New Merge Project)](Quick_Start.md#create-new-merge-game-new-merge-project).

**Коротко:**
1. Відкрийте **Window → Expecto → Merge Toolkit** та натисніть **New Project**.
2. Оберіть потрібний шаблон конфігурації у полі **Template Settings** (використовує ScriptableObject асети типу `MergeTemplateSettings`).
3. Вкажіть бажаний **Namespace**, унікальний **Prefix** та натисніть кнопку **Create New Merge Project**, обравши або створивши папку нової гри.
4. Інструмент автоматично створить повну структуру папок на основі конфігурації шаблону, сцену, згенерує C# класи `{Prefix}MergeLifetimeScope` та `{Prefix}MergeInitializer`, скопіює та перейменує базові префаби поля, підготує інтеграційні тести (`.Tests.asmdef`, тестові ассети та шаблон класу тесту) та автоматично перемкне відкрите вікно **Merge Toolkit** на використання нових налаштувань.

Після цього ваш проєкт готовий до розширення.

---

## 2. Extension via VContainer (Dependency Injection)

Проєкт використовує **VContainer** для керування залежностями. Точка конфігурації для класичного 2D поля — клас `MergeClassicLifetimeScope`, який наслідує `LifetimeScope` та реалізує `IMergeLifetimeScope`.

### How It Works

У методі `Configure(IContainerBuilder builder)` реєструються всі сервіси та дані:

```csharp
protected override void Configure(IContainerBuilder builder)
{
    // Static data (instances)
    builder.RegisterInstance(fieldData).As<IFieldData>().AsSelf();
    builder.RegisterInstance(fieldData.ChipDataCollection).As<IChipDataCollection>().AsSelf();

    // MonoBehaviour components (scene hierarchy)
    builder.RegisterComponentInHierarchy<FieldEventHandler>().As<IFieldEventHandler>().AsSelf();
    builder.RegisterComponentInHierarchy<FieldGrid>().As<IFieldGrid>().AsSelf();
    builder.RegisterComponentInHierarchy<FieldInitializeCommand>().As<IFieldInitializeCommand>().AsSelf();
    builder.RegisterComponentInHierarchy<InputManager>().As<IInputManager>().AsSelf();
    builder.RegisterComponentInHierarchy<MergeCamera>().As<IMergeCamera>().AsSelf();

    // Pure C# services (singletons)
    builder.Register<ChipFactory>(Lifetime.Singleton).As<IChipFactory>().AsSelf();
    builder.Register<ChipMovingLogic>(Lifetime.Singleton).As<IChipMovingLogic>();
    builder.Register<FreeCellFinder>(Lifetime.Singleton).As<IFreeCellFinder>();
    builder.Register<ChipFlyAnimation>(Lifetime.Transient).As<IChipFlyAnimation>();

    // Entry Point
    builder.RegisterEntryPoint<MergeClassicInitializer>();
}
```

### Key Interfaces

| Інтерфейс | Реалізація | Призначення |
|---|---|---|
| `IFieldGrid` | `FieldGrid` | Управління сіткою (2D масив `ICell`): динамічне створення комірок через `CreateCells<TCell>`, валідація координат, розміщення чіпів |
| `IFieldEventHandler` | `FieldEventHandler` | Точка входу для подій вводу (Tap, Drag), координація взаємодії між Input та полем |
| `IFieldInitializeCommand` | `FieldInitializeCommand` | Ініціалізація рівня: створення комірок (`CreateField<TCell>`), візуалу, камери та завантаження початкових чіпів |
| `IMergeLifetimeScope` | `MergeClassicLifetimeScope`, `IsoMergeLifetimeScope` | Уніфікований доступ до `IFieldData`, `CellType`, `Container` та `UnityObject` |
| `IChipMovingLogic` | `ChipMovingLogic` | Валідація та виконання переміщень, розрахунок ланцюгових релокацій сусідніх чіпів |
| `IFreeCellFinder` | `FreeCellFinder` | Пошук найближчої вільної комірки (спіральний алгоритм) |
| `IChipFlyAnimation` | `ChipFlyAnimation` | Анімація "польоту" чіпа до цільової позиції |
| `IChipEvolutionService` | `ChipEvolutionService` | Валідація простору, релокація сусідів і спавн фішок при еволюції та злитті |
| `IChipFactory` | `ChipFactory` | Створення, ініціалізація та розміщення екземплярів `IChip` на ігровому полі |
| `IChipModule` | `Merge2Module`, `ContainerModule`, `GeneratorModule`, `PowerBoosterModule` | Модульні компоненти фішки: життєвий цикл, тапи, перетягування та drag-and-drop взаємодії (`CanInteract`, `OnInteract`) |

### Recommended Approach: Creating Custom LifetimeScope

> [!IMPORTANT]
> Рекомендується **не змінювати** `MergeClassicLifetimeScope` напряму. Замість цього створіть **власний клас**, який наслідує `LifetimeScope` та реалізує `IMergeLifetimeScope`, скопіювавши конфігурацію з `MergeClassicLifetimeScope` як базу (або згенеруйте його через **New Merge Project**). Після цього замінюйте або додавайте реалізації за потребою.

Це дозволяє:
- Зберегти оригінальний `MergeClassicLifetimeScope` без змін.
- Мати повний контроль над реєстрацією залежностей.
- Замінювати окремі реалізації (наприклад, `IChipMovingLogic`, `IFreeCellFinder`) на власні.
- Так як `MergeClassicLifetimeScope` не використовується — він не потрапить у білд.

```csharp
public class MyGameLifetimeScope : LifetimeScope, IMergeLifetimeScope
{
    [SerializeField] private FieldData fieldData;

    public IFieldData FieldData { get => fieldData; set => fieldData = value as FieldData; }
    public System.Type CellType => typeof(Cell);
    public UnityEngine.Object UnityObject => this;

    protected override void Configure(IContainerBuilder builder)
    {
        // --- Скопійовано з MergeClassicLifetimeScope ---
        _ = builder.RegisterInstance(fieldData).As<IFieldData>().AsSelf();
        _ = builder.RegisterInstance(fieldData.ChipDataCollection).As<IChipDataCollection>().AsSelf();

        _ = builder.RegisterComponentInHierarchy<FieldEventHandler>().As<IFieldEventHandler>().AsSelf();
        _ = builder.RegisterComponentInHierarchy<FieldGrid>().As<IFieldGrid>().AsSelf();
        _ = builder.RegisterComponentInHierarchy<FieldInitializeCommand>().As<IFieldInitializeCommand>().AsSelf();
        _ = builder.RegisterComponentInHierarchy<InputManager>().As<IInputManager>().AsSelf();
        
        _ = builder.Register<DeferredChipChangeNotifier>(Lifetime.Singleton).As<IChipChangeNotifier>();
        _ = builder.RegisterComponentInHierarchy<CellObserverManager>().AsSelf();

        _ = builder.Register<MergeEventHandler>(Lifetime.Singleton).As<IMergeEventHandler>();
        _ = builder.Register<ChipFactory>(Lifetime.Singleton).As<IChipFactory>().AsSelf();
        _ = builder.Register<FreeCellFinder>(Lifetime.Singleton).As<IFreeCellFinder>();
        _ = builder.Register<ChipFlyAnimation>(Lifetime.Transient).As<IChipFlyAnimation>();
        _ = builder.Register<NeighborChipFinder>(Lifetime.Singleton).As<IChipFinder>();
        _ = builder.Register<ChipCollections>(Lifetime.Singleton).As<IChipCollections>();
        _ = builder.Register<ChipEvolutionService>(Lifetime.Singleton).As<IChipEvolutionService>();
        _ = builder.RegisterComponentInHierarchy<MergeCamera>().As<IMergeCamera>().AsSelf();

        _ = builder.RegisterEntryPoint<MergeClassicInitializer>();

        // --- Замінена реалізація ---
        _ = builder.Register<MyChipMovingLogic>(Lifetime.Singleton).As<IChipMovingLogic>();

        // --- Додані нові сервіси ---
        _ = builder.Register<MyNewService>(Lifetime.Singleton).As<IMyNewService>();
    }
}
```

Після цього замініть компонент `MergeClassicLifetimeScope` на `MyGameLifetimeScope` на сцені (або скористайтеся **New Merge Project**, який виконує це автоматично).

### Recommended Approach: Creating Custom Initializer

> [!IMPORTANT]
> Аналогічно до `MergeClassicLifetimeScope`, рекомендується створити **власний клас ініціалізатора** замість зміни `MergeClassicInitializer`. Скопіюйте його як базу та розширюйте за потребою.

`MergeClassicInitializer` — це **Entry Point** (точка входу), зареєстрований через `builder.RegisterEntryPoint<MergeClassicInitializer>()`. Він реалізує `VContainer.Unity.IInitializable` і автоматично викликається при старті гри. Його задачі:
- Ініціалізація системи вводу (`InputManager`) та `IChipFactory`.
- Підключення подій вводу (`OnTap`, `OnDrag`, тощо) до `IFieldEventHandler`.
- Створення ігрового поля (`CreateField<Cell>()`), візуального поля, VScripting, завантаження початкових фішок та налаштування камери.

```csharp
public class MyGameInitializer : VContainer.Unity.IInitializable
{
    [Inject] private readonly InputManager inputManager;
    [Inject] private readonly IChipFactory chipFactory;
    [Inject] private readonly IObjectResolver resolver;
    [Inject] private readonly IFieldEventHandler field;
    [Inject] private readonly IFieldGrid fieldGrid;
    [Inject] private readonly IFieldInitializeCommand fieldInitializeCommand;
    [Inject] private readonly IChipCollections chipCollections;
    [Inject] private readonly IMergeEventHandler mergeEventHandler;

    // --- Додані залежності ---
    [Inject] private readonly IMyNewService myNewService;

    public void Initialize()
    {
        // --- Скопійовано з MergeClassicInitializer ---
        inputManager.Init();
        chipFactory.Init(resolver, fieldGrid, chipCollections, mergeEventHandler);

        inputManager.OnTap += field.OnTap;
        inputManager.OnDragStart += field.OnDragStart;
        inputManager.OnDrag += field.OnDrag;
        inputManager.OnDragEnd += field.OnDragEnd;

        fieldInitializeCommand.CreateField<Cell>();
        fieldInitializeCommand.CreateLevelVisual();
        fieldInitializeCommand.CreateVScripting();
        fieldInitializeCommand.LoadChips();
        fieldInitializeCommand.InitCamera();

        // --- Додана власна ініціалізація ---
        myNewService.Init();
    }
}
```

Не забудьте замінити реєстрацію у вашому `LifetimeScope`:

```csharp
// Замість: builder.RegisterEntryPoint<MergeClassicInitializer>();
builder.RegisterEntryPoint<MyGameInitializer>();
```

### How to Add Custom Service

1. **Створіть інтерфейс** (за потреби) та **реалізацію**.
2. **Зареєструйте у `MergeClassicLifetimeScope`** (або у вашому власному `LifetimeScope`):
   ```csharp
   // Pure C# service
   builder.Register<MyService>(Lifetime.Singleton).As<IMyService>();

   // Або MonoBehaviour на сцені
   builder.RegisterComponentInHierarchy<MyComponent>().As<IMyComponent>();
   ```
3. **Ін'єктуйте** через `[Inject]` або конструктор:
   ```csharp
   public class MyClass
   {
       [Inject] private readonly IMyService myService;
   }
   ```

### How to Add Custom Interaction (`IChipModule`)

Щоб додати новий тип drag-and-drop взаємодії між фішками (на додачу до `Merge2Module` та `ContainerModule`):

1. Реалізуйте методи взаємодії інтерфейсу `IChipModule` у компоненті фішки (`MonoBehaviour` на префабі `Chip`):
   ```csharp
   public class MyInteractionModule : MonoBehaviour, IChipModule
   {
       // Стандартні методи життєвого циклу IChipModule (Init, UpdateVisual тощо)

       public bool CanInteract(ICell sourceCell, ICell targetCell)
       {
           // Перевірка: чи можлива ця взаємодія (без зміни стану поля)?
           return false;
       }

       public bool OnInteract(ICell sourceCell, ICell targetCell, out DragInteractionResult result)
       {
           // Виконання взаємодії та класифікація результату (Partial або Full)
           result = DragInteractionResult.None;
           return false;
       }
   }
   ```
2. Додайте компонент на префаб `Chip` (наприклад, на шаблонну фішку або спеціалізований префаб).
3. Якщо взаємодія потребує підсвітки сумісних цілей (`MergeHint`) на старті перетягування — реалізуйте `IChipCollectionHandler` (включно з `CollectHintTargets`) та зареєструйте його в `LifetimeScope` (як `Merge2CollectionHandler` або `ContainerCollectionHandler`).
4. **Пріоритет**: `DraggableChipLogic` для кожної зайнятої клітинки під курсором спочатку перевіряє модулі перетягуваної фішки (`Chip.CanInteract`), а далі — модулі цільової фішки (`targetChip.CanInteract`). Усередині одного чіпа `Chip.OnInteract` виконує перший модуль у порядку компонентів в інспекторі, чиї `CanInteract` та `OnInteract` повертають `true`.

---

## 3. Extending Chip

Базовий клас `Chip` надає набір віртуальних методів, які можна перекрити для створення спеціалізованих типів фішок (для нових ігрових механік зазвичай рекомендовано реалізувати модуль `IChipModule`).

### Step 1 — Create Derived Class

```csharp
public class MyChip : Chip
{
    // Власні поля та залежності
    [Inject] private readonly IMyService myService;
}
```

### Step 2 — Override `Init` for Initialization

```csharp
public override void Init(IChipData data, IChipRuntimeData runtimeData)
{
    base.Init(data, runtimeData); // Важливо! Ініціалізує базові ефекти та runtimeData
    
    // Власна логіка ініціалізації
    // Наприклад, читання додаткових даних з moduleDatas
    var settings = data.GetModuleData<ExtensionChipData>();
}
```

> [!TIP]
> Рекомендовано викликати `GetModuleData<T>()` лише один раз під час `Init` і кешувати результат у полі чіпа. Не викликайте його повторно в `Update` або інших гарячих ділянках логіки.

### Step 3 — Add Specific Effects via `InitEffects`

```csharp
protected override void InitEffects()
{
    base.InitEffects(); // Ініціалізує стандартні ефекти та ефекти з ChipEffectsData
    
    // Додати специфічні ефекти програмно
    var myEffect = InstantiateEffect<IEffect>(myEffectPrefab);
    AddEffect(myEffect, MyEffectId, true);



}
```

### Step 4 — Extend RuntimeData (Optional)

Якщо новому чіпу потрібен додатковий runtime стан:

```csharp
// 1. Створити клас рантайм-даних
public class MyChipRuntimeData : ChipRuntimeData
{
    public int CustomProperty;
}

// 2. Ініціалізувати через InitRuntimeData
public override void InitRuntimeData(IChipData data, ref IChipRuntimeData runtimeData)
{
    if (runtimeData == null)
    {
        runtimeData = new MyChipRuntimeData();
    }
    base.InitRuntimeData(data, ref runtimeData);
}
```

### Key Virtual Methods of Chip

| Метод | Коли використовувати |
|---|---|
| `Init(IChipData, IChipRuntimeData)` | Ініціалізація. Завжди викликайте `base.Init(data, runtimeData)`. |
| `InitRuntimeData(IChipData, ref IChipRuntimeData)` | Створення та ініціалізація об'єкта `RuntimeData`. |
| `InitEffects()` | Створення об'єктів ефектів. Завжди викликайте `base.InitEffects()`. |
| `PostInitEffects()` | Налаштування після ініціалізації всіх ефектів (наприклад, для систем знищення). |
| `OnTap(Vector2)` | Реакція на тап (наприклад, ручна генерація у `ChipGenerator`). |
| `OnDragStart/OnDrag/OnDragEnd` | Кастомна поведінка при перетягуванні. |
| `UpdateVisual()` | Синхронізація візуального стану ефектів з `RuntimeData`. |
| `SetMoving(bool)` | Зміна sorting order та сповіщення ефектів про початок/кінець руху. |
| `OnNeighborsChipOfInteraction()` | Реакція на те, що на сусідній клітинці відбулася взаємодія (використовується для систем знищення ефектів). |
| `OnDraggingChipWithMoveLocked()` | Візуальна реакція на спробу перемістити заблокований чіп. |
| `Destroy(Cell)` | Очищення при знищенні. |
| `CanMoving()` | Чи може фішка бути переміщена. |

---

## 4. Extending Effects

Системи ефектів побудована на інтерфейсі `IEffect` та базовому класі `Effect`. Детальний опис всіх ефектів: [Visual Effects](Visuals/Effects.md).

> [!TIP]
> Немає жорсткої прив'язки до конкретних реалізацій ефектів. Чіп прив'язується до **інтерфейсу** ефекту, а не до його реалізації. Усі вбудовані ефекти (Highlight, MergeAvailable, MoveLocked тощо) підключаються через **префаби**, тому їх можна легко **замінити** власною реалізацією або **розширити**, створивши похідний клас. Достатньо створити новий префаб з вашим компонентом, що реалізує `IEffect`, `IEffectContainerHint`, `IChargingEffect` або власний інтерфейс, що наслідує `IEffect`.

### Custom Effect IDs & Inspector Integration

Щоб визначити власні кастомні ефекти без зміни базового файлу `EffectConsts.cs`, настійно рекомендується створити окремий файл з константами у вашому проєкті.

Щоб уникнути конфліктів ID з базовими ефектами під час майбутніх оновлень рушія, **починайте власні ID з 1000**.

Використовуйте атрибут `[EffectDefinition]` (або `[EffectBlockerDefinition]` для блокерів) із простору імен `Expecto.MergeCore` над вашими `const int` константами в класі з унікальним модульним іменем (напр. `MyModuleEffectConsts`). У Unity Editor `MergeCore.Editor.EffectRegistry` автоматично збере їх через `TypeCache` з усіх збірок (без необхідності залежати від `MergeBase`), перевірить унікальність імен та ID та інтегрує до випадаючих списків `[EffectSelector]` / `[EffectBlockerSelector]`.

```csharp
using Expecto.MergeCore;

public static class MyEffectConsts
{
    // Починайте з 1000, щоб уникнути конфліктів з базовими ID!
    [EffectDefinition("FrostEffect")]
    public const int FrostEffect = 1000;
    
    [EffectDefinition("PoisonEffect")]
    public const int PoisonEffect = 1001;
}
```

Якщо у ваших скриптах потрібен випадаючий список (комбобокс) в інспекторі для вибору одного з доступних ефектів (як базових, так і кастомних), використовуйте атрибут `[EffectSelector]` над серіалізованим `int` полем:

```csharp
[EffectSelector]
[SerializeField] private int mySelectedEffectId;
```

### Option A — Inheriting from `Effect` (Recommended)

Базовий клас `Effect` — це потужна система, яка автоматизує більшість типових задач для візуальних ефектів:
- **Автоматичне масштабування (`AutoSize`)**: Ефект може автоматично змінювати свій `localScale` під розмір чіпа (1x1, 2x2 тощо), використовуючи різні стратегії (`ScaleByChipSize`, `ScaleByMaxChipSize`).
- **Керування ієрархією**: Підтримка різних типів прив'язки (`ParentChip`, `ParentCell`, `ParentChipAnimationNode`).
- **Життєвий цикл та стан**: Автоматичне приховування під час руху (`DeactivateOnMove`) та відновлення стану після завершення переміщення.
- **Інтеграція з Animator**: Вбудована підтримка тригерів `Activate` та `Deactivate`, а також система `dontRepeatTrigger`.
- **Позиціонування**: Можливість автоматичного зміщення центру ефекту залежно від розмірності чіпа.
- **Система блокування та знищення**: Вбудована підтримка `EffectBlockingSettings` та прогресивного знищення через `TryDestroyEffect`.

```csharp
public class MyCustomEffect : Effect
{
    // Власні serialized поля
    [SerializeField] private Color glowColor;
    
    public override void Activate(IChip chip)
    {
        base.Activate(chip); // Відправляє тригер "Activate" якщо sendAnimatorTrigger = true
        // Додаткова логіка
    }
    
    public override void Deactivate(IChip chip, bool force = false)
    {
        base.Deactivate(chip, force);
        // Додаткова логіка
    }
    
    // Реакція на зміну комірки під час drag
    public override void OnInteractionOverCellChanged(ICell prevCell, ICell currentCell, ICell underCell)
    {
        // Оновити візуал
    }
}
```

### Option B — Implementing `IEffect` Directly

Для ефектів, які не потребують Animator або стандартної логіки `Effect`:

```csharp
public class MyPureEffect : MonoBehaviour, IEffect
{
    public int GetId() => 0;
    public GameObject gameObject => gameObject;
    public IEffectBlockingSettings BlockingSettings => null;
    public IEffectDestroyingSettings DestroyingSettings => null;
    public bool IsActive => gameObject.activeSelf;
    public bool IsSkipDestroy => false;
    public ISubEffect[] SubEffects => Array.Empty<ISubEffect>();
    public HashSet<ISubEffectOwner> Owners { get; } = new();

    public void Init(IChip chip, int effectHash) { }
    public bool Activate(IChip chip) => true;
    public void Deactivate(IChip chip, bool force = false) { }
    public void SendTrigger(string triggerName, bool allowRepeat = false) { }
    public void OnChangedCell(ICell sourceCell, ICell targetCell) { }
    public void OnInteractionOverCellChanged(ICell prevCell, ICell currentCell, ICell underCell) { }
    public void OnInteractionUnderCellChanged(ICell underCell, ICell overCell) { }
    public void OnTap() { }
    public void OnMovingStateChanged(IChip chip, bool isMoving) { }
    public void OnChipAnimationTrigger(string triggerName) { }
    public bool TryDestroyEffect(IChip chip, IEffectDestroyingSettings settings, EffectDestroyingRuntimeData destroyingData) => false;
    public void SkipDestroy() { }
    public bool ActivateByOwner(IChip chip, ISubEffectOwner owner) => true;
    public void DeactivateByOwner(IChip chip, ISubEffectOwner owner, bool force = false) { }
}
```

### Specific Effect Interfaces

Для ефектів з розширеним контрактом існують специфічні інтерфейси:

| Інтерфейс | Метод | Призначення |
|---|---|---|
| `IEffectHint` | `Hint(bool force)` | Відображення візуальних підказок |
| `IEffectContainerHint` | `UpdateElements(...)` | Візуалізація вмісту контейнерів з підказками |
| `IChargingEffect` | `OnCharging(float progress)` | Відображення прогресу зарядки |
| `IEffectPowerBoosterJoin` | `OnJoin(IPowerBoosterTarget)` / `OnLeave(IPowerBoosterTarget)` | Відображення зв'язку з бустером |


Щоб створити новий ефект:
1. Створіть інтерфейс, що наслідує `IEffect`.
2. Створіть `InterfaceRef<T>` обгортку для серіалізації в інспекторі:
   ```csharp
   [Serializable]
   public class MyEffectRef : InterfaceRef<IMyEffect> { }
   ```
3. Використовуйте `MyEffectRef` як серіалізоване поле у чіпі.

### Connecting Effect to Chip

1. **Через ChipData.moduleDatas**: Для blocker-ефектів або інших додаткових ефектів додайте дані `ChipEffectsData` у `moduleDatas` і заповніть список `Blockers` або `OtherEffects`.
2. **Через InitEffects**: У похідному класі `Chip` створіть ефект через `InstantiateEffect<T>(prefab)` та додайте його за допомогою `AddEffect`.

### Effect Notifications

Ефекти, додані до `effects`, автоматично отримують сповіщення через наступні методи `IEffect`:

| Подія | Метод(и) | Призначення |
|---|---|---|
| Зміна комірки | `OnChangedCell` | Викликається при фактичній зміні батьківської комірки чіпа. |
| Рух під час drag | `OnInteractionOverCellChanged`, `OnInteractionUnderCellChanged` | Оновлення візуалу ефектів (наприклад, підсвічування цілі) під час перетягування. |
| Зміна стану руху | `OnMovingStateChanged` | Початок або кінець візуального переміщення (drag або relocation). |
| Вимога на самознищення | `TryDestroyEffect` | Обробка вхідних подій (наприклад, мердж сусідів) для систем знищення ефектів. |
| Знищення чіпа | — | Ефекти автоматично знищуються разом із Game-об'єктом чіпа. |

---

## 5. Guidelines for Creating New Mechanics

Коли ви хочете додати новий тип чіпу (наприклад, чіп, що прискорює сусідні генератори), рекомендується дотримуватися наступного алгоритму:

### Step 1 — Setting Up ChipData

Починайте з визначення даних. Бажано не захаращувати базовий `ChipData`.
1. Створіть окремий serializable-клас для параметрів вашої механіки (наприклад, `ExtensionChipData`), який реалізує `IChipModuleData`.
2. Додайте цей тип у `ChipData.moduleDatas` через `Merge Toolkit` -> секцію **Module Data**.
3. В коді чіпа отримуйте дані в `Init` так: `var settings = data.GetModuleData<ExtensionChipData>();` (рекомендовано викликати один раз і зберігати в полі).

```csharp
[Serializable]
public class ChipExtensionData : IChipModuleData
{
    public float Power = 1.2f;
}
```

> [!TIP]
> `ModuleData`-класи можна розширювати через наслідування. Наприклад, якщо ви робите власний чіп на базі `ChipGenerator`, зручно наслідуватися від `ChipGeneratorData` і додати тільки нові параметри.

```csharp
[Serializable]
public class ChipGeneratorDataEx : ChipGeneratorData
{
    ...
}
```

### Step 2 — Creating Tests

Перш ніж писати логіку самого чіпа, напишіть прості **тести**, які описують очікувану поведінку. Це дозволить вам ітерувати набагато швидше, не перезапускаючи всю гру.

Для механіки "Прискорювач" важливо перевірити:
1. **Прискорення по часу**: Засікти час, за який заряджається сусідній генератор з прискорювачем і без нього. Він має бути меншим згідно з вашими налаштуваннями.
2. **Скасування при переміщенні**: Якщо перенести генератор (або прискорювач) в іншу частину поля, де немає прискорювача (або генератора) — прискорення повинно зупинитися.

### Step 3 — Implementing Chip

Створіть свій модуль або клас відповідно до композиційної архітектури:
- Створіть компонент, що реалізує `IChipModule` (рекомендований підхід), та приєднайте його до префабу `Chip`.
- Позначте клас модуля атрибутом `[RequireModuleData(typeof(YourModuleData))]`, щоб декларативно зв'язати його з відповідним класом конфігурації та увімкнути автоматичну валідацію в `MergeToolkitWindow`.
- Якщо механіка передбачає перетворення або створення наступних фішок після виконання умови (еволюцію):
  - Додайте поле `[SerializeReference] public IChipEvolutionProvider EvolutionProvider;` у відповідний `IChipModuleData`.
  - Інжектуйте `IChipEvolutionService` через VContainer.
  - Налаштуйте параметри виконання через `EvolutionExecutionSettings` (анімаційні тригери, точка польоту, затримки).
  - Перед виконанням перевірте доступність клітинок через `evolutionService.CanEvolve(...)` та за потреби обробіть `EvolutionPlan`.
  - Виконайте еволюцію через `evolutionService.Evolve(...)`.

### Step 4 — Creating Effects

Розробіть візуальну частину:
1. Створіть префаби ефектів, реалізуючи `IEffect` (або використовуйте `Effect`).
2. Підключіть їх через `InitEffects` у вашому коді чіпа.

### Step 5 — Continuous Verification

Протягом усієї розробки запускайте тести. Це гарантує, що нова механіка не зламала існуючі (регресія) і працює згідно з вашим початковим дизайном.
