# study-C

C で小さな C コンパイラ(9cc)を書く学習リポジトリです。

## 今できること

`9cc/9cc.c` は、整数の四則演算と括弧の式を読み、アセンブリを出力します。

```bash
cd 9cc
make          # 9cc をビルド
make test     # test.sh を実行
```

```bash
./9cc "5*(9-6)" > tmp.s
cc -o tmp tmp.s
./tmp; echo $?   # 15
```

## 構成

| ファイル | 役割 |
|----------|------|
| `9cc/9cc.c` | トークナイザ・パーサ(`expr` / `mul` / `primary`)・コード生成 |
| `9cc/test.sh` | 式と期待する終了コードを並べたテスト |
| `9cc/Makefile` | ビルドとテスト |
