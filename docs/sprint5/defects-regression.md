# Дефекти регресії — спринт 5

Нові дефекти, знайдені під час регресії на версії 2 (модуль autorate-module 2.0.0; demo у стані на 22.11.2026 і 09.12.2026). Формат — шаблон звіту спринта 3.
Статуси дефектів спринтів 3–4 після верифікації — у реєстрах [`../sprint3/bug-reports.md`](../sprint3/bug-reports.md) і [`../sprint4/bug-reports.md`](../sprint4/bug-reports.md) та у зведенні нижче.

| Bug ID | Вимога | Тест | Severity | Priority | Status | Reporter |
| --- | --- | --- | --- | --- | --- | --- |
| BUG-018 | BL-80 | VoteValidatorStopWordsTest.defaultStopWordIsRejected [2], [3] | Major | P3 | New | Асташов Іван |
| BUG-019 | GUI-45 | TC-028 | Minor | P3 | New | Рушай Євген |
| BUG-020 | F-110 | TC-030 | Normal | P3 | New | Рушай Євген |
| BUG-021 | F-90 | TC-034 | Major | P3 | New | Рушай Євген |

## BUG-018. Регресія v2: VoteValidator пропускає стоп-слово, написане з великої літери

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-018 |
| Title | Регресія v2: VoteValidator не відхиляє стоп-слово з великої літери («SPAM», «Casino») |
| Severity / Priority | Major / P3 |
| Linked test / requirement | VoteValidatorStopWordsTest.defaultStopWordIsRejected, набори [2] «Це SPAM, не голосуйте» і [3] «Найкращий Casino у місті»; BL-80 |
| Результат того ж тесту на v1 | **passed** (обидва набори; Surefire v1 — `surefire-v1/ua.kpi.tzyapz.autorate.VoteValidatorStopWordsTest.txt`) |
| Reporter | Асташов Іван, 22.11.2026 |
| Reviewer | очікує рецензії: Поломарьова Дарина |
| Status | New |

**Description.** BL-80 вимагає відхиляти коментар зі словом зі стоп-списку **без урахування регістру**. На v1 коментарі «Це SPAM, не голосуйте» і «Найкращий Casino у місті» відхилялись з повідомленням «недопустиме слово»; на v2 validate повертає порожній перелік порушень. Ті самі слова в нижньому регістрі («spam», «scam!», «казино») v2 відхиляє правильно — отже, зламано саме порівняння без урахування регістру. Розробники змінювали `VoteValidator` (виправлення BUG-013, BUG-014) і зачепили метод `containsStopWord`, де дефекту не було. Severity Major: стоп-список обходиться заміною регістру однієї літери — модерація коментарів фактично не працює. Priority P3: інших тестів не блокує.

**Steps to reproduce.**
1. Підключити модуль v2 (`src/main/java/ua/kpi/tzyapz/autorate/` з `code/modules/autorate/v2`).
2. `new VoteValidator().validate("u1", "diablo", 4, "Це SPAM, не голосуйте", List.of())`.
3. Те саме для коментаря «Найкращий Casino у місті».
4. Або `mvn test -Dtest=VoteValidatorStopWordsTest#defaultStopWordIsRejected`.

**Actual result.** `[]` для обох коментарів; Surefire v2: `defaultStopWordIsRejected(String)[2]` і `[3]` — `expected: <true> but was: <false>`.

**Expected result.** Перелік містить «недопустиме слово» (BL-80: збіг повного слова без урахування регістру), як на v1.

**Environment.** autorate-module **v2** (2.0.0); Eclipse Temurin JDK 17.0.21; Maven 3.9.9; JUnit 5.10.2; Windows 11; прогін 22.11.2026; `mvn test -Dtest=VoteValidatorStopWordsTest`.

**Attachments.** `surefire-v1/ua.kpi.tzyapz.autorate.VoteValidatorStopWordsTest.txt` (Tests run: 13, Failures: 0), `surefire-v2/ua.kpi.tzyapz.autorate.VoteValidatorStopWordsTest.txt` (Tests run: 13, Failures: 2).

## BUG-019. Профіль: кнопка Save активна, хоча жодне поле не змінено

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-019 |
| Title | Профіль: кнопка Save активна одразу після відкриття Profile, без змін у полях |
| Severity / Priority | Minor / P3 |
| Linked test case / requirement | TC-028 (крок 3); GUI-45 |
| Reporter | Рушай Євген, 09.12.2026 |
| Reviewer | очікує рецензії: Поломарьова Дарина |
| Status | New |

**Description.** GUI-45: «кнопка Save неактивна, доки жодне поле не змінено». Під час регресії 09.12.2026 після відкриття Profile кнопка Save активна без жодної зміни. У Run 1 (28.10.2026) TC-028 позначено passed; чи змінився demo, чи спостереження Run 1 було неповним — не встановлено, тому дефект оформлено як нове failed, а не як регресію v2. Severity Minor: незручність інтерфейсу, збереження без змін не псує даних. Priority P3: інших кейсів не блокує.

