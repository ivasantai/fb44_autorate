# Реєстр дефектів АвтоРейт — спринт 3

Дата: 28.10.2026. Еталон: SRS 1.1. 

| Bug ID | Кейс | Вимоги | Severity | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| BUG-001 | TC-002 | GUI-10 | Normal | P3 | New |
| BUG-002 | TC-006 | GUI-20; F-30 | Minor | P3 | New |
| BUG-003 | TC-009 | GUI-20; F-30 | Minor | P3 | New |
| BUG-004 | TC-010 | GUI-20; F-30 | Minor | P3 | New |
| BUG-005 | TC-011 | GUI-20; F-30 | Minor | P3 | New |
| BUG-006 | TC-016 | F-80 | Major | P3 | New |
| BUG-007 | TC-017 | F-80 | Minor | P3 | New |
| BUG-008 | TC-018 | F-80 | Normal | P3 | New |
| BUG-009 | TC-031 | F-110; GUI-45 | Minor | P3 | New |
| BUG-010 | TC-035 | F-90; BL-50 | Major | P3 | New |

Reporter — Асташов Іван (Інженер з тестування спринта 3), Reviewer — Кінаш Єгор (Скрам-майстер / рецензент); рецензування — за чек-листом звіту про дефект (7 правил). Для BUG-002–BUG-005 перевірено стан кнопки Register (GUI-20); форму не надсилали, щоб не створювати зайвих облікових записів на публічному demo. Кожне порушене обмеження пароля — окремий звіт.

## BUG-001. Buggy Rating зі сторінки марки не повертає на головну

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-001 |
| Title | Buggy Rating зі сторінки марки не повертає на головну |
| Severity | Normal |
| Priority | P3 |
| Linked test case / requirement | TC-002; GUI-10 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 28.10.2026 — чек-лист 7/7 |

### Description

На сторінці марки посилання «Buggy Rating» у верхній панелі веде на адресу /broken замість кореневої, тому натискання не відкриває головну сторінку. Порушено GUI-10: назва «Buggy Rating» у верхній панелі є посиланням на головну сторінку на всіх сторінках. Severity Normal: є обхід — відкрити кореневу адресу вручну, але штатна навігація перервана. Priority P3: незалежні кейси можна виконувати далі, блокування інших сценаріїв не виявлено.

### Передумови

Chrome, JavaScript увімкнено; користувач не авторизований; нова вкладка. Дані каталогу спільні, абсолютні лічильники не фіксуються як очікувані.

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/make/ckl2phsabijs71623vk0.
2. Натиснути Buggy Rating у верхній панелі.

### Actual result

Крок 2: сторінка марки залишилась відкритою. Посилання Buggy Rating має href /broken.

### Expected result

1. Завантажено Lamborghini.
2. Відкрито головну сторінку з трьома блоками, URL: https://buggy.justtestit.org/.

Підстава: GUI-10 виправленої SRS 1.1.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; гість, без входу.

### Attachments

- [BUG-001-1.jpg](attachments/BUG-001-1.jpg) — сторінка марки Lamborghini після кроку 2: адреса й вміст не змінились, курсор на «Buggy Rating».


## BUG-002. Register активна для пароля з 7 символів

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-002 |
| Title | Register активна для пароля з 7 символів |
| Severity | Minor |
| Priority | P3 |
| Linked test case / requirement | TC-006; GUI-20; F-30 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 28.10.2026 — чек-лист 7/7 |

### Description

Перевірка нижньої межі. Severity Minor: Клієнтська валідація пропускає недопустиму довжину; прийняття пароля сервером не перевірялось. Priority P3: незалежні кейси можна виконувати далі, блокування інших сценаріїв не виявлено.

### Передумови

