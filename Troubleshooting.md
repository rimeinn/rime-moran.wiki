# 安裝

## Android

→ [同文輸入法](https://f-droid.org/packages/com.osfans.trime/)

同文輸入法默認不攜帶任何方案和必須的文件，因此需要做一定的處理才能正常安裝：

1. 使用 F-droid 上的最新版本的同文輸入法（Google Play 和 酷安 版本均過時！）
2. 複製粘貼 [rime-prelude](https://github.com/rime/rime-prelude) 中的 key_bindings.yaml 和 punctuation.yaml，否則無法正常部署
3. （1.2 版本以前）手動刪除 default.yaml 中的 `- luna_pinyin` 一行。
