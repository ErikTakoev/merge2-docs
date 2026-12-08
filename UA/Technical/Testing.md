# Testing

[← На Головну](../Main.md)


Проект використовує комбінацію Integration та Unit тестів для забезпечення стабільності.

## Integration Tests
> [!IMPORTANT]
> Інтеграційні тести підтримуються починаючи з версії Unity **6000.0**.

Розташовані в `Assets/Expecto/MergeClassic/Tests/Integration/` (збірка `MergeClassic.Tests`). Перевіряють роботу системи в зборі на реальному полі (або його емуляції).

### ChipBaseTests
Тести базової функціональності створення, переміщення та злиття чіпів.

#### CreateChip_SpawnChips
- **Мета**: Перевіряє коректність спавну чіпів різних розмірів через `IChipFactory` та `IFreeCellFinder`.
- **Сценарій**: Заповнює поле чіпами різних розмірів від центру, використовуючи `FindNearestFreeCell` для пошуку вільних клітинок. Перевіряє цілісність посилань між чіпами та клітинками після спавну.

#### CreateChip_SpawnCarTomato4_UntilFieldFull
- **Мета**: Перевіряє послідовний спавн багатокоміркових фішок `CarTomato_4` (розміром 3x2) до повного заповнення поля, коректність зміщення `AnimationNode` та миттєву синхронізацію прозорості (альфи) між спрайт-рендерером фішки та `ShadowEffect`.
- **Сценарій**: Знаходить найближчу вільну зону 3x2 від центру поля через `FindNearestFreeCell` та створює фішку `CarTomato_4`. Перевіряє, що `AnimationNode.localPosition` дорівнює `(0,0,0)` одразу після `CreateChip`, змінює координати після відправки тригеру `SendTrigger(Spawn)`, а альфа рендерера чіпа та рендерера тіні дорівнює 0 (миттєва синхронізація). Продовжує спавн кожні 3 секунди до повного заповнення поля та валідує консистентність сітки поля (`AssertFieldConsistency`).

#### CreateChip_DraggingChip
- **Мета**: Перевіряє коректність переміщення чіпів через drag-and-drop.
- **Сценарій**: Створює кілька чіпів на полі та симулює перетягування одного з них на іншу позицію. Перевіряє цілісність поля після переміщення.

#### DraggingChip_RandomMoves
- **Мета**: Перевіряє стабільність системи при великій кількості випадкових переміщень.
- **Сценарій**: Заповнює поле чіпами, потім виконує 5200 випадкових drag операцій між випадковими клітинками. Перевіряє цілісність поля після всіх операцій.

#### MergeableChip_NextChipIsBiggerThanParent
- **Мета**: Перевіряє коректність злиття чіпів, коли результуючий чіп більший за вихідні.
- **Сценарій**: Створює чіпи різних розмірів та симулює злиття меншого чіпа з більшим, що призводить до створення ще більшого чіпа. Перевіряє кількість чіпів та цілісність поля після злиття.

### ChipGeneratorTests
Тести функціональності ручного генератора чіпів (`IsAutoGeneration = false`, компілюються за наявності `MERGE_BASE_GENERATOR`).

#### ManualGenerator_SpawnsChipOnTapAndRecharges
- **Мета**: Перевіряє, що генератор створює чіпи при тапі, використовує заряди та коректно перезаряджається.
- **Сценарій**: Створює заряджений генератор, симулює тапи для використання всіх зарядів. Перевіряє, що чіпи були створені, генератор перейшов у стан перезарядки, а після очікування знову заряджений з відновленою кількістю зарядів.

#### ManualGenerator_SpawnsChipWithMoveLockedEffect
- **Мета**: Демонструє та перевіряє ініціалізацію й візуальне застосування блокер-ефекту `EffectConsts.Blockers.MoveLockedEffect` на ручному генераторі.
- **Сценарій**: Створює ручний генератор на позиції `(3, 3)`, додає `EffectConsts.Blockers.MoveLockedEffect` до `RuntimeData.EffectEnables`, викликає `UpdateVisual()` та очікує завершення `TestHelper.WaitForSingleRun()`.

#### ManualGenerator_Taps
- **Мета**: Перевіряє процес ручної генерації за допомогою послідовних тапів на генератор, його подальшу повну розрядку та еволюцію.
- **Сценарій**: Створює генератор, який еволюціонує в наступну фішку. Симулює тапи на генератор для створення фішок до вичерпання ліміту зарядів, після чого чекає закінчення інтервалу, робить додатковий тап і перевіряє, що генератор успішно знищився/еволюціонував у наступний чіп.

#### ManualGenerator_EvolutionIntoNull
- **Мета**: Перевіряє, що генератор знищується після використання всіх перезарядок, коли `EvolutionProvider = null`.
- **Сценарій**: Створює копію ChipData через `Clone()`, встановлює `TotalRecharges = 1` через `GetModuleData<ChipGeneratorData>()`. Використовує всі заряди генератора. Перевіряє, що генератор був знищений (клітинка порожня).

#### ManualGenerator_EvolutionIntoNextChip
- **Мета**: Перевіряє, що генератор еволюціонує в наступну фішку через `EvolutionProvider` після використання всіх перезарядок.
- **Сценарій**: Створює копію ChipData через `Clone()`, встановлює `TotalRecharges = 1` та `EvolutionProvider` (`ConstantEvolutionProvider`) через `GetModuleData<ChipGeneratorData>()`. Використовує всі заряди. Перевіряє, що генератор замінився на `nextChipData`.

