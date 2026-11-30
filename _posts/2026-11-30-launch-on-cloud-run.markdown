---
layout: post
title:  "earthquake-map、cutup-machine、oulipo-s-7をCloud Runで公開しました"
date:   2026-11-30 18:00:00 +0900
categories: update
---
これまでソースコードだけを公開していた3つのWebアプリを、Google Cloud Runで公開しました。
ブラウザから、そのまま試すことができます。

- [earthquake-map](https://earthquake-map-36340410645.asia-northeast1.run.app/)
  - 2026年以降に日本国内で発生した最大震度5弱以上の地震を、インタラクティブな日本地図の上に表示します。
- [cutup-machine](https://cutup-machine-974962552903.asia-northeast1.run.app/)
  - 複数の文章をカットアップ技法(形態素解析で分解し、マルコフ連鎖で単語単位に再構成)で組み合わせ、新しい文章を作ります。
- [oulipo-s-7](https://s7-maker-587760694432.asia-northeast1.run.app/)
  - ウリポ(OuLiPo、潜在文学工房)の言葉遊び「S+7」を日本語の文章で試せます。文章中の名詞を、日本語WordNetの辞書でN個先の名詞に置き換えます。

ソースコードは、それぞれのGitHubリポジトリ([earthquake-map](https://github.com/tariki/earthquake-map)、[cutup-machine](https://github.com/tariki/cutup-machine)、[oulipo-s-7](https://github.com/tariki/oulipo-s-7))をご覧ください。
