展示魔然在實際使用時的樣子——

（目前本頁面只有默認模式的截圖）

## Windows - 小狼毫

→ [下載小狼毫](https://rime.im/)

![20ad7cc82c9b046be5679d02a535c475](https://github.com/ksqsf/rime-moran/assets/23358293/eaaf6a26-3f90-48b1-baf6-01046e7bb62c)

## macOS - 小企鵝輸入法 (fcitx5-macos，通過 Rime 插件)

→ [下載小企鵝輸入法](https://fcitx-contrib.github.io/)

<img width="478" alt="image" src="https://github.com/user-attachments/assets/9ab4d5f5-e337-4aaa-b81a-02a1a9e71ef2">

## macOS - 鼠鬚管

→ [下載鼠鬚管](https://rime.im/)

<img width="466" alt="image" src="https://github.com/ksqsf/rime-moran/assets/23358293/f8748311-520a-43a5-bb0c-98ef27f624a7">

## Android - 同文輸入法

→ [下載同文輸入法](https://f-droid.org/packages/com.osfans.trime/)

![b19c89b5f9816c7b34e73c4053f9e3ed](https://github.com/ksqsf/rime-moran/assets/23358293/ebbb67b5-5b99-479c-9d32-236901275eab)

## Android - 小企鵝輸入法（fcitx5-android，通過 Rime 插件）

→ [下載小企鵝輸入法](https://fcitx5-android.github.io/)

![f2a48e22deb208f3996fce824ffd8380](https://github.com/ksqsf/rime-moran/assets/23358293/3acd41d2-04c5-41f1-8511-0c27b659eab2)

## iOS - 倉輸入法

→ [下載倉輸入法](https://apps.apple.com/cn/app/%E4%BB%93%E8%BE%93%E5%85%A5%E6%B3%95/id6446617683)

![362D46C601C20E5333DF353748FCEDAC](https://github.com/ksqsf/rime-moran/assets/23358293/9a95f947-1fce-4592-ba39-9544ea3a575b)

## Emacs

→ [emacs-rime](https://github.com/DogLooksGood/emacs-rime)

<img width="634" alt="image" src="https://github.com/ksqsf/rime-moran/assets/23358293/90d7b849-d536-414c-ad6c-a7a9c425a159">

emacs-rime 參考配置：

```lisp
(use-package rime
  :defer t
  :custom
  (default-input-method "rime")
  :init
  (defun rime-menu ()
    (interactive)
    (let ((last-input-event (aref (kbd "C-`") 0)))
      (rime-send-keybinding)))
  (defun rime-moran-trad ()
    (interactive)
    (rime-lib-set-option "simplification" nil))
  (defun rime-moran-simp ()
    (interactive)
    (rime-lib-set-option "simplification" t))

  ;; 這些按鍵在 rime 輸入法活躍時會透傳給 rime，而不被 emacs 捕獲
  (setq rime-translate-keybindings
        '("C-f" "C-b" "C-n" "C-p" "<left>" "<right>" "<up>" "<down>" "<prior>" "<next>" "<delete>"
          "C-`" "C-s" "C-k" "C-q" "C-k" "C-i")))
```