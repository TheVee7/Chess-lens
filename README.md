# ♟️ ChessLens

<div align="center">

[![Flutter](https://img.shields.io/badge/Flutter-3.47+-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.13+-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Engine](https://img.shields.io/badge/Engine-Stockfish%2016-informational?logo=lichess&logoColor=white)](https://stockfishchess.org)
[![AI Coach](https://img.shields.io/badge/AI%20Coach-Google%20Gemini-orange?logo=googlegemini&logoColor=white)](https://ai.google.dev)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**A 100% free, private, and unlimited alternative to Chess.com's expensive Game Review.**  
*Stockfish crunches the math. Google Gemini explains your mistakes in friendly, plain English.*

[The Problem It Solves](#-the-problem-it-solves) •
[Real-World Use Cases](#-what-can-you-do-with-it-real-world-use-cases) •
[How It Works (Code Made Simple)](#-how-the-code-works-without-the-geek-speak) •
[Code Tour](#-tour-of-the-codebase-what-each-folder-does) •
[Jargon Buster](#-quick-jargon-buster-plain-english-dictionary) •
[Getting Started](#-getting-started-easy-setup)

</div>

---

## 💡 The Problem It Solves

If you play chess on **Chess.com**, you probably know that sinking feeling: you just played an intense 30-minute game, you lost, and you desperately want to know **where things went wrong**.

Chess.com offers a feature called **Game Review** that gives you an accuracy score, points out your blunders, and explains your moves. But there's a big catch:
- 🔒 **Expensive Paywall**: Full access costs **$100+ every year** (Diamond membership).
- ⏳ **Harsh Limits**: Free users are restricted to **just 1 game review per day**. Once that's used up, you're locked out.
- 🤖 **Cryptic Computer Numbers**: Other free apps show you complicated formulas like `+3.42` or `14...Nxe4 15.Qh5+` without explaining *why* a move was bad in words humans understand.

### ✨ Enter ChessLens
**ChessLens** is a free, open-source Android app that puts a grandmaster and a friendly tutor directly into your pocket.

- **Unlimited Reviews**: Review 5, 50, or 500 games a day. Never pay a penny.
- **Human Explanations**: An AI coach explains tactical slip-ups in conversational English (*"You moved your knight, which left your bishop completely unprotected!"*).
- **Runs On Your Phone (100% Offline Engine)**: The chess brain runs right on your phone hardware. It doesn't rely on remote servers or drain your mobile data.
- **Private & Clean**: No accounts, no sign-ups, no ads, and no data tracking.

---

## 🎯 What Can You Do With It? (Real-World Use Cases)

| Everyday Situation | How ChessLens Helps You |
| :--- | :--- |
| **"I just finished a game on Chess.com / Lichess"** | Tap the **Share** button inside your chess app, pick **ChessLens**, and your entire game opens instantly for review. |
| **"Why did my position fall apart?"** | Open the **Quick Report** to see your accuracy score (e.g., White 84% vs Black 68%) and an interactive **Momentum Chart** showing the exact turn the game slipped away. |
| **"I don't understand computer chess math"** | Tap the **Ask Coach** button on any mistake. The AI translates computer numbers into simple coaching tips you can use in your next game. |
| **"I play on a physical wooden board at home"** | Paste your game moves into ChessLens and replay the game move-by-move with full computer evaluation. |
| **"I'm on a plane or have no internet"** | The chess calculation engine (Stockfish) lives right inside your phone and works completely offline without any internet connection. |

---

## ⚔️ Chess.com Game Review vs. ChessLens

| Feature | Chess.com Game Review | ChessLens |
| :--- | :---: | :---: |
| **Cost** | Up to $120 / year | **100% Free Forever** |
| **Daily Limit** | 1 free review / day | **Unlimited** |
| **Explanations** | Short scripted text | **Custom AI Coach (Gemini)** |
| **Offline Analysis** | ❌ Requires Internet | **✅ 100% Offline Engine** |
| **Account Required** | Yes (login required) | **No (Open & use immediately)** |
| **Privacy** | Stores your data on servers | **All data stays on your device** |

---

## 🧠 How the Code Works (Without the Geek Speak)

You don't need a computer science degree to understand how ChessLens works under the hood. Think of ChessLens as a team of four specialists working together inside your phone:

```mermaid
flowchart TD
    User([📱 You play a game]) -->|Share or Paste moves| Referee[1. The Referee / Rulebook\nChecks legal chess rules & reads the game]
    Referee --> Engine[2. The Grandmaster Brain - Stockfish\nCalculates millions of moves offline\nProduces win/loss percentages]
    Engine --> Screen[3. The Face - Flutter UI\nDisplays board, accuracy scores, and charts]
    Engine -.->|Sends raw numbers| Coach[4. The Friendly Tutor - Google Gemini AI\nTranslates math into plain English coaching advice]
    Coach -.-> Screen
    
    style User fill:#2196F3,stroke:#fff,stroke-width:2px,color:#fff
    style Referee fill:#4CAF50,stroke:#fff,stroke-width:2px,color:#fff
    style Engine fill:#9C27B0,stroke:#fff,stroke-width:2px,color:#fff
    style Screen fill:#FF9800,stroke:#fff,stroke-width:2px,color:#fff
    style Coach fill:#E91E63,stroke:#fff,stroke-width:2px,color:#fff
```

### The 4 Teammates:

1. **The Referee (Chess Rulebook)**:
   - *What it does in the code*: Reads your game text (called PGN notation) and makes sure every pawn move, knight jump, and castle adheres to official chess rules.
   - *Folder*: `lib/chess/`

2. **The Grandmaster Brain (Stockfish Engine)**:
   - *What it does in the code*: Stockfish is the world champion chess computer. Instead of asking a website on the internet to calculate moves, ChessLens packs a miniature version of Stockfish directly inside your Android app (using high-speed C++ code). It calculates thousands of possibilities per second to tell you who is winning and what the best move was.
   - *Folder*: `lib/engine/`

3. **The Friendly Tutor (Google Gemini AI Coach)**:
   - *What it does in the code*: Stockfish is a genius at math, but terrible at talking to humans—it only speaks in cold numbers like `eval: -4.18`. Gemini takes that number, looks at the board, and explains it like a patient teacher: *"You walked into a pin! Your bishop couldn't escape because your king was right behind it."*
   - *Folder*: `lib/ai/`

4. **The Face (Flutter User Interface)**:
   - *What it does in the code*: Built with Google Flutter, this is everything your eyes see and your fingers tap—the smooth wooden board, the momentum graph, the colorful move badges, and the dark-mode menus.
   - *Folder*: `lib/screens/` and `lib/widgets/`

---

## 🗂️ Tour of the Codebase (What Each Folder Does)

If you're browsing the files in this repository, here is a quick map of where everything lives:

```text
chess-app/
│
├── lib/
│   ├── ai/          👉 The Coach: Connects to Google Gemini to write plain-English explanations.
│   ├── chess/       👉 The Rulebook: Reads chess game notation (PGN) and validates legal moves.
│   ├── core/        👉 The Nervous System: Manages game state, user preferences, and app themes.
│   ├── engine/      👉 The Calculator: Houses the offline Stockfish engine that crunches move scores.
│   ├── models/      👉 The Data Sheets: Plain data structures (game history, move evaluations, player names).
│   ├── screens/     👉 The Rooms: Full screens you see on your phone:
│   │   ├── home/         • The front page with past games and shortcuts.
│   │   ├── pgn_import/   • The paste screen where you import games.
│   │   ├── quick_report/ • The match summary (accuracy %, blunder count, momentum graph).
│   │   ├── analysis/     • The interactive chessboard where you replay moves and read AI tips.
│   │   └── settings/     • Where you adjust engine strength and enter your free AI key.
│   │
│   └── widgets/     👉 The Building Blocks: Reusable UI pieces (the chessboard, advantage bar, graphs).
│
└── pubspec.yaml     👉 The Ingredients List: Lists libraries and tools the app relies on.
```

---

## 📖 Quick Jargon Buster (Plain English Dictionary)

Don't let chess or programming terms intimidate you! Here is what they actually mean:

- **PGN (Portable Game Notation)**: The universal text format for chess games. It looks like `1. e4 e5 2. Nf3 Nc6`. You can copy this from Chess.com or Lichess with a single click.
- **Stockfish**: The strongest chess computer engine in history. It is completely open-source and free for everyone to use.
- **Evaluation / Eval Bar**: A score that shows who is currently winning. `+1.5` means White has an advantage roughly worth 1.5 pawns. `-3.0` means Black is heavily winning.
- **Blunder**: A terrible move that turns a win into a draw or a loss (e.g. giving away your queen for free).
- **Gemini**: Google's modern artificial intelligence. In ChessLens, it acts as a translator between complex computer calculations and everyday human language.
- **Flutter**: Google's tool that lets developers build beautiful, fast mobile apps for Android and iOS using one codebase.
- **Offline / On-Device Engine**: The chess calculation happens inside your phone's processor, so it works anywhere—even in airplane mode.

---

## 🚀 Getting Started (Easy Setup)

### Option A: Using the App on Your Phone (Takes 1 Minute)

1. **Install the App**: Download the `.apk` file from the [Releases](https://github.com/TheVee7/Chess-lens/releases) section and install it on your Android phone.
2. **(Optional) Enable the Free AI Coach**:
   - Stockfish move analysis, accuracy scores, and charts work **100% offline out-of-the-box**.
   - If you want the AI Coach to write human explanations, you just need a free Google Gemini key (no credit card required):
     1. Visit [Google AI Studio](https://aistudio.google.com/apikey) and click **Create API Key**.
     2. Open ChessLens, go to **Settings**, paste your key, and tap **Save & Verify Key**.
3. **Analyze a Game**: Copy any game from Chess.com or Lichess, paste it in, and enjoy unlimited reviews!

---

### Option B: For Developers & Hobbyists (Building From Source)

If you'd like to inspect or run the source code on your computer:

#### Requirements
- [Flutter SDK](https://flutter.dev) (v3.47 or newer)
- Android Studio with Android SDK & NDK installed

#### Steps:
```bash
# 1. Download the code
git clone https://github.com/TheVee7/Chess-lens.git
cd Chess-lens

# 2. Download project dependencies
flutter pub get

# 3. Connect your Android phone (or launch an emulator) and run
flutter run
```

#### Creating a Lean Android APK:
Modern Android phones run on 64-bit ARM (`arm64-v8a`). To generate a compact ~27 MB installer without bloat:
```bash
flutter build apk --split-per-abi --release
```
The finished file will be ready at:
`build/app/outputs/flutter-apk/app-arm64-v8a-release.apk`

---

## 🔒 Privacy & Security

- **Zero Tracking**: No analytics, no ads, and no telemetry.
- **Your Games Stay Yours**: Games you analyze are processed on your device and are never uploaded to our servers (we don't even have a server!).
- **Safe Key Storage**: Your optional Gemini key is stored in your phone's hardware-encrypted secure storage (`FlutterSecureStorage`).

---

## 🤝 Credits & Acknowledgments

- **Creator**: [Varun Dev Sharma (Vee)](https://www.linkedin.com/in/varun-dev-sharma-b88260259/)
- **Chess Engine**: The incredible open-source [Stockfish Team](https://stockfishchess.org).
- **Chessboard UI**: [flutter-chessground](https://github.com/lichess-org/flutter-chessground) by the Lichess team.
- **AI Explanations**: Powered by Google Gemini.

---

## 📜 License

ChessLens is proudly open-source under the **GNU General Public License v3.0** ([GPL-3.0](LICENSE)). It will remain free, open, and community-friendly forever.

