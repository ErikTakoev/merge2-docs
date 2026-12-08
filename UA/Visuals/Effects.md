# Visual Effects

[← На Головну](../Main.md)

Цей документ описує систему візуальних ефектів, що використовуються для забезпечення зворотного зв'язку (Feedback) гравцеві під час взаємодії з фішками (Chips) на ігровому полі.

## Base System

### `EffectConsts.cs` та `EffectRegistry.cs`
Централізований реєстр вбудованих цілочисельних констант-ідентифікаторів (`Expecto.MergeBase.Effects.EffectConsts` у збірці `MergeBase.Effects`, `Assets/Expecto/MergeBase/Features/Effects/Scripts`) та модульних констант для всіх ефектів у системі. Замість зберігання посилань на окремі поля ефектів, система використовує словник `Dictionary<int, IEffect>` з ключами-константами. Модулі, що залежать лише від `MergeCore` (і за потреби від `MergeBase.Effects` без `MergeBase`), можуть реєструвати власні константи через `[EffectDefinition]` / `[EffectBlockerDefinition]` (простір імен `Expecto.MergeCore`) у власних класах виду `<Module>EffectConsts` (наприклад, `TapEvolutionEffectConsts`, `LockedAreaEffectConsts`).

**Базові та модульні ефекти (1–15)**:

