<div align="center">

<img src="planner/icon-192.png" width="96" alt="Planner icon: a white and turquoise eight-pointed star on cobalt">

# 🌙 مفكرة الشهر · Monthly Planner

**An Arabic planner for prayers, azkar, Quran and daily goals, with a score that shows how your month is going.**

[![Open the planner](https://img.shields.io/badge/Open_the_planner-1b3fa8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://worof.github.io/planner/)

![HTML5](https://img.shields.io/badge/HTML5-c9341a?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-no_framework-2bb3bd?logo=javascript&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-works_offline-1b3fa8?logo=pwa&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-56608a)

<img src="planner/assets/demo.gif" width="320" alt="Ticking off daily tasks while the score rises, then scrolling to the month report">

</div>

<p dir="rtl">مفكرة شهرية عربية تجمع الصلوات والأذكار وورد القرآن والمهام في صفحة واحدة، بالتقويمين الهجري والميلادي. اختر مهامك لكل شهر وحدد نقاطها، ثم سجّل يومك، واجمع نقاطك، وشاهد في نهاية الشهر أداءك وما عليك أن تراجعه.</p>

## 📸 Screenshots

| 🏠 Home | 📊 Month report | 📿 Azkar |
|:---:|:---:|:---:|
| <img src="planner/assets/home.png" width="240" alt="Prayer times, countdown and today's score"> | <img src="planner/assets/report.png" width="240" alt="Average, points, daily bars and consistency per task"> | <img src="planner/assets/azkar.png" width="240" alt="Morning azkar with tap counters"> |

| 🗓️ Calendar | 🕌 Day view | 🌑 Dark mode |
|:---:|:---:|:---:|
| <img src="planner/assets/calendar.png" width="240" alt="Month grid of stars that fill as prayers are logged"> | <img src="planner/assets/day.png" width="240" alt="Prayers, sunnah, azkar and Quran pages for one day"> | <img src="planner/assets/dark.png" width="240" alt="Home screen in dark mode"> |

**💻 On a larger screen**

<img src="planner/assets/desktop.png" alt="Calendar beside the day view on desktop">

<sub>Screenshots use sample data.</sub>

## ✨ Features

- 🗓️ **Two calendars:** switch between Hijri and Gregorian months. Each day shows both dates, and occasions such as Ramadan, Eid and the white days are marked.
- 🕌 **Prayer times:** calculated for 31 cities, with a countdown to the next prayer. Tick each prayer and mark it as prayed in congregation.
- ⭐ **Stars that fill:** each calendar day is an eight-pointed star that colours in as its five prayers are logged.
- 📿 **Azkar counters:** morning, evening, after prayer, sleep and waking, plus a free tasbih.
- 📖 **Quran:** log pages and follow your khatma through the month.
- 🎯 **Monthly programme:** your own daily tasks and points, scored out of 100.
- 📈 **Month report:** average, streaks, trend, consistency per task, and what to review.
- ✅ **Planning:** daily tasks, notes, monthly goals and your own habits.
- 📴 **Offline and installable:** add it to your Home Screen and open it without a connection.
- 💾 **Backup and restore:** save everything to a file and load it on another device.

## 🎯 Your own monthly programme

The app starts with no tasks. You choose them for each Hijri month:

| 🌱 Start empty | ✏️ Edit any task |
|:---:|:---:|
| <img src="planner/assets/start.png" width="240" alt="A new month with no tasks and buttons to add the first one"> | <img src="planner/assets/edit.png" width="240" alt="Task list in edit mode with the form open for one task"> |

- ➕ **Add** a task with its own points, and a daily count if it's something you count.
- ✏️ **Edit or delete** any task from **تعديل المهام**. Deleting one keeps it in the days you already logged.
- 📋 **Copy** last month's tasks into a new month, or start fresh.
- 📂 **Load from a file** with **أضف من ملف**, handy for preparing a list or sharing one with friends.
- 💯 **Score:** each day is worked out of 100, however many tasks or points you use. Counted tasks earn part of their points for part of the count.

Tasks added after you start logging count from that day on. Changing a task's points recalculates earlier days. The five daily prayers are tracked separately and don't affect the score.

The report starts from the first day you log in a Hijri month and leaves today out of the average until the day is over. When the month ends, it becomes the final report.

<details>
<summary><b>📂 Task file format</b></summary>

<br>

Start from [`planner/examples/tasks.json`](planner/examples/tasks.json):

```json
{
  "app": "mfk",
  "data": {
    "pg-1448-8": {
      "l": [
        { "id": "quran", "f": "r_quran", "n": "ورد القرآن", "w": 40 },
        { "id": "hamd", "f": "r_hamd", "n": "الحمد لله", "w": 30, "g": 100 }
      ]
    }
  }
}
```

| Key | Meaning |
|---|---|
| `pg-1448-8` | Hijri year and month the list belongs to (here, Sha'ban 1448) |
| `id` | Short unique name in English letters and digits |
| `f` | `r_` followed by the same `id` |
| `n` | Task name shown in the app |
| `w` | Points, from 1 to 100 |
| `g` | Daily count, only for counted tasks |
| `h` | Tip shown in the report, optional |

Loading a file replaces that month's task list and keeps everything else. If the month already has tasks, load it with **استعد نسخة** in Settings.

</details>

## 📲 Install it on your phone

1. Open **[worof.github.io/planner](https://worof.github.io/planner/)** in Safari (iPhone) or Chrome (Android).
2. Tap **⬇ ثبّت التطبيق** at the top. Where the browser supports it, the install prompt opens. Otherwise, the app shows you the steps.
3. Open **مفكرتي** from its new icon **before** you start logging, because the installed app may keep its data separately from the browser.

The button disappears once you're using the installed app.

## 🔒 Privacy

There is no account, server or tracking code. What you log stays in your own browser and is never sent to this repository. The page loads its fonts from Google Fonts.

> ⚠️ Clearing your browser data erases your progress, and devices don't sync. Download a backup regularly from **الضبط** (Settings).

## 🛠️ Run it locally

```bash
git clone https://github.com/Worof/Worof.github.io.git
cd Worof.github.io/planner
python3 -m http.server 8000
```

Then open `http://localhost:8000`. There is nothing to build or install.

```text
planner/
├── index.html             the whole app: markup, styles and script
├── sw.js                  offline support
├── manifest.webmanifest   install settings
├── icon-192.png, icon-512.png
├── examples/tasks.json    sample task file
└── assets/                images for this README
```

**To adapt it,** edit these lists in `planner/index.html`:

- `ZK`: azkar texts and counts
- `CT`: cities
- `MT`: prayer time calculation methods

## 📌 Good to know

- Prayer times are calculated and can differ from your mosque by a few minutes.
- Hijri dates follow the Umm al-Qura calendar. You can shift them by one or two days in Settings to match your country.
- Please check the azkar against a trusted book such as *Hisn al-Muslim*. Corrections are welcome through an [issue](https://github.com/Worof/Worof.github.io/issues).

## 📄 License

[MIT](LICENSE) © 2026 Worof

<div align="center">

⭐ **If the planner helps you, give the repository a star.**

</div>
