---
layout: post
title:  "javascript-gauntletの4人協力プレイ化事例のドキュメントを公開しました"
date:   2026-12-17 21:30:00 +0900
categories: update
---
ドキュメント「[javascript-gauntlet を AI だけで4人協力プレイ化した](/docs/2026-12-17-gauntlet-implementation/)」を公開しました。

先日公開した[javascript-gauntlet](https://github.com/tariki/javascript-gauntlet)のマルチプレイ対応は、Claude Codeを使った仕様駆動開発で実装しました。1人用だった既存のゲームを、コードも設計もAIが書いて、5日間で最大4人の協力プレイに対応させました。
このドキュメントでは、次の内容を紹介しています。

- 壁打ちから設計書、機能ごとの実装までの進め方と、その中での人間の役割
- 元のゲーム性を壊さずに改造するために、AIが立てた設計方針
- オンライン協力プレイの仕組み（ホストだけがゲームを計算する同期方式、通信の中身、遅延への対処、中継サーバーの守り）
- 振り返り（AIがこなせたことと、人間に残ったこと）

新規アプリの開発に仕様駆動開発を使った事例は、以前のドキュメント「[仕様駆動開発をClaude Codeで試してみた](/docs/2026-09-26-spec-driven-development/)」をご覧ください。
