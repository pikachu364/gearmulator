# CodeQL: miniz の TOCTOU 警告調査

## 対象

- リポジトリ: `pikachu364/gearmulator`
- 関連 PR: [#15](https://github.com/pikachu364/gearmulator/pull/15)
- 対象: `source/3rdparty/jdtools/miniz.c:7453`
- CodeQL Rule: `cpp/toctou-race-condition`
- 警告: Time-of-check time-of-use filesystem race condition
- 調査対象コミット: PR #15 の upstream sync（2026-12-03 取り込み分）

## 結論

警告箇所には、ファイルの状態確認と、その後のファイル操作の間に競合が入り得る実装上の問題がある。一方、今回確認した88emu側の処理経路からは、警告対象の ZIP ファイル作成 API が呼び出されていない。

したがって、**ライブラリ内の潜在的な問題は実在するが、現時点で88emu本体への直接的な影響は確認されていない**。この結論は調査した呼び出し経路の範囲に限る。

## 問題の仕組み

調査メモで確認した処理は、概ね次の順序となっている。

1. `stat()` で ZIP ファイルの存在を確認する。
2. 存在しない場合に `fopen(..., "wb")` で新規作成する。
3. 作成後の処理に失敗した場合、`remove()` でファイルを削除する。

確認と操作の間に別プロセスがファイルを作成・差し替えできる場合、意図しないファイルを操作する競合が発生し得る。特に `fopen("wb")` は既存ファイルを切り詰めるため、条件によっては既存データを破壊する可能性がある。失敗時の `remove()` にも競合リスクがある。

攻撃成立には、対象ディレクトリへの書き込みなど一定の条件が必要となる。

## 88emu側の利用状況

調査メモで確認した利用箇所は次のとおり。

- `SVZ.cpp` からの `mz_crc32()`（CRC32計算）
- `mz_compress2()`（メモリデータの圧縮）
- `mz_uncompress()`（メモリデータの解凍）
- SVZ形式の読み込み経路は `jdImport.cpp` から `SVZ.cpp` に到達する。
- Plugin Manager の ZIP 展開は JUCE の `ZipFile` を使用しており、今回の miniz の警告箇所とは別経路である。
- 調査した範囲では、`mz_zip_add_mem_to_archive_file_in_place()` および `mz_zip_writer_init_file_v2()` の呼び出しは確認されていない。
- `jdtools` は Jade ライブラリに静的リンクされている。

以上から、警告対象の ZIP 作成処理はライブラリ内に存在するものの、今回確認した88emuの実行経路では使用されていないと判断した。なお、将来のコード変更や未調査の間接呼び出しまで含めた恒久的な未使用の証明ではない。


## 追加調査（2026-12-05）

### 実際のアプリ側呼び出しを再確認

ソースの実際の配置を確認し、次のファイルを調査した。

- `source/3rdparty/jdtools/SVZ.cpp`
  - `miniz.h` を include している。
  - 使用している miniz API は `mz_crc32()`、`mz_uncompress()`、`mz_compressBound()`、`mz_compress2()`。
  - いずれもメモリ上のデータ処理で、ファイル名を受け取る ZIP アーカイブ操作ではない。
- `source/ronaldo/jade/jadeLib/jdImport.cpp`
  - SVZ ファイルを判定し、`ReadSVZ` に渡す経路を確認した。
- `source/3rdparty/jdtools/CMakeLists.txt`
  - `miniz.c` は jdtools 静的ライブラリのソースとしてコンパイルされる。

### 重要な補足

`miniz.h` では ZIP アーカイブ API を無効化する `MINIZ_NO_ARCHIVE_APIS` が定義されていない。そのため、ZIP 関連コード自体はビルド対象となる。これは「脆弱なコードがバイナリに含まれない」という意味ではない。

一方、確認した SVZ の実行経路はメモリ圧縮・解凍 API のみであり、警告対象の `mz_zip_add_mem_to_archive_file_in_place_v2()` を呼び出す経路は確認できていない。

GitHub のコード検索 API でも対象関数の呼び出しを検索したが、結果は0件かつ `incomplete_results=true` だった。この検索結果だけでリポジトリ全体に呼び出しが存在しないとは断定しない。

### 現時点の判断

- TOCTOU の実装上の問題は miniz 内に存在する。
- miniz の ZIP API はビルド対象である。
- ただし、今回確認した 88emu の SVZ 処理経路からは問題の ZIP API に到達しない。
- 現時点でアプリケーション上の実害や、修正が必要となる呼び出し経路は確認できていない。

したがって、**現段階ではコード修正を行わない判断を維持する**。警告を消すだけの修正は不要。今後、ZIP API の呼び出し元が見つかった場合、または外部からその API が呼び出される設計であることが確認された場合に、改めて修正要否を判断する。


## 追加調査（2026-12-05）：88emu とのリンク関係

CMake のターゲット依存関係を確認した。

- `source/3rdparty/CMakeLists.txt`：`jdtools` は `SYNTH_JADE` が有効な場合に追加される。
- `source/ronaldo/jade/jadeLib/CMakeLists.txt`：`jadeLib` は `jdtools` をリンクする。
- `source/ronaldo/88emu/88emuplayer/CMakeLists.txt`：88emuPlayer がリンクするのは `88lib`、JUCE 関連ライブラリ等で、`jadeLib` / `jdtools` は含まれていない。
- `source/ronaldo/88emu/88lib/CMakeLists.txt`：88lib のリンク依存にも `jadeLib` / `jdtools` は含まれていない。
- `source/ronaldo/88emu/CMakeLists.txt`：88emuPlayer、88emuClapHeadless、88lib を別ターゲットとして構成している。

### ここから判断できること

今回確認した CMake 構成では、CodeQL 警告のある `miniz.c` は Jade のパッチ変換ライブラリ `jdtools` 側に属し、**88emuPlayer のリンク依存には入っていない**。したがって、88emuPlayer の実行ファイルにこの miniz 実装が取り込まれる経路は、確認した CMake 依存関係上は見つからない。

一方、Jade を有効にしたビルドでは `jadeLib -> jdtools -> miniz.c` の依存が成立する。よって「リポジトリ全体として脆弱コードが使われていない」とは言えず、Jade 側で ZIP API が呼ばれるかどうかは別途確認が必要。

### 判断の更新

- 88emuPlayer に関しては、確認したターゲット依存関係上、今回の miniz TOCTOU 警告が実行ファイルに影響する可能性は低い。
- Jade 製品／JadeTestConsole については、miniz がリンクされるため、未解決。
- したがって、88emuPlayer のためだけに miniz.c を変更する必要性は、さらに低いと判断する。
- Jade 側の ZIP API 呼び出し有無を確認するまでは、リポジトリ全体の修正要否は確定しない。

## 本家コードとの関係

調査メモでは、本家 `dsp56300/gearmulator` にも同じ処理が存在すると確認されている。今回のPRで新たに導入された独自処理ではなく、取り込まれた miniz ライブラリに由来する問題と考えられる。

本家側で修正済みかどうかは、別途確認が必要。

## 対応方針

- 今回のPRでは、警告を消すことだけを目的とした変更や、miniz の ZIP 機能への独自修正は行わない。
- 本家ライブラリの修正状況を確認する。
- miniz の ZIP API に新たな呼び出しが追加された場合は、呼び出し経路と利用条件を再評価する。
- 修正が必要と判断された場合は、ファイルハンドルを利用した排他的な新規作成など、競合そのものを防ぐ方法を検討する。
- 対応する場合は Windows / Linux の双方で動作と安全性を確認する。

## 調査状況

| 項目 | 状況 |
|---|---|
| CodeQL 警告箇所の実装上の競合リスク | 確認 |
| 88emu側のメモリ圧縮・解凍の利用 | 確認（SVZ.cpp） |
| 調査した経路での ZIP 作成 API 呼び出し | 未確認（SVZ経路では呼び出しなし） |
| 88emu本体への直接的な影響 | 現時点で確認されず |
| 本家側の修正状況 | upstream main と author-updates の miniz.c は同一SHA（前回確認） |
| コード変更 | なし |

## 参照

- [PR #15](https://github.com/pikachu364/gearmulator/pull/15)
- [対象ファイル miniz.c](https://github.com/pikachu364/gearmulator/blob/author-updates/source/3rdparty/jdtools/miniz.c)
- CodeQL Rule: `cpp/toctou-race-condition`


## 追加調査（2026-12-05）：Jade側のインポート経路

Jade プラグイン側の呼び出し元まで追跡した。

- `source/ronaldo/jade/jadeJucePlugin/JadePatchManager.cpp`
  - `PatchManager::parseFileData()` が `jadeLib::jdImport::importPatches(_data)` を呼ぶ。
  - 引数はファイルパスではなく、既に読み込まれたバイト列 `_data`。
- `source/ronaldo/jade/jadeLib/jdImport.cpp`
  - SVZ形式は先頭のマジック値 `SVZa` で判定される。
  - `readContainer()` がバイト列を `std::string` / `std::istringstream` に変換し、`ReadSVZ` に渡す。
  - ZIPアーカイブファイルを作成・削除する処理はこの経路にない。
- `source/3rdparty/jdtools/CMakeLists.txt`
  - `jdtools` に含まれるのは変換処理、SVZ reader/writer、`miniz.c` 等。CLIフロントエンドは意図的に除外され、Jade側アダプターが関数を直接利用する構成。
- `source/3rdparty/jdtools/SVZ.cpp`
  - 確認できた miniz 呼び出しは CRC32、メモリ圧縮、メモリ展開に限定される。

### このラウンドの結論

確認した Jade のインポート経路は、ファイルを読み込んだ後のメモリ上のデータを処理する。CodeQL が警告しているファイルベースの ZIP 作成 API へ到達する呼び出しは、この経路では見つからなかった。

したがって、**Jade の通常のパッチインポート処理についても、今回の TOCTOU 警告が実行される経路は確認できていない**。ただし、GitHub のコード検索 API は引き続き `incomplete_results=true` であり、検索結果0件を全ソースの不存在証明には使わない。今回の結論は、実際に確認した CMake 構成・Jade import 呼び出し経路・SVZ 実装の範囲に限定する。

### 判断

- 88emuPlayer は確認済み CMake 依存上 `jdtools` をリンクしない。
- Jade は `jdtools` をリンクするが、確認したパッチインポート経路は miniz のメモリ API のみを利用する。
- CodeQL の警告対象関数自体は miniz.c に残るため、ライブラリ単体の実装上の問題は解消していない。
- 現時点で、アプリケーション側に修正を必要とする到達可能な呼び出し経路は確認できない。

**結論：ソース変更は行わない。** CodeQL の警告を消す目的だけで miniz.c を改変する必要性は、現時点の調査では認められない。
