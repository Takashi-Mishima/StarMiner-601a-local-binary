# StarMiner-601a-local-binary

# StarMiner 601a (12V) Local Edition Prebuilt Binaries (`V1.0.1-rc.17-local.3`)

Ustarminer **StarMiner 601a (12V版 Bitaxe Gamma クローン)** 向けの、クラウド通信機能を排除した完全ローカル動作版（`601a-local` ブランチ / `V1.0.1-rc.17-local.3`）のビルド済みバイナリおよび初期設定ファイルです。

Prebuilt firmware binaries and factory-test-bypassed NVS configuration for **Ustarminer 601a (12V Bitaxe Gamma variant)**, compiled from the `601a-local` branch (`V1.0.1-rc.17-local.3`) without manufacturer cloud dependencies.

---

## ⚠️ 安全上の重要な注意 / Safety Warning

* **12V入力基板（`601a`）専用です / For 12V `601a` Boards Only:**
  * 本ファームウェアは `CONFIG_BOARD_POWER_INPUT_ADC_DETECT_ENABLED=y` および BLE 機能を有効化してビルドしており、基板のハードウェア自動判別（ADC）により入力電圧を検出します。
  * **通常の 5V版 Bitaxe Gamma（`601` / `602`）には絶対に 12V 電源を接続しないでください**（基板焼損の原因になります）。
  * *Never connect a 12V power supply to a standard 5V Bitaxe Gamma (`601` / `602`). Use at your own risk.*

---

## 📦 配布ファイル（Releases） / Included Files

リポジトリの **[Releases](../../releases)** から以下の3ファイルをダウンロードしてください。

1. **`star-miner-601a-local-v3.bin`** (16MB)
   * USB経由で書き込む工場出荷フルイメージ（Bootloader + Partition Table + App + Web UI 結合済み）。
   * *Merged 16MB factory image for initial USB flashing.*
2. **`star-miner-601a-local-v3-ota.bin`** (~2.3MB)
   * ローカル版導入後、ブラウザ管理画面（AxeOS）の「Update」メニューからアップロードできる単体アップデート用バイナリ。
   * *Standalone app binary for Web UI OTA updates.*
3. **`config-601a-perfect.cvs`**
   * `boardversion=601a` を維持したまま、工場ライン検査待ち（`wait_signal`）を解除（`selftest=0`, `ft2_finished=1`, `ft2_success=1`）した NVS 初期設定ファイル。
   * *Pre-configured NVS CSV with `boardversion=601a` and factory test bypass (`wait_signal` skipped).*

---

## 🚀 書き込み手順 / Flashing Instructions

### 1. 初回導入（USB経由 / Initial USB Flash）
※`601a` 基板は USB 給電だけではマイコンに通電しない設計のため、**12V DC電源を接続したまま** PC と USB-C ケーブルで接続してください。  
*(Note: Keep the 12V DC power supply connected while flashing via USB, as the `601a` board does not power the ESP32-S3 from USB alone.)*

#### 方法A：`bitaxetool` を使う場合（推奨 / Recommended）
ファームウェア本体と NVS 設定を1コマンドで同時に書き込みます。
```bash
pip install bitaxetool
bitaxetool --config config-601a-perfect.cvs --firmware star-miner-601a-local-v3.bin
```

#### 方法B：ブラウザ（Espressif ESP Web Tool）を使う場合
1. Chrome または Edge で [Espressif ESP Web Tool](https://github.io) を開きます。
2. Flash Address **`0x0`** に **`star-miner-601a-local-v3.bin`** を指定して `Program` を実行します（必要に応じて `bitaxetool --config config-601a-perfect.cvs` で設定を書き込みます）。

### 2. 起動後の初期設定 / Initial Setup
1. 書き込み完了後、USBケーブルを抜いて再起動します。
2. Wi-Fiアクセスポイント（`Bitaxe_XXXX` / `StarMiner_XXXX`）または画面のQRコードから接続し、`http://192.168.4.1` を開きます。
3. ご自宅の **2.4GHz帯 Wi-Fi** とマイニングプール情報を入力し、`Save` → `Restart` を実行します。
4. Dashboard の `Input Voltage` が **`12.2 V`** 前後で正常認識されていることを確認してください。

---

## 🔧 ビルド仕様 / Build Configuration

* **Source Repository:** [ustarminer/StarMiner](https://github.com) (Branch: `601a-local`, Tag: `V1.0.1-rc.17-local.3`)
* **ESP-IDF Version:** `release/v5.5` (Target: `esp32s3`)
* **Added `sdkconfig.defaults` flags:**
  * `CONFIG_BOARD_POWER_INPUT_ADC_DETECT_ENABLED=y` (Enables hardware/ADC input voltage detection for 12V `601a`)
  * `CONFIG_BT_ENABLED=y`, `CONFIG_BT_BLUEDROID_ENABLED=y`, `CONFIG_BT_BLE_ENABLED=y`, `CONFIG_BT_GATTS_ENABLE=y`, `CONFIG_BT_BLE_42_FEATURES_SUPPORTED=y`

---

## 📄 ライセンス / License

本バイナリは元のソースコード（[ustarminer/StarMiner](https://github.com) および [bitaxeorg/ESP-Miner](https://github.com)）のライセンスに基づき、**GNU General Public License v3.0 (GPL-3.0)** のもとで公開されています。
