# KanaPrism

ローマ字で打つだけで、漢字になる。変換キーも、半角/全角の切り替えもいらない日本語入力。英字もファイル名も、そのまま打てます。Mac / Windows 用、無料。

> **ベータ版**：バージョンが 0. の間はベータ版です。

公式サイト：https://kukkiikunn.github.io/kanaprism/

## ダウンロード（いつも最新）

- Mac：[KanaPrism.dmg](https://github.com/kukkiiKUNN/kanaprism/releases/latest/download/KanaPrism.dmg)（macOS 13.3 以降、Apple シリコン / Intel）
- Windows：[KanaPrism-Setup.exe](https://github.com/kukkiiKUNN/kanaprism/releases/latest/download/KanaPrism-Setup.exe)（Windows 10 / 11、64ビット）

これまでのバージョンと新しいところ：[Releases](https://github.com/kukkiiKUNN/kanaprism/releases)

## はじめかた

**Mac**
1. DMG をひらいて、KanaPrism を Applications フォルダにドラッグ
2. KanaPrism をひらく（入力ソースが入ります）
3. メニューバーの入力ソースで KanaPrism を選んで打つ

「壊れている」「開けない」と出たら、ターミナルでこれを1回だけ：

```
xattr -cr /Applications/KanaPrism.app
```

**Windows**
1. KanaPrism-Setup.exe をひらく（「PC が保護されました」と出たら「詳細情報」→「実行」）
2. Windows キー + Space で KanaPrism を選ぶ

## キー

| キー | すること |
|---|---|
| （2秒待つ） | 打っている間はひらがな。2秒手を止めると漢字になる |
| Enter | 見たまま確定（漢字にする前なら、ひらがなのまま） |
| Tab | 漢字にする（2秒待たなくていい）。そのあとは次の候補（はじめは、枠で囲まれた所へ） |
| ← → | 変わりそうな所（枠）を選ぶ |
| Shift + Tab | ひとつ前の候補 |
| Esc | 候補えらびをやめる／打ちかけを消す |
| 1+2= のあと Tab | 計算（1+2=3） |

## AI で読み直す

設定で「AI で読み直す」をオンにすると、漢字にするときに小さな AI（zenz）が文全体を読んで、文の流れに合う漢字を選びます。AI のファイル（約 70MB）は、オンにしたときに1回だけダウンロードします。変換はパソコンの中だけで動き、打った字はどこにも送りません。

## 使っているもの

- 辞書とローマ字表：Mozc のオープンソース版（BSD 3-Clause、IPAdic 由来のデータを含む）
- AI：zenz-v3-small（© Miwa-Keita、CC BY-SA 4.0）
- AI を動かす道具：llama.cpp（MIT）

## ライセンス

KanaPrism は無料で使えます。ほかの場所で配る・売る・改造する・AI の学習に使うことはできません。くわしくは [LICENSE.md](LICENSE.md)。
どうしてもしたいときは、先に cookie.dev.license@gmail.com に相談してください。

## 感想・バグ報告

[Issues](https://github.com/kukkiiKUNN/kanaprism/issues) からどうぞ。

---

© 2026 Cookie (kukkiiKUNN). All rights reserved. ・ ライセンス：[LICENSE.md](LICENSE.md) ・ このリポジトリには配布用のファイルとサイトだけを置いています。
