# kmuto ワークフロー覚え書き

## GitHubリリース
- lib/pandoc2review.rb の opts.version を更新
- pandoc2review.gemspec の spec.version を更新
- Changelogに記入
- ひととおりコミット、PR、マージ
- git tag -a vX.X.X -m "Version X.X.X"
- git push origin vX.X.X
- GitHubのプロジェクトでReleasesをクリック
- Draft a new releaseをクリック
- tagを選び、「Version X.X.X」を入れ、リリースノートを記入
- リリース!

## RubyGemsリリース
- rake clean
- rake build
- rake release (最初はgem push pkg/pandoc2review-X.X.X.gem が必要。そのあとは~/.gem/credentialsができる)

MFAはgemコマンドバージョンが古いとダメ。