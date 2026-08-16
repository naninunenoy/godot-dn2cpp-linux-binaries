# godot-dn2cpp Linux エディタ

Unofficial **Linux x86_64** builds of the [godot-dn2cpp](https://github.com/takuma-komatsu/godot-dn2cpp) editor: Godot 4 with a C# export backend that transpiles IL to C++ (see [dn2cpp](https://github.com/takuma-komatsu/dn2cpp)). Exported games do **not** ship a .NET runtime. Upstream Godot cannot export C# projects to the Web; this editor can.

このリポジトリは Godot Foundation の公式ビルドではありません。Windows / macOS 向けのエディタ zip は [takuma-komatsu/godot-dn2cpp の Releases](https://github.com/takuma-komatsu/godot-dn2cpp/releases) にあります。こちらは **公式が出していない Linux ホスト用**の、同じ系統の事前ビルドです。

## なぜ Linux zip が別配布か

dn2cpp の公式リリースレーンは macOS（Apple Silicon）と Windows（x86_64）です。Linux はホストとしてもターゲットとしてもバックエンドが動きますが、`package-editor-linux.sh` に相当する配布手順は上流にありません。glibc とディストリビューション差があるため、単一の「全 Linux 向け」ELF を公式が保証しにくい、という事情です。

このリポジトリのバイナリは **Ubuntu 24.04 / glibc 2.39 / x86_64** でビルドしています。同じ世代の glibc（2.39 以上）なら動く想定です。それより古い glibc（例: Ubuntu 22.04 の 2.35）では `GLIBC_2.39 not found` で落ちることがあります。新しい Ubuntu でビルドしたものを古いクラウドイメージへ持っていくのが、いちばん失敗しやすい組み合わせです。

## 動作要件

エクスポートするマシン側の要件です。書き出したゲームを遊ぶ側には不要です。

- **OS:** Linux x86_64。glibc 2.39 以上（Ubuntu 24.04 相当）。WSL2 の Ubuntu 24.04 も含みます
- **.NET SDK:** リリースタグの Provenance に書いた TFM（例: 10.0.x）
- **公式 Godot エディタと混在させない。** 環境変数 `GODOT_BIN` が指す本家バイナリでは C# の Web エクスポートはできません

cmake / ninja / Emscripten / Node.js はエディタに同梱します。Web エクスポートのために別途 emsdk を入れないでください。ホストの `emcc` と混ぜるとテンプレートとゲームの ABI が割れます。

## ダウンロードと検証

[Releases](../../releases) から、**同じタグ**の次を揃えてください。エディタだけ、あるいは別タグの Web テンプレートだけ、は使わないでください。Web ゲームはテンプレートの side module としてリンクされるため、**同じ bake の emcc** である必要があります。

| 資産 | 内容 |
|---|---|
| `Godot-<version>-linux-x86_64.tar.gz` | ディレクトリ `Godot-dn2cpp/`（実行ファイルと隣必須の `GodotSharp/`） |
| `godot-<version>-web-template.zip` | Web エクスポートテンプレート |
| `SHA256SUMS.txt` | 上記の SHA-256 |

```bash
sha256sum -c SHA256SUMS.txt
```

一致しないファイルは使わないでください。ハッシュは改ざん検知であり、Linux の実行許可ではありません。

## 展開

```bash
tar -xzf Godot-<version>-linux-x86_64.tar.gz
chmod +x Godot-dn2cpp/godot.linuxbsd.editor.x86_64.mono
./Godot-dn2cpp/godot.linuxbsd.editor.x86_64.mono --version
```

展開するとディレクトリ `Godot-dn2cpp/` が出ます。中の実行ファイルはフォークが Linux エディタに付ける名前のままです。

```
Godot-dn2cpp/godot.linuxbsd.editor.x86_64.mono
Godot-dn2cpp/GodotSharp/
```

Windows の `Godot-dn2cpp.exe` や macOS の `.app` のようにリネームはしていません。`GodotSharp/` は実行ファイルの隣に置いたままにします。**ELF だけを別ディレクトリへコピーすると動きません。** 移動するなら `Godot-dn2cpp/` ごとです。

展開先に `RELEASE.txt` がある場合、その内容（`release` / `fork_commit` / `engine_provenance` / `toolchain_content_hash` / `editor_version_string`）をバグ報告にそのまま貼ってください。

## 環境変数

公式 Godot 用の `GODOT_BIN` とは別にしてください。

```bash
export GODOT_DN2CPP_BIN=/path/to/Godot-dn2cpp/godot.linuxbsd.editor.x86_64.mono
export GODOT_DN2CPP_WEB_TEMPLATE=/path/to/godot-<version>-web-template.zip
```

ヘッドレス:

```bash
"$GODOT_DN2CPP_BIN" --headless --path /path/to/YourGame.Godot --export-release "Web" /path/to/out/index.html
```

プリセット名 `"Web"` はプロジェクトの `export_presets.cfg` に合わせます。

## Web エクスポート

プロジェクト → エクスポート → Web プリセットで次を設定します。

1. **`dotnet/export_backend` = `dn2cpp`**
2. **カスタムテンプレート（リリース / デバッグ）** の両方に、同じ Release の `godot-<version>-web-template.zip` をアーカイブのまま指定する（中身を展開して渡さない）
3. **`variant/extensions_support` = `true`** ? ゲームは GDExtension と同じ経路で side module になる
4. **`variant/thread_support` = `false`** ? このバックエンドの Web はスレッドなし。`true` にすると Emscripten がロードを拒否します

ホストの C++ コンパイラは Web エクスポートには使いません。同梱の Emscripten がコンパイルします。

### 成否の見方

エディタの終了コード 0 と、出力ディレクトリにファイルがあることでは足りません。エクスポートプラグインの失敗が警告に落ちることがあります。次を確認してください。

- `<出力パス>/dn2cpp/logs/export-*.log` にエラーが無い
- `index.html` と `.wasm` と `.pck` が揃っている

詳細・他プラットフォーム・既知の制限は、同じバージョンの [エディタ利用ガイド](https://github.com/takuma-komatsu/dn2cpp/blob/main/docs/EDITOR-GUIDE.ja.md) を見てください。Linux 固有の差分はこの README の glibc と「公式が Linux zip を出していない」点だけです。

## 書き出したゲームについて

- ゲーム側に .NET ランタイムは不要です
- このバックエンドの Web はスレッドなしです（`Task.Run` などは使えません）
- ブラウザに TCP ソケットは無いので、HTTP クライアントやローカル TCP のデバッグ口は期待しないでください
- 静的ファイルとして HTTPS で配れば遊べます。スレッドなしのため SharedArrayBuffer 用の COOP/COEP ヘッダは不要です
- `.wasm` は数十 MB になりがちです。ホスト側の 1 ファイル上限（例: 25 MiB）に注意してください

## 自分でビルドする場合

事前ビルドが glibc と合わないときや、中身を追いたいときです。エディタ ELF の `scons` だけでは足りません。dn2cpp のゲートが、Linux エディタ・glue・同梱ツールチェーン・Web テンプレートを揃えます。

```bash
# dn2cpp と godot-dn2cpp を兄弟ディレクトリに clone し、タグを揃える
./gates/setup-buildtools.sh
./gates/setup-emsdk.sh
./gates/setup-godot-fork.sh       # Linux エディタ + GodotSharp/Dn2Cpp
./gates/setup-godot-fork-web.sh   # WASM テンプレート（dlink, threads=no）
```

手順の正本は [dn2cpp の RELEASE](https://github.com/takuma-komatsu/dn2cpp/blob/main/docs/RELEASE.md) です。上流に Linux 用 packager は無いので、`bin/` のエディタと隣の `GodotSharp/` をディレクトリごと tar し、同じ bake の Web テンプレート zip を添えてこの Releases に載せる、という運用です。配布物から ELF だけ抜き出さないこと、テンプレートとエディタを別 emcc で組まないことは、公式の macOS / Windows zip と同じです。

## ライセンス

Godot は MIT、dn2cpp バックエンドも MIT です。エディタが同梱するツールチェーン（Emscripten、LLVM、vendored C ライブラリなど）はそれぞれ元の条項に従います。対応する文書は上流の配布物および `emsdk/LICENSES/` にあります。

このリポジトリが再配布するバイナリも、その集合です。Godot Foundation および dn2cpp 作者の公式リリースではありません。問題の切り分けは `--version` と `RELEASE.txt` を添えて、エンジン／バックエンドの不具合なら [dn2cpp の issue](https://github.com/takuma-komatsu/dn2cpp/issues) へ（フォーク側リポジトリは issue が閉じていることがあります）。この Linux 梱包自体の欠けるファイル・展開手順・glibc 前提は、このリポジトリの issue で受けます。