Chrome, JavaScript увімкнено; користувач не авторизований; нова вкладка. Дані каталогу спільні, абсолютні лічильники не фіксуються як очікувані.

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/register.
2. У Login ввести autorate_ui_20261028.
3. У First Name ввести Test.
4. У Last Name ввести User.
5. У Password ввести Auto123.
6. У Confirm Password ввести Auto123.
7. Перевірити стан кнопки Register, не надсилаючи форму.

### Actual result

Крок 7: Register активна для Auto123 (7 символів).

### Expected result

1. Відкрито форму реєстрації.
2-6. Поля заповнено заданими тестовими значеннями.
7. Register неактивна: 7 < 8.

Підстава: GUI-20; F-30 виправленої SRS 1.1.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; гість, без входу.

### Attachments

- [BUG-002-1.jpg](attachments/BUG-002-1.jpg) — форма реєстрації після кроку 6: пароль із 7 символів, кнопка Register активна.


## BUG-003. Register активна для пароля з 65 символів

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-003 |
| Title | Register активна для пароля з 65 символів |
| Severity | Minor |
| Priority | P3 |
| Linked test case / requirement | TC-009; GUI-20; F-30 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 28.10.2026 — чек-лист 7/7 |

### Description

Перевірка верхньої межі. Severity Minor: Клієнтська валідація не відхиляє перевищення верхньої межі; стан сервера не перевірявся. Priority P3: незалежні кейси можна виконувати далі, блокування інших сценаріїв не виявлено.

### Передумови

Chrome, JavaScript увімкнено; користувач не авторизований; нова вкладка. Дані каталогу спільні, абсолютні лічильники не фіксуються як очікувані.

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/register.
2. У Login ввести autorate_ui_20261028.
3. У First Name ввести Test.
4. У Last Name ввести User.
5. У Password ввести Auto1234Auto1234Auto1234Auto1234Auto1234Auto1234Auto1234Auto1234A.
6. У Confirm Password ввести Auto1234Auto1234Auto1234Auto1234Auto1234Auto1234Auto1234Auto1234A.
7. Перевірити стан кнопки Register, не надсилаючи форму.

### Actual result

Крок 7: Register активна для рядка з 65 символів.

### Expected result

1. Відкрито форму реєстрації.
2-6. Поля заповнено заданими тестовими значеннями.
7. Register неактивна: 65 > 64.

Підстава: GUI-20; F-30 виправленої SRS 1.1.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; гість, без входу.

### Attachments

- [BUG-003-1.jpg](attachments/BUG-003-1.jpg) — форма реєстрації після кроку 6: пароль із 65 символів, кнопка Register активна.

## BUG-004. Register активна для пароля без цифри

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-004 |
| Title | Register активна для пароля без цифри |
| Severity | Minor |
| Priority | P3 |
| Linked test case / requirement | TC-010; GUI-20; F-30 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 28.10.2026 — чек-лист 7/7 |

### Description

Перевірка обов’язкової цифри. Severity Minor: Окреме обмеження складу пароля не відображено у стані кнопки. Серверне прийняття не перевірялось. Priority P3: незалежні кейси можна виконувати далі, блокування інших сценаріїв не виявлено.

### Передумови

Chrome, JavaScript увімкнено; користувач не авторизований; нова вкладка. Дані каталогу спільні, абсолютні лічильники не фіксуються як очікувані.

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/register.
2. У Login ввести autorate_ui_20261028.
3. У First Name ввести Test.
4. У Last Name ввести User.
5. У Password ввести Autotest.
6. У Confirm Password ввести Autotest.
7. Перевірити стан кнопки Register, не надсилаючи форму.

### Actual result

Крок 7: Register активна для Autotest.

### Expected result

1. Відкрито форму реєстрації.
2-6. Поля заповнено заданими тестовими значеннями.
7. Register неактивна: немає обов’язкової цифри.

Підстава: GUI-20; F-30 виправленої SRS 1.1.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; гість, без входу.

### Attachments

- [BUG-004-1.jpg](attachments/BUG-004-1.jpg) — форма реєстрації після кроку 6: пароль Autotest без цифри, кнопка Register активна.

