`MLGame.py` 是整個遊戲的啟動檔案，會解析使用者指定的選項，並嘗試執行對應的遊戲。

## 解析選項

`MLGame.py` 在解析使用者的命令後會產生一個 `GameConfig` 物件，儲存使用者指定的資訊：

* `game_name`：欲執行的遊戲名字
* `game_params`：遊戲額外的參數，為一個 list
* `game_mode`：遊戲模式。手動模式或機器學習模式
* `one_shot_mode`：布林值，遊戲是否只運行一次。也就是在遊戲結束後要不要自動重新執行
* `record_progress`：布林值，是否紀錄遊戲過程
* `fps`：遊戲的更新頻率
* `input_modules`：玩家用來玩遊戲的模組，為一個 list

## 啟動遊戲

在專案中遊戲必須放置在 "games" 資料夾底下，一個遊戲一個資料夾，並以遊戲名稱命名該資料夾，該名稱即為使用者要指定的遊戲名稱。遊戲資料夾必須為 python package，並且提供 `main.py` 檔案，此檔案為遊戲執行的進入點，`MLGame.py` 會以 import module 的方式執行遊戲進入點。遊戲的檔案架構會像這樣：

```
games/
├── arkanoid/
│   ├── __init__.py
│   ├── main.py
│   └── ...
└── __init__.py
```

`main.py` 中需要有 `manual_mode` 與 `ml_mode` 兩個函式，`MLGame.py` 會依照使用者指定的模式呼叫對應的函式，同時將產生的 `GameConfig` 作為參數傳入，遊戲開發者可以依照指定的參數做對應的處理。