#### ManualGenerator_NoSpace
- **Мета**: Перевіряє поведінку генератора при спробі створити чіп, коли на полі немає вільного місця.
- **Сценарій**: Заповнює поле повністю, залишаючи тільки клітинку з генератором. Симулює тап на генератор. Перевіряє, що новий чіп не був створений.

#### ManualGenerator_StartsUncharged_Recharges
- **Мета**: Перевіряє поведінку генератора, який починає без заряду (`IsStartCharged = false`).
- **Сценарій**: Створює копію ChipData через `Clone()`, встановлює `IsStartCharged = false` через `GetModuleData<ChipGeneratorData>()`. Чекає час перезарядки, симулює тап. Перевіряє, що генератор заряджається та створює чіп після тапу.

#### ManualGenerator_CarTomato2_Tap_SpawnedGeneratorsRechargeEffectDeactivated
- **Мета**: Перевіряє, що ручні генератори, створені внаслідок тапу по фішках `CarTomato_2`, не вмикають ефект перезарядки (`GeneratorCharging`) помилково під час та після спавну і зберігають стан деактивації протягом усього часу очікування (2 секунди).
- **Сценарій**: Створює 6 багатокоміркових фішок `CarTomato_2` (розміром 3x2) на полі. Симулює тап на кожну з них через `InputHelper.SimulateTap`. Знаходить усі 12 спавнених генераторів (`TomatoPlant_3_2` та `TomatoPlant_3_3`), знаходить їхній ефект перезарядки `EffectConsts.GeneratorCharging`, і покадрово протягом 2 секунд перевіряє `IsActive == false`. Наприкінці перевіряє цілісність сітки поля (`AssertFieldConsistency`).

#### Evolution_IntoMultipleChips
- **Мета**: Перевіряє, що ручний генератор на останньому заряді та останній перезарядці успішно генерує фішку та еволюціонує у 2 чіпи (`SeedlingContainer_4` та `SeedlingContainer_3`) без виклику події `OnNotEnoughSpaceForEvolution`, повністю заповнюючи поле.
- **Сценарій**: Розміщує генератор на `(0,0)`, залишає порожніми `(0,1)` та `(6,6)`, а решту 46 клітинок заповнює `Tomato_1`. Підписується на подію `IMergeEventHandler.OnNotEnoughSpaceForEvolution`. Симулює тап на `(0,0)`, чекає завершення анімацій та перевіряє, що `OnNotEnoughSpaceForEvolution` не викликалась, а всі 49 клітинок сітки зайняті фішками.

#### Evolution_IntoMultipleChips_NotEnoughSpace
- **Мета**: Перевіряє, що ручний генератор на останньому заряді та останній перезарядці перериває еволюцію та викликає подію `OnNotEnoughSpaceForEvolution`, коли місця для всіх еволюційних чіпів недостатньо, а вільна клітинка залишається незайманою.
- **Сценарій**: Розміщує генератор на `(0,0)`, залишає порожньою тільки клітинку `(6,6)`, а решту 47 клітинок заповнює `Tomato_1`. Підписується на `OnNotEnoughSpaceForEvolution`. Симулює тап на `(0,0)`, чекає та перевіряє, що подія `OnNotEnoughSpaceForEvolution` була викликана, нова фішка не згенерована, клітинка `(6,6)` залишилась порожньою, а поле консистентне.

#### ManualGenerator_MultiGeneration_RandomWeightedSelection
- **Мета**: Перевіряє, що ручний генератор з налаштованим `RandomGenerationProvider` генерує пари випадкових фішок (`Tomato_1` або `Tomato_2`) при кожному тапі згідно з ваговими коефіцієнтами.
- **Сценарій**: Клонує `TomatoPlant_3_1`, встановлює `ChargeCount = 10`, `TotalRecharges = 0` та `EvolutionProvider = null`. Налаштовує `RandomGenerationProvider` з двома опціями однакової ваги (по 50): перша генерує 2x `Tomato_1`, друга — 2x `Tomato_2`. Симулює 10 тапів по генератору. Перевіряє, що на полі знаходиться рівно 21 фішка (1 генератор + 20 згенерованих), серед згенерованих присутні як `Tomato_1`, так і `Tomato_2`, їхня сума дорівнює 20, а поле консистентне.

#### ManualGenerator_SequenceGeneration_CyclesThroughChips
- **Мета**: Перевіряє циклічну генерацію фішок за заданою послідовністю через `SequenceGenerationProvider`.
- **Сценарій**: Клонує `TomatoPlant_3_1`, встановлює `ChargeCount = 6`, `TotalRecharges = 0` та `EvolutionProvider = null`. Налаштовує `SequenceGenerationProvider` з послідовністю з трьох кроків: `Tomato_1`, `Tomato_2` та `Tomato_3`. Симулює 6 тапів по генератору. Перевіряє, що на полі знаходиться рівно 7 фішок (1 генератор + 6 згенерованих), кожен з типів томатів згенерований рівно по 2 рази, а поле залишається консистентним.

### AutoChipGeneratorTests
Тести функціональності автоматичного генератора чіпів (`IsAutoGeneration = true`, компілюються за наявності `MERGE_BASE_GENERATOR`).

#### AutoGenerator_SpawnsChipAutomaticallyBeforeCharge
- **Мета**: Перевіряє, що автоматичний генератор створює чіпи автоматично протягом усього циклу зарядки.
- **Сценарій**: Створює заряджений автоматичний генератор, чекає інтервали генерації. Перевіряє, що всі чіпи (згідно з `ChargeCount`) були створені автоматично до повної розрядки.