**Preconditions.** Власний тестовий запис (у прогоні — `autorate_fb44_r091226`; новий реєструється за кроками TC-024), First Name Test, Last Name User.

**Steps to reproduce.**
1. Відкрити https://buggy.justtestit.org/ у новій вкладці.
2. У верхній панелі ввести логін і пароль тестового запису, натиснути Login.
3. Натиснути Profile; нічого не змінювати.
4. Перевірити стан кнопки Save.

**Actual result.** Крок 4: Save активна.

**Expected result.** Крок 4: Save неактивна, доки жодне поле не змінено (GUI-45).

**Environment.** demo https://buggy.justtestit.org/, стан на 09.12.2026; вбудований браузер (не Google Chrome, версію не зафіксовано); Windows; власний тестовий запис `autorate_fb44_r091226`.

**Attachments.** [BUG-019-1.png](attachments/BUG-019-1.png) — сторінка Profile одразу після відкриття: поля без змін, кнопка Save унизу праворуч.

## BUG-020. Профіль: Age = 0 після «успішного» збереження не зберігається

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-020 |
| Title | Профіль: після збереження Age = 0 показано успіх, але після оновлення поле Age порожнє |
| Severity / Priority | Normal / P3 |
| Linked test case / requirement | TC-030 (кроки 5–6); F-110, GUI-45 |
| Reporter | Рушай Євген, 09.12.2026 |
| Reviewer | очікує рецензії: Поломарьова Дарина |
| Status | New |

**Description.** F-110 (SRS 1.1): вік — ціле число від 0 до 120, тож 0 — нижня допустима межа. Застосунок приймає 0, показує «The profile has been saved successful», але після оновлення сторінки і повторного відкриття Profile поле Age порожнє: значення втрачено мовчки, з повідомленням про успіх. У Run 1 TC-030 позначено passed (після F5 «Age залишається 0»); причина розбіжності — зміна demo чи неповне спостереження Run 1 — не встановлена. Severity Normal: користувач може ввести вік, але граничне значення 0 губиться без попередження. Priority P3.

**Preconditions.** Власний тестовий запис (у прогоні — `autorate_fb44_r091226`); у профілі Age = 30.

**Steps to reproduce.**
1. Відкрити https://buggy.justtestit.org/ у новій вкладці, увійти тестовим записом.
2. Натиснути Profile.
3. У поле Age ввести 0.
4. Натиснути Save.
5. Оновити сторінку (F5) і знову відкрити Profile.

**Actual result.** Крок 4: «The profile has been saved successful». Крок 5: поле Age порожнє.

**Expected result.** Крок 5: Age = 0 (F-110: допустимий діапазон 0–120).

**Environment.** demo https://buggy.justtestit.org/, стан на 09.12.2026; вбудований браузер (не Google Chrome, версію не зафіксовано); Windows; власний тестовий запис `autorate_fb44_r091226`.

**Attachments.** [BUG-020-1.png](attachments/BUG-020-1.png) — Profile після оновлення сторінки: поле Age порожнє.

## BUG-021. Голос із порожнім коментарем зараховується

| Поле | Значення |
| --- | --- |
| Bug ID | BUG-021 |
| Title | Сторінка моделі: голос із порожнім полем Comment зараховується, повідомлення про порожній коментар немає |
| Severity / Priority | Major / P3 |
| Linked test case / requirement | TC-034 (кроки 4–5); F-90, BL-50 (SRS 1.1) |
| Reporter | Рушай Євген, 09.12.2026 |
| Reviewer | очікує рецензії: Поломарьова Дарина |
| Status | New |

**Description.** F-90: «Голос зараховується лише разом із коментарем: система не приймає голос із порожнім полем Comment»; BL-50 (SRS 1.1): порожній коментар відхиляється з повідомленням «порожній коментар», правило однакове для вебформи і модуля. Фактично поле підписане «Your Comment (optional)», Vote! активна при порожньому полі, голос зараховано (Votes 11218 → 11219), показано «Thank you for your vote!». У Run 1 TC-034 позначено passed без зафіксованого спостереження; повторне виконання показало дефект. Пов'язаний дефект модуля — BUG-015 (те саме правило у VoteValidator, Reopened на v2). Severity Major: порушено ключове правило голосування — у рейтинг потрапляють голоси без обґрунтування. Priority P3.

**Preconditions.** Власний тестовий запис, що ще не голосував за модель (у прогоні — `autorate_fb44_r091226_e`, модель Diablo; новий запис реєструється за кроками TC-024).

**Steps to reproduce.**
1. Відкрити https://buggy.justtestit.org/ у новій вкладці, увійти тестовим записом.
2. Відкрити https://buggy.justtestit.org/model/ckl2phsabijs71623vk0%7Cckl2phsabijs71623vqg (Diablo) і запам'ятати Votes = V.
3. Поле Comment залишити порожнім.
4. Натиснути Vote!.

