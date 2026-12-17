<h1 align="center">🔴🟡 Connect Four AI</h1>

<p align="center">
  <strong>لعبة أربعة في صف مع ذكاء اصطناعي: Alpha-Beta ضد MCTS</strong><br />
  Connect Four with AI: Alpha-Beta vs MCTS
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-183f5b?style=flat-square&logo=python&logoColor=white" />
  <img alt="No libraries" src="https://img.shields.io/badge/Libraries-none%20needed-0f795e?style=flat-square" />
  <img alt="Alpha-Beta" src="https://img.shields.io/badge/AI-Alpha--Beta-285f87?style=flat-square" />
  <img alt="MCTS" src="https://img.shields.io/badge/AI-MCTS-ba7517?style=flat-square" />
  <img alt="Course" src="https://img.shields.io/badge/Course-CS1360-10211c?style=flat-square" />
</p>

<p align="center"><a href="#العربية">العربية</a> · <a href="#english">English</a></p>

---

<a id="العربية"></a>

## المشروع في سطر واحد

لعبة **أربعة في صف (Connect Four)** مكتوبة بلغة Python، يلعبها الكمبيوتر بخوارزميتين من خوارزميات الذكاء الاصطناعي: **Alpha-Beta** و **MCTS**. نقارن بين الخوارزميتين لنعرف أيهما أقوى وأيهما أسرع.

## ما هي اللعبة؟

لوحة فيها 6 صفوف و 7 أعمدة. كل لاعب يُسقط قطعة في عمود. أول من يصف **4 قطع** متتالية (أفقيًا أو عموديًا أو قطريًا) يفوز.

## الخوارزميتان بكلام بسيط

| الخوارزمية | كيف تفكر؟ | الإعداد الذي نغيّره |
|---|---|---|
| **Alpha-Beta** | تتخيل الحركات القادمة خطوة بخطوة، وتتجاهل الطرق التي لا فائدة منها لتوفر الوقت. | العمق `k`: كم خطوة تنظر للأمام (2 أو 6 أو 10) |
| **MCTS** | تجرّب ألعابًا عشوائية كثيرة في رأسها، ثم تختار الحركة التي فازت أكثر. | عدد المحاولات `s`: (100 أو 1000 أو 2000) |

## طريقة التشغيل

تحتاج فقط **Python 3.10** أو أحدث. لا تحتاج تثبيت أي مكتبة.

```bash
git clone https://github.com/mo-python50/ConnectFour-algorithmAI.git
cd ConnectFour-algorithmAI
python main.py
```

بعدها اختر:
1. **إنسان ضد الكمبيوتر** أو **كمبيوتر ضد كمبيوتر**
2. نوع الذكاء: Alpha-Beta أو MCTS
3. القوة: العمق `k` أو عدد المحاولات `s`

للعب اكتب رقم العمود من **0 إلى 6**. اللاعب الأصفر يبدأ دائمًا.

## التجارب

لتشغيل كل التجارب (209 لعبة، تأخذ حوالي نصف ساعة):

```bash
python experiments/runner.py
```

| التجربة | ماذا تقارن؟ | عدد الألعاب |
|---|---|---:|
| A | Alpha-Beta ضد Alpha-Beta بأعماق مختلفة | 9 |
| B | MCTS ضد MCTS بعدد محاولات مختلف | 180 |
| C | أفضل Alpha-Beta ضد أفضل MCTS | 20 |

النتائج تُحفظ في الملف `results/results.csv`.

## النتائج

| التجربة | اللاعب | فوز | تعادل | خسارة | وقت الحركة (ثانية) |
|---|---|---:|---:|---:|---:|
| A | Alpha-Beta (k=2) | 2 | 0 | 4 | 0.0002 |
| A | Alpha-Beta (k=6) | 2 | 1 | 3 | 0.0192 |
| A | Alpha-Beta (k=10) | 3 | 3 | 0 | 1.5312 |
| B | MCTS (s=100) | 25 | 0 | 95 | 0.0071 |
| B | MCTS (s=1000) | 72 | 7 | 41 | 0.0574 |
| B | MCTS (s=2000) | 78 | 3 | 39 | 0.1163 |
| C | **Alpha-Beta (k=10)** | **17** | 0 | 3 | 4.3017 |
| C | MCTS (s=2000) | 3 | 0 | 17 | 0.1129 |

