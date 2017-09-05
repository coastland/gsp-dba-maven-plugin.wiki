## リリース方法
例）↓ 1.0.0をリリースする時

#### 1. developブランチ
    git checkout develop
    ### pom.xmlのバージョンのSNAPSHOT削除
    git commit -am "Change version, For release 1.0.0."
#### 2. masterブランチにマージ
    git checkout master
    git merge --no-ff develop -m "Merge develop, 1.0.0."
    ### コンフリクトなど発生した場合は修正。
#### 3. テスト環境でテスト実施
    ### pom.xmlでテスト用のサードパーティJDBCドライバの依存定義をコメントイン。
    ### ※JDK1.8系で実施すること。
    mvn -P all_test clean integration-test site
    ### 結果を確認。OKなら下記コマンドでテスト用に行ったJDBCドライバ修正を元に戻す。
    git reset @ --hard
#### 4. OSSRHへデプロイ
    mvn -P ossrh deploy
#### 5. プッシュ(master)
    git push
#### 6. リリース
    ### Releasesページで必要事項記入。
```
1.0.0@Target: master
```

タイトル（バージョンだけ）
```
1.0.0
```

テンプレート
```
### Bug

* ああああ。

### Improvement
* あああああ。

### New
* ああああ。

### Cautions(when Update)
* ああああ。
```

*ビルドしたjarの添付。*

#### 7. developブランチ、1.1.0-SNAPSHOTスタート
    git checkout develop
    ### pom.xmlでversionを1.1.0-SNAPSHOTに修正。
    git commit -am "1.1.0-SNAPSHOT START"
    git push