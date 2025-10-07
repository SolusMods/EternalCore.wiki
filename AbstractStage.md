# Загальний огляд
`AbstractStage` задає базовий контракт для стадій культивації: клас реалізує `IResource` та `INBTSerializable`, вимагає попередньої реєстрації у `StageRegistry` й оголює гачки життєвого циклу для встановлення, досягнення та прориву, які мають бути ідемпотентними на сервері.

# Ідентифікація та кешування
* Кожна реалізація повинна повернути власний `ResourceLocation` через `getResource()`, а утиліта `creteResource()` допомагає створювати ідентифікатори в просторі назв `EternalCore`.
* Методи `getStageName()` і `getId()` кешують path та повний рядковий ідентифікатор відповідно, щоб мінімізувати повторні виділення під час частих викликів.

# Конфігурація та базові показники Qi
* Реалізації мають надати конфігурацію за замовчуванням через `getDefaultConfig()`, після чого `getMinBaseQi()` і `getMaxBaseQi()` витягують поточні межі Qi із серверних налаштувань, побудованих на `StageConfig (type, min/max Qi, коефіцієнт, прапорець прориву)`.

# Унікальна інформація та ефекти
* `getUniqueInfo()` дозволяє повернути список компонентів для UI або логів, а `getEffect()` — обгортку `Changeable` з постійним ефектом, який додається, коли стадія активна; базова реалізація повертає порожні значення, тож моди можуть їх перевизначити за потреби.

# Серіалізація та користувацькі дані
* Клас зберігає ідентифікатор та довільний під-тег у полі tag, підтримуючи повну симетрію `toNBT(), serialize() та deserialize()`, а також лінивий доступ до контейнера користувацьких даних через `getOrCreateTag()`.
* Статичний `fromNBT()` знаходить реалізацію в реєстрі та викликає десеріалізацію, повертаючи `null`, якщо дані не зареєстровано.

# Дерево проривів, порівняння та теги
* Методи `getNextBreakthroughs()`, `getPreviousBreakthroughs()` і `getDefaultBreakthrough()` формують дерево прогресії для конкретної сутності.
* Перевизначені `equals()`, `hashCode()` і `toString()` опираються на ресурсний ідентифікатор, а `is(TagKey<AbstractStage>)` дозволяє перевіряти належність стадії до тегів через `StageRegistry`.

# Життєвий цикл і взаємодія зі StageStorage
* Гачки `onSet()`, `onReach()`, `onTrack()`, `onTick()` та `onBreakthrough()` викликаються системою прогресу; їх виклик здійснює `StageStorage`, коли гравець досягає або активує стадію, а також під час синхронізації, тому реалізації мають бути безпечними до повторних викликів.
* Події `StageEvents` дозволяють перехопити встановлення, досягнення, трекінг і тики стадії, змінити повідомлення або скасувати дію через `EventResult` і `Changeable` параметри.

# Доступ через API
`StageAPI` надає реєстр стадій, ключ для `DeferredRegister`, а також утиліти для отримання `StageStorage/IReachedStages` з будь-якої живої сутності та надсилання клієнтських пакетів прориву.

# Приклад реалізації
```java
public final class FoundationStage extends AbstractStage {
    private static final ResourceLocation ID = EternalCore.create("foundation_stage");

    @Override
    public ResourceLocation getResource() {
        return ID;
    }

    @Override
    public StageConfig getDefaultConfig() {
        return new StageConfig(cfg -> cfg
            .type("core")
            .minQi(100f)
            .maxQi(500f)
            .coefficient(1.25f)
            .canBreakthrough(true));
    }

    @Override
    public List<AbstractStage> getNextBreakthroughs(@Nullable LivingEntity living) {
        return List.of(MyStages.CONDENSATION);
    }

    @Override
    public List<AbstractStage> getPreviousBreakthroughs(@Nullable LivingEntity living) {
        return List.of();
    }

    @Override
    public AbstractStage getDefaultBreakthrough(@Nullable LivingEntity living) {
        return MyStages.CONDENSATION;
    }

    @Override
    public List<MutableComponent> getUniqueInfo(@Nullable LivingEntity living) {
        return List.of(Component.translatable("stage.foundation.tooltip"));
    }

    @Override
    public Changeable<MobEffectInstance> getEffect() {
        return Changeable.of(new MobEffectInstance(MobEffects.REGENERATION, 200, 0, true, false));
    }

    @Override
    public void onReach(@Nullable LivingEntity living) {
        if (living != null) {
            living.sendSystemMessage(Component.translatable("stage.foundation.reached"));
        }
    }
}
```
Такий клас перевизначає всі обов’язкові методи, налаштовує `StageConfig`, описує наступні прориви та застосовує унікальний ефект, що відповідає контракту `AbstractStage` і можливостям конфігурації.