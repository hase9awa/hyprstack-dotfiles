[English](README.en.md)

# Hyprstack dotfiles

Мои настройки [Hyprstack](https://github.com/hase9awa/hyprstack-shell) для
CachyOS, Hyprland 0.57.2 и NVIDIA RTX 3060 Ti.

Снимок обновлён **21.11.2026** для **Hyprstack 1.5.2**.

| Монитор | Режим | Автозапуск |
| --- | --- | --- |
| DP-1 · P275MR+ | 2560×1440, 200 Гц, HDR | AyuGram на воркспейсе 2 |
| HDMI-A-1 · BenQ GW2406Z | 1920×1080, 75 Гц, вертикальный | Discord на воркспейсе 1 |

[home/](home/) повторяет домашний каталог: Hyprland, оформление GTK/Qt,
терминалы, Neovim, шрифты, обои, личные расширения оболочки и Studio Mic.
[system/](system/) содержит службу и EDID для 75 Гц на моём BenQ.
Первый воркспейс второго монитора имеет внутренний номер **21**.
Позиции: DP-1 — `1920x0`, левый вертикальный HDMI-A-1 — `840x-360`.
На основном экране включён VRR; личный `vrr-guard` поддерживает обновление
статичного рабочего стола. Его исходники и служба включены в снимок.
Экран входа и его системные настройки остаются только на моём ПК.

Включены кнопка VPN на основной панели и быстрые действия VPN. Профили,
подписки, пароли и сетевые ядра в репозиторий не входят: после восстановления
импортируйте свои профили через **Настройки → Сеть → Настройки VPN**.
EasyEffects и Discord при автозапуске ожидают готовности трея через
`wait-for-tray`, чтобы значки не терялись при входе.

## Восстановление

Сначала установите [основную оболочку](https://github.com/hase9awa/hyprstack-shell)
версии **1.5.2** или новее и приложения. Версии зависимостей —
в [packages/versions.txt](packages/versions.txt), фактически используемая версия
локального Quickshell — в [packages/runtime.txt](packages/runtime.txt).
HDR-модуль собирается под установленный Hyprland; нужны Make, C++23 и заголовки
его зависимостей.

```bash
git clone https://github.com/hase9awa/hyprstack-dotfiles.git
cd hyprstack-dotfiles
make -C home/.local/share/hyprstack-personal/native/hdr-reference
make -C home/.local/share/hyprstack-personal/extras/vrr-guard

dotfiles_backup="$HOME/hyprstack-dotfiles-backup.$(date +%Y%m%d-%H%M%S)"
umask 077
rsync -rlt --omit-dir-times --backup --backup-dir="$dotfiles_backup/home" home/ "$HOME/"
systemctl --user daemon-reload
fc-cache -f
```

Чтобы восстановить значки Papirus с резервной копией существующих тем:

```bash
mkdir -p "$HOME/.local/share/icons" "$dotfiles_backup/icons"
for theme in Papirus Papirus-Dark Papirus-Light; do
    if [ -e "$HOME/.local/share/icons/$theme" ] || [ -L "$HOME/.local/share/icons/$theme" ]; then
        mv -- "$HOME/.local/share/icons/$theme" "$dotfiles_backup/icons/"
    fi
done
tar -xJf assets/papirus-icons.tar.xz -C "$HOME/.local/share/icons" --no-same-owner --no-same-permissions
```

Для 75 Гц на BenQ требуется системная служба: она загружает персональный EDID
до запуска экрана входа. Этот EDID предназначен для указанного монитора.

```bash
sudo rsync -rlt --backup --backup-dir="$dotfiles_backup/system" system/ /
sudo systemctl daemon-reload
sudo systemctl enable --now hyprstack-benq-75hz.service
```

После копирования войдите в Hyprland заново. На другом компьютере измените
[monitors.lua](home/.config/hyprstack/monitors.lua) и пути `/home/hasegawa`.
Программы и аудиоплагины Studio Mic устанавливаются отдельно.

Локальная сборка Quickshell и бинарный HDR-модуль не включены. Патч обнаружения
значков и указания по сборке Quickshell сохранены в
[основном репозитории](https://github.com/hase9awa/hyprstack-shell/blob/main/MAINTENANCE.md#диагностика).

## HyprFM и Downloads

Win+E запускает локальный HyprFM. В HyprFM и файловом диалоге Hyprstack
файлы и папки в Downloads сортируются вместе по дате изменения. Снимок
сохраняет настройки для `~/Downloads` и `/mnt/HDD/Downloads`.

После копирования dotfiles установите пакет HyprFM, чтобы получить темы и
ресурсы в `/usr/share/hyprfm`. Соберите локальную версию с патчем сортировки.
Для встроенного терминала нужен Zig 0.17.

```bash
git clone --recurse-submodules https://github.com/soyeb-jim285/hyprfm.git
git -C hyprfm checkout --detach 21dcdc35bcac0b3b98eb5e547dc5344b6afed973
git -C hyprfm submodule update --init --recursive
git -C hyprfm apply "$HOME/.local/share/hyprfm-local/folder-sort.patch"
cmake -S hyprfm -B hyprfm/build -G Ninja -DCMAKE_BUILD_TYPE=Release -DHYPRFM_TERMINAL=ON
cmake --build hyprfm/build --target hyprfm --parallel 2
hyprfm_local="$HOME/.local/share/hyprfm-local"
install -Dm755 hyprfm/build/src/hyprfm "$hyprfm_local/bin/hyprfm"
mkdir -p "$HOME/.local/bin" "$hyprfm_local/share"
ln -sfn ../share/hyprfm-local/bin/hyprfm "$HOME/.local/bin/hyprfm"
ln -sfn /usr/share/hyprfm "$hyprfm_local/share/hyprfm"
```

## Лицензии

[GPL-3.0](LICENSE). Отдельно сохранены лицензии
[Papirus](assets/licenses/Papirus-GPL-3.0.txt),
[Hasklug](home/.local/share/fonts/hasklug-restore/LICENSE.md) и
[Neovim](home/.config/nvim/LICENSE) и
[FlickrFree/MIT](home/.local/share/hyprstack-personal/extras/vrr-guard/LICENSE.flickrfree). Значки —
[Papirus Development Team](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme);
изображения сохраняют права своих авторов.
