`MLGame.py` 是整個遊戲的啟動檔案，讓玩家者可以指定啟動的遊戲與參數。使用 `python MLGame.py -h` 指令可以查看使用方法與可用的參數。

## 解析參數

`MLGame.py` 在執行遊戲前會解析玩家者指定的參數是否有效。當以機器學習模式啟動時，會檢查玩家是否有指定用來玩遊戲的程式碼，以及指定的程式碼是否存在於 `games/<game_name>/ml` 資料夾中。

`MLGame.py` 在解析使用者的命令後會產生一個 `mlgame.gameconfig.GameConfig` 物件，儲存使用者輸入的資訊，像是 FPS、執行模式、玩家程式碼等。

## 啟動遊戲

在專案中遊戲必須放置在 `games/` 資料夾底下，一個遊戲一個資料夾，並以遊戲名稱命名該資料夾，該名稱即為使用者要指定的遊戲名稱。遊戲資料夾必須為 python package，並且提供 `main.py` 檔案，此檔案為 `MLGame.py` 執行遊戲的進入點。一個完整的遊戲資料夾結構如下：

```
arkanoid/
├── game/          # 放置遊戲程式碼的資料夾
├── ml/            # 放置玩家程式碼的資料夾
├── __init__.py    # 使遊戲資料夾為一個 python package
├── main.py        # MLGame.py 啟動遊戲的主檔案
└── communication.py    # 遊戲開法者提供給玩家的 API

```

`main.py` 中需要有 `manual_mode` 與 `ml_mode` 兩個函式，`MLGame.py` 會依照使用者指定的模式呼叫對應的函式，同時將產生的 `GameConfig` 作為參數傳入，遊戲開發者可以依照指定的參數做對應的處理。