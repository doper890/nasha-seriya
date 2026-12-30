# Наша серия — как запустить (≈10 минут, бесплатно)

Файлы: `index.html` (сам сайт), `config.js` (настройки), `manifest.json`, `icon.png`.
Пока в `config.js` нет Firebase — сайт работает в ДЕМО-режиме (только на одном телефоне).

## 1. База Firebase (чтобы стрик был общий)
1. Зайди на https://console.firebase.google.com → **Add project** (Создать проект). Название любое, Google Analytics можно выключить.
2. Слева **Build → Firestore Database → Create database** → регион любой (например `eur3`) → **Start in production mode**.
3. Вкладка **Rules** — вставь это и нажми **Publish**. Вместо `ТВОЁ-СЕКРЕТНОЕ-СЛОВО` придумай что-то длинное (латиница, цифры, дефисы), например `vero-german-iron-83kq1`:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /streaks/{room} {
         allow get, create, update: if room == "ТВОЁ-СЕКРЕТНОЕ-СЛОВО";
       }
     }
   }
   ```
4. Шестерёнка (Project settings) → внизу **Your apps** → значок `</>` (Web) → имя любое → **Register app**. Покажется блок `const firebaseConfig = {...}`.
5. Открой `config.js`:
   - в `firebase:` вставь этот объект (вместо `null`);
   - в `room:` впиши то же секретное слово, что в правилах.

## 2. Выложить сайт (GitHub Pages)
1. https://github.com/new → имя, например `iron-streak`, Public → Create.
2. **Add file → Upload files** → перетащи все 4 файла → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / root → Save.
4. Через минуту сайт будет на `https://ТВОЙ-НИК.github.io/iron-streak/`.

## 3. На iPhone
Открыть ссылку в **Safari** → «Поделиться» → **На экран «Домой»**. Появится иконка, открывается как приложение.
При первом входе каждый выбирает «Кто ты?» — телефон запоминает.

## Как работает
- День засчитывается, когда нажали **оба** (по местному времени телефона, новый день начинается в 3:00).
- Пропустили день — серия обнуляется, рекорд остаётся.
- Имена меняются в `config.js` → `names`.
- Штанга растёт с серией: 1–4 дня пустой гриф, 5 красные блины, 10 синие, 15 жёлтые, 20 зелёные, 25 белые, дальше вторые и третьи, 100 золотой гриф. Полный список открывается нажатием на штангу.
- Посмотреть без базы: добавь к ссылке `?demo=12` (12 дней серии, нажатия никуда не сохраняются).
