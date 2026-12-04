<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">Bookshelf</h1>
<p align="center">A Russian-language Android app for keeping a personal reading list.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Code license MIT"></a>
  <img src="https://img.shields.io/badge/Android-9%2B-3DDC84?style=flat-square" alt="Android 9 or later">
</p>
<p align="center"><a href="#features">Features</a> · <a href="docs/getting-started.md">Getting started and usage</a></p>

## Overview

Bookshelf keeps your next reads, current books, and finished titles in one place. A fresh install starts with an empty shelf. The personal list works offline and requires no account. [GitHub Releases](https://github.com/Pikatoise/Bookshelf/releases) has no published APKs.

## Features

- Add a book with a title, an author, and one of three statuses. **В планах** means Planned, **Читаю** means Reading, and **Прочитано** means Read.
- Browse the three lists, or tap a book to remove it after confirmation.
- Open the selection of 50 popular books from **Главная** (Home). This page requires internet access. [LiveLib selection](https://www.livelib.ru/selection/836114-50-samyh-populyarnyh-knig-v-mire)

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=kotlin,androidstudio,gradle,sqlite&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=kotlin,androidstudio,gradle,sqlite&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=kotlin,androidstudio,gradle,sqlite&amp;theme=light" alt="Kotlin, Android Studio, Gradle, SQLite">
</picture>

## Technical Highlights

### Local SQLite storage

The [database helper](app/src/main/java/com/example/bookshelf/DatabaseHelper.kt) copies the [bundled SQLite database](app/src/main/assets/books.db) into the app's private storage on first use. The [book repository](app/src/main/java/com/example/bookshelf/BookRepository.kt) reads and writes titles, authors, and statuses locally. The Books tab groups records by their saved status.

## License

The project's original source code and documentation are under the [MIT License](LICENSE). The declared AndroidX and Material Components libraries use [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

The imported icons are credited in the [third-party asset notices](docs/third-party-assets.md). The source and reuse terms of the app logo are undocumented.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
