<div align="center">

<img src="planner/icon-192.png" width="96" alt="Planner icon: a white and turquoise eight-pointed star on cobalt">

# 🌙 مَدار · Madar

**Madar means orbit: days turn into a month, then a year. An Arabic planner for prayers, azkar, Quran and daily goals, with one daily score that feeds your week, month, year and goals.**

[![Open the planner](https://img.shields.io/badge/Open_the_planner-1b3fa8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://worof.github.io/planner/)

![HTML5](https://img.shields.io/badge/HTML5-c9341a?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-no_framework-2bb3bd?logo=javascript&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-works_offline-1b3fa8?logo=pwa&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-56608a)

<img src="planner/assets/demo.gif" width="320" alt="Ticking off daily tasks while the score rises, then opening the month, year and goals">

</div>

<p dir="rtl">مَدار مفكرة عربية تجمع الصلوات والأذكار وورد القرآن والمهام في صفحة واحدة، بالتقويمين الهجري والميلادي. اختر مهامك وسجّل يومك مرة واحدة، ومنه تُحسب نتيجة الأسبوع والشهر والسنة وتتقدم أهدافك.</p>

## 📸 Screenshots

**[See it with sample data](https://worof.github.io/planner/#demo)**. Nothing you tap there is saved.

| ☀️ Today | 📅 Month | 📊 Year |
|:---:|:---:|:---:|
| <img src="planner/assets/home.png" width="240" alt="Today's score linked to the week, month and year"> | <img src="planner/assets/month.png" width="240" alt="Month grid of stars coloured by each day's score"> | <img src="planner/assets/year.png" width="240" alt="Year average with a tile of daily squares for each month"> |

| 🎯 Goals | 📿 Azkar | 🌑 Dark mode |
|:---:|:---:|:---:|
| <img src="planner/assets/goals.png" width="240" alt="Goals with progress bars and a marker for the expected pace"> | <img src="planner/assets/azkar.png" width="240" alt="Morning azkar with tap counters"> | <img src="planner/assets/dark.png" width="240" alt="Today in dark mode"> |

| 📄 Report |
|:---:|
| <img src="planner/assets/report.png" width="240" alt="Choosing a period for the PDF report, with a preview"> |

**💻 On a larger screen**

<img src="planner/assets/desktop.png" alt="Month calendar beside its result on desktop">

<sub>Screenshots use sample data.</sub>

## ✨ Features

- 🗓️ **Two calendars:** switch between Hijri and Gregorian months. Each day shows both dates, and occasions such as Ramadan, Eid and the white days are marked.
- 🕌 **Prayer times:** calculated for 31 cities, with a countdown to the next prayer. Tick each prayer and mark it as prayed in congregation.
- ⭐ **One score:** log your day once. The week, month and year are averages of the same daily scores.
- 📅 **Month and year views:** each star or square is a day, coloured by its score. Tap one to open it.
- 📿 **Azkar counters:** morning, evening, sleep and waking, and after each of the five prayers separately, plus a free tasbih.
- 📖 **Quran:** log pages and follow your khatma through the month.
- 🎯 **Goals that move by themselves:** link a goal to a task, Quran pages, prayers or fasting, for a month, a year or your own dates. A marker shows where you should be today.
- ☀️ **A clear Today screen:** what's left comes first, finished tasks fold away, and worship and one-off things have their own tabs.
- 💡 **Suggested goals:** built from your own tasks and added with one tap.
- 🔗 **Linked tasks:** prayers, azkar, Quran and fasting can count towards your score, and you still log them only once.
- 🛌 **Excused days:** mark a rest day or skip one task, and it won't lower your average.
- 📈 **Reports:** average, points, streaks, comparison with the previous period, consistency per task, and what to review.
- ✅ **Day list and notes:** one-off things to do, with a time if you want.
- 📄 **PDF report:** download a daily, weekly, monthly, yearly or custom report from **التقرير**. It is made on your device, and your notes are left out unless you add them.
- 📴 **Offline and installable:** add it to your Home Screen and open it without a connection.
- 💾 **Backup and restore:** save everything to a file and load it on another device.

## 🧮 How the score works

| Level | How it is worked out |
|---|---|
| **Day** | 100 points shared among that day's tasks by importance. Half of a counted task earns half its points. |
| **Week, month, year** | The average of their days. |
| **Goals** | Counted from the same daily entries. They don't change your score. |

- Counting starts on the first day you log.
- Today joins the averages once it is over.
- Rest days and excused tasks are left out. A day with tasks and nothing logged counts as zero.
- Changing a task's importance, target or days takes effect from today. Past scores stay as they were.

The app explains this too, with your own numbers, under the **؟** button on the Today screen.

## ✏️ Your own tasks

| 🌱 Start | ✏️ Edit any task |
|:---:|:---:|
| <img src="planner/assets/start.png" width="240" alt="Choosing daily tasks from suggestions"> | <img src="planner/assets/edit.png" width="240" alt="Form for a task's importance, days and duration"> |

Nothing is chosen for you. Start from a ready set, pick from the suggestions or write your own, then set its importance, daily count, weekdays, and whether it continues or ends this month. Manage them from **إدارة المهام**.

**Coming from the first version?** Your tasks, habits, goals and logged days carry over the first time you open this one. When a monthly list ends, one tap on **واصلها** continues it.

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

Load it from **إدارة المهام** with **أضف مهام من ملف**. Its tasks are added to that month and everything else is kept. For the current month, they count from today.

</details>

## 📲 Install it on your phone

1. Open **[worof.github.io/planner](https://worof.github.io/planner/)** in Safari (iPhone) or Chrome (Android).
2. Tap **⬇ ثبّت** at the top. Where the browser supports it, the install prompt opens. Otherwise, the app shows you the steps.
3. Open **مدار** from its new icon **before** you start logging, because the installed app may keep its data separately from the browser.

The button disappears once you're using the installed app.

## 🔒 Privacy

There is no account, server or tracking code. What you log stays in your own browser and is never sent to this repository. The page loads its fonts from Google Fonts.

> ⚠️ Clearing your browser data erases your progress, and devices don't sync. Download a backup regularly from **الضبط** (Settings, the icon at the top).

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
