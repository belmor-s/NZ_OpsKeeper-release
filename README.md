# NZ_OpsKeeper

NZ_OpsKeeperは、Windowsの自動スリープ、ディスプレイの自動消灯、アイドル状態への移行を抑止するタスクトレイ常駐アプリです。各機能を個別に切り替えられます。任意のPNG画像を画面全体に表示する機能もあります。

## 動作環境

v1.1.3は64ビット版Windows（x64）向けです。.NETランタイムを同梱しているため、別途インストールする必要はありません。

## 起動と操作

1. [Windows x64版の配布ZIP](https://github.com/belmor-s/NZ_OpsKeeper-release/releases/download/v1.1.3/NZ_OpsKeeper_v1.1.3.zip) をダウンロードし、すべて展開します。
2. 展開した `NZ_OpsKeeper.exe` を起動します。
3. タスクトレイのアイコンを右クリックして操作します。

起動時は3種類の抑止機能がすべて有効です。終了すると抑止を解除します。設定の切り替えは次回起動時に引き継がれません。Windowsログイン時の自動起動設定だけは保存されます。

画像を表示する場合は、EXEと同じフォルダに `Screen0.png` などを用意し、`Scroll Lock` で表示、`Esc` で閉じます。画像は配布ZIPに同梱していません。

- [操作マニュアル](Documents/操作マニュアル.md)
- [利用条件](Documents/利用条件.md)
- [公式ダウンロード先](https://github.com/belmor-s/NZ_OpsKeeper-release/releases)

手動のスリープや画面ロックを防ぐものではありません。他のアプリの在席表示の維持も保証しません。

© 2026 脳挫傷
