 # Загальний огляд
`AbstractRealm` — базовий клас для опису шляхів культивації (`Realms`), які мають бути зареєстровані в `RealmRegistry` до старту гри. Він задає життєвий цикл шляху: серіалізацію через `toNBT()/deserializ`e і гачки подій `onSet, onReach, onBreakthrough`, що можуть викликатися повторно під час синхронізації, тому реалізації мають бути ідемпотентними.

# Ідентифікація та створення екземпляра
* Константа `REALM_ID_KEY` визначає ключ ідентифікатора в `NBT`, а кешовані поля `realmName` і `realmID` зменшують накладні витрати під час повторних викликів.

* Статичний `fromNBT` завантажує `Realm` із тегу, шукаючи його в реєстрі й викликаючи `deserialize` для внутрішнього стану; якщо ідентифікатора немає, повертає `null`.

* Абстрактний `getResource()` обов’язковий для кожної реалізації; допоміжний `creteResource (sic)` створює ідентифікатор у просторі назв `EternalCore`.

# Конфігурація Realm
* `getDefaultConfig()` вимагає надання конфігурації за замовчуванням, а `getConfig()` автоматично дістає активну конфігурацію через ServerConfigs.

* Допоміжні методи (`getBaseHealth, getMinQi, getMaxQi, getBaseAttackDamage, getBaseAttackSpeed, getKnockbackResistance, getJumpHeight, getMovementSpeed, getSprintSpeed, getCoefficient, getAbsorptionBonus`) інкапсулюють доступ до значень конфігурації, спрощуючи балансування `Realm`.

# Прогресія та зв’язок зі стадіями
* `canFlyConfig()` віддзеркалює конфігураційний прапорець польоту, а абстрактні методи `getNextBreakthroughs, getPreviousBreakthroughs` і `getDefaultBreakthrough` описують дерево проривів між `Realm` і контролюють автоматичний вибір наступного шляху.

* `getRealmStages` визначає список стадій, пов’язаних із `Realm`, getRespawnDimension дозволяє налаштувати вимір/блок відродження, а `passivelyFriendlyWith` вирішує відносини з мобами.

# Життєвий цикл
* `canFly` можна перевизначити для гнучкішого контролю польоту порівняно з конфігурацією.

* Гачки `onSet`, `onReach`, `onTrack`, `onBreakthrough` і `onTick` у базовій реалізації порожні; вони викликаються сховищами/мережевими подіями й дають можливість налаштувати поведінку сутності під час переходів та періодичних оновлень.

* getUniqueInfo дає змогу відображати користувацьку інформацію гравцю, наприклад, бонуси чи вимоги.

# Керування атрибутами
* `addAttributeModifier` додає шаблон модифікатора до внутрішньої мапи, `createModifiers` генерує `AttributeModifier` з урахуванням рівня, а `addAttributeModifiers/removeAttributeModifiers` застосовують або очищують ефекти на сутності, гарантувавши відсутність дублювання за ідентифікатором.

* Шаблони зберігаються через `AttributeTemplate`, який підтримує як фіксовану величину, так і криву `(Int2DoubleFunction)` для масштабування за рівнем.

# Серіалізація та додаткові дані
`toNBT` створює тег і делегує запис `serialize`, що зберігає ідентифікатор `Realm` і копію додаткових даних користувача `(tag)`. Відновлення відбувається в `deserialize`, який читає вкладений тег, якщо він існує.

Метод `getOrCreateTag` забезпечує лінивий доступ до користувацького `CompoundTag`, дозволяючи реалізаціям зберігати власні параметри.

# Утиліти
`equals` та `hashCode` порівнюють `Realms` за ресурсним ідентифікатором, а `toString` повертає компактне представлення з `id`. Метод `is(TagKey<AbstractRealm>)` перевіряє належність `Realm` до тегу через реєстр.

# Інтеграція зі сховищами та API
Реєструвати нові `Realms` слід через `Register.registerRealm(modId, id, supplier`), щоб платформа підвантажила їх у відповідний реєстр.

`RealmStorage` викликає `onReach`, додаючи `Realm` до досягнутих шляхів, і маркує сховище «брудним» для подальшої синхронізації, що критично для реакції реалізацій на прориви.

Через `RealmAPI` можна отримати сховище активних/досягнутих `Realms` або надіслати клієнту пакети про прориви, забезпечуючи тісну інтеграцію між реалізацією `Realm` і загальною системою прогресії.

# Приклад створення власного Realm

```java
public class FoundationRealm extends AbstractRealm {
    @Override
    public ResourceLocation getResource() {
        return creteResource("foundation"); // Реєструється в просторі назв мода
    }

    @Override
    public RealmConfig getDefaultConfig() {
        // Побудуйте конфіг із бажаними значеннями здоров'я, Qi та швидкостей
    }

    @Override
    public List<AbstractRealm> getNextBreakthroughs(@Nullable LivingEntity living) {
        return List.of(RealmAPI.getRealmRegistry().get(EternalIds.CORE_REALM));
    }

    @Override
    public List<AbstractRealm> getPreviousBreakthroughs(@Nullable LivingEntity living) {
        return List.of(); // стартовий шлях
    }

    @Override
    public AbstractRealm getDefaultBreakthrough(@Nullable LivingEntity living) {
        return RealmAPI.getRealmRegistry().get(EternalIds.CORE_REALM);
    }

    @Override
    public List<AbstractStage> getRealmStages(@Nullable LivingEntity living) {
        return List.of(Stages.FOUNDATION_STAGE);
    }

    @Override
    public boolean passivelyFriendlyWith(@Nullable LivingEntity entity) {
        return entity instanceof Player;
    }

    @Override
    public void onReach(@Nullable LivingEntity living) {
        addAttributeModifiers((LivingEntity) living, 0);
    }
}
```
1. Перевизначте обов’язкові методи (`getResource`, `getDefaultConfig`, `getNextBreakthroughs`, `getPreviousBreakthroughs`, `getDefaultBreakthrough`, `getRealmStages`, `passivelyFriendlyWith`) згідно з контрактом базового класу.

2. Використовуйте `addAttributeModifier` для налаштування бонусів і застосовуйте їх у гачках життєвого циклу (наприклад, `onReach`).

3. Збережіть додатковий стан у `getOrCreateTag`, якщо Realm має власні дані, щоб серіалізація автоматично перенесла їх між сесіями.

4. Зареєструйте `Realm` у `Register.registerRealm` під час ініціалізації мода, щоб `RealmStorage` і клієнтська синхронізація могли з ним працювати.