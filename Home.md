//color in orange means they might be displayed independently or in other section

//排序可依據 搜尋、個人、通知、設定 編排

- **搜尋** [ 歷史搜尋紀錄+建議熱門搜尋、搜尋結果呈現 ]
    - 展示狀態，方案一與二待確認
        - ~~方案一：search 功能為一個放大鏡 button，點擊後才展開 search bar。search bar 出現位置在 action bar 上，且置中~~
        - 方案二：search bar 一開始就出現在 action bar 上，且置中。旁邊附上一個放大鏡 button，點擊表示開始搜尋
    - search bar 內預設顯示文字：求職（這邊放的是近期關鍵字，或我們初期想主打的內容，動態變更，初期手動設定）（目前熱門搜尋：XXXX）
    - 區隔全站搜尋與限定範圍搜尋功能
        - 除了當開啟搜尋功能時已經在特定單一討論串內，其餘均使用全站搜尋（意指沒有顯示進階搜尋選項）
        - 限定範圍搜尋：直接提供一個進階搜尋選項，定義為：搜尋範圍僅限於此討論串。於 search bar 上直接顯示有此功能，勾選則為啟動此搜尋範圍
    - 當游標已經在 search bar 內時，顯示六筆推薦搜尋關鍵字。
        - ~~方案一：資料來源預設為熱門搜尋，倘若已有歷史搜尋紀錄，則替換為歷史搜尋紀錄~~
        - 方案二：資料來源預設為熱門搜尋，倘若已有歷史搜尋紀錄，則前三項替換為歷史搜尋紀錄，但仍保留後三項為熱門搜尋

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/087439fc-d7f4-43fa-b5a7-58223680e16c/Screenshot_2020-06-08_at_20.05.55.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/087439fc-d7f4-43fa-b5a7-58223680e16c/Screenshot_2020-06-08_at_20.05.55.png)

    - 搜尋結果呈現方式
        - search bar 仍維持在 action bar 上，search bar 內的搜尋關鍵字依然保留
        - 主畫面會顯示：XXX 的搜尋結果如下
        - 排序內的選項可以先都保留
        - 搜尋結果的時間顯示，統一改為發文日期顯示
        - 

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/016b43f4-cb60-4563-9d97-e925f4e00476/Screenshot_2020-06-08_at_20.10.17.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/016b43f4-cb60-4563-9d97-e925f4e00476/Screenshot_2020-06-08_at_20.10.17.png)

        ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4d34e745-8449-42b2-9ccd-fa306a3933d3/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4d34e745-8449-42b2-9ccd-fa306a3933d3/Untitled.png)

- **個人** [ 照片、username、password、第三方登入綁定、contact email==login account mail、~~followed topic~~、activity log ]
    - 可修改的個人資訊：
        - 註冊時使用第三方登入綁定：
            - 顯示照片、username（初期直接拿第三方帳號）、第三方登入綁定方
            - 可修改部分只有照片跟 ~~username~~
        - 註冊時使用 email  註冊：
            - 顯示照片、username、password、登入 email
            - 可修改部分只有照片、password （username 一樣不能改。**之後可以討論**。）
    - ~~顯示已追蹤（關注）的討論串列表，並有取消追蹤的選項~~
    - 顯示活動軌跡（我在這個網站做了什麼事情）

- **通知** [ mark all read ]
    - 附上 mark all read 功能
- **設定** [ give feedback、通知、Help & support（QA）、~~Dark/light mode switch、 language switch 繁中/英文~~ ]
    - feedback：
        - 方案一：直接開啟 message to admin 的功能
        - ~~方案二：留 nexf email~~
    - 分成**系統內通知**與 **email 通知**
        - 系統內通知**預設開啟**下列全部項目。 email 通知**預設不開啟**下列全部項目（在**設定**內調整
        - 條件：

            當別人回覆您的貼文時，您想要收到系統內通知

            當別人引用您的貼文時，您想要收到系統內通知

            ~~當別人回覆您所追蹤的討論串，您想要收到系統內通知~~

            當別人 tag 您的帳號時，您想要收到系統內通知

            當別人推文您的貼文時，您想要收到系統內通知

            ~~當別人 upvote 您的貼文時，您想要收到系統內通知（拿掉 upvoted 功能）~~

            當別人 按讚 (emoji only provide : like) 您的貼文時，您想要收到系統內通知

- **訊息**
    - 訊息通知自己獨立出來，不跟其他通知混淆（類似臉書做法）
    - 依照時間軸顯示，不要分成送出或收到兩個分類。依照對象區分即可
    - editor 同其他編輯器

- **登入、註冊**（when it happen、oauth_FB/ LinkedIn/ Google、填寫的資料項目定義、email checking）
    - 權限
        - 方案一：未登入狀態可瀏覽全部貼文，但無法按讚 、推文、回文、傳訊
        - 未登入狀態可以搜尋
        - 先全開放，後續再說
        - ~~方案二：未登入狀態可瀏覽部份貼文，包含每篇討論串的前三筆回文，但無法 vote 、推文、回文~~
    - 多增加第三方綁定：FB, LinkedIn, Google。綁定當下拿 email 跟 username 跟顯示照片。僅允許事後從 setting 內修改顯示照片~~與 username~~
    - 網站上僅顯示「登入」，即可。但開啟登入視窗後可改為註冊新帳號
    - 假設未登入狀態下，點擊任何按讚、推文、回文、或傳訊功能時，都會跳出登入視窗

future :

emoji 要多加一點，例如 hug