#### AutoGenerator_SpawnAround
- **Мета**: Перевіряє, що автоматичний генератор створює чіпи тільки навколо себе (у сусідніх клітинках).
- **Сценарій**: Створює копію ChipData через `Clone()`, встановлює `ChargeCount = 100` через `GetModuleData<ChipGeneratorData>()`. Чекає генерацію 8 чіпів. Перевіряє, що всі чіпи створені навколо генератора (всього 9 чіпів на полі).

#### AutoGenerator_EntersWaitingStateDuringDrag
- **Мета**: Перевіряє, що генератор переходить у стан очікування під час перетягування.
- **Сценарій**: Створює заряджений генератор, починає перетягування генератора. Перевіряє поведінку генератора під час та після перетягування.

#### AutoGenerator_StartsUncharged_RechargesAndGenerates
- **Мета**: Перевіряє поведінку автоматичного генератора, який починає без заряду.
- **Сценарій**: Створює копію ChipData через `Clone()`, встановлює `IsStartCharged = false` через `GetModuleData<ChipGeneratorData>()`. Чекає час перезарядки. Перевіряє, що генератор автоматично створив чіп після перезарядки.

#### AutoGenerator_Evolution_IntoNull
- **Мета**: Перевіряє знищення автоматичного генератора після використання всіх перезарядок, коли `EvolutionProvider = null`.
- **Сценарій**: Створює копію ChipData через `Clone()`, встановлює `ChargeCount = 2` та `TotalRecharges = 1` через `GetModuleData<ChipGeneratorData>()`. Чекає завершення всіх циклів генерації. Перевіряє, що генератор був знищений (клітинка порожня).

#### AutoGenerator_Evolution_IntoNextChip
- **Мета**: Перевіряє еволюцію автоматичного генератора через `EvolutionProvider` після використання всіх перезарядок.
- **Сценарій**: Створює копію ChipData через `Clone()`, встановлює `ChargeCount = 2`, `TotalRecharges = 1` та `EvolutionProvider` (`ConstantEvolutionProvider`) через `GetModuleData<ChipGeneratorData>()`. Чекає завершення всіх циклів. Перевіряє, що генератор еволюціонував у вказану фішку.

### ChipContainerTests
Тести функціональності контейнера для чіпів (`ChipContainer`). Всі тести використовують `SeedlingContainer_2` як базовий тип контейнера.

#### Container_Dragging
- **Мета**: Перевіряє, що контейнер може бути переміщений drag-and-drop без заповнення.
- **Сценарій**: Створює `SeedlingContainer_2` на позиції (1, 1). Виконує серію drag-переміщень між позиціями. Перевіряє, що поле містить рівно 1 чіп та що посилання між фішкою і клітинками залишаються коректними.

#### Container_Dragging_Pause_Dragging
- **Мета**: Перевіряє стабільність переміщення контейнера з паузою між drag-операціями.
- **Сценарій**: Аналогічний до `Container_Dragging`, але між другою та третьою drag-операцією вставлена затримка 1 секунда. Перевіряє стабільність поля після паузи.

#### Container_Filling
- **Мета**: Перевіряє процес заповнення контейнера з двома різними вимогами та коректний результат після повного заповнення.
- **Сценарій**: Клонує `SeedlingContainer_2` через `ChipData.Clone()` та програмно додає другу вимогу (`TomatoSeed_2`) через параметризований конструктор `ContainerInfo`, а також встановлює `EvolutionProvider = new ConstantEvolutionProvider { Chips = new() { new ChipSpawnData { ChipId = tomatoPlant1Data.name } } }`. Послідовно перетягує `BagOfSoil_2` та `TomatoSeed_2` у контейнер. Після першого перетягування перевіряє `AssertFieldConsistency`. Після другого (фінального) — перевіряє, що на полі залишився рівно 1 чіп (результат `TomatoPlant_1`) та цілісність поля.

#### Evolution_IntoMultipleChips
- **Мета**: Перевіряє, що контейнер при заповненні останньої вимоги успішно еволюціонує у 2 чіпи (`SeedlingContainer_3` та `TomatoSeed_2`) без виклику події `OnNotEnoughSpaceForEvolution`, коли доступне точне місце (клітинка контейнера та клітинка перетягнутого чіпа), повністю заповнюючи поле.
- **Сценарій**: Розміщує клон `SeedlingContainer_2` на `(0,0)`, `BagOfSoil_2` на `(6,6)`, а решту 47 клітинок заповнює `Tomato_1` (всі 49 клітинок зайняті). Підписується на подію `IMergeEventHandler.OnNotEnoughSpaceForEvolution`. Симулює drag `BagOfSoil_2` з `(6,6)` на `(0,0)`, очікує завершення анімацій та перевіряє, що `OnNotEnoughSpaceForEvolution` не викликалась, а всі 49 клітинок сітки зайняті фішками.

