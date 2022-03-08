## 背景
- GitHubの使用経験が少ない人にとって修正を反映させるまでの流れがわかりづらい状況がある
- 事故をなるべく減らすためにも、記事を作成してかつGitHubの知識を知識を付けられるようになってほしい


## 大まかな流れ
1. リモートリポジトリであるrecursion-team-o/typing-gameから修正を取得
1. originへ取得してきた修正を反映
1. ブランチを切る
1. 作業を行う
1. add & commit
1. originへpush
1. (Issueでやるべきタスクが全て終わったら)PRの作成
1. developの本番環境が問題なく動作していることを確認
1. Approveをもらう
1. マージ
1. 自分のリモートリポジトリのブランチを削除
1. PRがcloseされていることの確認


## 手順

1. リモートリポジトリであるrecursion-team-o/typing-gameから修正を取得
<img width="1918" alt="スクリーンショット 2022-03-06 19 30 21" src="https://user-images.githubusercontent.com/46068674/156919886-2a25708b-fefe-49de-8fdc-5c27aa02e28b.png">

手順
```
git pull upstream develop
```
---

2. originに取得してきた修正を反映

手順
コマンド(作業ブランチによってはoriginとmasterがなくてもOK)
```
git push [origin] [master]
```

---

3. ブランチを切る

手順
- ブランチ名は自分がわかれば問題ありません。 好きにつけてください
```
// issue番号が16でドキュメントの作成作業をする場合
git switch -c issue16_create_document
```

---

4. 作業を行う
- 現在行っているタスクでやるべきコード変更などを行う
<img width="1918" alt="スクリーンショット 2022-03-06 19 30 56" src="https://user-images.githubusercontent.com/46068674/156919883-1e9ad81d-f739-4a27-80de-6cbba1332d8d.png">

手順
```
コード変更などを行う
```
---

5. add & commit
- 変更を適切に分けてcommitを行います
- 1つのPRに1commitなどのような制限はありません
<img width="1918" alt="スクリーンショット 2022-03-06 19 31 16" src="https://user-images.githubusercontent.com/46068674/156919878-e8a0b760-4d2f-4121-aeda-225f67b88d8e.png">

手順
```
git add [必要に応じてオプションを指定する]
git commit -m '#[issue番号] [コミットメッセージ]'
```

---

6. originへpush
- 自身が管理しているリモートリポジトリへpush
- resetなどを行っているとrejectされることがあります
  - リモートリポジトリのmasterをrebaseしましょう
  - 可能な限りforce pushは避けましょう
  - 参考記事: [マンガでわかるGit 11話「強制プッシュするとどうなるの？プッシュできないときはどうすべき？」](https://next.rikunabi.com/journal/20180209_t12_iq/)
<img width="1918" alt="スクリーンショット 2022-03-06 19 31 33" src="https://user-images.githubusercontent.com/46068674/156919876-847ca5fd-2b1e-40fa-88fa-9f388b201ec8.png">

手順
```
git push origin [branch_name]
or
git push -u origin [branch_name]
```

---

7. (Issueでやるべきタスクが全て終わったら)PRの作成

- `base:`が**develop**になっていることを確認
  - Pull requestsからPRを作成する際にbaseがmasterになっていることがあります
<img width="1918" alt="スクリーンショット 2022-03-06 19 32 14" src="https://user-images.githubusercontent.com/46068674/156919874-4e40ce22-ddbc-4185-ad65-2e65de784e8a.png">

---

- Create pull requestした直後
<img width="1918" alt="スクリーンショット 2022-03-06 19 32 26" src="https://user-images.githubusercontent.com/46068674/156919887-fbbd282a-61ac-4944-93a0-e7a8003cb08f.png">

---

- 「Create pull request」にチェックマークが付いていることを確認
  - ドラフトのPRを作成したい場合は、下の「Create draft pull request」にチェックマークが付いていることを確認
<img width="1918" alt="スクリーンショット 2022-03-06 19 33 10" src="https://user-images.githubusercontent.com/46068674/156919885-39fbec33-6d5c-453c-ad45-f6ab3d3727ad.png">

---

- CIが走っておりマージができない状態
  - このCIはホスティングサービスとして今回使用しているNetlifyが勝手に行ってくれているものです
    - [CI/CDとは](https://pfs.nifcloud.com/navi/words/ci_cd.htm#:~:text=%E3%80%8CCI%2FCD%E3%80%8D%E3%81%A8%E3%81%AF,%E3%82%A2%E3%83%97%E3%83%AD%E3%83%BC%E3%83%81%E3%82%92%E6%8C%87%E3%81%99%E5%90%8D%E7%A7%B0%E3%81%A7%E3%81%99%E3%80%82)
<img width="1918" alt="スクリーンショット 2022-03-06 19 33 29" src="https://user-images.githubusercontent.com/46068674/156919881-89290de9-06f5-4f10-b1c3-5f19f8fdc7de.png">

---

8. developの本番環境が問題なく動作していることを確認
<img width="1918" alt="スクリーンショット 2022-03-06 19 33 52" src="https://user-images.githubusercontent.com/46068674/156919877-fc577f36-d17c-4ec7-b903-193db3b87309.png">

---
- 先ほどのリンクをクリックすることで本番環境の画面が開きます
- 自分が行った修正が反映され、動作していることを確認してください
<img width="1918" alt="スクリーンショット 2022-03-06 19 33 59" src="https://user-images.githubusercontent.com/46068674/156919875-a937333d-1a14-4e50-b039-c2d121274211.png">

---

9. Approveをもらう
- 手順書を作成している現在はありませんが、PRには最低1つのApproveが必要なルールを追加する予定です
- Approveがない状態でのマージはできません
  - 可能であっても避けてください

10. マージ
- 「Merge pull request」をクリックすると以下のような表示になります
<img width="1918" alt="スクリーンショット 2022-03-06 19 35 12" src="https://user-images.githubusercontent.com/46068674/156919873-d1bda060-d30a-4b13-ba97-7fe7b5d2632f.png">

---

11. 自分のリモートリポジトリのブランチを削除
- PRの作成者である場合、「Delete branch」が表示されます
<img width="1918" alt="スクリーンショット 2022-03-06 19 35 21" src="https://user-images.githubusercontent.com/46068674/156919872-f46f8b4f-0236-4825-bd99-f92087d8f595.png">

---

12. PRがcloseされていることの確認
<img width="1918" alt="スクリーンショット 2022-03-06 19 35 26" src="https://user-images.githubusercontent.com/46068674/156919868-fd1aa0e4-b081-4a67-a079-5fd817538743.png">

---

- 作業は以上です。お疲れ様でした