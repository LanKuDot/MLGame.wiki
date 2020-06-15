Welcome to the MLGame wiki!

這份 Wiki 寫的時候是 Beta 4.1，所以教學無法使用在現在的版本。目前正在開發 Beta 7.0，等完成後會回來更新 Wiki。

## 簡介

MLGame 提供 API 幫助遊戲分離控制操作的部分，讓玩家可以透過撰寫程式來玩遊戲。本 wiki 介紹 MLGame 的運作方式與如何使用 API 來開發遊戲。

## 基礎概念

* [**遊戲架構設計**](https://github.com/LanKuDot/MLGame/wiki/%E9%81%8A%E6%88%B2%E6%9E%B6%E6%A7%8B%E8%A8%AD%E8%A8%88)：介紹 MLGame 專案下的遊戲架構
* [**機器學習模式**](https://github.com/LanKuDot/MLGame/wiki/%E6%A9%9F%E5%99%A8%E5%AD%B8%E7%BF%92%E6%A8%A1%E5%BC%8F)：介紹機器學習模式與其如何被執行
* [**以 `MLGame.py` 執行遊戲**](https://github.com/LanKuDot/MLGame/wiki/%E4%BB%A5-MLGame.py-%E5%95%9F%E5%8B%95%E9%81%8A%E6%88%B2)：介紹 `MLGame.py` 如何啟動遊戲

## 遊戲製作教學

在 MLGame 中的遊戲開發流程，會先以做出手動模式為目標，除了可以先遊玩，看看遊戲性，還可以確認遊戲核心有無問題。再以手動模式為基底，套用 MLGame 提供的 API，將遊戲改為機器學習模式。這裡以貪食蛇遊戲為例，逐步教學 MLGame 的遊戲製作流程與相關 API。本教學會需要擁有基礎的 python 概念，例如：資料結構（list、tuple、dict）、類別、類別繼承等。

### 基礎

* [**設置環境**](https://github.com/LanKuDot/MLGame/wiki/%E8%A8%AD%E7%BD%AE%E7%92%B0%E5%A2%83)：如果還沒設置過 python 開發環境，可以參考這篇
* [**pygame 簡介**](https://github.com/LanKuDot/MLGame/wiki/pygame-%E7%B0%A1%E4%BB%8B)：簡介 pygame 與常用的模組及函式

### 貪食蛇

這一部分會逐步教學製作出一個完整的貪食蛇遊戲。

* [**功能簡單的蛇**](功能簡單的蛇.md)：一開始蛇只能爬行，再給個空間讓蛇行動
* [**執行遊戲**](執行遊戲.md)：接著讓蛇動起來，發現蛇不受控
* [**控制蛇的行走**](控制蛇的行走.md)：用鍵盤來控制蛇的移動方向
* [**蛇吃食物**](蛇吃食物.md)：蛇朝著食物走，蛇咬了食物
* [**遊戲結束**](遊戲結束.md)：小心！別撞了牆
* [**顯示分數**](顯示分數.md)：吃了多少，100、200？
* [**將遊戲導入 MLGame**](將遊戲導入-MLGame.md)：將製作好的遊戲放在 MLGame 下執行
