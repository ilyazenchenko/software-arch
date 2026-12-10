# АРМ врача-офтальмолога с мультимодальной моделью анализа ОКТ

Домашнее задание по архитектуре программных систем. **Вариант 2 — собственный проект.**

**Тема:** разработка автоматизированного рабочего места врача-офтальмолога с дообученной мультимодальной моделью локализации патологий на ОКТ-снимках сетчатки и генерации диагностических подсказок.

---

## Состав работы

| Задача | Артефакт | Баллы |
|--------|----------|-------|
| Контекст, цели, границы | [`docs/00-context.md`](docs/00-context.md) | — |
| 1. Акторы и портреты пользователей | [`docs/01-actors.md`](docs/01-actors.md) | 10 |
| 2. Пользовательские истории и критерии приёмки | [`docs/02-user-stories.md`](docs/02-user-stories.md) | 10 |
| 3. Нефункциональные требования | [`docs/03-nfr.md`](docs/03-nfr.md) | 30 |
| 4. BPMN-схема процесса загрузки и анализа ОКТ | [`diagrams/04-process.bpmn`](diagrams/04-process.bpmn) | 30 |
| 5. UML-диаграмма компонентов | [`diagrams/05-components.puml`](diagrams/05-components.puml) | 10 |
| 6. UML-диаграмма развёртывания | [`diagrams/06-deployment.puml`](diagrams/06-deployment.puml) | 10 |
| Бизнес-слой, слой данных, логическое разбиение | [`docs/07-architecture-views.md`](docs/07-architecture-views.md) | — |

---

## Диаграммы

| Диаграмма | Исходник | Экспорт |
|-----------|----------|---------|
| Контекст системы | [`diagrams/01-context.puml`](diagrams/01-context.puml) | [`PNG`](diagrams/export/01-context.png) · [`SVG`](diagrams/export/01-context.svg) |
| BPMN: анализ ОКТ | [`diagrams/04-process.bpmn`](diagrams/04-process.bpmn) | [`PNG`](diagrams/export/04-process.png) · [`SVG`](diagrams/export/04-process.svg) |
| Компоненты | [`diagrams/05-components.puml`](diagrams/05-components.puml) | [`PNG`](diagrams/export/05-components.png) · [`SVG`](diagrams/export/05-components.svg) |
| Развёртывание | [`diagrams/06-deployment.puml`](diagrams/06-deployment.puml) | [`PNG`](diagrams/export/06-deployment.png) · [`SVG`](diagrams/export/06-deployment.svg) |
| Доменная модель | [`diagrams/07-domain.puml`](diagrams/07-domain.puml) | [`PNG`](diagrams/export/07-domain.png) · [`SVG`](diagrams/export/07-domain.svg) |

### Как открыть

- **`.puml`** — PlantUML: плагин IntelliJ IDEA / VS Code, либо `java -jar plantuml.jar -tpng diagrams/*.puml`.
- **`.bpmn`** — BPMN 2.0: [bpmn.io](https://bpmn.io/toolkit/bpmn-js/) (перетащить файл в браузер) или Camunda Modeler. Файл содержит пул, 5 дорожек и DI-разметку.
- **PNG/SVG** — готовые изображения в [`diagrams/export/`](diagrams/export/). SVG — векторный, удобен для вставки в PDF и масштабирования.

---

## Ключевые архитектурные решения

1. **Decision support, а не диагноз.** Модель формирует находки и подсказку, но заключение подписывает врач; низкая уверенность эскалируется, а не скрывается.
2. **On-prem и 152-ФЗ.** ОКТ-снимки и данные пациента не покидают контур клиники, внешние LLM-API запрещены, доступ — по RBAC с аудитом.
3. **Изоляция ML-компонента.** Инференс вынесен в отдельный GPU-сервис с очередью; при его отказе АРМ сохраняет просмотр снимков и ручное заключение.
4. **Воспроизводимость.** Каждый результат хранит версии модели, LoRA-адаптера, промпта, препроцессинга и seed; журнал аудита неизменяем.
5. **Разделение слоёв.** Presentation → Access → Domain → Processing/ML → Data, интеграции с PACS/МИС — через изолированные адаптеры.

Подробнее: [`docs/07-architecture-views.md`](docs/07-architecture-views.md).

---

## Структура репозитория

```
.
├── README.md
├── docs/
│   ├── 00-context.md
│   ├── 01-actors.md
│   ├── 02-user-stories.md
│   ├── 03-nfr.md
│   └── 07-architecture-views.md
├── diagrams/
│   ├── 01-context.puml
│   ├── 04-process.bpmn
│   ├── 05-components.puml
│   ├── 06-deployment.puml
│   ├── 07-domain.puml
│   └── export/            # PNG и SVG
```

---

## Статус

- [x] Задача 1 — 4 портрета пользователей + реестр акторов, включая системных и косвенных.
- [x] Задача 2 — 25 историй (23 пользовательских + 2 интеграционных) с критериями приёмки Given/When/Then, приоритетами и MVP-срезом.
- [x] Задача 3 — 6 измеримых НФТ с обоснованием и способами проверки.
- [x] Задача 4 — BPMN 2.0: 5 дорожек, 25 узлов, негативные сценарии и циклы.
- [x] Задача 5 — диаграмма компонентов по слоям с протоколами связей.
- [x] Задача 6 — диаграмма развёртывания: сетевые зоны, GPU, данные, интеграции.
- [x] Бизнес-слой и слой данных описаны отдельно.

---

## Примечание о конфиденциальности

Работа не содержит персональных данных пациентов и коммерческой информации. Если в вашей версии появятся закрытые сведения, добавьте в комментарий к сдаче фразу: «В основу решения положена конфиденциальная информация».
