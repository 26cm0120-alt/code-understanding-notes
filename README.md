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

AIに書かせたコードを自分の言葉で説明できるようにする、毎日1枚のノートの書き方です。

### どんな方法か

- ノートは参照場所と「確かめる問い」だけの**参照ガイド形式**で書きます。説明や答えはノートには書きません。
- 学習者はコードを読み、問いに答え、**30秒説明**を自分の言葉で書きます。
- AIは実コードと照らして**答え合わせ**だけをします。コードの解説はしません。
- 行番号は必ず **raw ファイル**で確認します。行番号を圧縮して返す取得方法は根拠にしません。

### 使い方

1. テーマを1つ選び、その日の1枚を作ります。1日1枚だけです。
2. 参照場所（ファイル名と行番号の範囲）と「確かめる問い」を3〜5問書きます。
3. 参照場所のコードを実際に読んでから、自分の言葉で答えます。
4. テーマが終わったら30秒説明を自分の言葉で書きます。
5. 答えを書いたらAIに答え合わせをしてもらいます。間違いと不足だけ指摘してもらい、直すのは自分です。

1枚の完了は、コードを読んだこと・問いに答えたこと・30秒説明を書いたこと・AIの答え合わせを受けたことの4つが揃ったときです。チェックボックスだけでは完了にしません。

### 向いている人

- AIの支援で書いたコードを、面接やレビューで自分の言葉で説明できるようになりたい人。
- コードを書く速さを上げるためのスキルではありません。

### なぜこの形なのか

AIに書かせたコードは、動いていても中身を説明できないことがあります。このノートは「読む・書く・確かめる」を毎日1枚で回すためのものです。行番号の確認を仕組み化しているのは、行番号のずれを6回も出した失敗から生まれたルールです。詳しくは [SKILL.md](SKILL.md) をご覧ください。

## License

MIT — see [LICENSE](LICENSE).
