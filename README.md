<p align="center">
  <img src="./assets/kyomi.webp" width="100%" alt="Kyomi — Haimiya Mio под цветущей сакурой">
</p>

<h3 align="center">Привет! &nbsp; ✧ &nbsp; はじめまして</h3>

<p align="center">
  Пишу твики для <strong>iOS</strong> и утилиты для <strong>Windows</strong>.
</p>

<p align="center">
  <code>Rust</code>&nbsp;<code>C++</code>&nbsp;<code>TypeScript</code> &nbsp; <code>React</code>&nbsp;<code>Node.js</code>&nbsp;<code>SQLite</code>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/kyomi-ml/Pupue"><img src="./assets/pupue.webp" width="100%" alt="Pupue — открыть репозиторий"></a>
      <h3>Pupue</h3>
      <p>Ищет заданный цвет на экране и передаёт сигнал на Arduino Leonardo.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/kyomi-ml/nfa-hub"><img src="./assets/nfa-hub.webp" width="100%" alt="NFA Hub — открыть репозиторий"></a>
      <h3>NFA Hub</h3>
      <p>Сравнивает предложения в каталоге NFA и хранит историю цен на ПК.</p>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/kyomi-ml/Pupue/releases/latest"><strong>Релиз</strong></a> · <a href="https://github.com/kyomi-ml/Pupue">Код</a>
    </td>
    <td align="center">
      <a href="https://github.com/kyomi-ml/nfa-hub/releases/latest"><strong>Релиз</strong></a> · <a href="https://github.com/kyomi-ml/nfa-hub">Код</a>
    </td>
  </tr>
</table>

<details>
<summary><strong>Заглянуть в код</strong> &nbsp; · &nbsp; 開発ノート</summary>

#### Pupue &nbsp; / &nbsp; От пикселя до платы

[Захват экрана](https://github.com/kyomi-ml/Pupue/blob/master/src/screen.rs) → [проверка цвета](https://github.com/kyomi-ml/Pupue/blob/master/src/detect.rs) → [связь по USB](https://github.com/kyomi-ml/Pupue/blob/master/src/hidlink.rs) → [прошивка Leonardo](https://github.com/kyomi-ml/Pupue/blob/master/firmware/src/main.cpp)

Приложение на Rust работает в трее Windows и проверяет небольшой участок экрана. В стандартном профиле это всего **5 × 8 пикселей**. Прошивка на C++ обрабатывает сигнал и ввод с мыши SteelSeries Rival 3. [Подробнее об архитектуре →](https://github.com/kyomi-ml/Pupue/blob/master/docs/engineering/ARCHITECTURE.md)

#### NFA Hub &nbsp; / &nbsp; От базы данных до интерфейса

[SQLite](https://github.com/kyomi-ml/nfa-hub/blob/main/src/db.js) → [фильтры](https://github.com/kyomi-ml/nfa-hub/blob/main/src/filters.js) → [панель на React](https://github.com/kyomi-ml/nfa-hub/blob/main/web/src/Dashboard.jsx) → [эффект стекла](https://github.com/kyomi-ml/nfa-hub/tree/main/web/src/components/liquid-glass)

Node.js хранит данные на компьютере, а React показывает их в браузере. Чтобы изучить интерфейс без подключения к каталогу, запусти `start-demo.bat` из корня проекта. В демо есть четыре тестовых предложения. [Подробнее об архитектуре →](https://github.com/kyomi-ml/nfa-hub/blob/main/docs/ARCHITECTURE.md)

</details>

<p align="center">
  <sub>🌸 &nbsp; 桜の下で &nbsp; · &nbsp; <a href="https://github.com/kyomi-ml?tab=repositories">Все репозитории ↗</a></sub>
</p>