## BUG-005. Register активна для пароля без латинської літери

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-005 |
| Title | Register активна для пароля без латинської літери |
| Severity | Minor |
| Priority | P3 |
| Linked test case / requirement | TC-011; GUI-20; F-30 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 28.10.2026 — чек-лист 7/7 |

### Description

Перевірка обов’язкової латинської літери. Severity Minor: Не перевіряється окреме обмеження на наявність літери у клієнтському стані кнопки. Priority P3: незалежні кейси можна виконувати далі, блокування інших сценаріїв не виявлено.

### Передумови

Chrome, JavaScript увімкнено; користувач не авторизований; нова вкладка. Дані каталогу спільні, абсолютні лічильники не фіксуються як очікувані.

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/register.
2. У Login ввести autorate_ui_20261028.
3. У First Name ввести Test.
4. У Last Name ввести User.
5. У Password ввести 12345678.
6. У Confirm Password ввести 12345678.
7. Перевірити стан кнопки Register, не надсилаючи форму.

### Actual result

Крок 7: Register активна для 12345678.

### Expected result

1. Відкрито форму реєстрації.
2-6. Поля заповнено заданими тестовими значеннями.
7. Register неактивна: немає обов’язкової латинської літери.

Підстава: GUI-20; F-30 виправленої SRS 1.1.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; гість, без входу.

### Attachments

- [BUG-005-1.jpg](attachments/BUG-005-1.jpg) — форма реєстрації після кроку 6: пароль 12345678 без літери, кнопка Register активна.

## BUG-006. У коментарях Diablo порожній стовпець Author

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-006 |
| Title | У коментарях Diablo порожній стовпець Author |
| Severity | Major |
| Priority | P3 |
| Linked test case / requirement | TC-016; F-80 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 28.10.2026 — чек-лист 7/7 |

### Description

Перші три коментарі мають дату й текст, але не автора. Severity Major: Ідентифікація автора коментаря повністю відсутня у перевірених рядках; дані для заявленої функції перегляду коментарів неповні. Priority P3: незалежні кейси можна виконувати далі, блокування інших сценаріїв не виявлено.

### Передумови

Chrome, JavaScript увімкнено; користувач не авторизований; нова вкладка. Дані каталогу спільні, абсолютні лічильники не фіксуються як очікувані.

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/model/ckl2phsabijs71623vk0%7Cckl2phsabijs71623vqg.
2. Прокрутити до таблиці Date / Author / Comment.
3. Перевірити Author у перших трьох непорожніх коментарях.

### Actual result

Крок 3: Author порожній у всіх трьох перших рядках; Date і Comment заповнено. Приклад на дату прогону: hello, hi, azsdgggggggggggggggg.

### Expected result

1. Відкрито Diablo.
2. Є Date, Author, Comment.
3. Для кожного коментаря показано автора, а не порожню комірку.

Підстава: F-80 виправленої SRS 1.1.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; гість, без входу.

### Attachments

- [BUG-006-1.jpg](attachments/BUG-006-1.jpg) — таблиця коментарів Diablo: стовпець Author порожній у всіх рядках.

## BUG-007. Текстова назва Lamborghini на картці моделі не є посиланням

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-007 |
| Title | Текстова назва Lamborghini на картці моделі не є посиланням |
| Severity | Minor |
| Priority | P3 |
| Linked test case / requirement | TC-017; F-80 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 28.10.2026 — чек-лист 7/7 |

### Description

Назва представлена h4 без посилання. Severity Minor: Назва не виконує заявлену навігаційну дію; перейти до марки можна через логотип. Priority P3: незалежні кейси можна виконувати далі, блокування інших сценаріїв не виявлено.

### Передумови

Chrome, JavaScript увімкнено; користувач не авторизований; нова вкладка. Дані каталогу спільні, абсолютні лічильники не фіксуються як очікувані.

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/model/ckl2phsabijs71623vk0%7Cckl2phsabijs71623vqg.
2. Натиснути текст Lamborghini під логотипом марки.

