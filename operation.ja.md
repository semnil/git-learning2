# ブランチの練習

[English](operation.md)

空の練習用リポジトリだけで実行する。現在のブランチは `master`、`origin` は自分専用の空のリモートを指すことを確認する。

1. 最初の1行を書いた `operation.md` を作る。

   ```sh
   printf "start\n" > operation.md
   ```

2. 最初のコミットを練習用リポジトリに送る。

   ```sh
   git add operation.md
   git commit -m "add operation.md"
   git push origin master
   ```

3. 同じコミットから3本のブランチを作る。

   ```sh
   git branch staging
   git branch op1
   git branch op2
   ```

4. `staging` を送る。

   ```sh
   git push origin staging:staging
   ```

5. `op1` に切り替える。

   ```sh
   git checkout op1
   ```

6. 1行加えてコミットし、`op1` を送る。

   ```sh
   printf "op1\n" >> operation.md
   git add operation.md
   git commit -m "add op1 to operation.md"
   git push origin op1
   ```

7. `op2` に切り替える。

   ```sh
   git checkout op2
   ```

8. 1行加えてコミットし、`op2` を送る。

   ```sh
   printf "op2\n" >> operation.md
   git add operation.md
   git commit -m "add op2 to operation.md"
   git push origin op2
   ```
