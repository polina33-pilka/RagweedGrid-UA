# RagweedGrid UA

Оцінка придатності території України для амброзії полинолистої (*Ambrosia artemisiifolia* L.): модель Random Forest і двомовний вебсервіс.

**Вебсервіс:** https://polina33-pilka.github.io/RagweedGrid-UA/

## Що де лежить

| Папка | Вміст |
|---|---|
| [`.github/workflows`](.github/workflows) | автоматична публікація сторінки вебсервісу на GitHub Pages |
| [`ambrosia-backend`](ambrosia-backend) | серверна частина вебсервісу (Flask): розрахунок індексу, запити до Open-Meteo, пояснення від Gemini, файли моделі; опис у [README бекенду](ambrosia-backend/README.md) |
| [`ambrosia-frontend`](ambrosia-frontend) | сторінка вебсервісу: карта, пошук місця, індекс із поясненням українською й англійською |
| [`data/processed`](data/processed) | проміжні дані, потрібні скриптам |
| [`outputs`](outputs) | виводи скриптів із числами, на яких побудовано звіт |
| [`results`](results) | таблиці результатів; у `results/archive` ранні версії та виводи до виправлення |
| [`scripts`](scripts) | скрипти обробки даних, навчання й перевірки моделі |

Індекс показує схожість клімату й землі на місця зі знахідками амброзії, а не ймовірність наявності рослини.
