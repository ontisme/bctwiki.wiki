括號最後一個型態為回傳型態，沒有回傳值的也會回傳int，調用成功會傳1，異常則為-1。
***

## 遠程調用 remote(string 操縱對象, string 指令, int)


操縱對象 可填
```
-2 = 僅隊友
-1 = 全體（包含自身）
0 = 隊長
1 = 隊員2
2 = 隊員3
3 = 隊員4
4 = 隊員5
5 = 哨兵位
亦可直接輸入對象角色名稱
```

範例
```
remote(-2, "player_turnto('↗')")
remote(0, "player_turnto('↗')")
remote("-1", "player_turnto('↗')")
remote("-2", "player_logback()")
remote("Kauto", "player_logback()")
```
##	腳本延遲	delay	<int 延遲, int>
```
delay(1000)
```

***
##	NPC補血	npc_heal	<int>
```
player_turnto("↖")
npc_heal()
```

***
##	NPC醫傷	npc_treat	<int, int>
```
player_turnto("↖")
npc_treat()
```

***
##	NPC商店購買	npc_buy	<int 買的位置(0-1), string 購買物品序號與數量, int>
```
npc_buy(0,"0,1")
npc_buy(0,"0,1|1,7") -- 第一個值為買，會買 第0格商品x1、第1格商品x7
```

