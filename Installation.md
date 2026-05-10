# Установка

## Требования

| Компонент | Версия |
|-----------|--------|
| ОС | Linux (любой дистрибутив) |
| Компилятор | GCC (поддерживает C11) |
| Библиотека | libncurses |

typecode не имеет других зависимостей. Никаких фреймворков, никаких пакетных менеджеров - только стандартный C и ncurses.

---

## Установка ncurses

Если ncurses ещё не установлен, поставь его через пакетный менеджер своего дистрибутива:

```bash
# Ubuntu / Debian
sudo apt install libncurses-dev

# Arch Linux
sudo pacman -S ncurses

# Fedora / RHEL
sudo dnf install ncurses-devel

# openSUSE
sudo zypper install ncurses-devel
```

Проверить что ncurses установлен:

```bash
dpkg -l | grep libncurses   # Debian/Ubuntu
pacman -Q ncurses            # Arch
```

---

## Сборка из исходников

```bash
# 1. Склонируй репозиторий
git clone https://github.com/ginluv21/typecode.git
cd typecode

# 2. Собери проект
make

# 3. Запусти
./typecode
```

После `make` в корне появится исполняемый файл `typecode`. Никакой установки в систему не нужно - запускай прямо из папки.

---

## Цели Makefile

| Команда | Что делает |
|---------|-----------|
| `make` | Собрать проект |
| `make run` | Собрать и сразу запустить |
| `make debug` | Сборка с отладочными флагами (`-g -fsanitize=address,undefined`) |
| `make clean` | Удалить папку `build/` и исполняемый файл |

`make debug` полезен при разработке - включает AddressSanitizer и UndefinedBehaviorSanitizer, которые ловят утечки памяти и UB в рантайме.

---

## Обновление до новой версии

```bash
git pull
make clean && make
```
