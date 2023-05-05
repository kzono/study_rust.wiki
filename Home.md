Welcome to the study_rust wiki!

- [Rustの実用性が理解できる図を作成してみた 〜C/C++/Java/JS/Python/Go/TS/Elixirとの比較〜](https://zenn.dev/hinastory/articles/7857427ea390c5)

# Ubuntu へ rust の開発環境をインストール
 * [Install Rust](https://www.rust-lang.org/tools/install)
 * [rustup で Rust コンパイラーを簡単インストール](https://qiita.com/chikoski/items/b6461367e8c3875bb235)
# Rust のエコシステム
標準の Cargo が優秀！
 - パッケージ管理
 - プロジェクト管理
 - ビルドツール
 - テストツール

CIを考えると、unit test をローカルで実行し、テストをパスした段階で git push する。そのタイミングで統合テスト、必要に応じてシステムテストを行う。
git push のときに、
 - [[フォーマットチェック：rustfmt|tool_rstfmt]]
 - [[静的解析：clippy|tool_clippy]]
 - [[カバレッジ:tarpaulin|tool_tarpaulin]]

# Rust によるWebアプリケーション開発
- [RustでWebアプリケーションのバックエンドを開発するには ─ 型システムの堅牢性と柔軟性を業務システムにも！](https://eh-career.com/engineerhub/entry/2022/09/12/093000)
## actix-web
- [RustのWebフレームワークで実現する“爆速アプリ開発”「こういうのやりたい」がすぐできる、actix-webの活用](https://logmi.jp/tech/articles/326777)
- [Rustで始めるWebアプリケーション](https://atmarkit.itmedia.co.jp/ait/series/29483/)
- [Actix-Web 日本語チュートリアル](https://rustify.me/get-started-with-actix-web/)
## axum
- []()


rustfmt,clippy は公式ツールで tarpaulin は非公式なツール。

C++と違って rust だとメモリ関係のテストは不要？

# [[オブジェクト指向と Rust|OO_Rust]]
# [[関数型プログラミングと Rust|fp_Rust]]
# [[ジェネリックプログラミングと Rust|generics_Rust]]
# [[学習に役立つサイト|study_rust_info]]
# rust のREPL と jupyter notebook のカーネル
* [EvCxR Jupyter Kernel](https://github.com/google/evcxr/tree/master/evcxr_jupyter)
* [RustのREPL "evcxr" を使ってみた](https://qnighy.hatenablog.com/entry/2018/09/29/190000)