#### Evolution_IntoMultipleChips_NotEnoughSpace
- **Мета**: Перевіряє, що контейнер перериває заповнення/еволюцію, викликає подію `OnNotEnoughSpaceForEvolution`, повертає перетягнуту фішку на вихідну позицію (snap-back) та зберігає початковий стан поля, коли місця для всіх еволюційних чіпів недостатньо.
- **Сценарій**: Розміщує клон `SeedlingContainer_2` на `(0,0)` з налаштуванням еволюції у 3 чіпи (`SeedlingContainer_3`, `TomatoSeed_2`, `TomatoSeed_2`), `BagOfSoil_2` на `(6,6)`, а решту 47 клітинок заповнює `Tomato_1`. Підписується на `OnNotEnoughSpaceForEvolution`. Симулює drag `BagOfSoil_2` з `(6,6)` на `(0,0)`, очікує завершення анімацій та перевіряє, що подія `OnNotEnoughSpaceForEvolution` викликана (count == 1), на `(0,0)` залишився `SeedlingContainer_2`, на `(6,6)` повернувся `BagOfSoil_2`, всі 49 клітинок зайняті, а поле залишається консистентним.

### ChipPowerBoosterTests
Тести функціональності чіпа-підсилювача ([PowerBoosterModule](../Chips/PowerBoosterModule.md)) та системи підписок.

#### SpawnAndMovingCheckSubscribe
- **Мета**: Перевіряє коректність підписок бустера після спавну та серії drag-переміщень.
- **Сценарій**: Створює бустер на позиції (0,0), перевіряє очікувані `ObservedCellPositions`. Виконує 3 послідовних переміщення та після кожного валідує список підписаних клітинок через `CellObserverAssertions.AssertObservedCells`.

#### AddGeneratorAndMoveBoosterCheckSubscribe
- **Мета**: Перевіряє підписки та virtual-позиції при наявності генератора на полі та переміщенні бустера.
- **Сценарій**: Створює генератор та бустер. Перевіряє, що клітинки під генератором розділені на direct та virtual. Виконує 2 переміщення бустера та валідує оновлення підписок.

#### AddGeneratorAndMoveGeneratorCheckSubscribe
- **Мета**: Перевіряє apply/remove модифікаторів при переміщенні генератора відносно бустера.
- **Сценарій**: Створює генератор далеко від бустера — перевіряє `BoostedTargets.Count == 0`. Переміщує генератор поруч з бустером — перевіряє `BoostedTargets.Count == 1` та `AppliedBoosters.Count == 1`. Переміщує генератор на бустер та від нього — перевіряє динамічне оновлення підсилень.

#### CheckModifierPower
- **Мета**: Перевіряє, що один `PowerBoosterModule` прискорює одночасно manual і auto генератори в зоні впливу.
- **Сценарій**: Створює manual-генератор (`IsStartCharged = false`, `ChargingTime = 5f`) і auto-генератор (`ChargingTime = 5f`), ставить бустер так, щоб обидва потрапили в range (`AppliedBoosters.Count == 1`). Після очікування `ChargingTime / Power` перевіряє, що manual-генератор став `IsCharged == true`, а auto-генератор перейшов у заряджений цикл (`RuntimeDataOnlyEditor.ChargeCount != 0`).

#### CheckModifierPower_MoveGenerator
- **Мета**: Перевіряє, що модифікатор знімається при переміщенні генератора від бустера.
- **Сценарій**: Створює незаряджений генератор поруч з бустером (`AppliedBoosters.Count == 1`) з параметрами через `GetModuleData<ChipGeneratorData>()`. Переміщує генератор далеко. Чекає `ChargingTime / Power - timeToMove`. Перевіряє, що генератор **не** зарядився (підсилення було знято).

#### CheckGeneratorReturnsToBoosterRangeAfterLockedMove
- **Мета**: Перевіряє, що генератор і бустер повертаються до свого діапазону впливу після невдалого переміщення на `MoveLocked` чіп (snap-back).
- **Сценарій**:
  1. Розміщує генератор на позиції (0, 0) і бустер на позиції (4, 0) — генератор у зоні дії бустера (`AppliedBoosters.Count == 1`).
  2. Створює `Fire_1`-чіп на позиції (8, 0) з ефектом `EffectConsts.Blockers.MoveLockedEffect` у `EffectEnables`.
  3. Симулює перетягування **генератора** на `Fire_1` — переміщення блокується, генератор snap-back до (0, 0).
  4. **Ключова перевірка**: Після snap-back — `AppliedBoosters.Count == 1` і `BoostedTargets.Contains(generatorChip)` — підсилення відновлено коректно.
  5. Симулює перетягування **бустера** на `Fire_1` — переміщення блокується, бустер snap-back до (4, 0).
  6. **Ключова перевірка**: Після snap-back — `AppliedBoosters.Count == 1` і `BoostedTargets.Contains(generatorChip)` — підсилення не втрачено.
- **Важливість**: Гарантує, що `DraggableChipLogic` коректно reapply-є бустерів при snap-back через `OnChangedCell` після невдалого переміщення на `MoveLocked` ціль.

#### CheckModifierPower_Evolution
- **Мета**: Перевіряє коректність очищення підсилення при еволюції (злитті) бустера, що впливає на роботу сусідніх генераторів.
- **Сценарій**:
  1. Розміщує uncharged генератор на позиції (0, 0) з `ChargingTime = 5f`.
  2. Створює два бустери на позиціях (4, 0) і (4, 6), обидва з `boosterEvolutionChipData` (конфігурація, яка має merge результат).
  3. Генератор знаходиться в діапазоні першого бустера → `AppliedBoosters.Count == 1`.
  4. Перетягує другий бустер на перший (drag з (4, 6) на (4, 0)) — це викликає **злиття/еволюцію** бустерів.
  5. **Ключова перевірка**: Після merge генератор повинен мати `AppliedBoosters.Count == 0` (старий бустер знищений та очистив підсилення).
  6. **Верифікація**: Чекає час `ChargingTime / Power - timeToMove`. Генератор залишається UNCHARGED, оскільки підсилення було знято при знищенні першого бустера.
