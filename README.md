# Skills

Коллекция переиспользуемых скиллов для ИИ-агентов: разработки, работы с текстами и других задач. Каждый скилл содержит инструкции для агента и оформлен по открытому стандарту [Agent Skills](https://agentskills.io/specification).

## Каталог

| Скилл | Для чего |
| --- | --- |
| [python-development](skills/python-development/SKILL.md) | Разработка, исправление и проверка Python-кода. |
| [text-work](skills/text-work/SKILL.md) | Написание и редактирование текстов, составление расписаний. |

Скиллы дополняют возможности агента и не заменяют инструкции пользователя или правила конкретного проекта.

## Установка в Codex

Склонируйте репозиторий и перейдите в его каталог. Скопируйте нужные папки скиллов в `~/.agents/skills`: Codex обнаруживает скиллы в этом пользовательском каталоге. В примерах ниже устанавливаются оба скилла; если целевая папка уже существует, её содержимое не перезаписывается.

PowerShell:

```powershell
$destination = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
foreach ($skill in @('python-development', 'text-work')) {
    $target = Join-Path $destination $skill
    if (Test-Path -LiteralPath $target) {
        Write-Warning "Пропущен существующий скилл: $target"
    } else {
        Copy-Item -Recurse -LiteralPath (Join-Path 'skills' $skill) -Destination $target
    }
}
```

macOS / Linux:

```sh
mkdir -p "$HOME/.agents/skills"
for skill in python-development text-work; do
  if [ -e "$HOME/.agents/skills/$skill" ]; then
    printf 'Пропущен существующий скилл: %s\n' "$skill"
  else
    cp -R "skills/$skill" "$HOME/.agents/skills/$skill"
  fi
done
```

После установки перезапустите Codex или начните новую сессию, чтобы он обнаружил скиллы. Их можно вызвать явно как `$python-development` и `$text-work`; агент также может выбрать подходящий скилл по описанию. Для других агентов используйте их документацию по установке Agent Skills.

## Структура

```text
skills/
  python-development/
    SKILL.md
  text-work/
    SKILL.md
```

По мере необходимости внутри отдельного скилла можно добавлять `references/`, `scripts/` и `assets/`. Правила добавления и проверки описаны в [CONTRIBUTING.md](CONTRIBUTING.md).

## Лицензия

[Apache License 2.0](LICENSE).
