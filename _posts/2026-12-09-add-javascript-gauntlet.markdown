---
layout: post
title:  "javascript-gauntletを公開しました"
date:   2026-12-09 22:00:00 +0900
categories: update
---
プロジェクトリストに[javascript-gauntlet](https://github.com/tariki/javascript-gauntlet)を追加しました。

javascript-gauntletは、Jake Gordon氏が開発したHTML5製のGauntlet風ゲーム([オリジナル](https://github.com/jakesgordon/javascript-gauntlet))をフォークし、マルチプレイに対応させたものです。オリジナルは1人用でしたが、最大4人で一緒に遊べるようにしました。

- 1台のPCでのマルチプレイ
  - 同じキーボードで2人、ゲームパッドを使うと最大4人で遊べます。
- オンラインでの協力プレイ
  - 小さなWebSocketリレーサーバーを経由して、最大4人で遊べます。ホストが作ったルームに、ルームコードか招待URLで参加します。アカウントは必要ありません。
- 協力プレイ向けのルール
  - チームで共有する残機、画面に全員が収まるカメラ、全員分のスコアボードなどを追加しました。

ソースコードと遊び方は[GitHubリポジトリ](https://github.com/tariki/javascript-gauntlet)をご覧ください。
