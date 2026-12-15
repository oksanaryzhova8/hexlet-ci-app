# Итоговая работа: диагностика CI

**Репозиторий:** https://github.com/oksanaryzhova8/hexlet-ci-app

**Pull Request:** [PR #5 — test: verify CI failure diagnostics](https://github.com/oksanaryzhova8/hexlet-ci-app/pull/5)

## Неуспешный запуск CI

https://github.com/oksanaryzhova8/hexlet-ci-app/actions/runs/49652816929

## Причина сбоя

В файле `tests/app.test.js` было намеренно изменено ожидаемое поведение:

```js
expect(strapi).toBeUndefined();
```

Фактически Strapi успешно инициализировался, поэтому тест `strapi is defined` завершился ошибкой. Сбой воспроизводился на Ubuntu 24.04 и Ubuntu 26.04.

## Исправление

Восстановлено правильное ожидание:

```js
expect(strapi).toBeDefined(); // eslint-disable-line
```

Дополнительно в workflow добавлен диагностический шаг `Identify tested revision`, который выводит SHA проверяемого коммита и SHA последнего коммита PR.

## Успешный запуск CI

https://github.com/oksanaryzhova8/hexlet-ci-app/actions/runs/49659547056

## Наблюдаемый результат

- До исправления тест падал на обеих версиях Ubuntu.
- В JUnit-отчётах зафиксирована одна ошибка теста `strapi is defined`.
- После исправления все проверки CI завершились успешно.
- PR № 5 успешно объединён с `main`.
- Локальная ветка `main` синхронизирована с GitHub.
- Рабочая директория чистая.
