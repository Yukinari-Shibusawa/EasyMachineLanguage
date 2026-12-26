# EasyMachineLanguage

[English](README.md) | **日本語**

[![CI](https://github.com/Yukinari-Shibusawa/EasyMachineLanguage/actions/workflows/ci.yml/badge.svg)](https://github.com/Yukinari-Shibusawa/EasyMachineLanguage/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) ![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C.svg)

## デモ

[![デモ: 3Dプリンター転用自動給水機](https://img.youtube.com/vi/6bAElQh5MVo/hqdefault.jpg)](https://www.youtube.com/watch?v=6bAElQh5MVo)

MachineCoordinator・ArduinoController・MarlinController・EasyMachineLanguageで制作した、3Dプリンター転用の自動給水機の試作です（[YouTubeで見る](https://www.youtube.com/watch?v=6bAElQh5MVo)）。

## 概要

FOR/IF制御構文を持つ行指向のプログラムを解析・検証・実行する、独立したC++17ライブラリです。
命令や条件で使う識別子の意味は、組み込み側が`ProgramHost`で定義します。

## 主な機能

- 刻み幅を指定できる整数範囲の`FOR`ループと`IF`/`ELSE`条件分岐
- ループ変数の命令行への展開とソース位置付きエラー
- 実行前の検証と、IF分岐を含むホスト側検証状態の統合
- 命令行をホストへそのまま渡すため、利用側DSLで複数軸移動や経路命令を表現可能

## 必要環境

- CMake 3.16以降
- C++17対応コンパイラ

## ビルドとテスト

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## クイックスタート

プログラムは次のような行指向の構文で記述します。実際の命令は、組み込み側の
`ProgramHost`実装が検証・実行します。

```text
FOR step = 1 TO 3
MOVE X{step}
END

FOR position = 100 TO 300 STEP 50
MOVE X{position}
END

IF position <= 10
STOP
ELSE
MOVE X20
END
```

構文の詳細とライブラリの組み込み手順は利用ガイドを参照してください。

## 詳細ドキュメント

- [利用ガイド](docs/USAGE.md) — 構文、制限、ビルド、テスト、インストール
- [開発ガイド](docs/DEVELOPMENT.md) — `ProgramHost`拡張、検証/実行モデル、テスト

## 関連プロジェクト

以下のライブラリは単独でも、組み合わせても使えます。

| リポジトリ | 役割 |
|---|---|
| [ArduinoController](https://github.com/Yukinari-Shibusawa/ArduinoController) | USBシリアル経由のArduino Uno GPIO出力（デジタル・PWM・サーボ） |
| [MarlinController](https://github.com/Yukinari-Shibusawa/MarlinController) | MarlinファームウェアのG-codeによるXYZ移動 |
| [BeltConveyorController](https://github.com/Yukinari-Shibusawa/BeltConveyorController) | ベルトコンベアの登録と動作シーケンス |
| **EasyMachineLanguage** （このリポジトリ） | 機械プログラム用のFOR/IF制御言語 |
| [MachineCoordinator](https://github.com/Yukinari-Shibusawa/MachineCoordinator) | 上記ライブラリを組み合わせて1台の機械として動かす |

## ライセンスと免責事項

[MIT License](LICENSE)で公開しています。コピー、改変、再配布、商用利用は自由です。

本ソフトウェアは現状有姿（AS IS）で提供され、動作・安全性・特定目的への適合性を含め、
いかなる保証もありません。利用は**すべて利用者自身の責任**で行ってください。
作者は、本ソフトウェアの利用または利用不能によって生じたいかなる損害についても責任を負いません。
