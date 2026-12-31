
[torabo-tsuki LP](https://github.com/sekigon-gonnoc/torabo-tsuki-lp)用のZMKファームウェア

* _centralがついているuf2をトラックボールがついている方に、_peripheralを反対側に書き込んでください
* キーマップはkeymap-editorおよびzmk-studioで編集できます

ハードウェア、入力経路、Dynamic Settingsのsnippet構成は
[snippets/README.md](snippets/README.md)を参照してください。

## このフォークの構成（nemu-link + 高分解能ダイヤル）

- M サイズ、左に高分解能ダイヤル、右にトラックボール。設定は [nemu-link Studio](https://nemu-link-studio.pages.dev/) で行う
- 起動時は BLE。layer 3（右親指 Enter 長押し）の左 Alt の位置で BLE / 2.4GHz を切り替える（`&nl_mode 2`）
- ダイヤルの押し込みは B の右隣（キー位置 30）
- ダイヤル構成では `keymap-sensors` の先頭をダイヤルにしている（`zmk-driver-hires-dial` の動的割り当てが番号 0 固定のため）
- 既定の物理配列は L。Studio で M に切り替えて使う
