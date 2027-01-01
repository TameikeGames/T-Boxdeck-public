# T-boxdeck

Windows 10・11（64ビット）用のリアルタイム音声加工・録音アプリです。

**[v0.3.1 Windows x64 ポータブル版をダウンロード](https://github.com/TameikeGames/T-Boxdeck-public/raw/refs/tags/v0.3.1/T-boxdeck-0.3.1-Windows-x64.zip)** ・ [SHA-256](https://github.com/TameikeGames/T-Boxdeck-public/raw/refs/tags/v0.3.1/T-boxdeck-0.3.1-Windows-x64.zip.sha256)

1. 前のバージョンを終了し、ZIPを新しいフォルダーに「すべて展開」します。
2. DLLと同じフォルダーにある `t-boxdeck.exe` を起動します。インストールは不要です。
3. ヘッドホンの音量を下げ「おためし音声」で確認してください。Discord・OBSへの送信は「かんたん設定」で案内します。別途仮想オーディオデバイスが必要です。

Microsoft Edge WebView2 Runtime が必要です。Windowsコード署名はありません。警告が表示された場合は保護機能を無効にせず、配布元を確認してください。

## v0.3.1 の変更点

- 配信ロックと緊急全消音を追加。全消音を解除しても声はミュートのままです。
- 録音をディスクに順次保存し、中断した録音のWAV復旧に対応しました。
- 音声欠落の表示、声と効果音の合計音量の制御、任意の声の特徴保存を追加しました。

録音中は端末に一時ファイルを作ります。異常終了時はデータが残る場合があります。本人音声抽出は実験機能です。声の特徴の保存は初期オフで、有効時は端末内に暗号化せず保存します。詳細は同梱の README-JA.txt をご覧ください。

[旧版 v0.2.2（インストーラー）](https://github.com/TameikeGames/T-Boxdeck-public/releases/tag/v0.2.2)
