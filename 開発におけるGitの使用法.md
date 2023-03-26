# ブランチについて
複数人開発を行う場合は, 以下の規則に従ってブランチを分けて開発し, プルリクでdevブランチにマージする.

* feature/<feature名>: 機能ごとに分けたブランチ. 量産系の各スキル, 新要素系の実装などの粒度でfeatureを切る.  
* develop: 開発ブランチ. ここからfeatureブランチを作成/マージを行う.  
* main: メインブランチ. developからmainブランチにマージする. 安定バージョンはここに. サーバーを公開するまではあまり意味がない.  

mincra-debug-serverの場合,   
* main -> paper-1.19.3  
* develop -> paper-1.19.3/develop  
* feature/<feature名> -> paper-1.19.3/feature/<feature名>  

とする.  

## ブランチの分け方備忘録
`git branch <ブランチ名>`
`git branch checkout <ブランチ名>`

# コミットメッセージについて
コミットメッセージのprefixに [ADD], [Modify], [Fix], [Remove], [Refactor] などを付ける. これ以外のprefixを使用しても可.  
メッセージは日本語.  