- **Важливість**: Гарантує, що `PowerBoosterCellSubscriber.OnChipDestroy()` коректно видаляє всі підсилення перед знищенням бустера, щоб не залишати "привидів" активних бустерів у генераторів.

### ChipResourceTests
Тести функціональності фішок ресурсів ([ResourceModule](../../../../MergeCommon/Docs/UA/Chips/ResourceModule.md)), сервісу балансів ([Resources & HUD](../../../../MergeCommon/Docs/UA/Features/Resources.md)) та енергетичного гейту генераторів (`IGenerationAccessService`, `EnergyGenerationAccessService`). Розташовані в збірці `MergeClassic.Tests` (`Assets/Expecto/MergeClassic/Tests/Integration/ChipResourceTests.cs`, дефайн `MERGE_COMMON_RESOURCES`, налаштування `TestScenarioEventMergeClassicSettings`).

#### Coin1_OnTap_CreditsConfiguredCoins
- **Мета**: Перевіряє, що тап по фішці `Coin_1` зараховує налаштовану кількість монет (`amount = 10`, `ResourceConsts.Coins`) у логічний і візуальний баланси та знищує фішку.
- **Сценарій**: Створює `Coin_1` на `(5, 3)`, чекає `1.0s`, симулює тап через `InputHelper.SimulateTap`, чекає `3.0s` (для UVS-перельоту або затримки `Delay`). Перевіряє збільшення `GetAmount` і `GetDisplayAmount` на `10`, видалення фішки з поля та `AssertFieldConsistency`.

#### Coin1_OnTapSixCoinsWithDelay_CreditsConfiguredCoins
- **Мета**: Перевіряє, що послідовний тап по 6 фішках `Coin_1` із затримкою `0.5s` коректно сумує всі `60` монет без втрати відкладених візуальних оновлень.
- **Сценарій**: Спавнить 6 `Coin_1` на клітинках `(4..6, 3..4)`, по черзі тапає кожну з інтервалом `0.5s`, очікує `3.0s` та перевіряє приріст `GetAmount` і `GetDisplayAmount` на `60`, знищення всіх 6 фішок та `AssertFieldConsistency`.

#### Coin2_OnTap_CreditsConfiguredCoins
- **Мета**: Перевіряє, що тап по фішці `Coin_2` зараховує її вищу конфігуровану кількість монет (`amount = 30`, `ResourceConsts.Coins`) та знищує фішку.
- **Сценарій**: Створює `Coin_2` на `(5, 3)`, симулює тап, очікує завершення анімацій і перевіряє приріст логічного й візуального балансів на `30` та видалення фішки з клітинки.

#### Energy1_OnTap_CreditsConfiguredEnergy
- **Мета**: Перевіряє, що тап по фішці `Energy_1` зараховує конфігуровану кількість енергії (`amount = 10`, `ResourceConsts.Energy`) та знищує фішку.
- **Сценарій**: Створює `Energy_1` на `(5, 3)`, симулює тап, очікує завершення анімацій і перевіряє приріст `GetAmount` і `GetDisplayAmount` на `10` та знищення фішки.

#### Generator_21Charges_TriggersInsufficientEnergyOn21stTap_AndResumesAfterEnergyChips
- **Мета**: Перевіряє, що 20 ручних тапів по генератору вичерпують початкові `20` одиниць енергії, 21-й тап блокується з викликом `IGenerationAccessService.OnGenerationBlocked`, а збір двох фішок `Energy_1` відновлює `20` енергії та дозволяє завершити 21-у генерацію (`MERGE_BASE_GENERATOR && MERGE_COMMON_LOCKED_AREA`).
- **Сценарій**: Розблоковує всі ділянки (`force: true`) та очищує поле (`ClearFieldAndUnlockAreas`), перевіряє стартову енергію (`20`), створює клон `SeedlingContainer_1` (`ChargeCount = 21`, `TotalRecharges = 0`) на `(0, 0)` і дві `Energy_1` на `(6, 6)` та `(5, 6)`. Виконує 21 тап по генератору з інтервалом `0.5s`, перевіряючи, що `OnGenerationBlocked` не спрацьовує на 1–20 тапах і викликається один раз на 21-му тапі (енергія `0`, на полі `23` фішки). Далі тапає обидві `Energy_1` (енергія зростає до `20`), повторно тапає генератор і перевіряє зменшення енергії до `19`, відсутність повторного `OnGenerationBlocked`, `22` фішки на полі та `AssertFieldConsistency`.

### ChipWaitEvolutionTests
Тести функціональності автоматичної еволюції фішки з часом ([WaitEvolutionModule](../../../../MergeCommon/Docs/UA/Chips/WaitEvolutionModule.md)), розташовані в збірці `MergeClassic.Tests` (`Assets/Expecto/MergeClassic/Tests/Integration/ChipWaitEvolutionTests.cs`).

#### Evolution_IntoSingleChip_AfterTimeElapsed
- **Мета**: Перевіряє успішну еволюцію фішки в інший налаштований тип після закінчення таймера.
- **Сценарій**: Створює клон даних фішки `TomatoPlant_2_1` із часом еволюції 0.2с, спавнить фішку, чекає завершення таймера і перевіряє, що фішка еволюціонувала в `TomatoPlant_3_1`.

