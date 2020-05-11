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

### 製作手動模式

這一部分會逐步製作出一個完整的貪食蛇遊戲

* [**功能簡單的蛇**](https://github.com/LanKuDot/MLGame/wiki/%E5%8A%9F%E8%83%BD%E7%B0%A1%E5%96%AE%E7%9A%84%E8%9B%87)：一開始蛇只能爬行，再給個空間讓蛇行動
* [**執行遊戲**](https://github.com/LanKuDot/MLGame/wiki/%E5%9F%B7%E8%A1%8C%E9%81%8A%E6%88%B2)：接著讓蛇動起來，發現蛇不受控
* [**控制蛇的行走**](https://github.com/LanKuDot/MLGame/wiki/%E6%8E%A7%E5%88%B6%E8%9B%87%E7%9A%84%E8%A1%8C%E8%B5%B0)：用鍵盤來控制蛇的移動方向
* [**蛇吃食物**](https://github.com/LanKuDot/MLGame/wiki/%E8%9B%87%E5%90%83%E9%A3%9F%E7%89%A9)：蛇朝著食物走，蛇咬了食物
* [**遊戲結束**](https://github.com/LanKuDot/MLGame/wiki/%E9%81%8A%E6%88%B2%E7%B5%90%E6%9D%9F)：小心！別撞了牆
* [**顯示分數**](https://github.com/LanKuDot/MLGame/wiki/%E9%A1%AF%E7%A4%BA%E5%88%86%E6%95%B8)：吃了多少，100、200？

### 支援 MLGame 遊戲選項

MLGame 有多個啟動選項，要讓遊戲支援這些選項

* [**遊戲控制選項**](https://github.com/LanKuDot/MLGame/wiki/%E9%81%8A%E6%88%B2%E6%8E%A7%E5%88%B6%E9%81%B8%E9%A0%85)：手動模式、更新頻率、One-shot 模式
* [**記錄遊戲過程**](https://github.com/LanKuDot/MLGame/wiki/%E8%A8%98%E9%8C%84%E9%81%8A%E6%88%B2%E9%81%8E%E7%A8%8B)
* [**讀取遊戲紀錄檔**](https://github.com/LanKuDot/MLGame/wiki/%E8%AE%80%E5%8F%96%E9%81%8A%E6%88%B2%E7%B4%80%E9%8C%84%E6%AA%94)

### 製作機器學習模式

使用機器學習模式，讓程式來玩遊戲

* [**機器學習模式介紹**](https://github.com/LanKuDot/MLGame/wiki/%E6%A9%9F%E5%99%A8%E5%AD%B8%E7%BF%92%E6%A8%A1%E5%BC%8F%E4%BB%8B%E7%B4%B9)：了解機器學習模式與手動模式的差別
* [**建立機器學習模式**](https://github.com/LanKuDot/MLGame/wiki/%E5%BB%BA%E7%AB%8B%E6%A9%9F%E5%99%A8%E5%AD%B8%E7%BF%92%E6%A8%A1%E5%BC%8F)：將遊戲改造成機器學習模式
* [**制定機器學習端的 API**](https://github.com/LanKuDot/MLGame/wiki/%E5%88%B6%E5%AE%9A%E6%A9%9F%E5%99%A8%E5%AD%B8%E7%BF%92%E7%AB%AF%E7%9A%84-API)：告訴玩家怎麼玩遊戲
* [**執行機器學習模式**](https://github.com/LanKuDot/MLGame/wiki/%E5%9F%B7%E8%A1%8C%E6%A9%9F%E5%99%A8%E5%AD%B8%E7%BF%92%E6%A8%A1%E5%BC%8F)：讓程式來玩遊戲