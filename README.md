<img src="./assets/orealizz.svg" alt="orealizz · Minecraft · Kotlin и Java" width="100%">

Пишу серверные плагины для Minecraft. Люблю, когда по коду сразу видно, как будет выглядеть меню или что игрок получит в инвентарь.

<table>
<tr>
<td width="50%" valign="top">

### 🧰 [FunLibrary](https://github.com/orealizz/FunLibrary)

Собрал то, что постоянно нужно в плагинах для Paper. От создания предметов и спавна мобов до конфигов и запросов к БД.

[Предметы](https://github.com/orealizz/FunLibrary/blob/master/docs/items.md) · [Сущности](https://github.com/orealizz/FunLibrary/blob/master/docs/entity.md) · [Все примеры](https://github.com/orealizz/FunLibrary/tree/master/docs)

</td>
<td width="50%" valign="top">

### 🧩 [AdrenalinGUI](https://github.com/orealizz/AdrenalinGUI)

Рисую меню символами и назначаю каждому свою кнопку. В одном окне можно переключать страницы и обновлять предметы под игрока.

[Как собрать меню](https://github.com/orealizz/AdrenalinGUI/blob/main/README.ru.md) · [Релизы](https://github.com/orealizz/AdrenalinGUI/releases)

</td>
</tr>
</table>

### 🗝️ Ключ от данжа в FunLibrary

```kotlin
val key = item(Material.TRIPWIRE_HOOK) {
    name("<gold>Ключ от катакомб")
    lore("<gray>Открывает ворота под старой башней")
    pdc {
        this[ItemKeys.FTID] = "catacombs_key"
    }
}
```
