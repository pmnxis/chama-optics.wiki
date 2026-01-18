# Chama Optics for macOS インストール手順（日本語版）

## 1. DMGファイルをダウンロード
> https://github.com/pmnxis/chama-optics/releases
> 
> 上記のリンクから最新の release ファイルをダウンロードしてください。  
> dmgファイルの拡張子を持つファイルが mac 用ファイルです。

## 2. DMGファイルを開く
> 
> ![DMGファイルを開く](https://github.com/user-attachments/assets/7d4fd446-6cbf-4d0f-9ae0-f38f5e2f3eb5)
> 
> ダウンロードした DMG ファイルを開くと、上記の画像のように `Chama Optics.app` と Application ディレクトリのショートカットが表示されます。  
> 左側から右側にドラッグして、Application フォルダにコピーしてください。

## 3. Application 初回起動
> ![初回起動](https://github.com/user-attachments/assets/f4515669-eed2-4826-8a1f-19b511e2dd9f)
> 
> Application フォルダから App を実行してください。
> 
> <img width="372" height="344" alt="Screenshot 2025-10-22 at 2 03 31 AM" src="https://github.com/user-attachments/assets/d1e94e37-1d2f-4daf-9c89-7b044e02415e" />
> 
> ```
> Apple は「Chama Optics」によってユーザーの Mac が損傷を受けたり、ユーザーの個人情報が侵害される可能性がないことを確認できません。
> ```
> 上記のような警告が表示されますが、**完了** を押して一度閉じてください。

## 4. システム設定で実行を許可する
> 
> ![システム設定](https://github.com/user-attachments/assets/3dcfe8a7-d3f7-454f-8813-98f3dac5a40f)
>
> システム設定で `プライバシーとセキュリティ` -> `セキュリティ` -> `Mac を保護するために 'Chama Optics' がブロックされました。`  
> 右側の **それでも開く** を押して許可および実行してください。
> 
> ![それでも開く](https://github.com/user-attachments/assets/f03ce727-c42d-4ca8-adfe-6856cccc707b)
> 
> その後に表示されるポップアップで、中央の **それでも開く** を押してください。  
> これでプログラムを起動できるようになります。

---

このような手順が必要になるのは、Apple の SIP ポリシーによるもので、Apple の年間 99$ の Apple Developer Program に加入し、作成した macOS App に署名を行えば回避できます。しかし、毎年 99$ を登録するのは難しいため、このような手順を踏む必要があります。