#### Evolution_IntoNull_AfterTimeElapsed
- **Мета**: Перевіряє, що фішка з часом очікування еволюції руйнується (зникає), коли список наступних чіпів порожній (`NextChips = null`).
- **Сценарій**: Створює клон даних `TomatoPlant_2_1` із часом еволюції 0.2с та порожнім списком наступних чіпів. Після закінчення таймера перевіряє, що клітинка на полі стала порожньою (фішка знищилась).

#### Evolution_WeightedRandomSelection
- **Мета**: Перевіряє вибір наступного типу фішки на основі ймовірнісних ваг із кількох можливих цілей.
- **Сценарій**: Спавнить 10 фішок типу `TomatoPlant_2_2` на полі, які мають налаштовану еволюцію в `TomatoPlant_3_2` або `TomatoPlant_4` з певними вагами. Чекає завершення еволюції та перевіряє, що серед результатів є принаймні один чіп кожного з цих типів.

#### Evolution_TimerTicksDuringDragButEvolvesOnDrop
- **Мета**: Перевіряє, що еволюція відкладається, якщо фішка перетягується користувачем, і спрацьовує одразу після її завершення.
- **Сценарій**: Спавнить еволюціонуючий чіп, симулює перетягування фішки на іншу позицію протягом 2 секунд (при `EvolveTime = 0.5s`), так що таймер закінчується під час перетягування. Після завершення перетягування перевіряє, що фішка одразу ж еволюціонувала в цільовий тип на новій позиції.

### ChipTapEvolutionTests
Тести функціональності еволюції фішки при натисканні ([TapEvolutionModule](../../../../MergeCommon/Docs/UA/Chips/TapEvolutionModule.md)), розташовані в збірці `MergeClassic.Tests` (`Assets/Expecto/MergeClassic/Tests/Integration/ChipTapEvolutionTests.cs`).

#### Evolution_OnTap_IntoSingleChip
- **Мета**: Перевіряє успішну еволюцію фішки у наступну налаштовану фішку при тапі після завершення анімації спавну.
- **Сценарій**: Спавнить `TomatoPlant_4` з `SendTrigger(ChipAnimatorTrigger.Spawn)`, чекає 0.5с на спавн, симулює тап по клітинці. Перевіряє, що фішка еволюціонувала в `SeedlingContainer_4`.

#### Evolution_OnTap_IntoNull
- **Мета**: Перевіряє, що фішка руйнується (зникає), коли провайдер еволюції порожній або відсутній (`Provider = null`).
- **Сценарій**: Створює клон `TomatoPlant_4` із `Provider = null` у `ChipTapEvolutionData`, спавнить та чекає на спавн, симулює тап. Перевіряє, що після програвання анімації `Destroy` фішка повністю видаляється з поля та знищується.

#### Evolution_OnTap_BlockedDuringSpawning
- **Мета**: Перевіряє, що спроба тапу під час анімації спавну блокується, але відновлюється після її завершення.
- **Сценарій**: Спавнить фішку і одразу симулює тап (поки `IsSpawning == true`). Перевіряє, що фішка не еволюціонувала. Після очікування 0.5с симулює повторний тап і перевіряє успішну еволюцію в `SeedlingContainer_4`.

#### Evolution_OnTap_WeightedRandomSelection
- **Мета**: Перевіряє вибір наступної фішки за ймовірнісними вагами при наявності декількох варіантів еволюції через `RandomEvolutionProvider`.
- **Сценарій**: Налаштовує `ChipTapEvolutionData.EvolutionProvider` на `RandomEvolutionProvider` із двома рівноважними `ConstantEvolutionProvider` записами (`SeedlingContainer_4` та `TomatoPlant_4` через `ChipSpawnData`), спавнить 9 фішок, симулює тапи на кожній після спавну та перевіряє, що серед результатів присутні обидва типи фішок.

#### Evolution_OnTap_BlockedWhenCanBeTapedIsFalse
- **Мета**: Перевіряє, що еволюція та деактивація підказки тапу (`TapHint`) блокуються, якщо `CanBeTaped == false` (наприклад, при накладанні ефекту `WebEffect`).
- **Сценарій**: Спавнить фішку з ефектом `WebEffect` у `EffectEnables`. Перевіряє `CanBeTaped == false`, симулює тап та перевіряє, що фішка не еволюціонувала, а ефект `TapHint` деактивований (`IsActive == false`).

#### Evolution_OnTap_BlockedDuringMovement_ButSucceedsAfterSettle
- **Мета**: Перевіряє, що еволюція блокується під час візуального переміщення фішки (`IsMoving == true`), але успішно виконується після її зупинки.
- **Сценарій**: Симулює перетягування фішки на нову позицію. Під час польоту після перетягування симулює тап і перевіряє, що фішка не еволюціонувала. Чекає завершення польоту, симулює повторний тап і перевіряє еволюцію в `SeedlingContainer_4`.

### ChipMaterialControllerTests
Тести контролера матеріалів та MaterialPropertyBlock ([ChipMaterialController](../../../Scripts/Chips/Components/ChipMaterialController.cs)).

#### Init_CachesDefaultMaterialFromRenderer
- **Мета**: Перевіряє коректне кешування початкового матеріалу SpriteRenderer як дефолтного матеріалу.
- **Сценарій**: Ініціалізує контролер і перевіряє, що властивості `DefaultMaterial` та `CurrentMaterial` повертають призначений `defaultMat`, а `sharedMaterial` на рендерері залишається незмінним.

