# Linux 向け godot-dn2cpp フォークエディタをビルドして配布用 zip にする

WSL の Linux 上で、C# の Godot を Web エクスポートできる Linux 向けフォークエディタをビルドする。
目的は成果物を作って GitHub Release に添付すること。

## ピン（ここだけ更新する）

- dn2cpp: `<DN2CPP_COMMIT>`
- godot-dn2cpp: タグ `<GODOT_DN2CPP_TAG>`（例: `4.7.1-dn2cpp.4.1`）

`GODOT_DN2CPP_BIN` は設定しない（それは成果物を使う側の変数）。

## やってはいけないこと

- godot-dn2cpp だけを clone して scons して終わる
- 実行ファイルだけをコピーして「できた」とする
- 公式 Godot や `GODOT_BIN` を使う
- 実行ファイルを `Godot-dn2cpp` にリネームする（Windows/macOS の配布名に合わせない。scons が出した名前のまま）
- 固定秒数待ち。各スクリプトの終了と成果物の有無で判定する
- 余分なリネーム・再梱包・ドキュメント追加

## 手順

1. 作業ルートの下に兄弟ディレクトリで clone する（例: このリポジトリなら `src/`）
   - https://github.com/takuma-komatsu/dn2cpp
   - https://github.com/takuma-komatsu/godot-dn2cpp
2. 上記ピンに checkout する
3. `<作業ルート>/dn2cpp` で順に実行する
   ```
   ./gates/setup-buildtools.sh
   ./gates/setup-emsdk.sh
   ./gates/setup-godot-fork.sh
   ./gates/setup-godot-fork-web.sh
   ```
   `setup-godot-fork.sh` の前に、`setup-buildtools.sh` が展開した cmake / ninja を PATH に入れる。入れないと selfhost の cmake が落ちる。
   各スクリプトは終了コード 0 と、そのスクリプトが出す成果物の存在で判定する（固定秒数待ちはしない）。
4. フォークキャッシュ（既定: `$HOME/.cache/dn2cpp-godot-fork`）から次を確認する。無い・古いなら 3 に戻る。
   - `editor.txt` がある。1行目がエディタ本体の絶対パス
   - そのバイナリが実行可能である（名前は scons が出したまま。例: `godot.linuxbsd.editor.x86_64.mono`）
   - その隣に `GodotSharp/` がある（`Tools/GodotTools.dll` と `Dn2Cpp/manifest.json` を含む）
   - 同じキャッシュに `web_template.zip` がある（`setup-godot-fork-web.sh` の出力）
5. 確認できた3点をセットで **1つの zip** にする（実行ファイル単体は不可）
   - エディタ本体（`editor.txt` が指すバイナリ。名前は変更しない）
   - その隣の `GodotSharp/` ディレクトリ一式
   - `web_template.zip`
6. zip のフルパスと、中の3つの相対パスを報告する

## 成果物の形

- ファイル名: `Godot-<タグ>-linux-x86_64.zip`
  （macOS `Godot-<タグ>-macos-arm64.zip` / Windows `Godot-<タグ>-windows-x86_64.zip` と同じ collocation）
- zip 内（名前はビルド結果のまま）:
  - `Godot-dn2cpp/godot.linuxbsd.editor.x86_64.mono`
  - `Godot-dn2cpp/GodotSharp/`
  - `Godot-dn2cpp/web_template.zip`
- GitHub Release に付けるのはこの zip 1つだけ。中身をバラして添付しない。
- 約 500MB で問題ない（Release 資産はファイルあたり 2GiB 未満）。

## 補足

- 初回は数十分〜数時間かかる。
- sudo が無い場合はユーザー領域のコンパイラでよい。公式 Godot バイナリで代用しない。
- 報告時に godot-dn2cpp の HEAD と dn2cpp の pin commit も書く。
