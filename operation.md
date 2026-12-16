# Practice with branches

[日本語](operation.ja.md)

Use an empty practice repository on `master` with `origin` pointing to your own empty practice remote. Do not run these commands in this checkout.

1. Create `operation.md` with an initial line.

   ```sh
   printf "start\n" > operation.md
   ```

2. Publish the initial commit.

   ```sh
   git add operation.md
   git commit -m "add operation.md"
   git push origin master
   ```

3. Create the three branches at that commit.

   ```sh
   git branch staging
   git branch op1
   git branch op2
   ```

4. Publish `staging`.

   ```sh
   git push origin staging:staging
   ```

5. Switch to `op1`.

   ```sh
   git checkout op1
   ```

6. Append a line, commit it and publish `op1`.

   ```sh
   printf "op1\n" >> operation.md
   git add operation.md
   git commit -m "add op1 to operation.md"
   git push origin op1
   ```

7. Switch to `op2`.

   ```sh
   git checkout op2
   ```

8. Append a line, commit it and publish `op2`.

   ```sh
   printf "op2\n" >> operation.md
   git add operation.md
   git commit -m "add op2 to operation.md"
   git push origin op2
   ```