## ماذا تعلمنا؟

- **كلما نظر Alpha-Beta أبعد، صار أقوى.** بعمق 10 لم يخسر أي لعبة، لكنه صار أبطأ بكثير.
- **كلما جرّب MCTS أكثر، صار أقوى.** القفزة من 100 إلى 1000 محاولة كبيرة، أما من 1000 إلى 2000 ففرق صغير.
- **الفائز النهائي: Alpha-Beta.** فاز في 17 لعبة من 20 ضد MCTS، لكن حركته أبطأ.

## ملفات المشروع

| الملف | وظيفته |
|---|---|
| `main.py` | تشغيل اللعبة والقائمة |
| `2D_Engine/connect4_engine.py` | اللوحة وقوانين اللعبة ومعرفة الفائز |
| `heuristic.py` | تقييم اللوحة: من الأقرب للفوز؟ |
| `algorithms/minimax.py` | خوارزمية Minimax |
| `algorithms/alphabeta.py` | خوارزمية Alpha-Beta |
| `algorithms/mcts.py` | خوارزمية MCTS |
| `experiments/runner.py` | تشغيل التجارب وحفظ النتائج |
| `tests/` | اختبارات الكود |

---

<a id="english"></a>

## English

### What is this?

A **Connect Four** game written in Python. The computer plays using two AI algorithms: **Alpha-Beta** and **MCTS**. We compare them to see which one is stronger and which one is faster.

### The game

The board has 6 rows and 7 columns. Players take turns dropping a piece into a column. The first to line up **4 pieces** in a row (across, down or diagonal) wins.

### The two algorithms, simply

| Algorithm | How it thinks | What we change |
|---|---|---|
| **Alpha-Beta** | Looks at future moves step by step and skips paths that cannot help, to save time. | Depth `k`: how many moves ahead it looks (2, 6 or 10) |
| **MCTS** | Plays many random games in its head and picks the move that won the most. | Simulations `s`: how many tries (100, 1000 or 2000) |

### How to run

You only need **Python 3.10** or newer. No extra libraries.

```bash
git clone https://github.com/mo-python50/ConnectFour-algorithmAI.git
cd ConnectFour-algorithmAI
python main.py
```

Then choose:
1. **Human vs AI** or **AI vs AI**
2. The AI type: Alpha-Beta or MCTS
3. Its strength: depth `k` or simulations `s`

To play, type a column number from **0 to 6**. Yellow always goes first.

### Experiments

To run all the experiments (209 games, about 30 minutes):

```bash
python experiments/runner.py
```

| Experiment | What it compares | Games |
|---|---|---:|
| A | Alpha-Beta vs Alpha-Beta at different depths | 9 |
| B | MCTS vs MCTS with different simulation counts | 180 |
| C | Best Alpha-Beta vs best MCTS | 20 |

Results are saved to `results/results.csv`. The full results table is in the Arabic section above.

### What we learned

- **Alpha-Beta gets stronger the deeper it looks.** At depth 10 it never lost, but it was much slower.
- **MCTS gets stronger with more simulations.** Going from 100 to 1000 helped a lot. Going from 1000 to 2000 helped only a little.
- **Final winner: Alpha-Beta.** It won 17 of 20 games against MCTS, but its moves took longer.

### Project files

```text
main.py                       Start the game (menu)
heuristic.py                  Scores a board: who is closer to winning?
2D_Engine/connect4_engine.py  Board, game rules and win check
algorithms/minimax.py         Minimax
algorithms/alphabeta.py       Alpha-Beta
algorithms/mcts.py            MCTS
experiments/runner.py         Runs the experiments and saves the results
tests/                        Code tests
```

---

<p align="center">Term project for the <strong>CS1360</strong> course · مشروع مقرر <strong>CS1360</strong></p>
