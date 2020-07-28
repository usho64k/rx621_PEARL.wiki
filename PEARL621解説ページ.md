<!DOCTYPE>
<html lang="ja">
<head>
<meta charset="UTF-8">
<link rel="stylesheet" type="text/css" href="https://usho64k.github.io/csscommon/borderStyle.css">
</head>
<body>
<div class="global_border">
  ↓PEARL621の解説ページを管理人のgithub pagesで作ってみたので、よろしければご覧ください。↓<br>
  <a href="https://usho64k.github.io/workspace/PEARL621/PEARL621.html"> PEARL621解説 </a>
</div>
<h2>ざっくりした使い方</h2>
1．使いたいプロジェクトのソースフォルダにこいつをダウンロードします。<br>
<i>git clone https://github.com/usho64k/rx621_PEARL.git</i> <br>
<br>
2．タイマ割り込みを作り、「OsTmrInterrupt()」を配置します。<br>
タイマ系の動作を行うには必要です。<br>
<br>
3．main関数にpearl621.hにあるpearl621_init()を呼びます。<br>
<br>
4．タスクを登録していきます。
関数配列群のことを「タスク」と呼んでいます。RTOSのそれとは全然違いますが…。<br>
init()関数後に、OSが扱う関数配列群「タスク」を、登録していきます。<br>
これは「createTask」関数で可能です。<br>
<br>
5．次にタスクで動作させる関数を、動作順に登録していきます。<br>
作ったタスクに「setTaskFunc」で関数を登録していきます。<br>
<br>
6．ここまでの準備が出来たら「startTask」でタスク動作を開始します。
OSは動いているタスクとして認識することができます。<br>
<br>
7．main関数の最後に「tskMainLoop」を配置します。<br>
この関数は中身が無限ループですので、(変な実装しなければ)抜けることはありません。<br>
内部では、次に動くタスクを判定し、判定で次回実行タスク列で若い順に実行します。<br>
<br>
その後、必要なタスクと関数を宣言していきます。基本的な動きは上のリンクに書いてあるので参考にしてください。<br>
</body>
</html>