| Константа | ID | Опис |
|---|---|---|
| [`MergeAvailable`](#1-merge-available) | 1 | Активується коли фішка придатна для злиття |
| [`CellHighlight`](#2-cell-highlight) | 2 | Підсвітка клітин під фішкою |
| [`ContainerRequirements`](#3-container-requirements) | 3 | Відображає іконки предметів, що потрібні контейнеру |
| [`GeneratorCharged`](#4-generator-charged) | 4 | Активується коли генератор повністю зарядився |
| [`GeneratorCharging`](#5-generator-charging) | 5 | Показує прогрес зарядки генератора |
| [`PBoosterConnectorCells`](#6-power-booster-connector-highlight) | 6 | Підсвічує сусідні чіпи, які посилюються бустером |
| [`PBoosterJoin`](#7-power-booster-join-links) | 7 | Динамічні лінії між бустером і цілями підсилення |
| [`ShadowEffect`](#8-shadow-effect) | 8 | Постійна тінь під фішкою, що реагує на рух |
| [`MergeLight`](#9-merge-light) | 9 | Спалах підсвічування на результуючій фішці після злиття |
| [`MergeHint`](#10-merge-hint) | 10 | Підсвічує сумісні фішки та контейнери під час перетягування |
| [`TapEvolutionEffectConsts.TapHint`](#11-tap-hint-tapevolutioneffectconststaphint) | 11 | Візуальний ефект підказки тапу (OnTap) у `TapEvolutionModule` |
| [`GlowEffect`](#12-glow-effect) | 12 | Ефект світіння |
| [`SepiaEffect`](#13-sepia-effect) | 13 | Застосовує сепія-матеріал та керує шейдерним параметром `_Intensity` |
| [`LockedAreaEffectConsts.UnlockTapHint`](../../../../MergeCommon/Docs/UA/Chips/UnlockAreaModule.md#unlocktaphint-lockedareaeffectconstsunlocktaphint) | 14 | Візуальний ефект підказки тапу (OnTap) у `UnlockAreaModule` |
| [`ResourceEffectConsts.ResourceTapHint`](../../../../MergeCommon/Docs/UA/Chips/ResourceModule.md#resourcetaphint-resourceeffectconstsresourcetaphint) | 15 | Візуальний ефект підказки тапу (OnTap) у `ResourceModule` |

**Blocker-ефекти (101+)** — вкладений клас `EffectConsts.Blockers`:

| Константа | ID | Опис |
|---|---|---|
| [`BoxEffect`](#101-box-effect) | 101 | Ефект коробки |
| [`WebEffect`](#102-web-effect) | 102 | Ефект павутини |
| [`MoveLockedEffect`](#103-move-locked-effect) | 103 | Ефект блокування переміщення |
| [`BoxAndWebEffect`](#104-box-and-web-effect) | 104 | Комбінований ефект коробки та павутини |

**Editor-реєстр (`MergeCore.Editor.EffectRegistry`)**:
- Збирає через `TypeCache` усі `const int` поля з атрибутами `[EffectDefinition]` та `[EffectBlockerDefinition]` із усіх збірок і перевіряє унікальність імен та ID (логуючи помилку при колізіях).
- Надає методи **`GetAllEffects()`**, **`GetBlockerEffects()`**, **`GetNameById(int id)`** та **`GetIdByName(string name)`** для `EffectSelectorDrawer`, `EffectBlockerSelectorDrawer` та інструментів Level Editor.

Доступ до ефектів відбувається через методи `GetEffect(hash)` та `GetEffect<T>(hash)` у базовому класі `Chip`.

### `IEffect`
Основний контракт для всіх ефектів фішок (наслідує `ISubEffectOwner`):
- **`GetId()`**: Повертає унікальний ID ефекту (з `EffectConsts`).
- **`Init(IChip chip, int effectId)`**: Ініціалізація з посиланням на чіп та ідентифікатором ефекту.
- **`Activate(IChip chip) → bool`**: Активація ефекту. Повертає `false`, якщо `effectId` міститься в `chip.BlockingState.HideEffectIds` (ефект приховано іншим блокуючим ефектом). При успішній активації викликає `chip.BlockingState.ApplyBlock(BlockingSettings)`.
- **`Deactivate(IChip chip, bool force)`**: Деактивація ефекту. При `force = true` форсує негайну зміну стану (корисно для миттєвого очищення).
- **`SendTrigger(string triggerName, bool allowRepeat)`**: Відправка довільного тригеру в Animator.
- **`OnChangedCell` / `OnInteractionOverCellChanged` / `OnInteractionUnderCellChanged`**: Обробка зміни клітин (`ICell`).
- **`OnMovingStateChanged(IChip chip, bool isMoving)`**: Обробка зміни стану руху (початок перетягування або системне переміщення).
- **`OnChipAnimationTrigger(string triggerName)`**: Викликається при надсиланні анімаційного тригеру власнику-чіпу (`IChip.SendTrigger`). Дозволяє ефектам реагувати на зміну анімаційного стану чіпа.
- **`TryDestroyEffect(IChip, IEffectDestroyingSettings, EffectDestroyingRuntimeData) → bool`**: Перевіряє, чи досяг ефект порогу руйнування.
- **`BlockingSettings`** (`IEffectBlockingSettings`): Конфігурація блокувань чіпа при активації ефекту. Детальніше: [Chip Effect Blockers](../Features/ChipEffectBlockers.md#blocking-system).
- **`DestroyingSettings`** (`IEffectDestroyingSettings`): Конфігурація руйнування ефекту при сусідніх злиттях. Детальніше: [Effect Destroying System](../Features/ChipEffectBlockers.md#effect-destroying-system).
- **Методи саб-ефектів (успадковані від `ISubEffectOwner`)**: `Owners`, `SubEffects`, `ActivateByOwner(IChip, ISubEffectOwner)`, `DeactivateByOwner(IChip, ISubEffectOwner, bool)`.

### `ISubEffectOwner` and `ISubEffect`
Контракт для керування саб-ефектами та батьківськими залежностями:
- **`ISubEffect`**: Інтерфейс конфігурації саб-ефекту (`EffectId`, `ActivateDelay`, `DeactivateDelay`). Реалізується класом `SubEffect`.
- **`ISubEffectOwner`**: Інтерфейс компонента, що володіє або керується саб-ефектами. Реалізується `IEffect` (і базовим класом `Effect`) та `ILockedAreaEffect` (і класом `LockedAreaEffect`):
  - **`SubEffects`** (`ISubEffect[]`): Масив сконфігурованих саб-ефектів.
  - **`Owners`** (`HashSet<ISubEffectOwner>`): Множина активних власників, що наразі утримують цей ефект в активному стані.
  - **`ActivateByOwner(IChip chip, ISubEffectOwner owner) → bool`**: Активація ефекту із зазначенням батьківського контексту. Додає `owner` до `Owners` і активує ефект, якщо він ще не був активним.
  - **`DeactivateByOwner(IChip chip, ISubEffectOwner owner, bool force = false)`**: Деактивація ефекту із зазначенням батьківського контексту. Видаляє `owner` з `Owners` і виконує деактивацію лише тоді, коли `Owners.Count == 0`.

Докладніше про систему блокувань (Blocking Settings, Combined Blocking State) див. у документі **[Chip Effect Blockers](../Features/ChipEffectBlockers.md)**.

---

### `Effect.cs`
Базовий клас для всіх ефектів. Реалізує `IEffect` та надає віртуальні методи для керування життєвим циклом ефекту:
- **`sortingSpriteRenderers`** (`List<SpriteRenderer>`): Список рендерерів ефекту, порядок сортування яких має синхронізуватися з сортуванням чіпа через `IChipSortingLayer`.
- **`Init(IChip chip, int effectId)`**: Ініціалізує ефект, зберігає `effectId`, налаштовує позицію залежно від розміру чіпа, застосовує `AutoSizeType`, реєструє всі `sortingSpriteRenderers` у `chip.SortingLayer.AddSortingLayer()`, деактивує за замовчуванням.
- **`OnDestroy()`**: Гарантовано зупиняє delay-корутини саб-ефектів та видаляє всі `sortingSpriteRenderers` з `chip.SortingLayer.RemoveSortingLayer()`.
- **`Activate(IChip chip) → bool`**: Вмикає ефект. Якщо `deactivateOnMove = true` і фішка наразі рухається (`chip.IsMoving`), активація відкладається до завершення руху (`restoreStateAfterMove = true`, `IsActive = false`) і повертається `false`. Якщо `effectId` є в `HideEffectIds`, викликає `Deactivate` та повертає `false`. При успішній активації сповіщає `Chip?.SortingLayer?.SetEffectActive(effectId, true)` та викликає `chip.BlockingState.ApplyBlock(BlockingSettings)`.
- **`ActivateByOwner(IChip chip, ISubEffectOwner owner) → bool`**: Реєструє `owner` у списку `owners` (`Owners`) і викликає `Activate(chip)`, якщо ефект ще не активний.
- **`Deactivate(IChip chip, bool force = false)`**: Вимикає ефект. Сповіщає `Chip?.SortingLayer?.SetEffectActive(effectId, false)`. При `force = true` — негайна зміна стану через `animator.Play("Deactivate", -1, 1f)` та `animator.Update(0f)`.
- **`DeactivateByOwner(IChip chip, ISubEffectOwner owner, bool force = false)`**: Видаляє `owner` з `owners`. Якщо `owners.Count == 0` (всі батьківські ефекти деактивувалися), викликає `Deactivate(chip, force)`.
- **`Owners`**: Публічна властивість для доступу до активних батьківських ефектів (`HashSet<ISubEffectOwner>`).
- **`GetId()`**: Повертає збережений `effectId`.
- **`OnChangedCell(ICell sourceCell, ICell targetCell)`**: Викликається при переміщенні фішки. Якщо `parentType` встановлено в `ParentCell`, ефект переприв'язується до нової клітинки.
- **`OnInteractionOverCellChanged` / `OnInteractionUnderCellChanged`**: Обробка зміни клітин (`ICell`) під час Drag-and-Drop.
- **`OnMovingStateChanged(IChip chip, bool isMoving)`**: Керує відображенням ефекту при зміні стану руху:
  - При `isMoving == true`: якщо увімкнено `deactivateOnMove`, деактивує ефект (`Deactivate(chip)`) та позначає його для відновлення (`restoreStateAfterMove = true`) ТІЛЬКИ якщо ефект був активний (`IsActive == true`); якщо ефект був неактивний, скидає `restoreStateAfterMove = false`.
  - При `isMoving == false`: якщо `restoreStateAfterMove == true`, скидає прапорець `restoreStateAfterMove = false` та повторно активує ефект (`Activate(chip)`).
- **`OnChipAnimationTrigger(string triggerName)`**: Віртуальний метод для реакції на анімаційні тригери власника-чіпа. За замовчуванням порожній.
- **`TryDestroyEffect(IChip, EffectDestroyingSettings, EffectDestroyingRuntimeData) → bool`**: Якщо `NeighboringMergeCount` не перевищує кількість станів у `AdditionalStates`, відправляє тригер відповідного додаткового стану; коли всі додаткові стани вичерпано (або масив порожній) — деактивує ефект і повертає `true`.

**EffectParentType** (enum):
- `ParentChip`: Ефект прикріплений до трансформу фішки.
- `ParentChipAnimationNode`: Ефект прикріплений до дочірнього об'єкта `AnimationNode` (використовується для анімацій вильоту).
- `ParentCell`: Ефект прикріплений до трансформу клітинки (слідує за клітинкою, а не фішкою).
- `ParentCellWithoutRotation`: Ефект прикріплений до трансформу клітинки, але ігнорує її поворот.

**Налаштування руху**:
- `deactivateOnMove`: Якщо `true`, ефект автоматично деактивується під час руху/перетягування фішки, щоб зменшити візуальний шум.
- `restoreStateAfterMove`: Внутрішній захищений прапорець (`protected bool`) для відновлення активного стану після завершення руху. Встановлюється в `true` тільки тоді, коли ефект був дійсно активний (`IsActive == true`) на момент початку руху або якщо `Activate()` викликано під час руху фішки. Після зупинки фішки скидається в `false` при виклику `Activate(chip)`.

**Налаштування життєвого циклу (Lifecycle Settings)**:
- `destroyAfterActivate` (bool): Якщо `true`, ефект автоматично запускає самознищення (Destroy) свого `gameObject` після активації.
- `destroyDelayAfterActivate` (float): Затримка в секундах перед самознищенням після активації.
- `SkipDestroy()`: Метод відв'язує ефект від його власника-чіпа (`transform.SetParent(null)`) та встановлює прапорець `isSkipDestroy = true`. Це дозволяє ефекту дограти свою анімацію та самознищитися незалежно від життєвого циклу чіпа (наприклад, для ефекту злиття `MergeLight` на знищуваному чіпі).
- `IsSkipDestroy` (bool): Властивість, яка вказує, чи потрібно пропустити автоматичне знищення цього ефекту разом із власником чіпа в методі `DestroyEffects`.

**AutoSizeType** (enum):
- `None`: Без автомасштабування.
- `ScaleByChipSize`: `localScale = (chipSize.x, chipSize.y, 1)`.
- `ScaleByMaxChipSize`: `localScale = (max, max, 1)`.
- `ScaleByMinChipSize`: `localScale = (min, min, 1)`.
- `ScaleByAverageValue`: `localScale = (avg, avg, 1)`.
- `ScaleByAverageValueOnlyMinValue`: Масштабує тільки менший вимір до середнього значення.

**Додаткові можливості**:
- **Animator Integration**: Якщо налаштовано `sendAnimatorTrigger`, методи `Activate` та `Deactivate` автоматично відправляють тригери `"Activate"` та `"Deactivate"` в компонент `Animator`, а також скидають протилежні тригери для запобігання анімаційним артефактам.
- **`SendTrigger(string triggerName, bool allowRepeat = false)`**: Дозволяє відправити довільний тригер в `Animator` ефекту. Використовується для спеціальних взаємодій, таких як анімація при спробі перетягнути заблокований чіп (`MoveLocked`). Параметр `allowRepeat` дозволяє ігнорувати налаштування `dontRepeatTrigger` для конкретних викликів.
- **`ResetTrigger(string triggerName)`**: Скидає вказаний анімаційний тригер в `Animator` ефекту. Викликається при переключенні анімаційних станів, щоб запобігти конфліктам між протилежними тригерами (наприклад, скидає `"Deactivate"` перед надсиланням `"Activate"`). Безпечно обробляє випадок, коли `Animator` значення `null`.
- **`HasState(string stateName)`**: Перевіряє наявність анімаційного стану з вказаним ім'ям у шарах `Animator` перед викликом `animator.Play`, запобігаючи помилкам `State could not be found` у разі відсутності стану.

**Підсистема сабефектів (`Effect.SubEffects.cs`, `SubEffect.cs`)**:
Базовий клас `Effect` реалізує `ISubEffectOwner` та підтримує масив сабефектів (`SubEffects`), що дозволяє зв'язувати дочірні ефекти з основним ефектом:
- **`SubEffect : ISubEffect`**:
  - `effectId` (`[SerializeField] private int`): ID сабефекту з `EffectConsts`.
  - `activateDelay` (`[SerializeField] private float`, дефолт `-1`): Затримка перед активацією. Значення `<= 0` означає миттєву активацію, `> 0` — запуск корутини із затримкою.
  - `deactivateDelay` (`[SerializeField] private float`, дефолт `-1`): Затримка перед деактивацією. Значення `<= 0` або виклик з `force = true` означає миттєву деактивацію, `> 0` — запуск корутини із затримкою.
- **Синхронізація життєвого циклу та множинні батьки**:
  - Керування корутинами затримок інкапсульовано у словнику `delayCoroutines` (`Dictionary<int, Coroutine>` в `Effect` та `Dictionary<int, Coroutine>` в `LockedAreaEffect`).
  - При `ActivateSubEffects(chip)`: зупиняє активні корутини та викликає `chip.GetEffect(se.EffectId)?.ActivateByOwner(chip, this)` для всіх сабефектів (миттєво або з затримкою `ActivateDelay`). Передає `this` як батьківський `ISubEffectOwner`.
  - При `DeactivateSubEffects(chip, force)`: зупиняє активні корутини та викликає `chip.GetEffect(se.EffectId)?.DeactivateByOwner(chip, this, force)` (миттєво при `force` чи `DeactivateDelay <= 0`, або з затримкою `DeactivateDelay`). Передає `this` як батьківський `ISubEffectOwner`.
  - **Множинні батьки (Multiple Parents)**: якщо саб-ефект одночасно прив'язаний до кількох батьківських ефектів (наприклад, до блокера на фішці та до `LockedAreaEffect` ділянки), кожен батько реєструє себе в `Owners` саб-ефекту (`HashSet<ISubEffectOwner>`). При знятті одного з батьків саб-ефект залишається активним (`IsActive == true`), оскільки `Owners.Count > 0`. Саб-ефект деактивується лише тоді, коли деактивується останній активний батько (`Owners.Count == 0`).
  - При `OnDestroy()`: гарантовано зупиняє всі запущені delay-корутини.

---

### `ChipMaterialEffect.cs`
Базовий клас для візуальних ефектів, що керують матеріалами чіпа та анімують параметри шейдера без витоків пам'яті:
- Наслідує `Effect`.
- Поле `effectMaterial` (`Material`): спільний екземпляр матеріалу (`sharedMaterial`), призначений для цього ефекту.
- Поле `isMaterialAnimating` (`bool`): вказує, чи триває покадрова анімація властивостей матеріалу.
- **Життєвий цикл**:
  - `Init(Chip, int)`: реєструє `effectMaterial` у `Chip.MaterialController` за унікальним `effectId`.
  - `Activate(Chip)`: перемикає `sharedMaterial` рендерерів чіпа на `effectMaterial`, встановлює `isMaterialAnimating = true`, форсує негайне оновлення аніматора `animator.Update(0f)` та викликає `UpdateMaterialProperties(0f)`.
  - `Deactivate(Chip, bool)`: якщо `force`, скидає `isMaterialAnimating = false` та одразу відновлює дефолтний матеріал; інакше встановлює `isMaterialAnimating = true` для програвання анімації деактивації.
  - `OnAnimationEnd()`: Animation Event метод, що викликається в кінці кліпів анімації:
    - При `IsActive == true` (Activate): встановлює `isMaterialAnimating = false` та викликає `ClearPropertyBlock()` для відновлення статичного/динамічного батчингу.
    - При `IsActive == false` (Deactivate): встановлює `isMaterialAnimating = false` та відновлює вихідний матеріал через `RestoreDefaultMaterial(effectId)`.
- **Робота з шейдерами та батчингом**:
  - `UpdateMaterialProperties(float dt)`: віртуальний метод для оновлення параметрів шейдера через MPB під час анімації.
  - `ClearPropertyBlock()`: викликається після закінчення анімації для скидання MPB (`renderer.SetPropertyBlock(null)`), що миттєво об'єднує всі чіпи з цим матеріалом у єдиний спільний Draw Call / Sprite Batch.

---

### `ChipMaterialController.cs`
Компонент на фішці (`IChipMaterialController`), що керує `SpriteRenderer.sharedMaterial` та `MaterialPropertyBlock`:
- Кешує вихідний `DefaultMaterial` чіпа.
- Зберігає реєстр матеріалів ефектів `Dictionary<int, Material>`.
- Надає методи `ApplyEffectMaterial`, `RestoreDefaultMaterial`, `SetPropertyFloat/Color/Vector` та `ClearPropertyBlock`.

---

### `ChipSortingLayer.cs`
Компонент на фішці ([ChipSortingLayer.cs](../../../Scripts/Chips/Components/ChipSortingLayer.cs), реалізує `IChipSortingLayer`), що централізовано керує порядком сортування (`sortingOrder`) усіх рендерерів фішки (`SortingLayers`, динамічний список `List<SortingLayerData>`). Зберігає відносну візуальну глибину між шарами чіпа при зміні станів, руху, активації ефектів, програванні анімацій або примусовому ручному оверрайді:

- **Dynamic Layer Management**:
  - `AddSortingLayer(SpriteRenderer renderer)` — динамічно додає рендерер (наприклад, з ефекту), кешує його вихідний `CachedOrder` та миттєво синхронізує його порядок з поточним станом сортування фішки.
  - `RemoveSortingLayer(SpriteRenderer renderer)` — відновлює вихідний `CachedOrder` рендерера та видаляє його зі списку `SortingLayers`.
- **Movement Sorting (`MovingOrderOffset`)**: Додає зсув (за замовчуванням `110`) під час перетягування користувачем або польоту фішки (`isMoving == true`).
- **Effects Sorting (`EffectsSortingData`)**: Масив `EffectSortingData[]` (`EffectId` + `AdditionalOrder`). Ефекти при `Activate` та `Deactivate` автоматично сповіщають `SetEffectActive(effectId, isActive)`.
- **Animation Sorting (`AnimationsSortingData`)**:
  - Налаштовується масивом `AnimationSortingData[]` (`TriggerName`, `AdditionalOrder`).
  - При виклику `Chip.SendTrigger(trigger)` надсилається сповіщення `OnAnimationTrigger(trigger)`.
  - Автоматично інспектує стани `Animator` (`GetCurrentAnimatorStateInfo(0)` та `GetNextAnimatorStateInfo(0)`), знаходить стан із ім'ям `triggerName` і зчитує точну тривалість кліпу (`state.length`).
  - Застосовує `currentAnimationOffset` до всіх рендерерів і запускає корутину `AnimationSortingCoroutine(duration)`. Після завершення анімації оффсет скидається, а сортінг рендерерів повертається до норми.
  - Будь-який новий тригер або `OnDisable` негайно перериває активну корутину і скидає анімаційний зсув.
- **Manual Sorting Override**:
  - `SetSortingOrderOverride(int offset)` — примусово встановлює фіксований зсув поверх усіх інших станів.
  - `ClearSortingOrderOverride()` — знімає примусовий оверрайд.
- **Priority Hierarchy**:
  У системі діє суворе правило пріоритетів:
  ```
  sortingOrderOverride > isMoving > activeEffects > animationOffset > baseOrder
  ```
  Детальніше див. у розділі [Sorting Layer and Visual Depth Management](../Chips/Chip.md#sorting-layer-and-visual-depth-management).

---

## Effect Destroying System

Система руйнування ефектів дозволяє ефектам поступово руйнуватися при сусідніх злиттях.
Докладніше див. у документі **[Chip Effect Blockers](../Features/ChipEffectBlockers.md#effect-destroying-system)**.

---

## Implemented Effects

### 1. Merge Available
**Клас**: `MergeAvailableEffect.cs` (збірка `MergeBase.Merge2`)
**Використовується в**: [Merge2Module](../Chips/Merge2Module.md)

Активується на фішці, яка знаходиться "знизу", коли гравець заносить над нею іншу фішку, з якою можливе злиття (додається через `ChipEffectsData.OtherEffects` під ключем `EffectConsts.MergeAvailable`).
- **Особливості**:
  - `autoPosition`: Центрує ефект відносно фішки.
  - Використовує `Animator` з тригерами `Activate` та `Deactivate`.
  - Відстежує внутрішній стан `isActive` для запобігання повторним викликам `Activate` та `Deactivate` (окрім примусового очищення з `force = true`).
  - Масштабування визначається через `AutoSizeType` у базовому `Effect`.

### 2. Cell Highlight
**Клас**: `CellHighlightEffect.cs`
**Використовується в**: [Chip](../Chips/Chip.md)

Динамічно створює та відображає підсвітку под фішкою. Підтримує багатокоміркові фішки, створюючи сітку хайлайтів відповідно до розміру (`Size`) фішки.
- **Параметри**:
  - `highlightPrefab`: Префаб візуального елемента підсвітки.
  - `color`: Колір підсвітки.
  - `order`: Зсув по осі Z для правильного рендерингу над полем.
- **Shared Material**: Перший створений хайлайт генерує `Material` (через `SpriteRenderer.material`), всі наступні використовують `sharedMaterial` для спільного кольору.
- **Адаптація до архітектури**:
  - Використовує інтерфейс `ICell` для визначення цільових клітинок.
  - Впроваджено перевірку заблокованих зон через `IFieldGrid.HasBlockedCells`: якщо хоча б одна клітинка під фішкою заблокована, підсвітка приховується для візуалізації неможливості розміщення.
- **Extensibility**: Клас спроектований для наслідування та перевизначення:
  - `CreateHighlights()`: Віртуальний — базова реалізація створює сітку за `chipSize`. Може бути перевизначений для іншої геометрії (наприклад, [§ 6 Power Booster Connector Highlight](#6-power-booster-connector-highlight)).
  - `DestroyHighlights()`: Віртуальний — очищує `highlights` список та `sharedMaterial`.
  - `CreateHighlight(Vector3)`: Віртуальний — створює один елемент підсвітки з префабу.
  - `OnChangedCell(ICell, ICell)`: Віртуальний — реагує на зміну клітинки (активація/деактивація `gameObject`).

### 3. Container Requirements
**Клас**: `ContainerHintEffect.cs`
**Реалізує**: `IEffectContainerHint`
**Використовується в**: [ContainerModule](../Chips/ContainerModule.md)

Відображає Panel з іконками предметів, які необхідні контейнеру для виконання квесту, а також показує візуальні підказки (Hint).

- **Компоненти та Налаштування**:
  - `Animator`: Керує анімацією появи (`Activate`), зникнення (`Deactivate`) панелі та відтворення підказки (`Hint`).
  - `layoutForElements`: Контейнер для іконок предметів.
  - `flipX` (bool): Налаштування фліпнутого режиму по осі X. При активації змінює `layoutForElements.localPosition.x` на мінусове значення (`-Mathf.Abs(x)`) та інвертує масштаб створених елементів (`localScale.x = -1f`).
- **Логіка (`UpdateElements` / `Hint`)**:
  1. Отримує поточний список вимог (`containers`).
  2. Застосовує трансформацію `ApplyFlipX()` для `layoutForElements`.
  3. Очищає старі елементи та створює нові префаби (`ContainerElementPrefab`) для кожної вимоги в `layoutForElements` із врахуванням масштабу по осі X (`flipX ? -1f : 1f`).
  4. Якщо контейнер заповнений (`isFull`), викликає `ClearElements` та деактивує ефект.
  5. При спавні, зміні клітинки або тапі запускає підказку `Hint(bool force)` (через Animator-тригер `"Hint"` з налаштованою затримкою або миттєво).
  6. При активному туторіалі (`ITutorialManager.ActiveTutorial != null`) або відсутності сумісних фішок на полі візуальна підказка не відображається, окрім випадків примусового виклику (`force = true`).

### 4. Generator Charged
**Використовується в**: [GeneratorModule](../Chips/GeneratorModule.md)

Візуальний ефект, що активується, коли генератор повністю зарядився і готовий до створення нової фішки.
- **Активація**: Коли `IsCharged` стає `true` (через поле `chargedEffect`).
- **Деактивація**: Після успішної генерації фішки або під час процесу перезарядки.
- **Тип**: Використовує базовий клас `Effect`. Зазвичай це cyclic idle-анімація (світіння, пульсація), що показує гравцеві готовність об'єкта до взаємодії.

### 5. Generator Charging
**Клас**: `ChargingEffect.cs`
**Реалізує**: `IChargingEffect`
**Використовується в**: [GeneratorModule](../Chips/GeneratorModule.md), [WaitEvolutionModule](../../../../MergeCommon/Docs/UA/Chips/WaitEvolutionModule.md)

Візуалізує процес заряджання таймера (генератора або модуля очікування еволюції). Відображає прогрес у вигляді таймера-секундоміра (через зміну параметра матеріалу `_GrayProgress` та обертання стрілки-вказівника `arrowTransform`).
- **Метод `OnCharging(float progress)`**: Отримує значення від 0 до 1 та оновлює візуалізацію.

### 6. Power Booster Connector Highlight
**Клас**: `PowerBoosterConnectorCellsHighlightEffect.cs` (наслідує `CellHighlightEffect`)
**Використовується в**: [PowerBoosterModule](../Chips/PowerBoosterModule.md)

Підсвічує клітинки, за якими спостерігає бустер (його `ObservedCellPositions`), показуючи гравцеві зону впливу Power Booster.
- **Параметри**:
  - `globalAlpha`: Глобальна прозорість ефекту (шейдерний параметр `_Alpha`).
  - `distractionAmount`: Інтенсивність візуального спотворення (шейдерний параметр `_DistractionAmount`).
  - `waitTimeBeforePowerEffect`: Час очікування перед першим запуском анімації Power Effect.
- **Power Effect**: Корутіна `StartPowerEffect` після `waitTimeBeforePowerEffect` секунд відправляє анімаційний тригер `"PowerBooster"` на чіп та ефект, потім перезапускається з подвоєним інтервалом.
- **CreateHighlights()**: Перевизначає базовий метод — створює хайлайти за позиціями `connectorCellPositions` (зміщення відносно `originCellPosition` бустера), а не за сіткою `chipSize`.
- **OnChangedCell**: Перевизначає базовий — оновлює `originCellPosition` та `connectorCellPositions` з `CellSubscriber.ObservedCellPositions`, потім перестворює хайлайти.
- **Deactivate**: Зупиняє корутіну Power Effect та скидає `globalAlpha` до 0.
- **Update**: Кожен кадр оновлює шейдерні параметри `_Alpha` та `_DistractionAmount` на `sharedMaterial`.

### 7. Power Booster Join Links
**Клас**: `PowerBoosterJoinEffect.cs` (наслідує `Effect`, реалізує `IEffectPowerBoosterJoin`)
**Використовується в**: [PowerBoosterModule](../Chips/PowerBoosterModule.md)

Відповідає за динамічні particle-лінки між бустером і кожною активною ціллю `IPowerBoosterTarget`.
- **Join API**: `PowerBoosterModule` викликає `OnJoin`/`OnLeave` через контракт `IEffectPowerBoosterJoin` (`EffectPowerBoosterJoinRef`) під час додавання/зняття підсилення.
- **JoinPoints**: Ефект використовує `JoinPoints` бустера та цілі, обирає найближчі кандидати, а далі періодично перебіндовує активні лінки через корутіну `ChangeJoinPointsCoroutine` (`changeJoinPointsTime`).
- **Cleanup**: `OnLeave` і `Deactivate` зупиняють particle systems, планують `Destroy` по `startLifetime` і очищують runtime-словник лінків; `SetMoving(true)` у бустері також викликає `joinEffect.Deactivate(...)`.

### 8. Shadow Effect
**Клас**: `ShadowEffect.cs`
**Реалізує**: `IShadowEffect`
**Використовується в**: [Chip](../Chips/Chip.md)

Забезпечує постійну тінь під фішкою, яка динамічно реагує на стан руху та зміну висоти підйому чіпа.
- **Особливості**:
  - **Динамічне сортування через SortingLayers**: `shadowRenderer` призначається у `sortingSpriteRenderers` і автоматично реєструється в `ChipSortingLayer` під час `Init`. Сортування тіні під час руху, активації ефектів та анімацій централізовано контролюється компонентом сортування чіпа.
- **Динамічна висота (`OnHeightChanged`)**: Реалізує інтерфейс `IShadowEffect`. Метод `OnHeightChanged(float height)` викликається під час перетягування фішки або польоту та динамічно змінює:
  - `transform.localPosition` на основі `shadowOffsetPerOneHeight * height`.
  - `transform.localScale` на основі `shadowScalePerOneHeight * height * Vector3.one`.
- **Синхронізація альфи (`alphaFollowDuration`)**: Після виклику `Activate` або `Deactivate` ефект відслідковує прозорість (`color.a`) першого спрайт-рендерера чіпа (`chip.SortingLayer.SortingLayers[0].Renderer`) протягом часу `alphaFollowDuration` (за замовчуванням `0.5f`) та дублює її для `shadowRenderer`. Забезпечує плавне відображення або згасання тіні під час анімацій появи чи зникнення чіпа.
  - При `OnChipAnimationTrigger(string triggerName)` ефект миттєво синхронізує альфу тіні з поточною альфою чіпа (`SetShadowAlpha(chipRenderer.color.a)`), що усуває 1-кадрову затримку на початку анімацій (наприклад, `Spawn`).
  - При `Deactivate(chip, force = true)` відслідковування скасовується, а альфа тіні миттєво встановлюється в `0f`.
  - При `Deactivate(chip, force = false)` запускається корутина відслідковування згасання альфи до повної прозорості одночасно з чіпом.
- **Сортування**: Оскільки `shadowRenderer` налаштовується у `sortingSpriteRenderers`, керування сортуванням під час руху, анімацій та оверрайдів повністю делеговано базовому `Effect` та `ChipSortingLayer` (на величину `MovingOrderOffset` чіпа), що гарантує знаходження тіні під спрайтом фішки, але над полем.
- **Вплив ефектів на Sorting Order**: Ефекти при активації (`Effect.Activate`) та деактивації (`Effect.Deactivate`) автоматично сповіщають `chip.SortingLayer.SetEffectActive(effectId, isActive)`. Якщо на фішці налаштовано `EffectSortingData` для цього ефекту, порядок сортування всіх рендерерів зміщується на `AdditionalOrder`. У системі діє ієрархія пріоритетів `sortingOrderOverride > isMoving > activeEffects > animationOffset`: ручний оверрайд перекриває всі стани, рух має пріоритет над ефектами, а ефекти — над анімаційними зсувами.

### 9. Merge Light
**Константа**: `EffectConsts.MergeLight` (ID 9)
**Клас**: `MergeLightEffect.cs`
**Реалізує**: `IEffectMergeLight`
**Використовується в**: `MergeLightDragFeedback`, [ChipEvolutionExecutor](../../../Scripts/Chips/Evolution/ChipEvolutionExecutor.cs) (`EvolutionBehaviorSettings.PlayMergeLight` для [TapEvolutionModule](../../../../MergeCommon/Docs/UA/Chips/TapEvolutionModule.md), [WaitEvolutionModule](../../../../MergeCommon/Docs/UA/Chips/WaitEvolutionModule.md), [UnlockAreaModule](../../../../MergeCommon/Docs/UA/Chips/UnlockAreaModule.md))

Візуальний ефект спалаху або підсвічування, який відтворюється на результуючій фішці після успішного злиття або при еволюції (`TapEvolutionModule`, `WaitEvolutionModule`, `UnlockAreaModule`).
- **Особливості**:
  - **Класичний варіант (Merge)**: Активація відбувається автоматично після успішного виконання злиття через систему фідбеку `MergeLightDragFeedback` за допомогою методу `Activate(chip)`.
  - **Малий спалах (`IEffectMergeLight.Little`)**: Підтримує спеціалізовану властивість `bool Little { get; set; }`. При її встановленні (`mergeLight.Little = true`) значення миттєво передається в Animator-параметр `"Little"`, спрямовуючи анімацію в стан малого спалаху (використовується при еволюціях через `ChipEvolutionExecutor`, зокрема для `TapEvolutionModule`, `WaitEvolutionModule` та `UnlockAreaModule`).
  - Оскільки попередній чіп знищується, а новий з'являється на його місці, ефект допомогає зробити перехід візуально безшовним. Прапорець `destroyAfterActivate` зазвичай дорівнює `true`, що дозволяє йому автоматично самоочиститися з поля після завершення анімації спалаху.

### 10. Merge Hint
**Константа**: `EffectConsts.MergeHint` (ID 10)
**Використовується в**: `MergeHintDragFeedback`

Візуальний підказка (наприклад, анімоване сяйво або пульсація), яка активується на всіх сумісних фішках-цілях та контейнерах під час початку перетягування (Drag Start).
- **Особливості**:
  - Активація керується через `MergeHintDragFeedback`, який підписується на lifecycle перетягування через `IDragFeedback`.
  - Для уникнення просідання FPS при великій кількості об'єктів на полі, активація ефектів розподіляється по кадрах (порціями через корутіну).
  - Збір сумісних цілей делегується в `IChipCollections.CollectHintTargets(chip, hintTargetChips)`, який опитує всі зареєстровані `IChipCollectionHandler` (зокрема `Merge2CollectionHandler` для злиття та `ContainerCollectionHandler` для контейнерів) із дедуплікацією через `HashSet<IChip>`.
  - При завершенні перетягування (Drag End) всі активовані ефекти `MergeHint` деактивовуються.

### 11. Tap Hint (`TapEvolutionEffectConsts.TapHint`)
**Клас**: `HintEffect.cs`
**Реалізує**: `IEffectHint`
**Використовується в**: [TapEvolutionModule](../../../../MergeCommon/Docs/UA/Chips/TapEvolutionModule.md) (аналогічна підказка `LockedAreaEffectConsts.UnlockTapHint` з ID `14` використовується в [UnlockAreaModule](../../../../MergeCommon/Docs/UA/Chips/UnlockAreaModule.md), а `ResourceEffectConsts.ResourceTapHint` з ID `15` — у [ResourceModule](../../../../MergeCommon/Docs/UA/Chips/ResourceModule.md))

Візуальна підказка для фішок, що реагують на тап (наприклад, що еволюціонують).
- **Особливості**:
  - Реалізує `IEffectHint` для відтворення візуальної підказки `Hint(bool force)`.
  - Відтворює тригер `"Hint"` в Animator із затримкою (`delay`) або миттєво (`force = true`).
  - При активному туторіалі (`ITutorialManager.ActiveTutorial != null`) візуальна підказка не відображається, окрім випадків примусового виклику (`force = true`).
  - Спрацьовує автоматично при спавні фішки, зміні клітинки (`OnChangedCell`), або при тапі користувача.

### 12. Glow Effect
**Константа**: `EffectConsts.GlowEffect` (ID 12)
**Клас**: базовий `Effect.cs` (приклад префабу: [GlowEffect.prefab](../../../Examples/Common/Prefabs/Effects/GlowEffect/GlowEffect.prefab))

Візуальний ефект світіння, що підключається як префаб з базовим компонентом `Effect` та анімаціями станів (`GlowEffect_Activate`, `GlowEffect_Idle`, `GlowEffect_Deactivate`).

### 13. Sepia Effect
**Константа**: `EffectConsts.SepiaEffect` (ID 13)
**Клас**: `SepiaEffect.cs` (наслідує `ChipMaterialEffect`)

Візуальний ефект, що застосовує спільний сепія-матеріал до рендерерів чіпа та динамічно керує шейдерним параметром `_Intensity`.
- **Особливості**:
  - Наслідує `ChipMaterialEffect`, реєструючи `effectMaterial` у `ChipMaterialController`.
  - Містить серіалізоване поле `[Range(0f, 1f)] intensity` та властивість `Intensity`, значення яких може анімуватися за допомогою Unity Animation Clips / Animator.
  - У методі `UpdateMaterialProperties` передає значення `intensity` у `MaterialPropertyBlock` через `Chip.MaterialController.SetPropertyFloat(IntensityPropertyId, intensity)` без створення інстансів матеріалу.
  - Підтримує скидання MPB у `OnAnimationEnd()` для відновлення статичного/динамічного батчингу або повернення дефолтного матеріалу при деактивації.

### 101. Box Effect
Ефект коробки. Докладніше про налаштування та використання див. у документі **[Chip Effect Blockers](../Features/ChipEffectBlockers.md#blocker-effects-move-locked-web-box-box-and-web)**.

### 102. Web Effect
Ефект павутини. Докладніше про налаштування та використання див. у документі **[Chip Effect Blockers](../Features/ChipEffectBlockers.md#blocker-effects-move-locked-web-box-box-and-web)**.

### 103. Move Locked Effect
Ефект блокування переміщення. Докладніше про налаштування та використання див. у документі **[Chip Effect Blockers](../Features/ChipEffectBlockers.md#blocker-effects-move-locked-web-box-box-and-web)**.

### 104. Box And Web Effect
Комбінований ефект коробки та павутини. Докладніше про налаштування та використання див. у документі **[Chip Effect Blockers](../Features/ChipEffectBlockers.md#blocker-effects-move-locked-web-box-box-and-web)**.
