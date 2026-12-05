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
| 88emu側のメモリ圧縮・解凍の利用 | 確認 |
| 調査した経路での ZIP 作成 API 呼び出し | 未確認（呼び出しなし） |
| 88emu本体への直接的な影響 | 現時点で確認されず |
| 本家側の修正状況 | 未確認 |
| コード変更 | なし |

## 参照

- [PR #15](https://github.com/pikachu364/gearmulator/pull/15)
- [対象ファイル miniz.c](https://github.com/pikachu364/gearmulator/blob/author-updates/source/3rdparty/jdtools/miniz.c)
- CodeQL Rule: `cpp/toctou-race-condition`
