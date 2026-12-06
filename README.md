# artyle-resourcepack

Клиентский ресурспак Artylea для Minecraft 26.3 (pack format `97`).

Здесь лежат только исходники пака: `pack.mcmeta` и `assets/`. Сборочные скрипты
живут в основном репозитории проекта (`scripts/env/pack.sh`), сам ZIP в Git не
попадает.

## Выпуск новой версии

1. Подними версию в `pack.mcmeta` (`description.text` = `Artyle · base pack · X.Y.Z`).
2. Запусти из репозитория проекта:

   ```bash
   scripts/env/pack.sh release X.Y.Z
   ```

   Команда проверяет JSON и ссылки `artyle:`, собирает `ArtyleMedieval-Pack.zip`,
   пишет `sha1.txt`, делает коммит и тег `X.Y.Z`. Если установлен и
   авторизован `gh`, она сама создаёт GitHub Release и прикладывает ZIP.

3. Если `gh` недоступен, опубликуй вручную:

   ```bash
   git push origin HEAD:main
   git push origin X.Y.Z
   gh release create X.Y.Z ../artyle-medieval-local/resource-pack/dist/ArtyleMedieval-Pack.zip#ArtyleMedieval-Pack.zip \
     --title "Artyle resource pack X.Y.Z" --notes "sha1: <значение из sha1.txt>"
   ```

## Подключение на сервере

В релизе должен быть ровно один ассет — `ArtyleMedieval-Pack.zip`. Он же
скачивается клиентом по прямой ссылке:

```properties
resource-pack=https://github.com/NicolasMaserati/artyle-resourcepack/releases/download/X.Y.Z/ArtyleMedieval-Pack.zip
resource-pack-sha1=<значение из sha1.txt>
require-resource-pack=true
resource-pack-prompt={"text":"Для игры на Artylea требуется загрузить набор ресурсов.","color":"#E8E4EC"}
```

`sha1.txt` содержит только сам ключ — его можно копировать в
`resource-pack-sha1` без правок.

## Авторство файлов

В папку пишут несколько параллельных задач. Перед релизом убедись, что
`git status` показывает только ожидаемые изменения, и не запускай две сборки
одновременно — вторая упрётся в lock и не станет портить ZIP.
