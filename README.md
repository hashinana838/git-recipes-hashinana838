# git-recipes-hashinana838

# Git Recipes

## Part A: 内部構造の探偵
### A1
- 出力: 3　
- Blob オブジェクト, Tree オブジェクト, Commit オブジェクト
### A2:
```
6c81e27b267551383e3fddb90e4244435677b980
```
### A3:
```
100644 blob dc23c006e877d0cb81465e1b415d2b69b8a6c792    README.md
```
### A4
- git log --oneline | tail -1
```
6c81e27 Initial commit
```
- git checkout 6c81e27 && cat .git/HEAD
```
M       README.md
Note: switching to '6c81e27'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

HEAD is now at 6c81e27 Initial commit
6c81e27b267551383e3fddb90e4244435677b980
```
- git checkout -b rescue && git checkout kitchen/hashinana838 && git branch -d rescue
```
Switched to a new branch 'rescue'
M       README.md
Switched to branch 'kitchen/hashinana838'
Deleted branch rescue (was 6c81e27).
```

## Part B: 散らかった料理人
- 統合前ログ:
```
5129464 (HEAD -> kitchen/hashinana838) final2
8836e4d oops
47e0f1f fix
4fdef0a aaa
18f3828 feat: add omelet recipe
```
- 統合後ログ:
```
e8e4a46 (HEAD -> kitchen/hashinana838) feat: improve curry recipe
4fdef0a aaa
18f3828 feat: add omelet recipe
24cf936 feat: add pasta recipe
```
## Part C: キッチンでコンフリクト
- コンフリクトブロック:
```
<<<<<<< HEAD
1. Curry: rice + roux (MILD)
=======
1. Curry: rice + roux (EXTRA SPICY)
>>>>>>> spicy-version
```
- 解決後グラフ:
```
*   00e22c7 (HEAD -> kitchen/hashinana838) merge: resolve curry spice conflict
|\  
| * 923fc49 (spicy-version) feat: make curry extra spicy
* | 1e51b03 feat: make curry mild
|/  
* e8e4a46 feat: improve curry recipe
* 4fdef0a aaa
* 18f3828 feat: add omelet recipe
```

## Part D: レシピを1つだけもらう
- dessert ブランチの SHA:
```
999f901 (HEAD -> dessert) feat: add cake recipe
```
- kitchen ブランチの SHA:
```
f8b0564 (HEAD -> kitchen/hashinana838) feat: add cake recipe
```
- SHAが異なる理由: 変更内容は同じでも、親コミットやコミット日時などのメタデータが異なるため、SHAが新しく再計算されるから。