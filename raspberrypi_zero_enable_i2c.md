# RaspberyPi Zero WでI2Cを使う方法

## RaspberryPi Zero WでのI2Cについて

RaspberryPiのI2Cはデフォルトで無効になっているため、有効にする必要がある。

## 手順

以下のコマンドを実行し、設定画面を開く。<br>
```
$ sudo raspi-config
```

`3 Interface Options`を選択<br>
`P5 I2C`を選択<br>
`Would you like the ARM I2C interface to be enabled?`と聞かれるので`Yes`を選択<br>
`The ARM I2C interface is enabled`と表示されるので`OK`で終了<br>

以下のコマンドで再起動する。<br>
```
$ sudo shutdown -r now
```