### Actual result

Крок 2: переходу немає. Назва — звичайний h4 без посилання; логотип має окреме посилання.

### Expected result

1. Видно логотип і назву марки.
2. Відкрито /make/ckl2phsabijs71623vk0.

Підстава: F-80 виправленої SRS 1.1.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; гість, без входу.

### Attachments

- [BUG-007-1.jpg](attachments/BUG-007-1.jpg) — сторінка Diablo: курсор на тексті «Lamborghini» під логотипом, переходу немає.
## BUG-008. У Specification для Diablo 6.0 показано Max Speed 25km/h

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-008 |
| Title | У Specification для Diablo 6.0 показано Max Speed 25km/h |
| Severity | Normal |
| Priority | P3 |
| Linked test case / requirement | TC-018; F-80 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 28.10.2026 — чек-лист 7/7 |

### Description

Дані картки зіставлено з технічним описом виробника для Diablo 6.0. Severity Normal: Каталог показує недостовірну характеристику, але перегляд і навігація залишаються доступними. Priority P3: незалежні кейси можна виконувати далі, блокування інших сценаріїв не виявлено.

### Передумови

Chrome, JavaScript увімкнено; користувач не авторизований; нова вкладка. Дані каталогу спільні, абсолютні лічильники не фіксуються як очікувані.

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/model/ckl2phsabijs71623vk0%7Cckl2phsabijs71623vqg.
2. Прочитати Engine та Max Speed у Specification.

### Actual result

Крок 2: Engine 6.0l; Max Speed 25km/h. Зіставлення з Diablo 6.0 ґрунтується на об’ємі двигуна і тексті про 2000 рік у картці.

### Expected result

1. Відкрито Diablo.
2. Для Diablo 6.0 характеристики узгоджені з даними виробника: Engine 6.0l, Max Speed 330 km/h.

