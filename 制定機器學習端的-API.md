在建立完遊戲的機器學習模式後，要制定給機器學習端的 API，像是資料類別、溝通函式等，讓機器學習端可以透過這些 API 來與遊戲端溝通。

## 建立檔案

MLGame 的遊戲中，會在遊戲資料夾（`games/snake/`）下，新增一個檔案 `communication.py` 作為定義 API 的檔案。

## 資料類別

在 `communication.py` 中定義的資料類別需要包含：

* 遊戲端會傳給機器學習端的：`SceneInfo`、`GameStatus`（在 `SceneInfo` 中被使用）
* 機器學習端要傳給遊戲端的：`GameCommand`、`SnakeAction`（在 `GameCommand` 中被使用）

```python
from .game.gameobject import SnakeAction
from .game.gamecore import SceneInfo, GameStatus

class GameCommand:
    def __init__(self, frame, command):
        self.frame = frame
        self.command = command
        
    def __str__(self):
        print("# Frame {}\n# Command {}".format(self.frame. self.command))
```

`SnakeAction`、`SceneInfo`、`GameStatus` 已經定義在遊戲中，所以這邊直接匯入即可，機器學習端的程式碼可以直接透過 `communication.py` 匯入這些類別。

`GameCommand` 是機器學習端用來傳送遊戲指令給遊戲端的類別，有兩個屬性 `frame` 與 `command`。`frame` 的值代表這個指令是對應哪一幀的場景資訊，這個值會與收到的場景資訊一樣；`command` 則是要控制蛇的指令。

`__str__()` 會印出易讀的 `GameCommand` 資訊，方便除錯。

### 事先檢查 `GameCommand`

雖然在遊戲端會檢查收到的指令是否有效，但是如果可以事先檢查，則可以讓玩家知道傳送的指令有誤，因為遊戲端只會回傳預設指令，並不會報錯。改造後的 `GameCommand`：

```python
class GameCommand:
    def __init__(self, frame, command):
        if not isinstance(frame, int):
            raise TypeError("Invalid type of 'frame' for 'GameCommand'. " \
                "Type 'int' is needed, but '{}' is given." \
                .format(type(frame).__name__))
        if not isinstance(command, SnakeAction):
            raise TypeError("Invalid type of 'command' for 'GameCommand'. " \
                "Type 'SnakeAction' is needed, but '{}' is given." \
                .format(type(command).__name__))

        self.frame = frame
        self.command = command
```

透過 python 內建函式 `isinstance()` 來檢查 `frame` 與 `command` 的類別是否為期望的類別。`frame` 必須為 `int`，`command` 必須為 `SnakeAction` 類別的物件。如果不是指定類別的物件就會報錯。（在這裡也可以再檢查 `frame` 是否為非負數）

### 匯入遊戲

在定義完 `GameCommand` 後，要補匯入到遊戲核心中，因為前面的教學事先使用了這個類別。在機器學習遊戲主檔案（`games/snake/game/snake_ml.py`）中匯入這個 `GameCommand`：

```python
from ..communication import GameCommand
```

要注意的是 `communication.py` 是位在遊戲資料夾（`games/snake/`），不是遊戲程式碼資料夾（`games/snake/game/`）裡。

## 溝通函式

`mlgame.communication.ml` 提供機器學習端向遊戲端溝通的函式，可以拓展這些函式來制定與遊戲溝通的函式。基本的溝通函式有三：準備完成、接收場景資訊、傳送遊戲指令：

```python
from mlgame.communication import ml as comm

def ml_ready():
    comm.ml_ready()

def get_scene_info():
    return comm.recv_from_game()

def send_command(frame, command):
    comm.send_to_game(GameCommand(frame, command))
```

`ml_ready()` 會傳送準備完成的指令給遊戲端。`recv_from_game()` 會等待接受從遊戲端傳來的物件。`send_to_game()` 則會把物件傳給遊戲端。

## 機器學習端範例檔

提供範例檔除了可以給玩家撰寫程式碼的基本架構，也可以用來測試機器學習模式能否正常運作。

### 建立檔案

首先建立機器學習程式碼資料夾 `games/snake/ml/`，並在底下新增一個 `__init__.py` 檔案，讓該資料夾成為 python 套件。在 MLGame 中，遊戲的機器學習端程式碼都必須放在 `games/<game_name>/ml/` 資料夾下。

在機器學習程式碼資料夾下新增檔案 `ml_play_template.py` 作為範例檔。

### 匯入模組

```python
from games.snake.communication import ( \
    SnakeAction, SceneInfo, GameStatus, GameCommand
)
from games.snake import communication as comm
```

先從剛剛指定的 API 匯入所有需要的類別與函式，將所需要的內容定義在同一個檔案的好處是，玩家可以從同一個檔案匯入所需要的東西。

匯入資料類別的寫法是當匯入的程式碼過長時，如果要分行寫，就必須以 tuple 的寫法匯入。而函式則透過模組別名取用（也可以直接匯入函式名稱，像是 `from games.snake.communication import ml_ready`）。

### 執行迴圈

機器學習端的程式碼必須有 `ml_loop()` 函式，作為 MLGame 執行機器學習端的程式進入點，類似遊戲端的 `game_loop()`。

```python
def ml_loop():
    comm.ml_ready()

    while True:
        scene_info = comm.get_scene_info()

        if scene_info.status == GameStatus.GAME_OVER:
            comm.ml_ready()
            continue

        comm.send_command(scene_info.frame, SnakeAction.RIGHT)
```

機器學習端先告知遊戲端準備好了，如果有初始化工作，就必須要在這之前做。接著用 while 迴圈執行流程：接收場景資訊 → 處理場景資訊 → 回傳產生的指令。

遊戲結束後，遊戲端會等待機器學習端準備好，所以如果有重設的工作要做，就必須在告知遊戲端準備好的程式碼之前做，接著才重新開始執行迴圈。

每次收到場景資訊後，通常會執行程式碼來決定遊戲指令，而在範例檔中則簡單地直接傳向右走的指令給遊戲端。指令的 `frame` 直接以收到的場景資訊的 `frame` 指定，代表這個遊戲指令是針對這一幀的場景資訊做的。