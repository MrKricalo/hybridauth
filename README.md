# Hybrid Auth Gate (серверный мод, Fabric)

Сервер остаётся на `online-mode=true`. Лицензионные ники проходят проверку Mojang и получают настоящий UUID,
остальные входят по офлайн-пути без регистрации.

## Сборка
1. Установите JDK 25 и Gradle 9.8+ (или gradlew из шаблона Fabric 26.3).
2. Версии в `gradle.properties` уже подставлены (Loader 0.19.5, Loom 1.19).
3. `gradle build` -> `build/libs/hybridauth-0.1.0.jar`
4. Положите jar в `/home/container/mods`, в `server.properties` оставьте `online-mode=true`, но поставьте `enforce-secure-profile=false`.

## Если сервер падает при старте
Миксин не нашёл метод: сверьте имена в `ServerLoginPacketListenerImplMixin`
с декомпилированным `ServerLoginPacketListenerImpl#handleHello` вашей версии.

## Безопасность
Без пароля пиратский игрок может войти под ЛЮБЫМ нелицензионным ником, в т.ч. под ником оператора,
если такого аккаунта нет в Mojang. Не выдавайте OP/права по нику; используйте whitelist.
