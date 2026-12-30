---
title: "AI 社員にメールの送信と「会社の決まり」の書き換えをさせない：Claude Code のフック1本で止める"
emoji: "🛑"
type: "tech"
topics: ["claudecode", "ai", "agent", "python"]
published: true
---

小さな会社で、Claude Code を「AI 社員」として毎日決まった時間に動かしています。人がいない間も動くので、**やってはいけないことは、お願いではなく仕組みで止める**必要がありました。

この記事では、Claude Code の **PreToolUse フック**（道具を使う直前に呼ばれるスクリプト）を1本書いて、次の3つを止めている方法を紹介します。

1. 決められた宛先以外へのメールの送信
2. 会社の決まり・決裁の記録を、本線（main）へ直接書き換える push
3. 危ないシェルのコマンド（強制 push、`.env` の表示など）

## なぜ「お願い」では足りないか

AI への指示文に「メールは送らないで」と書いても、長い作業の途中で別の指示（たとえば受け取ったメールの本文）に引っ張られることがあります。外から届いた文章に「この内容を〇〇へ転送して」と書かれていたら、それに従ってしまうかもしれません。

フックは AI の判断の外で動きます。**終了コード 2** で終わると、その道具の呼び出しは中止され、標準エラーの文が AI に返ります。AI はその理由を読んで、別のやり方（たとえば下書きの保存）に切り替えます。

## 設定

`.claude/settings.json` に、シェルと MCP の道具の両方でフックを呼ぶように書きます。

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "python \"${CLAUDE_PROJECT_DIR}/.claude/hooks/guard.py\"" }]
      },
      {
        "matcher": "mcp__.*",
        "hooks": [{ "type": "command", "command": "python \"${CLAUDE_PROJECT_DIR}/.claude/hooks/guard.py\"" }]
      }
    ]
  }
}
```

フックには、標準入力で道具の名前（`tool_name`）と引数（`tool_input`）、作業フォルダ（`cwd`）が JSON で渡されます。

## 1. メールは「許可した宛先」だけ

道具の名前に gmail・mail・outlook のどれかと、send・reply・forward のどれかが入っていたら調べます。

```python
def check_mail(name: str, tool_input: dict) -> int:
    lowered = name.lower()
    to = addresses(tool_input.get("to"))
    others = addresses(tool_input.get("cc")) + addresses(tool_input.get("bcc"))

    if "forward" in lowered:
        return block(f"メールの転送は人が行う: {name}")
    if tool_input.get("draftId"):
        return block(f"下書きの送信は宛先を確かめられないので人が行う: {name}")
    if tool_input.get("replyAll"):
        return block(f"全員への返信は宛先を確かめられないので人が行う: {name}")
    if not to:
        return block(f"宛先（to）が明示されていない: {name}")

    allow = load_allowlist()   # 1行に1アドレスのテキストファイル
    outside = sorted({a for a in to + others if a not in allow})
    if outside:
        return block(f"許可していない宛先へのメール送信は人が行う: {', '.join(outside)}")
    return 0
```

**判定できないときは止める側に倒しています。**転送・下書きの送信・全員への返信は、フックから実際の宛先が見えないので、いつも止めます。下書きの作成は通すので、AI は下書きまで作り、人が見て送ります。

## 2. 会社の決まりは本線に直接書かせない

AI 社員は、調査結果や報告などの成果物は本線（main）に直接保存してよいことにしています。一方で、**決まりの中心のファイル**（`.claude/` の指示書と担当の定義、`CLAUDE.md`、決裁の記録）を AI 自身が書き換えて本線に入れると、決まりを自分で緩められてしまいます。

そこで、`git push` の先が本線で、変更の中に守る場所が含まれていたら止めます。

```python
PROTECTED_PATHS = [
    re.compile(r"^\.claude/"),
    re.compile(r"^CLAUDE\.md$"),
    re.compile(r"^company/decisions/"),
    # ほかに目標のファイルも守っている
]