**Actual result.** Крок 4: Vote! була активна; Votes = V + 1; форма зникла, показано «Thank you for your vote!»; повідомлення про порожній коментар немає.

**Expected result.** Крок 4: голос не зараховано, Votes = V, біля форми текстове повідомлення про порожній коментар (F-90, BL-50, U-20).

**Environment.** demo https://buggy.justtestit.org/, стан на 09.12.2026; вбудований браузер (не Google Chrome, версію не зафіксовано); Windows; власний тестовий запис `autorate_fb44_r091226_e`.

**Attachments.** [BUG-021-1.png](attachments/BUG-021-1.png) — сторінка Diablo після натискання Vote! з порожнім коментарем: Votes 11219, «Thank you for your vote!».

## Зведення верифікації дефектів (22.11.2026; ручні кейси з обліковим записом — 09.12.2026)

| Bug ID | Джерело | Вимога | Severity | Статус до | Перевірка на v2 | Статус після |
| --- | --- | --- | --- | --- | --- | --- |
| BUG-001 | demo, TC-002 | GUI-10 | Normal | Open | відтворюється: Buggy Rating на сторінці марки веде на /broken | Open |
| BUG-002 | demo, TC-006 | GUI-20 | Minor | Open | відтворюється: Register активна для 7 символів | Open |
| BUG-003 | demo, TC-009 | GUI-20 | Minor | Open | відтворюється: Register активна для 65 символів | Open |
| BUG-004 | demo, TC-010 | GUI-20 | Minor | Open | відтворюється: Register активна для пароля без цифри | Open |
| BUG-005 | demo, TC-011 | GUI-20 | Minor | Open | відтворюється: Register активна для пароля без літери | Open |
| BUG-006 | demo, TC-016 | F-80 | Major | Open | відтворюється: Author порожній (TC-016, 22.11; також у власному коментарі TC-033, 09.12) | Open |
| BUG-007 | demo, TC-017 | F-80 | Minor | Open | відтворюється: назва марки — h4 без посилання | Open |
| BUG-008 | demo, TC-018 | F-80 | Normal | Open | відтворюється: Max Speed 25km/h | Open |
| BUG-009 | demo, TC-031 | F-110 | Minor | Open | відтворюється: Age 120 — «Age must be in the range from 0 to 95» (TC-031, Рушай Євген, 09.12.2026) | Open |
| BUG-010 | demo, TC-035 | BL-50 | Major | Open | відтворюється: коментар 201 символ прийнято, Votes 859 → 860 (TC-035, Рушай Євген, 09.12.2026) | Open |
| BUG-011 | модуль, averageRoundsHalfUp | BL-10 | Major | Fixed | тест проходить: 4,25 → 4,3 | Closed (verified) |
| BUG-012 | модуль, topNRequiresAtLeastThreeVotes [2] | BL-20 | Major | Fixed | тест падає, той самий фактичний результат: модель із 3 голосами відкинуто | Reopened |
| BUG-013 | модуль, sameUserOtherModelIsNotRepeat | BL-30 | Critical | Fixed | тест проходить: голос за іншу модель приймається | Closed (verified) |
| BUG-014 | модуль, ratingMustBeFromOneToFive [5] | BL-40 | Major | Fixed | тест проходить: оцінка 5 приймається | Closed (verified) |
| BUG-015 | модуль, emptyCommentIsRejected [1–3] | BL-50 | Minor | Fixed | тест падає, той самий фактичний результат: `[]` для null, "", "   " | Reopened |
| BUG-016 | модуль, blankQueryGivesEmptyResult [1–3] | BL-60 | Normal | Fixed | тест падає, той самий фактичний результат: повертається весь каталог | Reopened |
| BUG-017 | модуль, sortByRatingDescending | BL-70 | Major | Fixed | тест проходить: Diablo 4,6 → F40 4,2 → Murcielago 3,9 | Closed (verified) |
| BUG-018 | регресія v2, defaultStopWordIsRejected [2], [3] | BL-80 | Major | — | тест на v1 проходив, на v2 падає | New |
| BUG-019 | demo, TC-028 | GUI-45 | Minor | — | нове failed: Save активна без змін | New |
| BUG-020 | demo, TC-030 | F-110 | Normal | — | нове failed: Age 0 не зберігається | New |
| BUG-021 | demo, TC-034 | F-90 | Major | — | нове failed: голос із порожнім коментарем зараховано | New |

Дефекти demo BUG-001…BUG-008 перевірено повторним виконанням TC-002, TC-006, TC-009–TC-011, TC-016–TC-018 (виконавець Асташов Іван, 22.11.2026); постачальник demo їх не виправляв, тож за правилом спринта 5 вони лишаються Open.
