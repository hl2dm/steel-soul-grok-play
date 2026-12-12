# 鋼魂戰線 戰鬥演出：Grok Imagine ⇄ Seedance 對照版

同一條 52 秒時間軸，11 段動畫有兩個版本，可即時切換對照：

- **Grok Imagine 版**（預設）：用 grok.com Grok Imagine 圖生影片（含首尾幀）生成，720p / 24fps。
- **Seedance 原版**：即夢 Seedance 2.5，來自原 repo `hl2dm/steel-soul-battle-demo`。


招式模式：上方可切換「⚡ 52s 大招」與「⚔️ 模組混搭（N+M）」。小招採 N+M 架構：攻方固定片（atk_hero_slash / atk_hero_wave）× 守方固定片（def_enemy_hit / guard / evade）可自由組合 6 種，硬切鏡＋前端 Canvas 特效對拍。網址 ?mode=ult 或 ?mode=modular&atk=slash|wave&def=hit|guard|evade（舊連結 ?mode=slash / ?mode=wave 自動轉為 +hit）。

第二台機體：小招模式可切換「⚔️ 斷嶽」或「🎯 蒼穹零式」（遠程型，無大招；招式：高能狙擊光束 / 微型飛彈齊射），兩台共用同一組 3 支守方反應片 → 2 機體 × 2 招 × 3 反應 = 12 種組合，只用 7 支模組片。網址例：?mode=modular&unit=azure&atk=beam&def=hit。

棋盤實戰（?mode=battle）：上方第一個分頁「🗺️ 棋盤實戰（機戰風）」，參考機戰 α3 / 30 的簡易戰棋。10×6 斜角格子、小行星地形（防禦／迴避 +15%），我方 斷嶽＋蒼穹零式 對上 3 台 赫鴉・改。點自軍 → 藍格移動 → 攻擊／待機／取消移動 → 選武器 → 點紅框敵機 → 戰鬥預覽（命中率、傷害、敵方反應：隨機／受擊／格擋／閃避）→「⚔️ 戰鬥開始」會播放真正的 N+M 攻守演出（斷嶽必殺會播 52s 大招，可 ⏭ 跳過），或「⚡ 略過動畫結算」。我方全部行動完或按「回合結束」進入 ENEMY PHASE，敵機會接近並用光束反擊；每回合我方 EN +15。全滅敵機 STAGE CLEAR。右鍵或 Esc 取消。

操作：按畫面上方紫色／橘色的版本按鈕，或按 `V` 鍵；網址 `?ver=grok` / `?ver=seedance` 可直接指定版本。Space 暫停／播放，← → 跳 2 秒。第一次點頁面後才會有聲音。

這是原創戰術 RPG 戰鬥演出 Demo（原創角色「斷嶽」「赫鴉・改」），全部素材為 AI 生成。
本頁為純靜態網頁（Vite 建置產物，相對路徑，可放在任何子路徑）。
