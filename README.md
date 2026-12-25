<div align="center">

# Mirage Stealth

**VPN для Android и роутеров Keenetic**

[![Скачать APK](https://img.shields.io/badge/Android-0.9.6%20%C2%B7%20APK-208653?style=for-the-badge&logo=android&logoColor=white)](https://github.com/SafeGuardian/mirage-releases/releases/download/v0.9.6-stealth/mirage-stealth-0.9.6-stealth-arm64.apk)
[![Скачать архив](https://img.shields.io/badge/Keenetic-0.9.0%20%C2%B7%20TAR.GZ-263C50?style=for-the-badge)](https://github.com/SafeGuardian/mirage-releases/releases/download/v0.9.0-stealth/mirage-keenetic-0.9.0-stealth.tar.gz)

[Первый запуск](#первый-запуск) · [Настройки](#настройки) · [Обновление](#обновление) · [Все версии](https://github.com/SafeGuardian/mirage-releases/releases)

</div>

## Скачать Mirage

| Устройство | Требования | Установочный файл |
| :--- | :--- | :--- |
| Телефон или планшет | Android 10 и выше · ARM64 | **[Скачать APK 0.9.6](https://github.com/SafeGuardian/mirage-releases/releases/download/v0.9.6-stealth/mirage-stealth-0.9.6-stealth-arm64.apk)** |
| Роутер Keenetic | Entware · aarch64, mipsel или mips | **[Скачать архив 0.9.0](https://github.com/SafeGuardian/mirage-releases/releases/download/v0.9.0-stealth/mirage-keenetic-0.9.0-stealth.tar.gz)** |

Android и Keenetic обновляются независимо. Для роутера скачайте архив на компьютер, распакуйте его и выберите сборку под архитектуру устройства.

## Первый запуск

Для Android понадобится личная ссылка на подписку Mirage. Её выдаёт администратор сервиса.

1. Откройте скачанный APK и установите приложение.
2. Перейдите в **Серверы → Добавить подписку**. Вставьте ссылку и нажмите **Добавить**.
3. Выберите сервер в появившейся группе.
4. На **Главной** нажмите **Подключить** и подтвердите запрос Android на создание VPN.

Чтобы добавить ещё одну подписку, повторите второй шаг. Кнопка ↻ рядом с названием группы обновляет только эту подписку.

> [!IMPORTANT]
> Ссылка на подписку даёт доступ к сервису. Не публикуйте её в отзывах, скриншотах и сообщениях об ошибках.

## Настройки

| Что хочется изменить | Куда нажать в Android |
| :--- | :--- |
| Выбрать приложения, которые будут работать напрямую | **Настройки → Туннель и DNS → Обход VPN**. Отметьте приложения и нажмите **Применить и переподключиться**. |
| Перенести список исключений | В разделе **Обход VPN** откройте меню **⋮** для экспорта или импорта через буфер обмена. |
| Сменить тему | **Настройки → Внешний вид**. Выберите Mono Light, Mono Dark или Tokyo Sakura. |
| Поставить свою картинку | **Внешний вид → Своя тема**. Выберите фото из галереи, настройте затемнение, цвет фона и акцент. |
| Оставить волны поверх фотографии | В разделе **Анимация** выберите **Волны**. Скорость и плотность настраиваются отдельно. |

## Обновление

Начиная с версии **0.9.5**, Mirage Stealth для Android проверяет обновления в этом репозитории. Откройте **Настройки → Обновления** или скачайте APK вручную. Версию 0.9.6 можно установить поверх 0.9.5.

<details>
<summary><strong>Какой файл выбрать в GitHub Releases?</strong></summary>

- **Android** — файл с окончанием `-arm64.apk`.
- **Keenetic** — архив с именем `mirage-keenetic-…tar.gz`.
- `mirage-update.json` нужен приложению для проверки обновлений. Скачивать его вручную не требуется.
- Архивы **Source code** не содержат готового установщика.

</details>

<details>
<summary><strong>Контрольные суммы SHA-256</strong></summary>

Сравните SHA-256 скачанного файла со значением для той же версии.

```text
mirage-stealth-0.9.6-stealth-arm64.apk
3650069ac27debfa4ab03f13f88e7f66907a034828500523679d8bef02edb224

mirage-keenetic-0.9.0-stealth.tar.gz
b7cda66918221be5880043e74619c17933f065936e786221bf8612fd3e183924
```

</details>
