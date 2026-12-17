# lexborpp

`lexborpp` は、[Lexbor](https://github.com/lexbor/lexbor) の HTML / DOM / CSS Selectors API を C++ から扱いやすくするための軽量なヘッダオンリーラッパーです。

生の `lxb_dom_node_t*` をそのまま扱いながら、`std::expected`、`std::optional`、`std::ranges` を使って次のような処理を短く書けます。

- RAII で HTML ドキュメントを所有する
- ID / class / CSS selector でノードを探す
- 属性・テキスト・HTML 文字列を取り出す
- DOM をその場で編集する
- Lexbor のノード列を ranges / views と組み合わせて絞り込む

Lexbor 自体は C 製の高速な HTML パーサです。公式ドキュメントでも HTML パースと CSS Selectors モジュールが公開されており、`lexborpp` はその上に薄い C++ API を重ねています。

## 特徴

- ヘッダオンリーライブラリ
- `lexborpp::document_ptr` と `parse_html()` による RAII ベースのパース
- `query_selector()` / `query_selector_all()` による CSS selector 検索
- `query_selector<"...">()` / `query_selector_all<"...">()` による NTTP 事前解析 selector 検索
- `document_id_index` による ID 逆引きインデックス (`O(1)` で id ノードを取得可能)
- `set_attr()` / `remove_attr()` / `set_text_content()` による DOM 編集
- `outer_html()` / `inner_html()` / `get_deep_text()` によるシリアライズ補助
- `node_walker` / `node_sibling_walker` / `node_prev_sibling_walker` / `attr_walker`
- `tag` / `id` / `clazz` / `attr` の range アダプタ
- CMake から `lexborpp::lexborpp` として利用可能

## 必要環境

- CMake 3.25 以上
- C++23 以上に対応したコンパイラ
  - `CMakeLists.txt` では C++26 を優先し、未対応なら C++23 を使います
- [Lexbor](https://github.com/lexbor/lexbor)

テストを実行する場合は追加で Catch2 が必要です。リポジトリの `vcpkg.json` には次の依存関係が入っています。

- `lexbor`
- `catch2` (`wasm32` では除外。wasip1 の `signal.h` がシグナル未対応のため)

## WASI Minimal モード

wasip1 (`wasm32-wasip1` / wasi-sdk) 向けに、例外なしでビルドできるモードです。
`-DENABLE_WASI_MINIMAL=ON` で configure すると `LEXBORPP_WASI_MINIMAL=1` が
`lexborpp::lexborpp` ターゲットの INTERFACE 定義として利用者にも伝搬します。
`-fno-exceptions` でビルドした場合、NTTP パーサの不正入力は
`LEXBORPP_CONSTEVAL_FAIL` 経由で `std::abort()` に置き換わり、ライブラリ全体
(NTTP 版セレクタ含む) が例外なしでビルドできます。コンパイル時評価での不正
セレクタは従来どおりコンパイルエラーになります。`-fno-exceptions` ビルドでは
通常の C++ 例外を使えないため、メモリ割り当て失敗を
`std::errc::not_enough_memory` へ変換することはできません。その場合は標準
ライブラリの割り当て失敗経路（通常はabort）に従います。

```bash
cmake -B build-wasi -S . -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=$HOME/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_TARGET_TRIPLET=wasm32-wasip1 \
  -DVCPKG_OVERLAY_TRIPLETS=$PWD/triplets \
  -DVCPKG_CHAINLOAD_TOOLCHAIN_FILE=/opt/wasi-sdk/share/cmake/wasi-sdk-p1.cmake \
  -DCMAKE_CROSSCOMPILING_EMULATOR=$(which wasmtime) \
  -DENABLE_WASI_MINIMAL=ON
cmake --build build-wasi
wasmtime build-wasi/test/smoke_wasi_minimal
```

`triplets/wasm32-wasip1.cmake` を同梱しているので、`-DVCPKG_OVERLAY_TRIPLETS=$PWD/triplets` で利用できます。

## 導入方法

### 1. `add_subdirectory` で取り込む

```cmake
add_subdirectory(external/lexborpp)

target_link_libraries(your_target
  PRIVATE
    lexborpp::lexborpp
)
```

`lexborpp` はヘッダオンリーですが、内部では Lexbor にリンクします。`find_package(lexbor CONFIG REQUIRED)` できる環境、または Lexbor のヘッダ / ライブラリを CMake が見つけられる環境が必要です。

### 2. vcpkg manifest mode で configure / build する

```bash
cmake -B build \
  -S . \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE="${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
cmake --build build --parallel
```

リポジトリ付属の `build.sh` でも同じ vcpkg 設定を使えます。`VCPKG_ROOT` は
呼び出し側の値を優先し、未指定時は `~/vm/vcpkg`。`VCPKG_TARGET_TRIPLET` も
呼び出し側の値を優先し、未指定時の `x64-linux-static` を
`-DVCPKG_TARGET_TRIPLET=...` として明示的に CMake cache へ渡します。
`VCPKG_OVERLAY_PORTS` / `VCPKG_OVERLAY_TRIPLETS` に既定値は追加しません。
呼び出し側の値はそれぞれ `-D...=...` として明示的に渡し、未指定時は空文字も
渡して既存 CMake cache の古い値を消去します。semicolon 区切りの複数 path は
1 個の quote 済み CMake argument として保持されます。`./build.sh static` は
出力先を `build_static/` に変えるだけで、triplet 自体は上書きしません。

既存の build tree に前回と異なる vcpkg toolchain が記録されている場合、
スクリプトは configure を開始せず停止します。`VCPKG_ROOT` を変更するときは、
該当 build directory を clean にするか、新しい build directory を使ってください。

### 3. インストールして `find_package` で使う

このプロジェクトは CMake package config をインストールできます。

```bash
cmake --install build --prefix /absolute/path/to/install
```

利用側では次のように参照できます。

```cmake
find_package(lexborpp CONFIG REQUIRED)

target_link_libraries(your_target
  PRIVATE
    lexborpp::lexborpp
)
```

利用側で `find_package(lexborpp CONFIG REQUIRED)` を実行したとき、package config
は Lexbor をその場で解決します。`lexbor::lexbor_static`、
`lexbor::lexbor` の config target と、header / library を直接探索する
raw fallback に対応しています。どちらも見つからない場合や、指定した linkage
で必要な library を見つけられない場合は configure で失敗します。

インストール済み export は、外部 Lexbor target 名やビルドマシン固有の path
ではなく、このライブラリ所有の安定した `lexborpp::lexbor` wrapper だけを参照
します。package config が利用側の Lexbor を解決した後にこの wrapper へ配線する
ため、`lexborpp::lexborpp` を同じ形で利用できます。

raw fallback の選択規則は `LEXBORPP_RAW_LEXBOR_LINKAGE` で固定できます。
未指定時の既定値は `AUTO` です。

| 値 | 探索する raw library | 動作 |
| --- | --- | --- |
| `AUTO` | `lexbor_static`、なければ generic `lexbor` | `lexbor_static` は static、generic `lexbor` は shared 扱い |
| `STATIC` | `lexbor_static`、なければ generic `lexbor` | どちらも static 扱いにして `LEXBOR_STATIC` を伝搬 |
| `SHARED` | generic `lexbor` のみ | shared 扱い。`lexbor_static` だけでは失敗 |

`AUTO` では basename だけでは判別できない generic `lexbor` を shared とみなします。
static library だと分かっているのに名前が generic の場合は、明示的に
`STATIC` を指定してください。同様に、許可される値は大文字の `AUTO` /
`STATIC` / `SHARED` だけです。大小文字違いなどの不正値や、指定した linkage
に対応する header / library が不足する組み合わせは configure を失敗させます。
raw static では `LEXBOR_STATIC` が利用者へ伝搬されます。

Windows の raw `SHARED` / generic `AUTO` では、`.dll.lib` と `.dll.a` を優先して
探索します。これらの明示的な import-library 名を使わない plain `.lib` /
`.a` は、対応する basename の DLL が library directory または
隣接 / prefix の `bin` にある場合だけ shared と認定します。runtime が見つからない
plain `.lib` / `.a` は「static 専用か shared import library か曖昧」として
configure で失敗します。自動探索できない layout では
`LEXBORPP_RAW_LEXBOR_RUNTIME_LIBRARY` に runtime shared library の path を
指定できます。
明示値は directory ではない既存の regular file で、platform の
`CMAKE_SHARED_LIBRARY_SUFFIX`（Windows では大小文字を無視した `.dll`）で
終わる必要があります。存在しない path、directory、`.lib` / `.a` は拒否されます。
この検査は non-Windows の明示値にも適用されます（Windows 以外では platform
suffix との一致も必要）。`STATIC` mode の `.lib` / `.a` は従来どおり static
library として扱います。

## 使用例

### HTML をパースして CSS selector で取得する

```cpp
#include <cstdlib>
#include <iostream>

#include <lexborpp.hpp>

auto main() -> int {
  auto constexpr html = R"HTML(
<!doctype html>
<div id="root">
  <ul class="items">
    <li id="a" class="item">first</li>
    <li id="b" class="item featured">second <b>item</b></li>
  </ul>
</div>
)HTML";

  auto doc_expected = lexborpp::parse_html(html);
  if (!doc_expected.has_value()) {
    std::cerr << "failed to parse html\n";
    return EXIT_FAILURE;
  }

  auto* root = lexborpp::get_root(doc_expected.value());
  auto featured_result = lexborpp::query_selector(root, "li.featured");
  if (!featured_result.has_value()) {
    std::cerr << "invalid selector\n";
    return EXIT_FAILURE;
  }
  auto* featured = featured_result.value();
  if (featured == nullptr) {
    std::cerr << "element not found\n";
    return EXIT_FAILURE;
  }

  if (!lexborpp::set_attr(lexborpp::as_element(featured), "data-state", "ready")) {
    std::cerr << "failed to set attribute\n";
    return EXIT_FAILURE;
  }

  std::cout << "text: " << lexborpp::get_deep_text(featured) << '\n';
  std::cout << "html: " << lexborpp::outer_html(featured) << '\n';

  auto items_result = lexborpp::query_selector_all(root, "li.item");
  if (!items_result.has_value()) {
    std::cerr << "selector query failed\n";
    return EXIT_FAILURE;
  }
  for (auto* node : items_result.value()) {
    if (auto const id = lexborpp::get_attr_value(node, "id"); id.has_value()) {
      std::cout << "id=" << *id << '\n';
    }
  }

  return EXIT_SUCCESS;
}
```

### NTTP で selector を事前解析して使う

```cpp
#include <lexborpp.hpp>

auto find_featured_item(lxb_dom_node_t* root) -> lxb_dom_node_t* {
  return lexborpp::query_selector<"div#content > p.target">(root);
}
```

この経路は selector 文字列をコンパイル時に解析し、実行時は Lexbor の DOM に対する照合だけを行います。現時点では、`type` / `*` / `#id` / `.class` / `[...]` / `=, ~=, |=, ^=, $=, *=` / `,` / child `>` / adjacent sibling `+` / following sibling `~` をサポートし、未対応の pseudo-class はコンパイルエラーになります。

出力イメージ:

```text
text: second item
html: <li id="b" class="item featured" data-state="ready">second <b>item</b></li>
id=a
id=b
```

### ranges と組み合わせてノードを絞り込む

`node_walker` は開始ノード自身を含め、その子孫を深さ優先で列挙します。

```cpp
#include <iostream>
#include <ranges>

#include <lexborpp.hpp>

auto dump_ready_items(lxb_dom_node_t* root) -> void {
  for (auto* node : lexborpp::node_walker{root}
                     | lexborpp::tag<LXB_TAG_LI>
                     | lexborpp::attr<"data-state", "ready">) {
    std::cout << lexborpp::get_deep_text(node) << '\n';
  }
}
```

## 主な API

### ドキュメント管理

| API | 説明 |
| --- | --- |
| `document_ptr` | `lxb_html_document_t*` を RAII で保持する `std::unique_ptr` エイリアス |
| `parse_html(html)` | `std::expected<document_ptr, lxb_status_t>` を返す |
| `get_root(doc)` | ドキュメントのルートノードを返す |

### 検索

| API | 説明 |
| --- | --- |
| `get_element_by_id(node, id)` | 開始ノードと子孫を走査して最初に一致した `id` を返す |
| `has_class(node, class_name)` | `class` 属性を空白区切りトークンとして判定する |
| `has_class(node, {"a", "b"})` | 指定したすべての class を持つか判定する |
| `get_first_element_by_class(node, class_name)` | `class` 属性文字列が**完全一致**する最初の要素を返す |
| `get_elements_by_class(node, class_name)` | 開始ノードを含め、class トークンが一致する全要素を返す |
| `get_following_element_by_op(node, op)` | 開始ノード自身と子孫を深さ優先で走査し、述語 `op` が最初に true を返したノードを返す（名前に反して "following 軸" ではない点に注意） |
| `get_sibling_element_by_op(node, op)` | 指定ノード自身から後続兄弟を順に述語 `op` で判定し、最初に一致したノードを返す |
| `query_selector(node, selector)` | CSS selector に一致する最初の要素を `std::expected<lxb_dom_node_t*, std::errc>` で返す |
| `query_selector_all(node, selector)` | CSS selector に一致する全要素を `std::expected<std::vector<lxb_dom_node_t*>, std::errc>` で返す |
| `query_selector<"...">(node)` | NTTP で渡した CSS selector に一致する最初の要素を返す |
| `query_selector_all<"...">(node)` | NTTP で渡した CSS selector に一致する全要素を返す |
| `document_id_index(root)` | 指定ルート配下の `id` 属性ノードをハッシュテーブルに保持する |
| `index.find(id)` / `index.contains(id)` | インデックス経由で `id` からノードを `O(1)` 検索する |
| `index.size()` | 重複を除いた `id` 値の数を返す |
| `index.is_ambiguous(id)` | その `id` がスナップショット内で重複しているか判定する |
| `index.covers_scope(scope)` | インデックスの root が `scope` 自身またはその祖先であるか判定する |
| `query_selector(node, selector, index)` | 実行時 selector + インデックスでルート参照を改善した最初の要素を返す |
| `query_selector_all(node, selector, index)` | 実行時 selector + インデックスでルート参照を改善した全要素を返す |
| `query_selector<"...">(node, index)` | NTTP selector + インデックスでルート参照を改善した最初の要素を返す |
| `query_selector_all<"...">(node, index)` | NTTP selector + インデックスでルート参照を改善した全要素を返す |

> **インデックス利用の前提**: セレクタの右端 compound に `id` simple
> selector が含まれる場合だけ単一ノードの fast path を使います。その `id`
> が重複して `index.is_ambiguous(id)` となる場合、またはインデックスの root
> が検索範囲全体を覆わず `index.covers_scope(node)` が false の場合は通常の
> DOM ツリー走査へフォールバックします。runtime / NTTP ともに、indexed
> query の first / all 結果は通常検索と一致します。
>
> **重複 ID の契約**: `document_id_index` は `id` ごとに最初に見つかった
> ノードを登録します。重複があっても `find(id)` はその最初のノードを返し、
> `size()` は出現回数ではなく一意な `id` 値の数です。重複情報は
> `is_ambiguous(id)` で確認できます。
>
> **スナップショットであることに注意**: `document_id_index` は構築時点の
> `id` マップと root を保持します。DOM を編集（id の変更・ノードの削除）した
> 後は自動追従しません。編集後や別の root 範囲を使いたい場合は `rebuild()`
> で作り直してください。

### 属性・テキスト・シリアライズ

| API | 説明 |
| --- | --- |
| `get_attr_value(node, name)` | 属性値を `std::optional<std::string_view>` で返す |
| `get_first_child_text(node)` | 直下の最初のテキストノードを返す |
| `get_all_children_text(node[, sep])` | 直下のテキストノードだけを連結して返す |
| `get_deep_text(node[, sep])` | 子孫全体のテキストを返す |
| `to_string(node)` | テキストノードなら文字列を返す |
| `to_name_string(attr)` | 属性名を返す |
| `to_string(attr)` | 属性値を返す |
| `outer_html(node)` | ノード自身を含む HTML を返す |
| `inner_html(node)` | 子ノードだけをシリアライズする |
| `tag_name(tag_id)` | Lexbor のタグ ID を大文字の代表名（`DIV`, `TEXT`等）で返す |

### DOM 編集

| API | 説明 |
| --- | --- |
| `as_element(node)` | `lxb_dom_node_t*` を `lxb_dom_element_t*` に変換する。要素ノード以外 (テキスト・コメント・document など) は `nullptr` を返す |
| `set_attr(element, name, value)` | 属性を追加 / 更新する |
| `remove_attr(element, name)` | 属性を削除する |
| `set_text_content(node, text)` | 既存の子ノードを消してテキストノードへ置き換える。要素ノード以外は `false` を返す |

### Walker / range アダプタ

| API | 説明 |
| --- | --- |
| `node_walker{node}` | 開始ノードを含め、子孫ノードを深さ優先で列挙する |
| `node_sibling_walker{node}` | 指定ノード自身から後続兄弟を列挙する |
| `node_prev_sibling_walker{node}` | 指定ノードの直前兄弟から逆方向に列挙する |
| `attr_walker{node}` | 要素の属性を列挙する |
| `attr_walker{attr}` | 指定属性から後続属性を列挙する |
| `tag<LXB_TAG_...>` | 指定したタグ ID のいずれかに一致するノードへ絞り込む |
| `id<"...">` | `id` 属性の完全一致で絞り込む |
| `clazz<"...">` | 指定した `class` 属性文字列のいずれかへの完全一致で絞り込む |
| `attr<"name", "value">` | 属性名と属性値の完全一致で絞り込む |

## テスト

```bash
./build.sh
./test.sh
```

手動で configure / build / test する場合は次です。

```bash
cmake -B build \
  -S . \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE="${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
cmake --build build --parallel
ctest --test-dir build -V
```

特定のケースだけ確認したい場合は次も使えます。

```bash
./build/test/all_test "range adapters tag id clazz attr filter expected nodes"
```

## 注意点

- `has_class()` と `get_elements_by_class()` は `class="alpha beta"` をトークン分割して判定します
- `has_class(node, {})` は空リストを渡すと **false** を返します（数学的な vacuous truth とは異なります）
- `get_first_element_by_class()` と `clazz<"...">` は `class` 属性文字列の完全一致です
- `get_first_child_text()` / `get_all_children_text()` は直下のテキストノードだけを対象にします
- `get_deep_text()` は子孫全体のテキストを対象にします
- 実行時版 (`query_selector(node, selector)`) は `std::expected` を返します。成功時に一致するノードがなければ `nullptr`、`query_selector_all()` では空配列を保持します。**不正な selector は `std::errc::invalid_argument` のエラー値**になります
  - 例外有効ビルドで `query_selector_all()` のメモリ割り当てに失敗した場合は `std::errc::not_enough_memory` になります
  - `-fno-exceptions` ビルドでは C++ の割り当て失敗を捕捉できないため、標準ライブラリの失敗経路（通常はabort）になります
- `outer_html()` / `inner_html()` のメモリ割り当てに失敗すると、例外有効ビルドでは `std::bad_alloc` を送出します。部分的に生成されたHTMLを正常な戻り値として返しません
- 実行時 selector の上限は **256 バイト**、compound / group / simple selector はそれぞれ **32 個**までです。超過は `std::errc::invalid_argument` になります
- 実行時 selector の**末尾カンマ** (`"div,"` など) は NTTP 版と同じく不正入力です
- `[attr^=""]` / `[attr$=""]` / `[attr*=""]` は CSS 仕様どおり**何にも一致しません**。`[attr=""]` は空の属性値に一致します
- SVG の `<text>` のように Lexbor が動的にタグ ID を登録する要素も、`text` / `svg text` のような type selector で一致します
- `query_selector()` / `query_selector_all()` と `query_selector<"...">()` / `query_selector_all<"...">()` は、いずれも**開始ノード自身を探索対象に含みます**（root 参加挙動を統一しています）
- `query_selector<"...">()` / `query_selector_all<"...">()` はコンパイル時解析済みの selector を使います。未対応構文はコンパイルエラーになります
- walker / range アダプタは Lexbor の生ポインタをそのまま返すため、元の `lxb_html_document_t` の寿命内でだけ使ってください
- インデックス付き query (`query_selector(node, selector, index)` 等) は、`id` が重複している場合や index root が query scope を覆わない場合に通常走査へフォールバックします。このため、通常検索との first / all 結果は一致します

## 収録ファイル

- `include/lexborpp.hpp`
  - 公開 API の umbrella ヘッダです。本ヘッダは `include/lexborpp/` 配下の 12 個のヘッダをまとめて `#include` します。利用者側はこれまで通り `#include <lexborpp.hpp>` だけで全 API が使えます。
- `include/lexborpp/`
  - 内部実装の分割ヘッダ群 (config / core / tag_name / serialize_runtime / nttp_parser / nttp_match / nttp_range_adapters / nttp_query / ranges_specializations / document_id_index / runtime_css_parser / runtime_css_match)。直接 `#include` することは想定していません。
- `cmake/lexborppConfig.cmake.in`
  - `find_package(lexborpp CONFIG REQUIRED)` 用の package config テンプレートです
- `build.sh`
  - vcpkg ツールチェーン前提で configure / build します
- `test/test_lexborpp.cpp`
  - 公開 API の期待動作を網羅する Catch2 テストです

## ライセンス

MIT ライセンスで提供します。詳細は `LICENSE` を参照してください。
