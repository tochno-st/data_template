# Шаблон дата-проекта «Если быть точным»

Шаблон [copier](https://copier.readthedocs.io) для дата-проектов. Внутри — стандартная структура
папок (`data/`, `notebooks/`, `src/`…), стандарты подготовки данных для Claude Code
(`.claude/rules/`) и тот же инструментарий, что в остальных репозиториях tochno-st: uv, ruff,
mypy, pytest, pre-commit, CI на каждый PR, mkdocs, правила для людей и агентов в `AGENTS.md`
и скилл `/pr`.

Главное отличие от прежнего cookiecutter-шаблона — **проекты обновляются**: поменяли стандарт
в шаблоне, и `copier update` приносит правку во все проекты, которые из него созданы.

## Требования

Только [uv](https://docs.astral.sh/uv/getting-started/installation/) той версии, что в
`required-version` в [`template/pyproject.toml.jinja`](template/pyproject.toml.jinja). Copier
ставить не нужно: его запускает `uvx`.

## Новый проект

```bash
uvx copier copy --trust git@github.com:tochno-st/data_template.git air-cities
```

`air-cities` — папка нового проекта. `--trust` разрешает шаблону выполнить команды после генерации:
`git init`, установку пакетов (`uv sync`) и git-хуков (`pre-commit install`). Без него copier
откажется их запускать.

Copier спросит:

| Вопрос            | Что это                                                                    | По умолчанию        |
|-------------------|----------------------------------------------------------------------------|---------------------|
| `project_name`    | Имя проекта в kebab-case: имя репозитория и проекта в `pyproject.toml`     | —                   |
| `package_name`    | Имя Python-пакета в `src/`                                                 | из `project_name`   |
| `description`     | Что за проект, одной фразой                                                | —                   |
| `author_name`     | Автор — имя или команда                                                    | Если быть точным    |
| `commit_data`     | Хранить ли файлы данных в git (до 10 МБ на файл) или только структуру папок | нет                 |
| `python_packages` | Дополнительные пакеты через пробел, ставятся с точной версией              | пусто               |

Имя проекта может начинаться с номера: `119-abortions`. В имя пакета номер не попадает (`abortions`):
имя в Python не может начинаться с цифры.

pandas, pyarrow, openpyxl, matplotlib и ipykernel ставятся всегда. Ответы сохраняются
в `.copier-answers.yml` проекта: по ним работает обновление.

После генерации — первый коммит и репозиторий на GitHub:

```bash
cd air-cities
git add -A
git commit --no-verify -m "chore: init project from data_template"
```

`--no-verify` — только здесь: хук `no-commit-to-branch` не пускает коммиты в `main`, а другой ветки
в пустом репозитории ещё нет. Сгенерированные файлы уже проверены CI шаблона. Все следующие
коммиты — в ветках, по `AGENTS.md` проекта. В настройках репозитория на GitHub:

- **Rules → Rulesets** для `main`: только через PR, обязательная проверка `pre-commit` (задача из CI),
  запрет force push и удаления ветки.
- **General → Pull Requests**: оставьте только **Allow merge commits**.

## Обновить проект до новой версии шаблона

В папке проекта, в отдельной ветке и с чистым рабочим деревом:

```bash
git switch -c chore/update-template
uvx copier update --trust
```

Copier сравнивает версию шаблона, из которой проект создан, с новой и переносит только разницу.
Правки проекта при этом сохраняются, а если они пересекаются с изменениями шаблона, появляются
конфликты, как при merge. После обновления `uv sync` пересобирает окружение. Дальше — проверить
diff, закоммитить, открыть PR.

## Перевести старый проект с cookiecutter

Copier не знает, из какой версии шаблона проект создан, поэтому первый раз — `copy`, а не `update`.
В ветке `chore/migrate-to-copier`, в папке проекта:

```bash
uvx copier copy --trust git@github.com:tochno-st/data_template.git .
```

Copier спросит про каждый файл, который уже есть. Для `.gitignore`, `CLAUDE.md`, `.claude/rules/`
обычно подходит перезапись: проектные заметки из `CLAUDE.md` перенесите в раздел «Проект»
`AGENTS.md`. Зависимости из `requirements.txt` — в `pyproject.toml` (`uv add --bounds exact <пакет>`),
сам `requirements.txt` и прежний `.venv` удалите. Код из `src/*.py` переезжает в `src/<пакет>/`.
После этого проект обновляется через `copier update`.

## JupyterHub

Если терминала на своей машине нет, всё делается в терминале JupyterHub (**File → New → Terminal**):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh   # uv, если его нет
uvx copier copy --trust git@github.com:tochno-st/data_template.git air-cities
cd air-cities
uv run python -m ipykernel install --user --name=air-cities --display-name="Python (air-cities)"
```

Теперь при создании ноутбука можно выбрать ядро «Python (air-cities)». Убрать ядро —
`uv run jupyter kernelspec uninstall air-cities`.

## Как устроен шаблон

| Что                   | Где                                                                        |
|-----------------------|----------------------------------------------------------------------------|
| Вопросы и команды после генерации | [`copier.yml`](copier.yml)                                       |
| Файлы проекта         | [`template/`](template/)                                                   |
| Стандарты данных      | [`template/.claude/rules/`](template/.claude/rules/)                       |
| Правила разработки проекта | [`template/AGENTS.md.jinja`](template/AGENTS.md.jinja)                |

Файлы с суффиксом `.jinja` проходят через шаблонизатор (суффикс отрезается), остальные копируются
как есть: в `.claude/rules/` и workflow можно свободно писать `{{ }}`. Как менять шаблон и выпускать
версии — в [AGENTS.md](AGENTS.md).