#### ApplyEffectMaterial_ChangesSharedMaterialOnRenderer
- **Мета**: Перевіряє застосування зареєстрованого матеріалу ефекту на рендерері без створення локальних копій матеріалу.
- **Сценарій**: Реєструє матеріал для вказаного ID ефекту через `RegisterEffectMaterial` та викликає `ApplyEffectMaterial`. Перевіряє, що `CurrentMaterial` та `sharedMaterial` рендерера оновилися на зареєстрований матеріал ефекту.

#### RestoreDefaultMaterial_RestoresDefaultMaterialAndClearsMPB
- **Мета**: Перевіряє відновлення дефолтного матеріалу та скидання MaterialPropertyBlock при деактивації ефекту.
- **Сценарій**: Застосовує матеріал ефекту, встановлює float-властивість у `MaterialPropertyBlock`, після чого викликає `RestoreDefaultMaterial`. Перевіряє повернення рендерера до `defaultMat` і те, що `MaterialPropertyBlock` став порожнім.

#### SetPropertyFloat_AppliesToRendererWithoutCreatingMaterialInstance
- **Мета**: Перевіряє зміну параметрів шейдера через `MaterialPropertyBlock` без створення інстансів матеріалу.
- **Сценарій**: Встановлює значення float через `SetPropertyFloat`. Перевіряє, що значення успішно передалося в `MaterialPropertyBlock` рендерера, а `sharedMaterial` не замінився на інстанційований матеріал.

#### ClearPropertyBlock_EmptiesPropertyBlockOnRenderer
- **Мета**: Перевіряє очищення `MaterialPropertyBlock` на рендерерах для повернення до статичного батчингу.
- **Сценарій**: Записує значення у `MaterialPropertyBlock`, викликає `ClearPropertyBlock` і валідує, що блок властивостей на рендерері очищено.

#### ChipMaterialEffect_Lifecycle_RegistersAppliesAndRestoresMaterial
- **Мета**: Перевіряє повний життєвий цикл роботи `ChipMaterialEffect` у зв'язці з `ChipMaterialController`.
- **Сценарій**: Створює тестовий ефект матеріалу. Перевіряє реєстрацію матеріалу під час `Init`, застосування матеріалу ефекту при активації, встановлення шейдерних параметрів через `SetPropertyFloat`, скидання блоку через `ClearPropertyBlock` та відновлення базового матеріалу при деактивації.

### VScriptingEventTests
Тести сюжетних сценаріїв та івентів розблокування зон ([Scenario System](../../../../MergeCommon/Docs/UA/Features/Scenario.md), [Locked Areas](../../../../MergeCommon/Docs/UA/Features/LockedAreas.md)). Розташовані в збірці `MergeClassic.Tests` (`Assets/Expecto/MergeClassic/Tests/Integration/VScriptingEventTests.cs`).

#### UnlockArea_Secateur_UnlocksArea
- **Мета**: Перевіряє, що натискання (тап) на `Secateur_1` у контексті сценарію подій знищує фішку, очікує підтвердження на екрані (`SimulateScreenTap`) та розблоковує Area 1.
- **Сценарій**: Завантажує тестове поле `TestScenarioEventMergeClassicSettings`. Спавнить фішку `Secateur_1` на клітинці `(5, 5)`, перевіряє початковий заблокований стан Area 1. Симулює тап по фішці через `InputHelper.SimulateTap`, чекає появи фейду екрана, емулює клік по екрану через `InputHelper.SimulateScreenTap()` для продовження сценарію та валідує, що фішка знищена, а клітинки Area 1 розблоковані. Валідує цілісність поля через `FieldAssertions.AssertFieldConsistency`.

#### UnlockArea_Blower_UnlocksArea
- **Мета**: Перевіряє, що натискання (тап) на `Blower_1` у сценарії подій ініціює ланцюг розблокування Area 2.
- **Сценарій**: Завантажує тестове поле `TestScenarioEventMergeClassicSettings`. Спавнить фішку `Blower_1`, емулює тап користувача, валідує знищення чіпа та розблокування клітинок Area 2.

### LockedAreaTests
Тести захисту фішок і блокер-ефектів у заблокованих зонах поля та базового розблокування зон ([Locked Areas](../../../../MergeCommon/Docs/UA/Features/LockedAreas.md), [UnlockAreaModule](../../../../MergeCommon/Docs/UA/Chips/UnlockAreaModule.md)). Розташовані в збірці `MergeClassic.Tests` (`Assets/Expecto/MergeClassic/Tests/Integration/LockedAreaTests.cs`, налаштування `TestLockedAreaMergeClassicSettings`).

#### CheckEffectsUnderLockedArea
- **Мета**: Перевіряє, що фішки та їхні блокер-ефекти під заблокованою ділянкою поля не зазнають впливу від сусідніх злиттів.
- **Сценарій**: Спавнить дві фішки `Tomato_1` на `(4, 2)` і `(4, 3)` поруч із заблокованою областю `(3, 2)..(3, 4)`, симулює drag-злиття в `Tomato_2`, очікує `2s` та перевіряє, що всі клітинки області залишаються `IsBlocked == true`, фішки на них мають `CanBeMoved == false`, їхній пріоритетний блокер (`EffectOfPrioritizingDestroying`) зберігся незмінним із `NeighboringMergeCount == 0`, а поле консистентне.

