---
Title: "Практическая работа #14: Базовые и стандартные виджеты Flutter"
Discipline: "Разработка мобильных приложений"
Tags: [flutter, standard-widgets, layout, stateful, row, column, stack, listview, gridview, gestures, forms]
---

# 📋 ПРАКТИЧЕСКАЯ РАБОТА №13 @flemixyt: "Стандартные виджеты во Flutter (Layout, Scrollable, Interactive, Forms)"

> [!NOTE]
> **Цель работы:** Глубоко изучить стандартную палитру встроенных виджетов Flutter. Научиться выстраивать адаптивные макеты с использованием `Container`, `Padding`, `Align`, `SizedBox`, управлять распределением пространства в `Row`, `Column`, `Stack` и `Wrap`, освоить виртуализированные списки (`ListView.builder`, `GridView.builder`), обрабатывать жесты через `InkWell` и `GestureDetector`, а также создавать защищенные формы ввода данных (`TextFormField`).

---

## 📋 Содержание

1. [Золотое правило верстки Flutter: Ограничения, Размеры и Позиции](#1-золотое-правило-верстки-flutter-ограничения-размеры-и-позиции)
2. [Тема 1. Базовые одиночные контейнеры: Container, SizedBox, Padding, Align](#тема-1-базовые-одиночные-контейнеры-container-sizedbox-padding-align)
3. [Тема 2. Многоэлементная компоновка: Row, Column, Stack, Wrap](#тема-2-многоэлементная-компоновка-row-column-stack-wrap)
4. [Тема 3. Списки и прокручиваемые области: ListView, GridView, ScrollView](#тема-3-списки-и-прокручиваемые-области-listview-gridview-scrollview)
5. [Тема 4. Интерактивные элементы, кнопки и обработка жестов](#тема-4-интерактивные-элементы-кнопки-и-обработка-жестов)
6. [Тема 5. Формы ввода и валидация данных: TextFormField, Switch, Checkbox](#тема-5-формы-ввода-и-валидация-данных-textformfield-switch-checkbox)
7. [50 Смешанных заданий по стандартным виджетам (Widgets Mastery)](#50-смешанных-заданий-по-стандартным-виджетам)

---

## 50 Смешанных заданий по стандартным виджетам

Задания охватывают реальные сценарии верстки интерфейсов мобильных приложений (FinTech, Delivery, Social, Media, E-Commerce).

### Блок 1: Контейнеры, геометрия и отступы (1–10)

1. **Карточка баланса с неоновым свечением:** Сверстайте контейнер с градиентным фоном и размытой цветной тенью `BoxShadow(spreadRadius: 4, blurRadius: 16)`.
<img width="1717" height="858" alt="image" src="https://github.com/user-attachments/assets/ab02b180-5f5d-4cd3-b86a-fd6fbe319ded" />

2. **Аватар с рамкой-вырезом:** Наложите фото пользователя в круглом контейнере поверх фоновой обложки профиля с отрицательным сдвигом.
<img width="1717" height="856" alt="image" src="https://github.com/user-attachments/assets/ac2df5d6-8213-4520-99e3-be0633f99577" />

3. **Кнопка с фиксированным соотношением сторон:** Сделайте квадратную плитку действия с помощью виджета `AspectRatio(aspectRatio: 1.0)`.
<img width="1719" height="857" alt="image" src="https://github.com/user-attachments/assets/812af052-eea8-4989-8110-5b7798b28028" />

4. **Контейнер с пунктирной границей:** Сверстайте область для загрузки файлов с рамкой из штрихов через кастомную отрисовку или `DottedBorder`.
<img width="1713" height="857" alt="image" src="https://github.com/user-attachments/assets/bd5d5353-67da-49b6-9611-dcefb1c56482" />

5. **Адаптивный отступ под нижнюю панель:** Настройте отступ контента снизу через `MediaQuery.paddingOf(context).bottom` для телефонов без физических кнопок.
<img width="1718" height="859" alt="image" src="https://github.com/user-attachments/assets/7608c973-39a0-4a6c-88b2-8b50eb03aec7" />

6. **Ограничитель максимальной ширины:** Ограничьте ширину карточки на планшете до 400px с помощью виджета `ConstrainedBox(constraints: BoxConstraints(maxWidth: 400))`.
<img width="1720" height="861" alt="image" src="https://github.com/user-attachments/assets/8dff1baa-7b56-4e41-86e8-bf0ad23bd44e" />

7. **Индикатор онлайн-статуса в Stack:** Разместите зеленый кружок строго в правом нижнем углу аватара 64x64.
<img width="1718" height="855" alt="image" src="https://github.com/user-attachments/assets/3a9c6754-dfff-4a83-904d-4d5ed77159dc" />

8. **Центрирование с выталкиванием:** Разместите заголовок строго по центру экрана, а версию приложения прижмите к нижнему краю через `Column` и `Spacer`.
<img width="1721" height="865" alt="image" src="https://github.com/user-attachments/assets/49f365d6-86b2-4d07-9202-50f9d7873973" />

9. **Карточка тарифа с ярлыком "Хит":** Разместите ярлык акции, повернутый под углом 45 градусов, в углу карточки через `Transform.rotate` и `Positioned`.
<img width="1721" height="865" alt="image" src="https://github.com/user-attachments/assets/6de2cafd-95b4-45eb-940d-2123dd199014" />

10. **Контейнер с фильтром размытия стекла (Glassmorphism):** Создайте эффект матового стекла с помощью `BackdropFilter(filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10))`.
<img width="1721" height="865" alt="image" src="https://github.com/user-attachments/assets/f8a5aa83-f812-42d4-a7c1-826fa3e5fced" />

### Блок 2: Сложные строки, колонки и автоперенос (11–20)

11. **Чат-сообщение переменной ширины:** Облачко сообщения мессенджера расширяется под длину текста, но не превышает 75% ширины экрана (`ConstrainedBox`).
<img width="1719" height="860" alt="image" src="https://github.com/user-attachments/assets/531b3351-0041-4a5a-8873-1b84041a038a" />

12. **Строка статуса рейса:** Горизонтальная строка: время вылета, линия с иконкой самолета посередине (`Expanded` с `Divider`) и время прилета.
<img width="1719" height="865" alt="image" src="https://github.com/user-attachments/assets/60e0499b-7420-4f20-8d8e-359784348106" />

13. **Сетка выбора времени доставки:** Сверстайте временные слоты («10:00-12:00», «12:00-14:00», ...) в виде кликабельных чипсов через `Wrap`.
<img width="1720" height="858" alt="image" src="https://github.com/user-attachments/assets/0814cc24-1297-42d2-8b5e-54f897f7048b" />

14. **Информационная строка с обрезкой текста:** Название товара слева с длинным текстом (`TextOverflow.ellipsis`) и цена справа с фиксированной шириной.
<img width="1719" height="858" alt="image" src="https://github.com/user-attachments/assets/a18386d7-3d07-470d-9223-b21b4778116c" />

15. **Карточка отзыва со звездами и датой:** В первой строке имя и дата по краям, во второй строке рейтинг звездами, в третьей — текст комментария.
<img width="1721" height="860" alt="image" src="https://github.com/user-attachments/assets/0e822152-ace0-4aa0-80f0-0e400ae54c73" />

16. **Равномерное распределение 4 кнопок:** Разместите 4 круглые иконки действий с одинаковыми промежутками через `MainAxisAlignment.spaceEvenly`.
<img width="1718" height="862" alt="image" src="https://github.com/user-attachments/assets/61b8b5e3-6b8b-408b-922c-d1dfac083637" />

17. **Колонка с прижатием содержимого по левому краю:** Настройте `CrossAxisAlignment.start` для всех дочерних элементов колонки профиля.
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/1cf8b324-0984-41d3-8f87-1d9a9dc1d68f" />

18. **Индикатор этапов заказа (Stepper):** Сверстайте горизонтальную цепочку из трех шагов с кружками номеров и соединительными линиями между ними.
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/c35fe5e8-44a5-414c-aa7e-94ba0082c3be" />

19. **Сложный бейдж скидки:** Контейнер с зачеркнутой старой ценой мелким шрифтом и новой ценой крупным жирным шрифтом в один ряд.
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/d3f0c8f3-f810-4a22-8b00-a1384dfcd690" />

20. **Список характеристик автомобиля:** Сверстайте ряд параметров (пробег, год, мотор), разделенных вертикальными черточками `VerticalDivider`.
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/689c8606-24cc-4a2b-95fa-49458d534518" />

### Блок 3: Высокопроизводительные списки и сетки (21–30)

21. **Каталог интернет-магазина 2х2:** Сверстайте сетку товаров через `GridView.builder` с `SliverGridDelegateWithFixedCrossAxisCount`.
<img width="1719" height="856" alt="image" src="https://github.com/user-attachments/assets/c0fa0a60-6ae3-4dea-a2b4-ebf708f8a87a" />

22. **Список контактов с алфавитными заголовками:** Реализуйте список диалогов с тонкими разделителями между именами через `ListView.separated`.
<img width="1720" height="862" alt="image" src="https://github.com/user-attachments/assets/20b1337a-ea15-427f-83e5-ba8f13d45dad" />

23. **Горизонтальная карусель карточек:** Сделайте список акций с горизонтальной прокруткой и жесткой фиксацией высоты контейнера.
<img width="1717" height="857" alt="image" src="https://github.com/user-attachments/assets/8b1e9f61-3069-4726-8b60-f0a2e94b2530" />

24. **Список с удалением свайпом (Dismissible):** Сделайте удаление позиции из списка покупок с красным фоном и иконкой корзины при свайпе.
<img width="1717" height="861" alt="image" src="https://github.com/user-attachments/assets/65715a3a-d521-4491-886b-ea87faf578e5" />

25. **Автоматическая прокрутка к началу (ScrollToTop):** Добавьте плавающую кнопку со стрелкой вверх, плавно возвращающую список в начало через `controller.animateTo(0, ...)`.
<img width="1718" height="857" alt="image" src="https://github.com/user-attachments/assets/037cdefe-48a9-49fd-be6a-15b53c56ffd6" />

26. **Список с индикатором обновления (RefreshIndicator):** Оберните `ListView` в виджет обновления свайпом сверху вниз с вызовом асинхронного обновления.
<img width="1719" height="858" alt="image" src="https://github.com/user-attachments/assets/8c9e144e-4129-4301-bb26-f605e3a922c2" />

27. **Сетка адаптивной ширины (MaxCrossAxisExtent):** Настройте сетку, которая сама увеличивает число колонок с 2 до 4 при повороте смартфона в альбомную ориентацию.
<img width="1719" height="855" alt="image" src="https://github.com/user-attachments/assets/e8b05f1d-9375-4f51-8990-e0b0df63adac" />

28. **Плитка настройки с раскрытием (ExpansionTile):** Сделайте раскрывающийся список ответов на частые вопросы (FAQ).
<img width="1719" height="863" alt="image" src="https://github.com/user-attachments/assets/f2825164-a1d1-43b5-95e4-a631ee4a2a59" />

29. **Список чатов со значком непрочитанных сообщений:** Сверстайте элемент `ListTile` с аватаром, жирным текстом последнего сообщения и зеленым бейджем справа.
<img width="1716" height="858" alt="image" src="https://github.com/user-attachments/assets/8167e8dd-7c4a-4006-8879-8de707eebd87" />

30. **Шапка со сжатием при скролле (SliverAppBar):** Создайте экран с фото профиля, плавно уменьшающимся при прокрутке ленты.
<img width="1716" height="858" alt="image" src="https://github.com/user-attachments/assets/b19fa555-20fb-403c-a42a-423011e5e50f" />

### Блок 4: Интерактивность, жесты и кнопки (31–40)

31. **Анимированная кнопка с индикатором прогресса:** Сделайте кнопку оплаты, которая при клике блокируется и показывает внутри круговой `CircularProgressIndicator`.
<img width="1716" height="861" alt="image" src="https://github.com/user-attachments/assets/e7961bde-d653-43f3-926a-86294065b515" />

32. **Интерактивный масштаб изображения (Pinch-to-Zoom):** Реализуйте просмотр фотографии с возможностью масштабирования двумя пальцами через `InteractiveViewer`.
<img width="1720" height="851" alt="image" src="https://github.com/user-attachments/assets/3efbc5f2-91cc-4064-8e92-e7516e92ab5a" />

33. **Кнопка-переключатель режимов (SegmentedButton):** Сверстайте выбор тарифа («День», «Месяц», «Год») через виджет `SegmentedButton`.
<img width="1719" height="857" alt="image" src="https://github.com/user-attachments/assets/65c62f8d-85ce-4f9b-88d7-87a8b90f4133" />
<img width="1719" height="856" alt="image" src="https://github.com/user-attachments/assets/12a55244-59bc-42f4-9c64-d6a9335e6405" />
<img width="1717" height="859" alt="image" src="https://github.com/user-attachments/assets/acebefeb-9cdd-4ed1-9006-6361663c72d1" />

34. **Перетаскивание элемента в корзину (Draggable):** Реализуйте перетаскивание карточки товара в нижнюю панель с помощью `Draggable` и `DragTarget`.
<img width="1720" height="860" alt="image" src="https://github.com/user-attachments/assets/88365d0d-2ca5-47d9-8b19-a17ff26bb679" />

35. **Карточка со звуковым откликом при клике:** Добавьте вибрационный отклик смартфона (`HapticFeedback.lightImpact()`) при нажатии на карточку через `InkWell`.
<img width="1722" height="860" alt="image" src="https://github.com/user-attachments/assets/32b37f74-c3fe-4471-9d89-b3846eb3fa4c" />

36. **Счетчик лайков с длительным удержанием:** По тапу прибавляется 1 лайк, по длительному удержанию (`onLongPress`) — сразу 10 лайков.
<img width="1715" height="859" alt="image" src="https://github.com/user-attachments/assets/0a95769a-969e-42b3-ba5b-15a170ac9830" />

37. **Кнопка подтверждения свайпом (Slide to Pay):** Сделайте слайдер разблокировки платежа с перетаскиванием ползунка слева направо.
<img width="1719" height="855" alt="image" src="https://github.com/user-attachments/assets/067c53ab-8d2f-404b-813b-680db33e8224" />

38. **Перехватчик кликов на фоне модального окна:** Создайте полупрозрачный слой `ModalBarrier`, блокирующий нажатия на контент под диалогом.
<img width="1718" height="860" alt="image" src="https://github.com/user-attachments/assets/60586f37-bebd-4df7-a92c-149d9b6e58c8" />

39. **Кнопка с таймером блокировки повторных нажатий:** Реализуйте отключение кнопки на 2 секунды после каждого клика для защиты от спама.
<img width="1719" height="861" alt="image" src="https://github.com/user-attachments/assets/5ac47ebf-d2c3-495a-9b88-f15a8917d838" />

40. **Жест смахивания экрана назад:** Настройте обработку горизонтального свайпа от левого края экрана для закрытия текущей страницы.
<img width="1718" height="859" alt="image" src="https://github.com/user-attachments/assets/05f3acc1-f0dc-44a1-a345-6c4f19dffc95" />

### Блок 5: Формы, валидация и комплексные экраны (41–50)

41. **Экран регистрации с комплексной валидацией:** Сверстайте форму: ФИО, телефон, пароль, подтверждение пароля и галочка согласия с офертой.
<img width="1717" height="854" alt="image" src="https://github.com/user-attachments/assets/3062df0c-4884-483e-a5cd-392af4051c61" />

42. **Кастомный радио-баттон выбора способа оплаты:** Сверстайте список плиток с выбором карты, СБП или наличных через `RadioListTile`.
<img width="1719" height="861" alt="image" src="https://github.com/user-attachments/assets/c6b0d3de-cf30-4fed-99af-f37802455262" />

43. **Поле ввода пин-кода из 4 квадратов:** Сверстайте 4 раздельных поля `TextFormField` с автоматической сменой фокуса через `FocusNode.requestFocus()`.
<img width="1719" height="860" alt="image" src="https://github.com/user-attachments/assets/c2db6167-7d79-4699-82dc-e0495a09da12" />

44. **Форма отзыва с динамическим рейтингом:** Поле многострочного текста `maxLines: 5`, селектор из 5 звезд и кнопка прикрепления фото.
<img width="1718" height="855" alt="image" src="https://github.com/user-attachments/assets/76fa0956-a60f-4062-8b3d-938ceaee34d2" />

45. **Поле поиска с кнопкой очистки:** Настройте `TextField` с иконкой крестика в конце, которая появляется только при наличии введенного текста и очищает поле по клику.
<img width="1718" height="861" alt="image" src="https://github.com/user-attachments/assets/7a9b7963-94cc-4786-a3cf-1c2473f44cb0" />

46. **Калькулятор кредита с ползунком:** Сверстайте ползунок выбора суммы кредита `Slider` с шагом в 10 000 руб. и текстовое поле срока выплат.
<img width="1716" height="859" alt="image" src="https://github.com/user-attachments/assets/25893f2b-e039-484d-a0c0-c6f4473b7a0c" />

47. **Выбор даты через ShowDatePicker:** Сделайте нередактируемое поле ввода, при клике на которое открывается системный календарь выбора даты рождения.
<img width="1716" height="864" alt="image" src="https://github.com/user-attachments/assets/135d0388-3e76-47ba-a699-277432586acc" />

48. **Экран оформления заказа с проверкой:** Блокируйте кнопку «Оформить заказ» до тех пор, пока не заполнены адрес, время доставки и способ оплаты.
<img width="1718" height="863" alt="image" src="https://github.com/user-attachments/assets/cc4cea34-41b6-4880-9fc3-39e337c78f38" />

49. **Форма обратной связи с выпадающим списком:** Сверстайте форму с селектором категории проблемы, полем email и переключателем «Срочный вопрос».
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/09dd24bf-ac92-45a0-868c-3243d52c94fd" />

50. **Итоговый комплексный экран корзины маркетплейса (Production Screen):**
<img width="1717" height="863" alt="image" src="https://github.com/user-attachments/assets/8c335566-b985-4471-b432-0329b034b523" />

    - `ListView.builder` с товарами: мини-фотография, название, счетчик количества `[-] 1 [+]`, кнопка удаления свайпом.
    - Блок промокода: поле ввода и кнопка «Применить» в один ряд (`Row` с `Expanded`).
    - Карточка детализации счета: сумма товаров, скидка, доставка, итоговая сумма.
    - Фиксированный нижний бар с кнопкой «Перейти к оплате» на всю ширину.

---
