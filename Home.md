# calc_dot のライセンスと Git 履歴の再構築

2026年12月13日。計算機の動作を保ちながら、初回から原典のライセンスが分かるように履歴を作り直した。ここでは Git のオブジェクトモデルと、マージを維持する方法を説明する。

## 1. 何を直したか

中井央『コンパイラ』（コロナ社、2007年、ISBN 978-4-339-02708-2）の[著者配布ページ](https://www.slis.tsukuba.ac.jp/~nakai.hisashi.gt/Compiler/)から配布物を確認した。初回の task.l と task.y は Compiler/3/ex1.l と ex1.y に対応する。README.utf に GPL、英語の README にバージョン2またはそれ以降と明記されている。

そこで全体を **GPL-2.0-or-later** として整理した。[LICENSE](https://github.com/OrzSabaku/calc_dot/blob/main/LICENSE) に GPLv2 全文を、[NOTICE.md](https://github.com/OrzSabaku/calc_dot/blob/main/NOTICE.md) に原著作者、配布元の告知、無保証の説明を収録した。各ソースには SPDX 識別子、改変日、表示を復元した日を記した。SPDX はライセンスを機械的にも判別できるようにする表記法で、末尾の or-later にも意味がある。

これらは後から加えた表示である。旧版には MIT 表記の時期があり、履歴の修正が過去の配布や第三者のコピーまで変更するわけではない。

## 2. 退避と調査

```bash
git bundle create ../original.bundle main
git bundle verify ../original.bundle
git log --graph --oneline main
git rev-list --count --merges main
```

bundle は参照と到達可能な Git オブジェクトをまとめたファイルだ。今回の対象は唯一のブランチ main で、タグはなかった。Wiki は別の Git リポジトリなので master を別途退避した。復元テストは別ディレクトリへ `git clone -b main original.bundle restored` で行える。未コミットの変更・Issue・PR は bundle の対象外だ。

## 3. どうして初回の変更が末尾に届くのか

```bash
git cat-file -p HEAD
git ls-tree HEAD
git rev-list --reverse --topo-order HEAD
```

最初のコマンドでコミット内部を、次でディレクトリの中身を見られる。blob はファイルの内容、tree は名前・モードと各オブジェクトの対応、commit はルート tree・親・作者・日時・メッセージなどを記録する。初回に LICENSE を追加すると tree の ID が変わり、commit の ID も変わる。次のコミットは親 ID を記録しているので、同じ連鎖が先端まで続く。

3行目は親を子より先に列挙する。これがグラフ理論でいうトポロジカル順序だ。日付順だけではマージ元が先に処理済みになる保証がない。

## 4. 実際の変換

作業用クローンに対し Python から Git の低水準コマンドを呼んだ。手順を擬似コードで示す。

```python
for old in parents_first:
    if only_adds_mit_license(old):
        mapping[old] = mapping[old.parents[0]]
        continue
    tree = add_notices_and_gpl(old.tree)
    parents = [mapping[p] for p in old.parents]
    mapping[old] = write_commit(tree, parents, old.metadata)
```

- 各版のファイルを直接読み、ソースの先頭にコメントを追加した。日付は両親の変更日の和集合に、その版で新しい内容になった日を加えた。README は登場した版から追記した。
- `git hash-object -w` で blob を保存し、`git mktree` で tree を構築した。MIT の LICENSE だけを追加した旧 7465c7e は親へ対応付けた。
- 各親の順番を保って新しい ID に置換した。マージの第1親は本流をたどる `git log --first-parent` に影響する。各版の確定済みの内容を使うため、マージの衝突解決を再実行する必要もない。
- 作者・コミッター・日時・メッセージを保持した。内容が変わると旧署名は検証できないので、新しい commit から署名を外した。旧署名は退避した履歴に残る。
- `git hash-object -w -t commit` で新しいコミットを格納し、最後に `git update-ref` で作業用の corrected ブランチを作った。

| 項目 | 旧 | 新 |
|---|---|---|
| 初回 | df218c5 | ffab446 |
| 先端 | bde3ba8 | faeaa31 |
| コミット | 57 | 56 |
| マージ | 11 | 11 |

## 5. 検証と公開

`git fsck --full` でオブジェクトを点検した。各版で追加コメントを取り除いたソースが元とバイト単位で一致すること、親の対応と順序も確認した。新旧の先端をそれぞれ `bash build.sh` でビルドし、14入力で標準出力・標準エラー・終了状態が一致した。例えば `2+3*4.0` は 14.000000、`1/0+` は構文エラーに先立ってゼロ除算になる。過去の全版のビルドまでは検証していない。

公開時の本体更新は次の形になる。作業用リポジトリで実行する例で、再実行は不要。

```bash
git push --force-with-lease=refs/heads/main:bde3ba8edf514677dc56d585d3e7a2e283b06f71 origin corrected:refs/heads/main
```

lease は「リモートが調査時の先端のまま」という条件を付ける。並行処理の compare-and-swap に似ていて、別の人が先に更新したら失敗する。Wiki は元の master に1件追加する通常の push で更新する。両者は別々の操作なので、一方だけ成功することもある。

旧クローンに未公開作業がある場合は、そのまま保存して別の場所へ再 clone し、必要な変更だけを移す。古い main 全体をマージすると旧履歴も再び到達可能になる。
