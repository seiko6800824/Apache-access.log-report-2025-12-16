# A4要約：Apache access.log 一次切り分け（4xx）

- 日付: 2025-12-16
- 対象: Ubuntu Server（VirtualBox）/ Apache2
- 目的: **「異常を定義 → 抽出 → 集計 → 判断」** をコマンドで実施し、未知IP由来の4xx有無を判定する。

---

## 結論（判断）
本日の 4xx（401/404）は **すべて自分の操作（演習）およびブラウザ由来**。  
自IP群（`192.168.56.1 / 127.0.0.1 / 192.168.56.101`）を除外すると 4xx は残らず、**未知IP由来の異常兆候は検出されなかった**。

---

## 観測（要点）
- ステータス概況（当日）: **404: 6件 / 401: 3件 / 200: 4件**
- 404 上位パス:
  - `/favicon.ico`（ブラウザ自動取得のノイズ）: 4件
  - `/aaaaaaa`（存在しないパス指定＝演習）: 2件
- 401 上位パス:
  - `/secret401` / `/secret401/`（Basic認証テスト＝演習）: 合計5件（末尾`/`差分あり）

---

## 根拠（再現可能なコマンド）
```bash
TODAY="$(date '+%d/%b/%Y')"
ACCESS="/var/log/apache2/access.log"

# 1) 当日のステータス集計
sudo grep "$TODAY" "$ACCESS" | awk '{print $9}' | sort | uniq -c | sort -nr | head -n 20

# 2) 404 パス上位
sudo grep "$TODAY" "$ACCESS" | awk '$9==404{print $7}' | sort | uniq -c | sort -nr | head -n 20

# 3) 401 パス上位
sudo grep "$TODAY" "$ACCESS" | awk '$9==401{print $7}' | sort | uniq -c | sort -nr | head -n 20

# 4) 自IP群除外（未知IP由来の4xxのみ抽出）
MYHOSTIP="192.168.56.1"
MYLOOP="127.0.0.1"
MYGUEST="192.168.56.101"

sudo grep "$TODAY" "$ACCESS" | awk -v a="$MYHOSTIP" -v b="$MYLOOP" -v c="$MYGUEST"   '$1!=a && $1!=b && $1!=c && $9+0>=400 {print}' | tail -n 50
```

---

## 判断理由（短文）
- 4xx の送信元IPは **自分の3系統**（ホストPC/ループバック/ゲストIP）で説明可能。
- 自IP群除外後に **4xxが残存しない**ため、探索・スキャン等の「未知IP由来」兆候は無し。

---

## 次回アクション（同じ型で拡張）
- **5xx（サーバ側異常）**: 抽出条件を `'$9+0>=500'` に変更して同様に判定。
- 未知IPが出た場合: 「IP×パス上位」「時間帯」「User-Agent」で深掘りし、必要なら fail2ban 等の対策検討。

---

## ポートフォリオ用一文
「Apache access.log を `grep/awk/sort/uniq` で当日抽出・集計し、送信元IPを自IP群で除外することで、4xxを“自分由来”と“未知IP由来”に切り分ける一次解析を実施。未知IP由来の4xxは残らず、異常兆候なしと判断した。」
