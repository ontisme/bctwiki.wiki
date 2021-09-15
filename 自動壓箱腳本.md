```
採集物 = "麻"

count = 80
while true do

    if not get_item_isfull() then

        tmp_name = string.format("『%s』×%s", 採集物, count)
        if get_item_exist(tmp_name) then
            useitem(tmp_name)
        end
        if get_item_count(採集物) >= 20 then
            npc_exchange(0, "0,1")
            npc_exchange(0, "0,2")
            npc_exchange(0, "0,3")
            npc_exchange(0, "0,4")
            npc_exchange(0, "0,5")
            npc_exchange(0, "0,6")
            npc_exchange(0, "0,7")
            npc_exchange(0, "0,8")
            player_say("/r")
        end

        count = count + 80
        if count == 880 then
            count = 80
        end
    else
        player_say("/r")

        if get_item_isfull() then
            print("怎樣都滿倉，結束腳本")
            error()
        end
    end

end

```