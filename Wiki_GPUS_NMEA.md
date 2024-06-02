# GPSのNMEAプロトコル(フォーマット)

## 主な種類

| フォーマット名 | 取得情報 |
| :-- | :-- |
| GLL | 位置情報と測位時刻 |
| GSA | 測位状態 |
| RMC | 速度, 進行方向, 位置情報, 測位時刻, etc... |
| VTG | 進行方向, 速度 |
| ZDA | 現在時刻 |
| GGA | 測位時刻, 位置情報 |

## miniconライブラリ

### インストール
+ `sudo apt install minicon`

### ターミナルでの測位確認
+ `sudo minicon -D /dev/serial0 -b 9600`
+ デバイスのパスとボーレートはGPS側と合わせる必要がある

