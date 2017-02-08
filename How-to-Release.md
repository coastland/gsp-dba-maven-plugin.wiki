## リリース方法
例）↓ 1.0.0をリリースする時

#### 1. developブランチ
    git checkout develop
#### 2. masterブランチにマージ
    git checkout master
    git merge --no-ff develop -m "merge 1.0.0-SNAPSHOT"
    ### コンフリクトなど発生した場合は修正。
    ### pom.xmlのバージョンのSNAPSHOT削除
    git commit -am "1.0.0リリース"
#### 3. テスト環境でテスト実施
    ### pom.xmlでテスト用のサードパーティJDBCドライバの依存定義をコメントイン。
    ### ※JDK1.7.0_79で実施。
    mvn -P all_test clean integration-test site
    ### 結果確認
    git reset @ --hard
#### 4. OSSRHへデプロイ
    mvn -P ossrh deploy
#### 5. プッシュ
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

#### 7. developブランチのバージョンアップ
    git checkout develop
    ### pom.xmlのバージョンを一つ上げる＋ 「-SNAPSHOT」付与。
    git commit -am "1.0.1-SNAPSHOT START"
    git push