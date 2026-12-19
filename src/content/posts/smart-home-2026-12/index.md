---
title: 再構成した我が家のスマートホーム構成(2026年12月版)
published: 2026-12-20
description: "2026年12月時点の自宅スマートホーム構成の備忘録です。"
image: ""
tags: ["Home Assistant", "Matter", "Thread", "スマートホーム"]
category: "Tech"
draft: false
lang: "ja"
---

![再構成した我が家のスマートホーム構成(2026年12月版)](./smart-home-stack-diagram.png)

## 基盤とネットワーク

Proxmox VE（ブリッジは`multicast_snooping=0`）上のHome Assistant OS VMで、Home Assistant Core `2026.11.2`・Matter Server `9.3.0`・Matterbridge `2026.11.2`・OpenThread Border Router `3.5.0`を稼働させています。IoT機器はVLAN110へ分離し、OpenWrtルーターにThreadのOMR `/64` 向けIPv6静的ルート（`route6`）を追加しました。各ホストのログ確認や設定編集はSSH経由でCoding Agentから行います。

## ThreadとBLEプロキシ

Thread無線部にはZephyr `v4.1.0`のOpenThread RCPを書き込んだnRF52840 SuperMiniを使い、USBパススルーでHAOS VMへ渡してChannel 25で動かしています。BLEコミッショニングが必要なThread機器を追加するときだけ、Raspberry Pi 3B上でMatter Serverの`--ble-proxy`向けクライアントを起動する構成です。

## デバイスと連携の切り分け

ネイティブMatter機器の7ノード（Tapo H200、CANDY HOUSE Hub 3、IKEA GRILLPLATS 2台、IKEA BILRESA 3台）はマルチアドミンでHome Assistant・Apple Home・Alexaへ直接参加させています。Matter非対応の8デバイス（照明3箇所、エアコン、サウンドバー、温湿度計、電気毛布のTP-Link HS105、郵便受け開閉センサーのAlexa連携）だけをMatterbridgeから公開しました。クラウドスキルはMatterで映像を扱えない玄関カメラ用のTapoだけ残しています。

## オートメーション

外出・帰宅時の照明と暖房の連動、洗濯機用GRILLPLATSの消費電力（20W以上30秒のあと1W未満2分）による完了通知（iPhoneと在宅時Alexa）、BILRESA 3台による鍵・照明・モニター操作をHome Assistantで動かしています。