***
##	NPC商店交換	npc_exchange	<int 交換的位置(通常為0), string 交換物品序號與數量, int>
[壓箱腳本示範](https://github.com/ontisme/bctwiki/wiki/%E8%87%AA%E5%8B%95%E5%A3%93%E7%AE%B1%E8%85%B3%E6%9C%AC)
```
npc_exchange(0, "0,1")
```

***
##	NPC商店販售	npc_sell	<int 賣的位置, int>
```
npc_sell(0)
```

***
##	NPC商店面板點擊	npc_shopclick	<int 要點的位置(買、賣、交換), int>
等待開啟對話介面後，只會點選指定的格數
```
npc_shopclick(0)
```

***
##	NPC接取獵殺	npc_accepthunt	<string 獵殺編號, int>
```
npc_accepthunt(26)
```

***
##	NPC領取獵殺	npc_submithunt	<int>
```
npc_submithunt()
```

***
##	NPC對話按鈕	npc_clickbutton	<string 按鈕名稱, int>
```
npc_clickbutton("是")
npc_clickbutton("否")
npc_clickbutton("確定")
npc_clickbutton("取消")
npc_clickbutton("下一步")
npc_clickbutton("左確定")
npc_clickbutton("右取消")
```

***
##	NPC就職	npc_getjob	<int>
```
npc_getjob()
```

***
##	NPC升階	npc_rankupjob	<int>
```
npc_rankupjob()
```

***
##	使用物品	useitem	<string 物品名稱, int>
```
useitem("地水的水晶（5：5）")
```

***
##	使用帶面板物品	useitem_panel	<string 物品名稱, int 對象位置, int>
此類的會需要手動開啟過一次面板才可使用，且對象僅對開啟的面板有用
假設你點選隊友的面板，填0就是對隊友使用，如果為1就是對他的寵物使用
```
useitem_panel("壽喜鍋",0) -- 對自己使用壽喜鍋
```

***
##	存入銀行	bank_input	<string 存入物品名稱, int 最大存入數量, int>
```
bank_input("壽喜鍋")
```

***
##	領出銀行	bank_output	<string 領出物品名稱, int 最大領出數量, int>
```
bank_output("壽喜鍋")
```

***
##	攤販購買	vendor_buy	<string 商品名稱, string 價格範圍, string 需求, int>
搭配 vendor_view 開啟攤販介面後，再使用此指令購買物品，且不會關閉視窗，走路會自動關閉，否則自行調用 close_dialog()
```
vendor_buy("高級帽子", "2999~7777", "防禦:30~100")
vendor_buy("骨衣", "2999~7777", "防禦:95~150|攻擊:0-10")
```

***
##	攤販瀏覽	vendor_view	<int>
```
vendor_view()
```

***
##	關閉所有視窗	closedialog	<int>
```
closedialog()
```

***
##	玩家移動	player_move	<int 移動東座標, int 移動南座標, bool 需精確走到(默認True，不需輸入), int>
若需要隨機走路效果，可使用 playerrandommove
```
player_move(100,100)
```

***
##	玩家轉向、玩家對話	player_turnto	<string 方向, int>
```
player_turnto("↖") player_turnto("0") player_turnto(0)
player_turnto("↑") player_turnto("1") player_turnto(1)
player_turnto("↗") player_turnto("2") player_turnto(2)
player_turnto("→") player_turnto("3") player_turnto(3)
player_turnto("↘") player_turnto("4") player_turnto(4)
player_turnto("↓") player_turnto("5") player_turnto(5)
player_turnto("↙") player_turnto("6") player_turnto(6)
player_turnto("←") player_turnto("7") player_turnto(7)
```

***
##	玩家隨機範圍移動	player_randommove	<int[] 原始座標, int>
```
player_randommove({100,100})

-- 可使用如下
練功座標 = get_player_pos_float()
player_randommove({ 練功座標[0], 練功座標[1] })

```

***
##	自動走迷宮	player_mazemove	<int, int, int>
```
未完成
```

***
##	前往NPC位置	player_findnpcmove	<string NPC名稱, int>
```
player_findnpcmove("雜貨商阿剛")
```

***
##	修復走路	player_fixmove	<int>
```
player_fixmove()
```

***
##	登回城	player_logback	<int>
```
player_logback()
```

***
##	登出伺服器	player_logout	<int>
```
player_logout()
```

***
##	登出伺服器	player_disconnect	<int>
```
player_disconnect()
```

***
##	說話	player_say	<string 內容, int>
```
player_say("123")
```

***
##	丟棄物品	player_dropitem	<string 丟棄內容, int>
```
set_dropitem_list("紙人娃娃,綠頭盔,卡片,藍色血液") --自動丟棄物品
```

***
##	使用技能	player_use_skill	<int 技能位置, int 技能等級, int>
```
player_use_skill(0, 0)
```

***
##	使用治療	player_use_skill_heal	<int 對象, int>
需要手動開啟面板過一次
```
player_use_skill_heal(0)
```

***
##	請求類	<int>
```
組隊	request_jointeam()
離隊	request_leaveteam()
PK	request_pk()
觀戰	request_pk_ob()
交換名片	request_exchangecard()
交易	request_trade	<string, int>
```
request_trade("trade(TradeName=XXX,Items={name:[魔石(12G),水的水晶碎片],count:[3,-1]},Pets=[0,1],Gold=10000)")
```

***
##	輸出LOG	print	<string 內容, int>
```
print("hello")
```

***
##	取得地圖名稱	get_map_name	<string>
##	取得地圖DAT編號	get_map_id	<string>
##	取得地圖DAT檔位置	get_map_id_path	<string>
##	取得是否為迷宮	get_map_ismaze	<bool>
##	取得地圖NPC資訊	get_map_npc_info	<string, List<string>>
##	取得對話視窗數量	get_dialog_count	<int>
```
code
```

***
##	取得地圖掉落物資訊	get_map_item_info	<string, List<string>>
```
code
```

***
```
code
```

***
##	取得對話文字	get_dialog_content	<int, List<string>>
```
code
```

***
##	取得攤販商品資訊	get_vendor_itemlist	<List<(string, int, string>>
```
code
```

***
##	取得伺服器ID	get_server_id	<int>
```
code
```

***
##	取得分流	get_server_channel	<int>
```
code
```

***
##	取得延遲最低的分流	get_fastest_server_channel	<int, int>
```
code
```

***
##	取得買物最大值	get_buyitem_maxcount	<int>
```
code
```

***
##	取得當前交易對象	get_current_trade_target	<string>
```
code
```

***
##	取得對象面對的位置	get_pos_from_face	<int[], int, int[]>
```
code
```

***
##	取得玩家登入狀態	get_status_player_login	<bool>
```
code
```

***
##	取得玩家連線狀態	get_status_player_connect	<bool>
```
code
```

***
##	取得UI轉場值	get_status_ui_transition	<int>
```
code
```

***
##	取得對話框ID	get_status_npc_dialog	<int>
```
code
```

***
##	取得對話框按鈕ID	get_status_npc_dialog_button	<int>
```
code
```

***
##	取得帳號	get_player_account	<string>
```
code
```

***
##	取得密碼	get_player_password	<string>
```
code
```

***
##	取得職業	get_player_job	<string>
```
code
```

***
##	取得等級	get_player_level	<int>
```
code
```

***
##	取得金幣	get_player_gold	<int>
```
code
```

***
##	取得傷勢	get_player_health	<int>
```
code
```

***
##	取得魂數	get_player_souls	<int>
```
code
```

***
##	取得角色面向位置	get_player_face	<int>
```
code
```

***
##	取得角色浮點座標	get_player_pos_float	<float[]>
```
code
```

***
##	取得角色整數座標	get_player_pos	<string>
```
code
```

***
##	取得角色名稱	get_player_name	<string>
```
code
```

***
##	取得當前生命	get_player_hp	<int>
```
code
```

***
##	取得當前魔力	get_player_mp	<int>
```
code
```

***
##	取得技能資訊	get_player_skill_info	<List<List<string>>>
```
code
```

***
##	取得技能位置	get_player_skill_index	<string, int>
```
code
```

***
##	取得技能最大等級	get_player_skill_max_level	<string, int>
```
code
```

***
##	取得是否為隊長	get_player_is_leader	<bool>
```
code
```

***
##	取得是否有隊伍	get_player_in_team	<bool>
```
code
```

***
##	取得是否在戰鬥	get_player_in_battle	<bool>
```
code
```

***
##	取得左手武器名稱	get_player_weapon_left_name	<string>
```
code
```

***
##	取得右手武器名稱	get_player_weapon_right_name	<string>
```
code
```

***
##	取得左手武器耐久	get_player_weapon_left_durability	<string>
```
code
```

***
##	取得右手武器耐久	get_player_weapon_right_durability	<string>
```
code
```

***
##	取得水晶名稱	get_player_crystal_name	<string>
```
code
```

***
##	取得水晶耐久	get_player_crystal_durability	<string>
```
code
```

***
##	取得物品是否存在	get_item_exist	<string, bool>
```
code
```

***
##	取得物品是否已滿	get_item_isfull	<bool>
```
code
```

***
##	取得物品數輛	get_item_count	<string, bool, int>
```
code
```

***
##	取得物品位置	get_item_index	<string, int>
```
code
```

***
##	取得物品資訊	get_item_info	<List<(string, int, int)>>
```
code
```

***
##	取得當前空位	get_item_empty_index	<int>
```
code
```

***
##	取得角色剩餘升級餘額	get_player_points_remain	<int>
```
code
```

***
##	取得寵物技能資訊	get_pet_skill_info	<List<string>>
```
code
```

***
##	取得寵物剩餘升級餘額	get_pet_points_remain	<int>
```
code
```

***
##	取得隊伍人數	get_team_count	<int>
```
code
```

***
##	取得隊伍資訊	get_team_info	<int, string, string>
```
code
```

***
##	取得戰鬥資訊	get_battle_info	<string>
```
code
```

***
##	取得戰鬥回合數	get_battle_rounds	<int>
```
code
```

***
##	取得附近物件列表	get_nearby_players	<int, List<string>>
```
code
```

***
##	取得附近物件數	get_nearby_objects	<int>
```
code
```

***
##	取得對話數量	get_message_count	<int>
```
code
```

***
##	取得所有對話	get_full_message_content	<List<string>>
```
code
```

***
##	取得腳本狀態	get_scriptstatus	<int>
```
code
```

***
##	設定玩家左上狀態	set_player_flag	<bool, bool, bool, bool, bool, bool, int>
```
code
```

***
##	設定隨機範圍移動大小	set_random_player_move_range	<int, int>
```
code
```

***
##	設定自動丟棄物品列表	set_dropitem_list	<string, int>
```
code
```

***
##	設定解除高速戰鬥列表	set_normalbattlespeed_list	<List<string>, int>
```
code
```

***
##	設定本地腳本狀態	set_sys_script_status	<int, int>
```
code
```

***
##	設定遠程腳本狀態	set_ws_script_status	<int, int>
```
code
```

***
##	重置周遭玩家記憶體	set_nearby_players	<int, int>
```
code
```

***
##	隱藏魔力	set_hide_window	<bool, int>
```
code
```

***
##	設定UI轉場值	set_status_ui_transition	<int, int>
```
code
```

***
##	暫停戰鬥時間	set_resume_battle_time	<bool, int>
```
code
```

***
##	高速切圖	set_bypass_animation	<bool, int>
```
code
```

***
##	移除戰鬥結果	set_bypass_battle_reuslt	<bool, int>
```
code
```

***
##	移除過圖顯示地圖名稱	set_bypass_cross_map_name_dialog	<bool, int>
```
code
```

***
##	設定遊戲速度(無用，會被我的程式強制改回)	set_game_speed	<double, int>
```
code
```

***
##	屏蔽音效	set_mute_audio	<bool, int>
```
code
```

***
##	設定角色移動速度	set_walkspeed	<int, int>
```
code
```

***
##	高速採集	set_huntspeed	<bool, int>
```
code
```

***
##	設定寵物戰鬥待命	set_pet_status	<int 寵物位置, int 狀態, int>

狀態說明
```
00 取消狀態 01 待命 02 戰鬥 03 展示
```

```
set_pet_status(0,2) -- 設定位置0寵物為戰鬥 
```

***
##	設定鼠標狀態	set_mouse_hold	<bool, int>
```
code
```

***
##	設定帳號	set_account	<string, int>
```
code
```

***
##	設定密碼	set_password	<string, int>
```
code
```

***
##	設定伺服器ID	set_server_id	<int, int>
```
code
```

***
##	設定分流	set_server_channel	<int, int>
```
code
```

***
##	輸入獵殺編號	set_hunt_mission_value	<string, int>
```
code
```

***
##	設定採集狀態	set_skill_hunt_status	<bool, int>
```
code
```

***
##	自動戰鬥	set_auto_battle	<bool, int>
```
code
```

***
##	高速戰鬥	set_fast_battle	<bool, int>
```
code
```

***
##	自動重連	set_auto_reconnect	<bool, int>
```
code
```

***
##	角色升級自動配點	set_player_auto_upgrade	<bool 是否自動配點,string 配點陣列, int>
```
set_player_auto_upgrade(true, "1,2,0,1,0") -- 人物配點
```

***
##	寵物升級自動配點	set_pet_auto_upgrade	<bool 是否自動配點, string 配點陣列, int>
```
set_pet_auto_upgrade(true, "0,1,0,0,0") -- 寵物配點
```

***