Підстава: F-80 виправленої SRS 1.1. F-80 визначає відображення характеристики, а еталон 330 km/h взято з [технічного опису виробника Diablo 6.0](https://www.thenewsmarket.com/news/lamborghini-diablo--celebrating-35-years-of-an-icon/s/230811c6-4cc5-4f0f-b519-d2c23e9d7908). Це перевірка достовірності даних за документацією, дозволена п. 4.8 методичних вимог; число 330 не приписується SRS.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; гість, без входу.

### Attachments

- [BUG-008-1.jpg](attachments/BUG-008-1.jpg) — сторінка Diablo, блок Specification: Engine 6.0l, Max Speed 25km/h.

## BUG-009. Профіль: Age = 120 не зберігається, допустимий максимум обмежено 95

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-009 |
| Title | Профіль: Age = 120 не зберігається, допустимий максимум обмежено 95 |
| Severity | Minor |
| Priority | P3 |
| Linked test case / requirement | TC-031; F-110, GUI-45 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 07.11.2026 — чек-лист 7/7 |

### Description

F-110 (SRS 1.1) визначає вік як ціле число від 0 до 120. Фактично сторінка Profile не зберігає значення 120: біля поля показано «Age must be in the range from 0 to 95». Тобто верхня межа застосунку — 95 замість 120, і користувачі віком 96–120 років не можуть зберегти профіль. Значення 0 зберігається, −1 і 121 відхиляються (TC-029, TC-030, TC-032 — passed). Severity Minor: незначна втрата функціональності — не зберігається лише вузький діапазон значень одного поля, решта профілю працює. Priority P3: інших кейсів не блокує.

### Передумови

Chrome, JavaScript увімкнено; власний тестовий обліковий запис (у прогоні 28.10.2026 — autorate_fb44_s3, First Name Test, Last Name User) існує; у профілі Age = 30, інші поля мають допустимі значення. Якщо запису немає (demo скинуто), зареєструвати новий за кроками TC-024: Register → Login autorate_fb44_r<ДДММРР>, First Name Test, Last Name User, пароль за правилами F-30 (8–64 символи, латинська літера й цифра).

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/ у Chrome, новий сеанс.
2. У верхній панелі в поле Login ввести autorate_fb44_s3, у поле Password — пароль тестового запису, натиснути Login.
3. Натиснути Profile.
4. У поле Age ввести 120.
5. Натиснути Save.
6. Оновити сторінку (F5).

### Actual result

Після кроку 5 біля форми показано «Age must be in the range from 0 to 95»; профіль не збережено. Після кроку 6 значення 120 у полі Age відсутнє. Те саме повідомлення з'являється вже для Age = 96.

### Expected result

Після кроку 5 профіль збережено без повідомлення про помилку. Після кроку 6 у полі Age — 120 (F-110: вік — ціле число від 0 до 120).

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; власний тестовий обліковий запис autorate_fb44_s3.

### Attachments

Немає: знімок екрана під час прогону не зроблено; дефект повністю описано в Steps to reproduce і Actual result.

## BUG-010. Голос із коментарем 201 символ зараховується, хоча максимум — 200

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-010 |
| Title | Голос із коментарем 201 символ зараховується, хоча максимум — 200 |
| Severity | Major |
| Priority | P3 |
| Linked test case / requirement | TC-035; F-90, BL-50 |
| Reporter | Асташов Іван |
| Date | 28.10.2026 |
| Status | New |
| Reviewer | Кінаш Єгор, 07.11.2026 — чек-лист 7/7 |

### Description

BL-50 (SRS 1.1) обмежує коментар до голосу 200 символами й вимагає відхиляти довший із повідомленням «коментар задовгий»; правило однакове для вебформи та модуля. Фактично форма голосування приймає коментар із 201 символу: голос зараховано, показано «Thank you for your vote!», коментар з'явився у таблиці коментарів моделі. Коментар рівно з 200 символів приймається правильно (TC-033 — passed). Severity Major: контроль довжини коментаря не працює, у публічну таблицю потрапляють дані поза обмеженням, хоча голосування з допустимим коментарем працює. Priority P3: інших кейсів не блокує.

### Передумови

Chrome, JavaScript увімкнено; власний тестовий обліковий запис (у прогоні 28.10.2026 — autorate_fb44_s3_long, First Name Test, Last Name User), який ще не голосував за модель Lamborghini Murciélago. Голосувати можна один раз на модель, тож для повторного відтворення: або новий запис, зареєстрований за кроками TC-024, або інша модель Lamborghini, за яку запис не голосував (на кроці 4 — її рядок замість Murciélago).

### Steps to reproduce

1. Відкрити https://buggy.justtestit.org/ у Chrome, новий сеанс.
2. У верхній панелі в поле Login ввести autorate_fb44_s3_long, у поле Password — пароль тестового запису, натиснути Login.
3. Відкрити https://buggy.justtestit.org/make/ckl2phsabijs71623vk0 (Lamborghini).
4. У рядку Murciélago натиснути View more.
5. У поле Comment вставити рядок із 201 символу: «Test», пробіл і 196 літер a.
6. Натиснути Vote!.

### Actual result

Після кроку 6 показано «Thank you for your vote!», форма голосування зникла, коментар із 201 символу з'явився у таблиці коментарів Murciélago.

### Expected result

Після кроку 6 голос не зараховано: показано повідомлення про перевищення довжини коментаря («коментар задовгий» за BL-50), лічильник Votes не змінився, коментар у таблиці не з'явився.

### Environment

ENV-01: demo https://buggy.justtestit.org/, стан на 28.10.2026 (номер збірки demo не показує); Chrome 156.0.8078.73; Windows 11; власний тестовий обліковий запис autorate_fb44_s3_long.

### Attachments

Немає: знімок екрана під час прогону не зроблено; дефект повністю описано в Steps to reproduce і Actual result.
