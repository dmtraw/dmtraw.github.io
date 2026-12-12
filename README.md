# Портфолио плейблов — dmtraw.github.io

Плейблы и обложки хранятся в vault/ в упакованном виде. Браузер загружает ключ из vault/meta.json, поэтому сайт открыт для всех посетителей.
Открытые исходники в репозиторий НЕ кладём.

## Добавить плейбл
1. Исходники (не в репозитории): папка с `playables.js` и `playables/<folder>/index.html` (+ `cover.jpg`, 9:16).
2. Добавь строку в `playables.js`:
   `{ title: "Merge Cats", folder: "merge-cats", cover: "cover.jpg", tags: "Cocos · 2026" },`
   (`land: true` для горизонтальных)
3. Собери: `node tools/build.mjs /путь/к/исходникам`
4. Закоммить папку `vault/`.
