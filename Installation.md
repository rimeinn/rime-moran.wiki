⚠️ 本頁面所提供的信息可能不是最新的，請依據頁面更新時間和自身情況進行判斷。

本品可直接於以下 Rime 發行版上全功能使用：

+ macOS: 鼠鬚管 0.18+
+ Windows: 小狼毫 nightly（目前尚未有足夠新的發佈版; 目前的0.15版本無法正常使用輔篩方案）
+ Android: 同文 3.2.17 及以上，最新 F-droid 及 GitHub 發佈版
+ Android: 小企鵝輸入法，F5A-Updater 最新版
+ iOS: 倉輸入法，最新商店版

本品可在 Linux 上使用。您需要確認安裝了以下軟件包版本：

- librime >= 1.8.5
- [librime-lua](https://github.com/hchunhui/librime-lua) >= 2023 年 8 月版本
- [librime-octagram](https://github.com/lotem/librime-octagram) （可選；建議安裝）

以下 Linux 發行版被認爲是與本品兼容的：

| 發行版 | 最低兼容的發佈版本 | 需要額外安裝 |
|-------|--------------|-------------|
| AOSC OS | (滾動更新) | 無 |
| Arch Linux | (滾動更新) | 無 |
| Debian | 13 "trixie" | `librime-plugin-lua`, `librime-plugin-octagram ` |
| openSUSE | Tumbleweed | `librime-lua` |
| Ubuntu | 24.04 | `librime-plugin-lua`， `librime-plugin-octagram` |
| Fedora | = 40 | `librime-lua` (需 Fedora Copr [pwu/librime](https://copr.fedorainfracloud.org/coprs/pwu/librime/)） |
| Fedora | > 40 | `librime-lua` |

以下 Linux 發行版因爲缺少關鍵組件，只能使用 `moran_sentence` 和 `moran_fixed` 方案。

| 發行版 | 原因 |
|--------|-----|
| Fedora < 40 | 缺少 `librime-lua` |

Fedora 上編譯的參考步驟：
```bash
sudo dnf install ibus-rime  # 或 fcitx-rime 或 fcitx5-rime
sudo dnf builddep librime
git clone https://github.com/rime/librime.git --depth=1
cd librime
./install-plugins.sh hchunhui/librime-lua
cmake . -Bbuild -DCMAKE_INSTALL_PREFIX=/usr  -DCMAKE_BUILD_TYPE=Release -DBUILD_MERGED_PLUGINS=OFF -DENABLE_EXTERNAL_PLUGINS=ON
cd build
make
sudo make install
```