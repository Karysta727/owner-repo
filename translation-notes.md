# Заметки по локализации (to_translate.json)

Перевод диалогового скрипта визуальной новеллы на русский язык.

## Правила

- Переводятся поля `text` и `content` (варианты выбора) и имена в поле `name`.
- Поле `scene_name` не переводится — это технический идентификатор сцены.
- Структура JSON, порядок элементов и форматирование (2 пробела, CRLF) сохраняются.
- Сцены сексуального насилия намеренно оставлены в оригинале (решение заказчика).
- Все имена персонажей переводятся на русский (см. «Имена» ниже), герои Dota 2 —
  по официальной русской локализации.
- Предметы Dota НЕ переводятся: Blink Dagger, Eclipse, Aghanim's Scepter и т.п.
  (исключения — Эгида, Рошан, Селемина, Нова, крип).
- Название таверны Sundered Moon→«Расколотая Луна» (решение заказчика).

## Имена (переводятся на русский)

Герои Dota 2 — по официальной русской локализации: Luna→Луна, Lanaya→Ланая,
Lyralei→Лиралей, Lina→Лина, Rylai→Рилай, Mirana→Мирана, Tusk→Таск,
Bristleback→Бристлбек, Tresdin→Тресдин, Axe→Акс, Anti-Mage→Антимаг,
Shadow Demon→Шадоу демон, Sagan (лев Mirana)→Саган, Selemene→Селемина,
Nova (лев Luna)→Нова, Roshan→Рошан, Aegis→Эгида, creep→крип.
Имена склоняются по-русски: «убил Рошана», «с Луной», «защитница Селемины».

Прочие персонажи: Higgs→Хиггс, Mimihr→Мимир, Goodkind→Гудкайнд, Matt→Мэтт,
Patt→Пэтт, Jackie→Джеки, Oswin of Kalabor→Освин из Калабора,
Counselor Aldred→Советник Алдред, Whisper of the Dread — не переводить (предмет Dota 2),
TitDang — НЕ переводить (имя разработчика).

Безымянные: Owner→Хозяин, Crowd→Толпа, Guy→Парень, Guys→Парни, Another guy→Другой парень,
Yet another guy→Ещё один парень, Third guy→Третий парень, Next guy→Следующий парень,
Strange Guy→Странный парень, Completely different guy→Совсем другой парень,
Guy from the crowd→Парень из толпы, Guy at the table→Парень за столом,
Guy with a question→Парень с вопросом, Guy with a stone→Парень с камнем,
Guy on the left/right→Парень слева/справа, Man→Мужчина,
First/Second/Third/Fourth Man→Первый/Второй/Третий/Четвёртый мужчина,
Man On The Right/Left→Мужчина справа/слева, Someone→Кто-то, Someone behind→Кто-то за спиной,
Somebody→Кто-то, Someone in the crowd→Кто-то в толпе, Creep→Крип,
Creep in the tavern→Крип в таверне, Ogre→Огр, Owl→Сова, Guard→Стражник,
Officer→Офицер, Soldier→Солдат, Recruit→Новобранец, Mercenary→Наёмник,
Porter→Носильщик, Shopkeeper→Лавочник, Tailor→Портной, Salesman→Торговец,
Buyer→Покупатель, Bookmaker→Букмекер, Count→Граф, Leader→Предводитель,
Rich Man→Богач, Moneybag→Богач, Boozer→Выпивоха, Lush→Пьяница, Drunkard→Пьяница,
Stallion→Жеребец, Captive→Пленник, Captives→Пленные.

Голоса: Awed Voice→Поражённый голос, Grim Voice→Мрачный голос, Adult Voice→Взрослый голос,
Young Voice→Молодой голос, Drunk Voice→Пьяный голос, Rough Voice→Грубый голос,
Squeaky Voice→Писклявый голос, Voice from outside→Голос снаружи.

Предметы-«говорящие» подписи (редкие): Door→Дверь, Suit→Костюм, Ropes→Верёвки,
Ring→Кольцо, Ale→Эль, Floorboard→Половая доска, Zipper→Молния, Phone→Телефон,
Pants→Штаны, Thread→Нитка, Something→Что-то, Zipper on the pants→Молния на штанах,
Green top→Зелёный топ, Phylactery→Филактерия, Dildo→Дилдо, Panties→Трусики.

## Терминология

- Игра «Я никогда не...» (never have I ever): участник говорит «Я никогда не делал X»;
  если Луна это делала — она пьёт.
- Название таверны («Расколотая Луна») и напитков («Западный Лес») — переводятся.
