---
title: "Chats (photo + typing fork)"
date_added: 2026-12-04
repo: "https://github.com/wsturgiss/chats"
download: "https://github.com/wsturgiss/chats/releases"
author: "wsturgiss"
author_url: "https://github.com/wsturgiss"
category: "Communication"
light_sdk: true
images:
  - "A.png"
  - "B.png"
  - "C.png"
  - "D.png"
description: "A fork of fenleon's Chats that adds photo sending, an incoming typing indicator, and a chat-list refresh indicator."
---

A fork of [fenleon/chats](https://awesome-light.garado.dev/apps/fenleon_chats), the Matrix-based messaging tool for the Light Phone III. Everything in Chats is still here. This fork adds:

## Features
- **Photo sending**: Pick a photo from a Light-style photo list and send it into a thread. If a send fails, tap the photo to retry, or discard it from the outbox.
- **Typing indicator**: See when the other person is typing in the thread you have open. It only runs while the tool is in the foreground.
- **List refresh indicator**: The chat list shows when it's updating, so you know whether you're looking at the latest messages.

## Install notes
- This build uses the same package name and the same LightSDK Dev signing key as fenleon's Chats, so it **installs over fenleon's Chats as an update** and keeps your sign-in. Installing a later fenleon release over it works the same way, as long as that release has a higher version code.
- Screenshots have private conversations and photos blurred.
