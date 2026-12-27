# Code Understanding Notes

A method for writing one note card a day so you can explain AI-written code in your own words.

## What it is

- Notes are written as a **reference guide**: only the reference location (file + line range) and "check questions". No explanations, no answers in the note itself.
- The learner reads the code, answers the questions, and writes a **30-second explanation** in their own words.
- The AI only **checks the answers** against the real code. It never explains the code for you.
- Line numbers are always verified against the **raw file**. Retrieval methods that return compressed line numbers are never used as evidence.

## Who it is for

- Anyone who writes code with AI assistance and wants to be able to explain it in their own words — in an interview, a review, or to a teammate.
- It is not a skill for writing code faster.

## Files

- [SKILL.md](SKILL.md) — the skill (Japanese, original)
- [SKILL.en.md](SKILL.en.md) — the skill (English translation)
- [skill.yaml](skill.yaml) — skill metadata

## 日本語

AIに書かせたコードを自分の言葉で説明できるようにする、毎日1枚のノートの書き方です。ノートは参照場所と「確かめる問い」だけの参照ガイド形式で、答えと30秒説明は自分の言葉で書きます。AIは答え合わせだけをし、解説はしません。行番号は必ず raw ファイルで確認します。

## License

MIT — see [LICENSE](LICENSE).
