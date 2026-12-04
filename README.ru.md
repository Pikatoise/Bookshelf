<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">Bookshelf</h1>
<p align="center">Русскоязычное приложение для Android с личным списком книг.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Лицензия на код MIT"></a>
  <img src="https://img.shields.io/badge/Android-9%2B-3DDC84?style=flat-square" alt="Android 9 или новее">
</p>
<p align="center"><a href="#возможности">Возможности</a> · <a href="docs/getting-started.md">Быстрый старт и использование</a></p>

## О проекте

Bookshelf помогает держать под рукой планы на чтение, текущие и уже прочитанные книги. После установки полка пуста. Личный список работает без интернета и учётной записи. Готовых APK в [GitHub Releases](https://github.com/Pikatoise/Bookshelf/releases) пока нет.

## Возможности

- Добавление книги с названием, автором и одним из трёх статусов **«В планах»**, **«Читаю»** или **«Прочитано»**.
- Просмотр трёх списков и удаление книги по нажатию на её карточку с подтверждением.
- Переход с вкладки **Главная** к подборке из 50 популярных книг. Для открытия страницы нужен интернет. [Подборка LiveLib](https://www.livelib.ru/selection/836114-50-samyh-populyarnyh-knig-v-mire)

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=kotlin,androidstudio,gradle,sqlite&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=kotlin,androidstudio,gradle,sqlite&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=kotlin,androidstudio,gradle,sqlite&amp;theme=light" alt="Kotlin, Android Studio, Gradle, SQLite">
</picture>

## Технические решения

### Локальное хранение в SQLite

При первом обращении [помощник базы данных](app/src/main/java/com/example/bookshelf/DatabaseHelper.kt) копирует [встроенную базу SQLite](app/src/main/assets/books.db) в закрытое хранилище приложения. [Репозиторий книг](app/src/main/java/com/example/bookshelf/BookRepository.kt) читает и сохраняет названия, авторов и статусы локально. На вкладке **Книги** записи сгруппированы по сохранённому статусу.

## Лицензия

Оригинальный код и документация проекта распространяются по [лицензии MIT](LICENSE). Подключённые библиотеки AndroidX и Material Components распространяются по [лицензии Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

Авторы и лицензии заимствованных значков указаны в [уведомлениях о сторонних материалах](docs/third-party-assets.md). Источник и условия использования логотипа приложения не задокументированы.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
