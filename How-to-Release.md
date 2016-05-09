## リリース方法
例）↓ 1.0.0をリリースする時

#### 1. developブランチのpom.xmlのバージョンからSNAPSHOTを消す。
    git checkout develop
    ### pom.xmlのバージョンのSNAPSHOT削除
    git commit -am "1.0.0リリース作業"
#### 2. masterブランチにマージ
    git checkout master
    git merge --no-ff develop -m "1.0.0 リリース"
    ### コンフリクトなど発生した場合は修正。
#### 3. テスト環境でテスト実施
    ### pom.xmlでテスト用のサードパーティJDBCドライバの依存定義をコメントイン。
    mvn -P all_test clean integration-test site
    ### 結果確認
    git reset @ --hard
#### 4. プッシュ
    git push
#### 5. リリース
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

#### 6. developブランチのバージョンアップ
    git checkout develop
    ### pom.xmlのバージョンを一つ上げる＋ 「-SNAPSHOT」付与。
    git commit -am "1.0.1-SNAPSHOT START"
    git push