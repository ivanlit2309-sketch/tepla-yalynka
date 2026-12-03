# Тепла ялинка — перевірений Firebase-пакет

У цьому пакеті є всі файли, які потрібні сторінці для запуску з поточною структурою: 

- `index.html` — сайт, стилі та JavaScript;
- `christmas-tree.png` — прозоре зображення ялинки;
- `database.rules.json` — правила Realtime Database, узгоджені з розширеною областю розміщення.

## Публікація

Завантаж усі три файли в корінь того самого GitHub Pages репозиторію. Не перейменовуй `index.html` або `christmas-tree.png`. У Firebase Realtime Database → Rules встав вміст `database.rules.json` і натисни Publish.

У Firebase Authentication має бути увімкнено Anonymous sign-in, а в Authorized domains має бути доданий домен `АКАУНТ.github.io`.

## Важливо

`index.html` підключений до Firebase-проєкту `tepla-yalynka` і використовує Realtime Database `tepla-yalynka-default-rtdb` у регіоні `europe-west1`. Не публікуй приватні service-account ключі або паролі.

Правила дозволяють усім читати прикраси, але створення, зміну й видалення — лише автентифікованому автору відповідного запису. Координати правил відповідають збільшеній зоні в цьому HTML: x від -82 до 542, y від -18 до 558. Перевірка клієнта для кожної форми залишається додатковим рівнем обмеження області.
обнова сату
