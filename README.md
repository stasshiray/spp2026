# Материалы по курсу СПП 2026

## Правила игры

- Посещения обязательны (почти), могут быть выборочные проверки.
- Автоматы выставляются первым 50% студентов группы, сдавшим все лабораторные работы, при условии средней оценки 8+. Оценка автоматом - средняя по лабораторным минус 1 балл. Если студен сдал лабы в первых 50%, но оценка меньше 8 - просто занял место, кто-то другой не получит автомата.
- За разные активности на лекциях, в том числе за вопросы и/или существенные исправления преподавателя ставится `+`. Каждые три `+` дают +1 балл на экзамене, вне зависимости от того, автомат или нет. Так же, потенциально будут другие активности, за которые можно будет заработать больше плюсов или другие бонусы.
- За помехи проведению лекций, например, излишнюю грмокость, студент может быть удален с лекции и/или могут быть применены штрафные санкции на экзамене.
- За пропуск каждых 4-х часов на экзамене либо доп. вопрос, либо -1 балл

#### [Бонусы, штрафы и оценки](https://docs.google.com/spreadsheets/d/1oHEQpjB8apre7QMJ5vsZ4cvGgdQ5k57M1Y4yRQg3nyo/edit?usp=sharing)

#### [Результаты контрольной 17.10.2026](https://drive.google.com/drive/folders/1Xw4jq-F8ehp0_tNEq_E-rpghLUUDzki7?usp=sharing)

## Экзамен

Список экзаменационных вопросов [находится тут](./EXAM_QUESTIONS.md).

Экзамен проводится письменно. Вся группа получает случайным образом (через генератор случайных чисел) 3 вопроса из списка. Далее есть час на написание ответов на вопросы. Через час проверка и выставление оценки. За попытки списать студент может быть удален с экзамена с выставлением отрицательной оценки в ведомость.

Для хорошей оценки, большинство ответов на вопросы должно содержать не только описание терминов, но и мотивацию зачем тот или иной подход/сущность/паттерн и т.п. появился и какую проблему он решает, а так же содержать иллюстративные примеры.

## Материалы по теме лекций

Материалы будут пополняться по мере чтения лекций. Если вы встретите ссылку на книгу, ~~ее можно гнусно спиратить~~ с ней можно ознакомиться строго в личных целях, скачав на [Z-library](https://z-library.sk/).

### Лекция 1 (06.09.2026)

- [Слайды](https://docs.google.com/presentation/d/1504km4FN91NSpgskQkHDoBLPAk4BdnoZiZ1WexzBLvg/edit?usp=sharing)
- Марк Ричардс и Нил Форд "Фундаментальный подход к программной архитектуре", стр. 27 - 31, раздел "Определение программной архитектуры"
- [Манифест 12-факторного приложения](https://12factor.net/ru/). Обратите внимание, что каждый фактор в списке - ссылка на отдельную страницу с подробным и достаточно понятным описанием.

### Лекция 2 (12.09.2026)

- [Слайды](https://docs.google.com/presentation/d/11Ori8cKx5RSFEKD2NMs2bZW49skZl6ayuFavkDtEIfc/edit?usp=sharing)
- [Хабр | Docker для начинающих: что это такое и как пользоваться](https://habr.com/ru/companies/netologyru/articles/967546/)
- [Хабр | Руководство по Docker Compose для начинающих](https://habr.com/ru/companies/ruvds/articles/450312/)
- [Render Docs | Your First Render Deploy](https://render.com/docs/your-first-deploy)
- [Render Docs | Render Blueprint (IaC)](https://render.com/docs/infrastructure-as-code)
- [Хабр | Github Actions. Простой пример для уверенного знакомства](https://habr.com/ru/articles/711278/)
- Github Actions Docs [EN](https://docs.github.com/en/actions) | [RU](https://docs.github.com/ru/actions)
- [Регистрация Trial в Google Cloud и создание кластера Kubernetes](./REGISTER_GKE.md)
- [Kubernetes | Руководства | Основы Kubernetes](https://kubernetes.io/ru/docs/tutorials/kubernetes-basics/)
- [Google Cloud | Kubernetes best practices: terminating with grace](https://cloud.google.com/blog/products/containers-kubernetes/kubernetes-best-practices-terminating-with-grace)
- [Хабр | Почему ваши логи бесполезны и как это починить за полчаса](https://habr.com/ru/companies/otus/articles/1034388/) - кратко о structured logging
- [Хабр | Человеческим языком про метрики (4 части)](https://habr.com/ru/companies/tochka/articles/683608/)
- [Примеры кода](https://github.com/stasshiray/spp2026-examples/tree/lecture-2-deployment)


### OAuth / JWT 

- [Презентация с JWT](https://docs.google.com/presentation/d/10cYN1HydRoOBng0ApOYR6sKyey--pGo-A0EoMASv8os/edit?usp=sharing)
- [Презентация с OAuth](https://docs.google.com/presentation/d/1WCSVNTfj9nDQwd7jJOlcGTnRl0WlSwiAtUkNPf8SFG0/edit?usp=sharing)

### Агенты

- [Код к лекции](https://github.com/stasshiray/bsuir-agent) - пример агента-помошника на TS
- [Рашка С. Строим LLM с нуля](https://www.piter.com/product/stroim-llm-s-nulya) - простая книга про мехнизм внимания и устройство LLM
- [Хьюэн Ч. AI-инжинерия](https://www.piter.com/product/ai-inzheneriya-postroenie-prilozheniy-s-ispolzovaniem-bazovyh-modeley) - базовая книга по использованию LLM в приложениях
- [Jungjun H, Younghee S. Build an AI Agent (From Scratch)](https://www.manning.com/books/build-an-ai-agent-from-scratch) - хорошее введение в написание агентов с примерами на Python

### Разработка с агентами

- [Код к лекции](https://github.com/stasshiray/bsuir-agentic-todolist) - пример приложения, написанного агентом, с Spec-Driven Development и quality gates
- Популярные паки скиллов для разработчиков: [от Addy Osmani](https://github.com/addyosmani/agent-skills), [от Matt Pocock](https://github.com/mattpocock/skills), [poteto mode](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md)
- Несколько популярных Spec-Driven Development фреймворков: [Github Spec-Kit](https://speckit.org/), [Open-Spec](https://openspec.dev/), [superpowers](https://github.com/obra/superpowers)
- [Что такое quality gates для ИИ-агентов](https://www.urvanov.com/ru/blog/quality-gates-ai-agents/)
- [Что такое evals и как проверить LLM-агента перед релизом](https://igor-ya.ru/posts/llm-agent-evals-production-framework/)
- [Как проверить пользу скилла с помощью evals — на примере падения CI](https://avito.tech/content/c7gykb3gm1-kak-proverit-polzu-skilla-s-pomoschyu-ev)
- [Top 10 агентских уязвимостей](https://genai.owasp.org/top-10-for-agentic-applications-2026/)
- [Top 10 уязвимостей навыков](https://owasp.github.io/www-project-agentic-skills-top-10/top10)

