# Raspberry Pi 3 SDカード修復手順（起動時に「_」だけ表示される問題）

## 症状
- Pi3が起動時に、黒画面の左上に点滅する「`_`」だけを表示して止まる
- 虹色（レインボー）画面が出ない
- 直前の状況：ThonnyでPythonを編集中 → 電源が落ちた/固まった疑い

## 原因（推定）
bootパーティション（FAT）はWindowsで正常に読める → **Linux側の本体パーティション（rootfs / ext4）が、電源断でファイルシステム破損**しているのが濃厚。
`fsck`（フォーマットではなく修復）でデータを残したまま直せる可能性が高い。

## 使う環境
- 正常動作する **Raspberry Pi 4 または 5（Raspberry Pi OS入り）**
- **USB SDカードリーダー**（壊れたSDをこれ経由でPi4/5に接続）
  - Pi本体のSDスロットは自分のOSで使用中なので、壊れたSDはUSB接続にする

---

## 手順

### ① Pi4/5を起動してターミナルを開く

### ② 壊れたSDをUSBリーダーで挿し、デバイス名を確認
```bash
lsblk
```
出力例：
```
sda           <- 壊れたSD（USB接続）
├─sda1        <- boot（FAT32、小さい方 256MB前後）
└─sda2        <- rootfs（ext4、大きい方）★これを修復
mmcblk0       <- Pi4/5自身のSD。絶対に触らない！
```

> ⚠️ **`mmcblk0` はPi本体のOS。絶対に触らない。**
> 修復対象はUSB側の `sda`（環境により `sdb` のことも）。サイズで見分ける。

### ③ 自動マウントされていたら外す
```bash
sudo umount /dev/sda1
sudo umount /dev/sda2
```
（"not mounted" と出てもOK、無視して進む）

### ④ ext4（rootfs）を修復 ★最重要
```bash
sudo fsck -y /dev/sda2
```
- `-y` = 修復確認に全部自動でYes
- エラーがずらずら出て修正されていくのが正常

### ⑤ boot（FAT）側もチェック
```bash
sudo fsck.vfat -a /dev/sda1
```

### ⑥ 安全に取り外す
```bash
sync
```
実行後にUSBリーダーを抜き、**元のPi3に戻して起動テスト**。

---

## 結果パターン
- **fsckで修正された → Pi3が正常起動** → 完全復活 🎉
- **fsckは通ったが起動しない** → rootfsの重要部分が破損。→ データ救出に切替
- **fsckが失敗（superblock読めない等）** → 重度破損。→ データ救出に切替

---

## データ救出（修復前にやる安全策 / 修復失敗時）
Pythonコードなどを先に吸い出しておく。Pi4/5に壊れたSDを挿した状態で：
```bash
sudo mkdir -p /mnt/old
sudo mount /dev/sda2 /mnt/old
ls /mnt/old/home/          # ユーザーデータは /mnt/old/home/pi/ に多い
```
見えたら必要なファイルを普通にコピー。

---

## Windows側でできる安全な作業（参考）
- bootパーティション（FAT）の軽い修復（非破壊）：
  ```
  chkdsk E: /f
  ```
  （`E:` はSDのドライブレターに置き換え）
- bootパーティションの中身をPCにコピーしてバックアップ
- Windowsが「フォーマットしますか？」と出ても **絶対に押さない**（データが消える）