#### UnlockArea_Secateur_UnlocksArea
- **Мета**: Перевіряє, що тап по `Secateur_1` знищує фішку-ключ та розблоковує Area 1.
- **Сценарій**: Перевіряє початковий заблокований стан клітинок Area 1 (`(4..6, 0..1)`), спавнить `Secateur_1` на `(5, 3)`, через `0.5s` симулює тап, чекає `5.0s` завершення анімації розблокування та перевіряє знищення фішки, `IsBlocked == false` для всіх клітинок Area 1 і `AssertFieldConsistency`.

#### UnlockArea_Blower_UnlocksArea
- **Мета**: Перевіряє, що тап по `Blower_1` знищує фішку, розблоковує Area 2 (`(0..3, 0..6)`), активує `GeneratorCharged` на `(0, 4)` та зберігає активними `WebEffect` і `SepiaEffect` на заблокованій павутиною фішці `(0, 5)`.
- **Сценарій**: Перевіряє початкові стани клітинок Area 2 та ефектів на `(0, 4)` (`GeneratorCharged.IsActive == false`) і `(0, 5)` (`WebEffect.IsActive == true`, `SepiaEffect.IsActive == true`), спавнить `Blower_1` на `(5, 3)`, симулює тап і після `5.0s` перевіряє розблокування клітинок, активацію `GeneratorCharged` на `(0, 4)`, збереження `WebEffect` і `SepiaEffect` на `(0, 5)` та `AssertFieldConsistency`.

## Instrumentation (Helpers)

### TestSettings
Клас-конфігурація для тестових налаштувань (`ScriptableObject`).
- **Призначення**: Зберігає посилання на префаб тестової сцени (`TestScenePrefab`) та прапорець незавершеного дебаг-режиму (`DebugModeNotFinished`).
- **Особливості**:
  - Завантажується з папки `Resources` через `TestFieldBuilder.Build(testSettingsPath)`.
  - Автоматично створюється та заповнюється для кожного нового проєкту інструментом `NewMergeProjectWindow`.

### TestFieldBuilder
Клас-помічник для створення тестового оточення.
- **Використання**: Завантажує тестовий префаб поля (`TestMergeClassic_Field` або `Test{ProjectName}_Field`), налаштовує DI Container та ініціалізує поле.
- **Конфігурація**: Використовує `TestSettings` через Resource loading для визначення префабу сцени та режимів налагодження.
- **Ізоляція**: Для повного скидання поля та всіх сесійних сервісів (включно з ресурсами, областями блокування тощо) у `[UnitySetUp]` викликається `TestHelper.ResetPauseState()`, `fieldBuilder?.Destroy()`, створюється новий `TestFieldBuilder` і викликається `yield return fieldBuilder.Build(TestSettingsPath)`. У `[UnityOneTimeTearDown]` достатньо викликати `fieldBuilder?.Destroy()`.

### FieldAssertions
Набір методів для валідації стану поля.
- `AssertFieldConsistency(field)`: Перевіряє цілісність посилань:
  - Чи кожна фішка в `MainCell` коректно посилається на свої `SecondaryCells`.
  - Чи всі клітинки під фішкою мають правильні посилання на цю фішку.
  - Чи немає "фантомних" блокувань.

### InputHelper
Статичний клас для симуляції користувацького вводу (тап та перетягування) в інтеграційних тестах.
- `Initialize(manager, fTransform, fSize)`: Ініціалізує посилання на `InputManager`, трансформацію поля та розміри сітки для конвертації координат.
- `SimulateTap(cellPosition)`: Симулює тап по клітинці та очікує перевірки паузи `TestHelper.WaitForSpaceTap()`.
- `SimulateScreenTap()`: Симулює тап/клік по екрану через чергу подій Input System (`DeltaStateEvent` для `Mouse.leftButton`), активуючи моніторинг `InputAction` (наприклад, для закриття оверлеїв або продовження сценаріїв туторіалів/розблокування), автоматично очищує тимчасовий пристрій миші у разі його створення та очікує `TestHelper.WaitForSpaceTap()`.
- `SimulateDrag(startCellPosition, endCellPosition, duration, chipSize)`: Інтерполює переміщення фішки між клітинками, викликаючи `TestHelper.WaitForSpaceTap()` на кожному кроці.

### TestHelper
Статичний клас з допоміжними методами для тестів та інтерактивного дебагу.
- `FindChipByChipId(field, chipId, exclude)`: Знаходить на полі вказаний чіп за його назвою (ID), дозволяючи виключити вже знайдені чіпи.
- `WaitForSpaceTap()`: Очікує зняття паузи, якщо режим паузи активний. Натискання клавіші `Space` відстежується в `EditorApplication.update` (rising edge): перше натискання клавіші активує паузу (`IsPaused = true`, `WasPausedInThisTest = true`), а наступне натискання `Space` відновлює виконання тесту.
- `ResetPauseState()`: Скидає стан паузи (`IsPaused = false`, `WasPausedInThisTest = false`, ініціалізує попередній стан клавіші) для запуску тестів на повній швидкості за замовчуванням (викликається у `[UnitySetUp]` / `BeforeEachTest`).
- `WaitForSingleRun()`: При завершенні тесту очікує фінального натискання `Space`, якщо під час виконання тесту активувався режим паузи.

## Test Writing Principles
1. **Clean Slate**: Кожен тест має починатися з чистого поля та скидання стану паузи (`TestHelper.ResetPauseState()`).
2. **Real Input Simulation**: Використовуйте `InputHelper` для емуляції кліків/drag, замість прямого виклику методів логіки (де це можливо), щоб тестувати повний пайплайн.
3. **Assert Consistency**: Після кожної складної маніпуляції (Merge, Move) викликайте `AssertFieldConsistency`.