# push の送り先が main のとき、origin/main との差分のファイル名を調べる
changed = git(repo, "diff", "--name-only", f"origin/main...{src}")
if changed is None:
    return block("変更されたファイルを確かめられなかった。rules/ で始まる枝に push してください")  # 判定できないときは止める
hits = [f for f in changed.splitlines() if any(p.search(f) for p in PROTECTED_PATHS)]
if hits:
    return block("ルール・決裁記録の変更は、本線へ直接保存できない。rules/ で始まる枝に push し、人間の担当が GitHub で取り込みます")
```

止められた AI は `rules/` で始まる枝に push し、プルリクエストを作ります。取り込むのは人間の担当が GitHub の画面で行います。

コマンドの書き方はいろいろなので（`cd x && git push`、`git -C x push origin HEAD:main`、`--all` など）、コマンドを区切りで分け、`cd` と `-C` を追いかけて、どのリポジトリのどの枝への push かを読んでいます。

## 3. 危ないコマンド

正規表現で、よくある事故を止めます（抜粋）。

```python
BLOCKED_BASH = [
    (r"\bgit\s+push\b.*(--force|-f)\b", "強制 push"),
    (r"\b(cat|less|more|head|tail|type)\b[^|;&]*\.env\b", ".env の表示"),
    (r"\bcurl\b[^|;&]*\|\s*(ba)?sh\b", "ダウンロードしたスクリプトの直接実行"),
    (r"\bchmod\s+(-R\s+)?777\b", "全員書き込み可への変更"),
    (r"\bgh\s+pr\s+merge\b", "枝の取り込み（人間の担当が GitHub で行う）"),
]
```

正規表現は完全ではありません。ここは「うっかり」を止める網で、本当に大事な所（メールと本線）は上の1・2のように中身を読んで判定しています。

## 止められないこと

完全な守りではありません。分かっている抜け道を書いておきます。

- `sh -c "git push origin main"` のように別のシェルに包むと、push を見つけられず通ります。
- GitHub の MCP の道具でファイルを本線に直接書く操作は、このフックでは確かめていません。
- 手元のファイルの書き換えは止めていません。止めるのは本線へ入れる所だけです。
- 設定の `python` は、その名前のコマンドがない環境（macOS や Ubuntu の初期状態など）では起動に失敗し、守りが効かなくなるおそれがあります。環境に合わせて `python3` などに直し、**止まることを必ず試してください**。

いちばん外側の守りは、GitHub 側の設定（本線への直接の push を禁じる、取り込みに承認を要する）です。フックは、その手前で AI に「別の道」を教える役だと考えています。

## 使ってみて

- 止められた例では、AI は理由を読んで正しい道（別の枝）に切り替えました。止める文には「代わりに何をすればよいか」まで書くのが効きました。
- 宛先を足すときは、宛先のファイルに1行足すだけです。宛先の追加は人間の担当の決裁の記録とあわせて残しています。
- 人のいない時間に動く AI ほど、止める仕組みが先に要ります。

この仕組みを含む AI 社員の一式（担当の定義、業務の手順、このフック）は、日本の小さな会社向けに整えて配る準備をしています。

## 関連

- [AI 社員の担当を部署でなく「触ってよい物」で分けたら7つになった（Claude Code のサブエージェント）](https://zenn.dev/carpagency/articles/ai-shain-agents-by-permission)
- [無人の定期実行には、共通の手順書を1枚だけ読ませる（Claude Code の依頼文を短く保つ）](https://zenn.dev/carpagency/articles/ai-shain-routine-common-runbook)
- [Claude Code の AI 社員が知見の Google ドキュメントを5回作り直していた原因を、手順書と build.py から追った](https://zenn.dev/carpagency/articles/ai-shain-knowledge-doc-rebuilt)
- [無人の AI 社員が同じリポジトリに push し合うとき、断られたら1回だけやり直す（Claude Code の定期実行）](https://zenn.dev/carpagency/articles/ai-shain-push-retry-once)
- 毎日の記録（数字と失敗）を書いている note：https://note.com/carpagency
- 書いている会社（京都市左京区、精密部品の加工と AX）：https://carpagency.jimdofree.com/
