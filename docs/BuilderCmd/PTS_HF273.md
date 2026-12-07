# BuilderCmd PTS HF273

`//xmastree`

---

`//xmasevent` - Запрашивает количество Xmas Seal у вашего персонажа.

---

`//initxmasevent` - Запрашивает инициализацию количества Xmas Seal у вашего персонажа.

---

`//bbsinfo`

---

`//npccount`

---

`//mrcreate`

---

`//mrendsell`

---

`//mrrun`

---

`//mrend`

---

`//setskill [skill id] [level]` - Добавляет или меняет навык выбранного игрока, а без него — вашего персонажа.

Формат ответа:

```text
set skill for (%s : %s) ( %d:%d )
```

---

`//serverstat`

---

`//event`

Сообщение:

```text
Not available command
```

---

`//eventview`

Сообщение:

```text
Not available command
```

---

`//delskill [skill id]` - Удаляет навык выбранного игрока, а без него — вашего персонажа.

Формат ответа:

```text
delete skill for (%s : %s) ( Id : %d ) result = %d
```

---

`//who` - Показывает счётчики current, playing, private store и max.

Формат ответа:

```text
current(%d), playing(%d), private store(%d), max(%d)
```

---

`//bk [<имя>]` - Без имени запрашивает список закладок, с именем — добавление закладки текущей позиции.

---

`//telbookmark [bookmark name]`

---

`//partytel [bookmark name]`

---

`//partycall [party_member_name]`

---

`//create_pet pet_index level`

---

`//delete_pet`

---

`//despawn_pet`

---

`//setpetparam type num`

---

`//set_skill_all`

---

`//reset_npc_db`

---

`//setonetimequest [quest id] [state]`

Формат ответа:

```text
set onetimequest for (%s : %s) ( %d:%d )
```

---

`//setquest quest_id state [state2] [state3] [state4]`

---

`//quest_npc_log [get/inc/del/npc_get/npc_inc] quest_id npc_id log_type`

---

`//setquest_nr quest_id state [state2]`

---

`//reset_skill`

---

`//healthy`

---

`//gmon`

Сообщения:

- `Now, you cannot be seen.`
- `Now, you cannot die.`

---

`//delquest [quest id]`

---

`//delquest_nr [quest id]`

---

`//killme`

---

`//home`

---

`//setai`

---

`//worlddebug`

---

`//viewpn`

---

`//show (superpoint name | territory | npcpos)`

---

`//gotopn`

---

`//qmove`

---

`//setkarma` - Задаёт карму вашего персонажа; отрицательное значение заменяется нулём.

---

`//setclass classId`

---

`//stopsay [CHAR_NAME] [STOP_MINUTE]`

---

`//stoplogin [CHAR_NAME] [STOP_MINUTE]`

---

`//gmliston`

---

`//ping`

---

`//teleport x y [z]`

---

`//netping`

---

`//pingon`

---

`//pingoff`

---

`//dropping`

---

`//petans`

---

`//endpet`

---

`//startpet`

---

`//cancelgmpeti [username]`

---

`//leavepetimsg [username] [msg]`

---

`//spawninfo`

---

`//debugnpc`

---

`//debug [name | .]`

---

`//castleincome`

---

`//setcastleincome [id] [0..1] [1] [0..100000000]`

Формат ответа:

```text
tax income[%I64d]
```

---

`//settax castle 0...100`

Формат ответа:

```text
castle[%d] : tax rate[%d]
```

---

`//updatecastleincome`

---

`//version`

Формат ответа:

```text
Server Update Version : %s
```

---

`//servername`

---

`//show_iobuffer`

Сообщение:

```text
Current IO Buffer Count
```

---

`//recall [CHAR_NAME]`

---

`//sendhome [CHAR_NAME]`

---

`//teleportto [CHAR_NAME]`

---

`//kick [CHAR_NAME]`

---

`//announce <текст>` - Отправляет текст объявления на общую рассылку.

---

`//setannounce [ANNOUNCE_ID] [interval] [ANNOUNCE_MESSAGE]`

---

`//delannounce [ANNOUNCE_ID]`

---

`//critannounce <текст>` - Отправляет текст объявления в канал 18.

---

`//announce2 <текст>` - Отправляет текст объявления в канал 19.

---

`//setbuilder [CHAR_NAME] [BUILDER_LEVEL]` - Меняет builder-уровень персонажа и отправляет запрос на сохранение.

---

`//infectedskill`

---

`//skillmod`

Формат ответа:

```text
ReuseBonus : %d
```

---

`//diet [on|off]`

Сообщения:

- `Currently, you are on diet mode.`
- `Currently, you are not on diet mode..`

---

`//undying [on|off]` - Переключает у вашего персонажа флаг режима «не умирать».

Сообщения:

- `Currently, you cannot die.`
- `Currently, you can die.`

---

`//hide [on|off]`

Сообщения:

- `Currently, you cannot be seen.`
- `Currently, you can be seen.`

---

`//gmspeed speed` - Задаёт вашему персонажу коэффициент скорости; отрицательное значение отклоняется.

---

`//npc_speed speed`

---

`//whisper`

---

`//giveitem [Object id|Object name] [number]`

---

`//summon [Object id|Object name] [number]`

---

`//summon2`

---

`//summon3`

---

`//summon_option [item_class_id | name] [option_no1 | name] [option_no2 | name] [enchant no]`

---

`//summon_option_random [item_class_id | name] [intensive_item_class_id | name]`

---

`//summon_set_item set_item_id enchanted`

---

`//summon_attribute [item_id] [type1(0~5)] [value1] [type2(0~5)] [value2] [type3(0~5)] [value3] [enchant3] [option normal] [option random]`

---

`//summonnpc [Object id|Object name] [number]`

---

`//summonfakenpc [Object id | Object name] suicide_time`

---

`//reload`

---

`//drop_item_each (item_class_id or item_name) amount [x y [z]]`

---

`//drop_item_each2 (item_class_id or item_name) amount each_amount`

---

`//remove_skill_delay skill_id` - Удаляет текущую запись задержки указанного навыка у вашего персонажа.

Формат ответа:

```text
remove skill delay(%d)
```

---

`//remove_skill_delay_all` - Очищает текущие задержки навыков выбранного игрока; без выбранного игрока отказывает.

---

`//cleareventtime`

---

`//remove_item_delay item_class_id` - Запрашивает сброс задержки предмета у выбранного игрока с учётом общей группы.

Формат ответа:

```text
remove item delay(%d)
```

---

`//remove_item_delay_all` - Сбрасывает задержки предметов выбранного игрока и обновляет сведения клиента.

---

`//delete_buff [all | good | bad]`

---

`//social [num]`

---

`//action [num]`

---

`//force_sitdown`

---

`//set_pledge_level pledge level`

---

`//set_siege castle year mon day hour min`

---

`//destruct_ctrl_tower castle`

---

`//set_quick_siege castle sec`

---

`//play_music music_name`

---

`//play_voice voice_name delay(msec)`

---

`//setarea area_name [on|off|buff_on|buff_off]`

---

`//setarea_all [areaType:all or type(0~11)] [on|off]`

Формат ответа:

```text
[%s] is %s
```

---

`//areaname`

Формат ответа:

```text
area : [%s]
```

---

`//set_freeze_field castle_name [on|off]`

---

`//set_pausable castle_name [on|off]`

---

`//view_enemy_list pledge_name`

---

`//view_enemy_list2 alliance_name`

---

`//cease_fire pledge1 pledge2`

---

`//cease_fire2 alliance1 alliance2`

---

`//auction_close agit_name`

---

`//auction_open agit_name`

---

`//show_agit_info agit_name`

Форматы ответов:

- `Residence name[%s], id[%d], owner_id[%d], SaleState[%d]`
- `for sale. auction end time [%d/%d/%d %d:0:0], bid count[%d], min price[%d]`
- `Owner Pledge Name[%s], Master Name[%s], Next Pay Time[%d/%d/%d %d:%d:%d], Pay Fail Count[%d]`

---

`//agit_next_cost_date [agit_name] [year] [month] [day] [hour] [min] [failCount]`

---

`//set_controltower_status control_tower_name [idle|dest|work|breakable|unbreakable]`

---

`//set_interval_announce`

---

`//enable_plane_collision collisio_name 1/0`

---

`//mid_victory castle pledge`

---

`//actorcount`

---

`//ask_residence`

Формат ответа:

```text
residence type: [%s], residence id: [%d], residence name: [%s]
```

---

`//load_pledge pledge`

---

`//door_levelup [doorname|all] level(total%)`

---

`//controltower_levelup [controltower|all] level`

---

`//set_siege_end castle year mon day hour min`

Форматы ответов:

- `Now: %s`
- `End: %s`

---

`//ask_now`

Формат ответа:

```text
Now: %s
```

---

`//show_castle_door_hp castle`

Формат ответа:

```text
DOOR[%s]: HP[%d] MAXHP[%d] BASEHP[%d] (mdefend:[%d] pdefend:[%d])
```

---

`//add_peti_chat char`

---

`//left_peti_chat char`

---

`//force_peti charname message`

---

`//killnpc`

---

`//killfakenpc`

---

`//ride type`

---

`//set_door_hp door hp`

---

`//defend castle pledge`

---

`//attack castle(agit) pledge`

---

`//unregister castle(agit) pledge`

---

`//set_siege_period castle sec`

---

`//setparam`

Варианты синтаксиса:

- `//setparam param value`
- `//setparam race value[0:HUMAN, 1:ELF, 2:DARKELF, 3:ORC, 4:DWARF, 5:KAMAEL] value2[0:FIGHTER, 1:MAGE]`

---

`//setpower grade_id power_id`

---

`//unsetpower power_id`

---

`//viewpower`

Формат ответа:

```text
You have a power[%d]
```

---

`//gmchat charname message`

---

`//escape`

---

`//addcomment COMMENT`

---

`//viewcomment`

---

`//closeauth`

---

`//set_castle_status castle no`

---

`//set_castle_owner castle pledge`

---

`//set_bp param value(sec)`

---

`//show_bp`

Форматы ответов:

- `PLEDGE_WAR_TIMEOUT(1)= %d`
- `PLEDGE_OUST_PENALTY_TIMEOUT(2)= %d`
- `PLEDGE_WITHDRAW_PENALTY_TIMEOUT(3)= %d`
- `PLEDGE_OUSTED_PENALTY_TIMEOUT(4)= %d`
- `PLEDGE_RECHALLENGE_PENALTY_TIMEOUT(5)= %d`
- `PLEDGE_RECHALLENGE_DESPITE_REJECTION_PENALTY_TIMEOUT(6)= %d`
- `PLEDGE_DISMISS_TIMEOUT(7)= %d`
- `PLEDGE_DISMISS_PENALTY_TIMEOUT(8)= %d`
- `CASTLE_ANNOUNCE_TIME(9)= %d`
- `CASTLE_STANDBY_TIME(10)= %d`
- `ALLIANCE_OUST_PENALTY_TIMEOUT(12)= %d`
- `ALLIANCE_WITHDRAW_PENALTY_TIMEOUT(13)= %d`
- `ALLIANCE_OUSTED_PENALTY_TIMEOUT(14)= %d`
- `ALLIANCE_DISMISS_PENALTY_TIMEOUT(15)= %d`
- `ALLIANCE_RECHALLENGE_PENALTY_TIMEOUT(16)= %d`
- `ALLIANCE_RECHALLENGE_DESPITE_REJECTION_PENALTY_TIMEOUT(17)= %d`

---

`//show_castle_info castle`

Форматы ответов:

- `status [%s]: %s [%d]SECs (%d DAY %d HOUR %d MIN %d SEC)`
- `siege elapsed [%d]SECs (castle only %d HOUR %d MIN %d SEC)`
- `lost time [%d]SECs (castle only %d HOUR %d MIN %d SEC)`
- `%s [%d]SECs (%d DAY %d HOUR %d MIN %d SEC)`
- `siege period [%d]SECs (%d HOUR %d MIN %d SEC)`
- `NPC Server [%s]`
- `owner id [%d] name [%s] (master[%s])`
- `team battle agit status [%s]`

---

`//show_r_terri residence [territoty_type]`

---

`//go_r_terri residence [territoty_type]`

---

`//show_n_terri [npcpos_territory_name]`

---

`//go_n_terri [npcpos_territory_name] [index]`

---

`//show_d_terri [range]`

---

`//show_b_terri [radius]`

---

`//show_zone [type] [territory_name]`

---

`//go_zone [type] [territory_name] [index]`

---

`//show_door_hp door`

Формат ответа:

```text
DOOR[%s]: HP[%d] MAXHP[%d] BASEHP[%d] (mdefend:[%d] pdefend:[%d])
```

---

`//set_door_status door [init|breakable|unbreakable|open|close]`

---

`//set_door_status2 door inzonenum [init|breakable|unbreakable|open|close]`

---

`//sesame [open | close]`

Форматы ответов:

- `Open Sesame~ [%s] door`
- `Close Sesame~ [%s] door`

---

`//door_open_all range on[:1]/off[:0]`

---

`//expel_from_castle castle`

---

`//reset_castle_owner castle`

---

`//polymorph [npc id|npc name]`

---

`//dice dice_classid number`

---

`//friendaddoff`

---

`//friendaddon`

---

`//time_limit char_name (Add | Del) min`

---

`//time_info [char_name | .(target)]`

---

`//reset_time`

---

`//register_tb_pledge agit pledge npctype`

---

`//unregister_tb_pledge agit pledge`

---

`//register_tb_user agit user`

---

`//unregister_tb_user agit user`

---

`//summon_illusion item_class_id count`

---

`//view_tb agit`

Форматы ответов:

- `=== %s ===`
- `defender id:[%d][online][%s] npctype:[%d]`
- `entry id:[%d][online][%s]`
- `entry id:[%d][offline]`
- `defender pledge id [%d][offline] npctype:[%d]`
- `attacker id:[%d][online][%s] color:[%d] npctype:[%d]`
- `attacker pledge id [%d][offline] color:[%d] npctype:[%d]`

---

`//tradeoff`

---

`//tradeon`

---

`//set_tb agit field value`

---

`//settime hhmm`

---

`//observer_end`

---

`//observer_start x y z yaw pitch`

---

`//is_in_water`

Формат ответа:

```text
near water : %s, rough water : %s, detailed test : %s (surface height : %d), FloatingMode : %s
```

---

`//ignore_weapon_random [on / off]`

---

`//lotto_pause`

---

`//lotto_resume`

---

`//lotto_cancel round`

---

`//lotto_info`

---

`//lotto_set_reward adena`

---

`//lotto_set_number n1 n2 n3 n4 n5`

---

`//lotto_set_draw day_of_week(sun,mon,tue,wed,thu,fri,sat)  hour(0~23)`

---

`//lotto_move_round round`

---

`//vote`

---

`//sociality`

---

`//reset_vote`

---

`//gen_summon_act shift ctrl action_id`

---

`//hennaequip`

---

`//hennaitemlist`

---

`//hennaunequip`

---

`//set_petition_disable_time t1 t2`

---

`//get_petition_disable_time`

Формат ответа:

```text
petition system is disabled from %d to %d. current time %d:%d
```

---

`//tutorial_event`

---

`//click_tutorial_question`

---

`//show_tutorial_html`

---

`//show_question_mark`

---

`//enable_client_event`

---

`//close_html`

---

`//show_radar`

---

`//del_radar`

---

`//spawn_npcs count ai`

---

`//spawn_all_npc`

---

`//show_clan_info pledge_name`

Формат ответа:

```text
name[%s], master[%s], level[%d], member level sum[%d], namevalue[%d], connected no[%d/%d(total)], challengeTime[%d], oustTime[%d]
```

---

`//reset_clan_name original_clan_name new_clan_name`

---

`//show_castle_tax castle`

Формат ответа:

```text
castle[%s], tax rate[%d], tax income[%I64d]
```

---

`//reset_clan_leader pledge_name leader_name`

---

`//declare_clan_war clan_1 clan2`

---

`//declare_clan_war2`

---

`//declare_truce clan_1 clan2`

---

`//disband clan_name`

---

`//invite user_name`

---

`//join clan_name`

---

`//snoop`

Варианты синтаксиса:

- `//snoop [char name | .] [ON | OFF]`
- `//snoop [char name | .] [no | off]`

Форматы ответов:

- `Now, you end snooping %s.`
- `Now, you are snooping %s.`

---

`//quiet [on|off]`

Сообщения:

- `Currently, Quiet world ON`
- `Currently, Quiet world OFF`

---

`//combat`

---

`//siege_list castle_id`

---

`//blockuser flag target_name`

---

`//instant_move`

---

`//instant_move2`

---

`//distance`

---

`//debug_item`

---

`//show_loc`

---

`//disband2 alliance_name`

---

`//join2 alliance_name`

---

`//invite2 clan_name`

---

`//declare_alliance_war enemy_alliance_name`

---

`//declare_truce2 enemy_alliance_name`

---

`//reset_alliance_name original_alliance_name new_alliance_name`

---

`//show_alliance_info alliance_name`

---

`//delete_alliance_member alliance_name pledge_name`

---

`//reset_respawn npc_db_name`

---

`//subjob`

Варианты синтаксиса:

- `//subjob command blablabla...`
- `//subjob new new_class`
- `//subjob delete subjob_index(1...)`
- `//subjob change subjob_class`
- `//subjob renew subjob_id subjob_class`

---

`//camera on/off`

---

`//ssq`

Варианты синтаксиса:

- `//ssq command [arg1 ... argN]`
- `//ssq event_period yyyy/mm/dd hh:mm:ss yyyy/mm/dd hh:mm:ss`
- `//ssq seal_period yyyy/mm/dd hh:mm:ss yyyy/mm/dd hh:mm:ss`
- `//ssq winner_effect [winner no] [immediately]`
- `//ssq partinfo [part number]  (twilight : 1, dawn : 0)`
- `//ssq dropguard [1 or 0]`
- `//ssq cyclemode [mode] [half cycle interval(min)] (mode: default, quick, manual)`
- `//ssq setpoll [part] [seal num] [count]`
- `//ssq setuserpoint [point]`
- `//ssq addmember [part 1~2] [sealnum 1~3]`
- `//ssq quickcycle [second] (start cycle after N second)`
- `//ssq setsealowner [seal no] [part]`
- `//ssq setwinner [part]`
- `//ssq addtimeattack [room no] [part] [point]`

Сообщение:

```text
this command is disabled
```

---

`//ssq3`

---

`//ssq5`

---

`//ssq_info`

---

`//ssq_status`

---

`//npcpos_event [event name] [on/off]`

---

`//boss_record_round_info`

---

`//next_boss_record_round`

---

`//initialize_boss_record`

---

`//set_boss_point`

---

`//col_setcolor color time_l2(min)`

---

`//col_ban`

---

`//set_journal quest_id state`

Формат ответа:

```text
set journal for (%s : %s) ( %d: %d)
```

---

`//set_journal_nr quest_id state`

Формат ответа:

```text
setjournal_nr for (%s : %s) ( %d: %d)
```

---

`//escape_mode (1~4)`

---

`//agitdeco`

Варианты синтаксиса:

- `//agitdeco command blablabla...`
- `//agitdeco set agit deco_id`
- `//agitdeco reset agit deco_type`
- `//agitdeco list agit`

Формат ответа:

```text
agit[%d] deco {type=%d level=%d id=%d remain=%02d:%02d:%02d}
```

---

`//agitdecolist`

Формат ответа:

```text
agit[%d] deco {type=%d level=%d id=%d remain=%02d:%02d:%02d}
```

---

`//peti_vote`

---

`//observer agit`

---

`//can_make_clan user_name`

---

`//move_cell dir cellcount`

---

`//set_newchr`

---

`//ps_cancel`

---

`//ps_stop [min]`

---

`//ps_start`

---

`//ride_wyvern`

---

`//getoff_wyvern`

---

`//char_stop [min] [r]`

---

`//party_stop`

---

`//party_teleport`

---

`//pledge_member_call [pledge_member_name]`

---

`//send_gmroom`

---

`//allgm`

---

`//showparty`

---

`//dispelall`

---

`//npcping`

---

`//set_npclook tick`

---

`//use_skill`

---

`//use_skill_all [range] [skill_id] [skill_level] ...`

---

`//eventmatch`

---

`//eventmatchop`

---

`//switch_market_price_warning`

Сообщения:

- `Market Price Warning Enabled!!!`
- `Market Price Warning Disabled!!!`

---

`//reload_market_price`

---

`//market_price item_type enchant`

---

`//loadhtml [html name] ...`

---

`//drop_item`

---

`//manor_reset`

---

`//manor_time_ignore`

---

`//manor_id_set manor_id`

---

`//defend_register castle pledge`

---

`//defend_reject castle pledge`

---

`//set_siege_regist_state castle`

---

`//dwarf_recipe`

---

`//common_recipe`

---

`//enchantskill_reset`

---

`//inspect_partyroom partyroom_id`

---

`//dismiss_partyroom partyroom_id`

---

`//show_partyroom [name] [index]`

---

`//set_partyroom_waiting_count count`

---

`//ns`

Варианты синтаксиса:

- `//ns command blablabla...`
- `//ns nobless nobless_type[0:none 1:nobless]`
- `//ns hero hero_type[0:none 1:waiting 2:hero]`
- `//ns diary class page`
- `//ns match_result class page`

Формат ответа:

```text
Nobless[%d] Hero[%d] MatchCount[%d] WinCount[%d] LoseCount[%d] OlympiadPoint[%d] PreviousPoint[%d] OlympiadTradePoint[%d] HeroWinCount[%d]
```

---

`//olympiad`

Варианты синтаксиса:

- `//olympiad command blablabla...`
- `//olympiad start_time year month day hour min`
- `//olympiad term sec [same_season]`
- `//olympiad term_ex start_sec, bonus1_sec, bonus2_sec, bonus3_sec, bonus_4_sec, nominate_sec [same_season]`
- `//olympiad observer user_name field_id`
- `//olympiad start_match_time hour min`
- `//olympiad add_point [point]`
- `//olympiad view_match_count [char_id]`
- `//olympiad show_inzone_type [field_no]`
- `//olympiad min_match_count [team] [classless] [class]`
- `//olympiad quick id user1 user2 [class]`
- `//olympiad result winner loser point [draw]`

Формат ответа:

```text
fieldId[%d] inzoneTypeId[%d]
```

---

`//abnormal_change [type (1-3)]`

---

`//load_event`

---

`//load_npcsetting`

---

`//load_pccafe_event_setting`

---

`//load_fishing_event_setting`

---

`//load_coretime_teleport_event_setting`

---

`//load_xmas_santa_event_setting`

---

`//load_vote_system_event_setting`

---

`//load_commondrop_event`

---

`//show_eventsetting`

---

`//show_eventsetting_one event_name`

---

`//show_npcsetting`

---

`//show_pccafe_event_setting`

---

`//show_fishing_event_setting`

---

`//show_coretime_teleport_event_setting`

---

`//show_vote_system_event_setting`

---

`//show_commondrop_setting`

---

`//set_nobless` - Запрашивает сохранение NoblessType=1 для вашего персонажа.

---

`//set_hero [1:HERO_WAITTING 2:HERO_ACTIVE]`

---

`//set_zzaga_hero`

---

`//create_pledge pledge_name`

---

`//create_academy`

---

`//acquire_pledge_skill pledge_name skill_id skill_level`

---

`//acquire_sub_pledge_skill pledge_name pledge_type skill_id skill_level`

---

`//del_pledge_skill pledge_name skill_id`

---

`//del_subpledge_skill pledge_name pledgetype skill_id`

---

`//del_subpledge_skill_all pledge_name skill_id`

---

`//switch_pledgewar_member_count_condition`

Сообщения:

- `pledge war member count condition disabled!!!`
- `pledge war member count condition enabled!!!`

---

`//earthquake [force] [time]`

---

`//set_fatigue_time [fatigue_time_sec]`

---

`//set_fatigue_user [on|off]`

---

`//teleport_to_npc [NPC class id | NPC name]`

---

`//check_bot`

---

`//gmreg`

---

`//gmunreg`

---

`//show_pccafe`

Формат ответа:

```text
pccafecode [%S]
```

---

`//pccafe [on|off]`

---

`//add_pccafe_point [num]`

---

`//get_item_by_pccafe_point [point] [itemclassid] [itemclasscount]`

---

`//check_boss_alive [npc_class_id | npc_name]`

---

`//register_mg_pledge [castle_id] [pledge_name] [certificate_num]`

---

`//join_mg [castle_id] [char_name]`

---

`//set_mg_time [castle_id] [waiting_time_sec] [game_time_sec] [close_time_sec]`

---

`//set_mg_winner [castle_id] [pledge_name]`

---

`//view_mg [castle_id]`

---

`//mg_pledge_check_loosely [agit_id] [on/off]`

---

`//add_pledge_namevalue pledgename namevalue`

---

`//graduate_academy char_name`

---

`//set_academy_master pledge_name academy_member_name master_name`

---

`//reset_academy_master`

---

`//cursed_weapon_delete [item_class_id]`

---

`//cursed_weapon_view`

---

`//cursed_weapon_killpoint [item_class_id] [kill_point]`

---

`//cursed_weapon_setting_view`

---

`//give_cursed_weapon [Object id|Object name]`

---

`//redsky`

---

`//setskilllock [skill id] [level] [on/off]` - Меняет флаг блокировки приобретённого навыка: точное on включает, любой иной непустой токен выключает.

---

`//record_fish_length [length]`

---

`//set_max_channel [number]`

---

`//set_party_per_channel [number]`

---

`//show_fish_ranklist`

---

`//show_fish_rewardlist`

---

`//request_fish_prize`

---

`//load_pccafe_coupon_event_setting`

---

`//show_pccafe_coupon_event_setting`

---

`//check_pccafe_coupon [coupon]`

---

`//use_pccafe_coupon [coupon]`

---

`//show_pccafe_coupon_ui`

---

`//check_plane_collision`

---

`//inzone`

Варианты синтаксиса:

- `//inzone command [params...]`
- `//inzone enter_individual inzone_type_id [cluster_id]`
- `//inzone dummy num inzone_type_id`
- `//inzone enter_party inzone_type_id [cluster_id]`
- `//inzone enter_mpcc inzone_type_id [cluster_id]`
- `//inzone reset_restrict [type_id | 'all' | 'group' group_id]`
- `//inzone reset_restrict group group_id`
- `//inzone status_type inzone_type_id [cluster_id]`
- `//inzone add_max_entrance inzone_group_id delta`
- `//inzone reset_extra_entrance [ 'group' group_id | 'all' ]`
- `//inzone reset_extra_entrance group group_id`
- `//inzone bind_all inzone_server_id`
- `//inzone change_min_user inzone_type_id min_user`
- `//inzone change_max_user inzone_type_id min_user`
- `//inzone set_flag inzone_db_id flag_index flag_value`

---

`//recall_party_member`

---

`//restart_client`

---

`//send_inspector`

---

`//re`

Формат ответа:

```text
execute %s %s!
```

---

`//view_pledgewar_list war_type(0:declare,1:targeted) page_num`

---

`//set_no_restart distance x y [z]`

---

`//show_no_restart`

Формат ответа:

```text
Gm_No_Restart_Position(%d, %d, %d), distance(%d), restart_point(%d, %d, %d)
```

---

`//remove_no_restart`

---

`//duel`

---

`//fortress`

---

`//vtest cmd item inten gem gemcount`

---

`//set_item_duration slot_type duration_minute`

---

`//multisell groupId`

---

`//daylight_saving`

Формат ответа:

```text
daylight saving : %d
```

---

`//drop_all_inven_item` - Отправляет запросы на выбрасывание подходящих предметов своего инвентаря.

---

`//destroy_all_inven_item` - Отправляет запросы на уничтожение предметов своего инвентаря.

---

`//show_usermapdensity`

Формат ответа:

```text
UserMapDensity --> MapNum : %d , Count : %d
```

---

`//invisible [on|off]` - Переключает флаг видимости выбранной цели, а без цели — вашего персонажа.

Сообщения:

- `Currently, you cannot be seen.`
- `Currently, you can be seen.`

---

`//targetable [on|off]` - Переключает возможность выбора цели, а без цели — вашего персонажа.

Сообщения:

- `Currently, your target cannot be targeted.`
- `Currently, your target can be targeted.`

---

`//nametag [on|off]`

---

`//show_territory`

---

`//spawn_pc_trap`

---

`//trap_detecting`

---

`//trap_detect_all range`

---

`//trap_activate`

---

`//trap_defuse`

---

`//show_line_by_adena x y z`

---

`//play_scene`

Формат ответа:

```text
play scene index=%d
```

---

`//summon_doppelganger npc_class_id`

---

`//set_economic_restriction [on|off]`

---

`//field_cycle`

Варианты синтаксиса:

- `//field_cycle command blablabla...`
- `//field_cycle set_step fieldID stepNumber`
- `//field_cycle add_point fieldID delta`

---

`//steal_Infected_skill`

---

`//broadcast_emitter_spawn emitterId`

---

`//unequip_weapon`

---

`//aship command`

---

`//vehicle`

Формат ответа:

```text
Vehicle : Name(%s), Pos(%d, %d, %d) [sid : %d]
```

---

`//vehicle_reload`

---

`//vehicle_start`

---

`//remove_caching_html [html name] ...`

Формат ответа:

```text
[%s] is deleted
```

---

`//show_auction_list`

---

`//set_auction_status`

Варианты синтаксиса:

- `//set_auction_status [auction_id] [none|start|done]`
- `//set_auction_status [auction_id] [none | start | done | done_now]`

---

`//create_auction_bid [auction_id] [price]`

---

`//withdraw_auction_bid [auction_id]`

---

`//create_auction npc_id`

---

`//set_static_mesh_status [doorname|doorId] [targetable:on|off] [stealth:on|off]`

---

`//show_trace`

---

`//show_mark x y z`

---

`//send_skill_list` - Отправляет вашему персонажу список навыков для изучения.

---

`//send_learnable_skill_list` - Формирует список навыков с проверкой возможности их изучения.

---

`//send_pledge_skill`

---

`//send_sub_pledge_skill`

---

`//set_tutorial [num]`

---

`//load_ui_setting`

---

`//evolve_pet newPetIndex`

---

`//cansee1`

---

`//cansee2 x, y, z`

---

`//movetest x, y, z, x, y, z float`

---

`//skill_master on/off`

---

`//skill_debugger on/off`

---

`//item_master on/off`

---

`//siege_defence_count pledge count`

---

`//set_create_char_count`

Формат ответа:

```text
Max Character / Account : %d
```

---

`//npc_use_skill`

---

`//npc_skill`

---

`//show_click_pos on/off`

Сообщения:

- `ok. show_click_pos off`
- `ok. show_click_pos on`

---

`//click x y z`

---

`//path_finder on/off`

---

`//tel_real_pos`

---

`//show_pos_trace [on / off]`

Сообщения:

- `show_pos_trace option turn on`
- `show_pos_trace option turn off`

---

`//show_action_trace [on / off]`

Сообщения:

- `show_action_trace option turn on`
- `show_action_trace option turn off`

---

`//userpacket_monitor [on|off]`

---

`//botcheckitem`

---

`//botcheckitem_npc`

Форматы ответов:

- `target [%s] had botcheckitem`
- `target [%s] didn't have botcheckitem`

---

`//botcheckitem_user`

Форматы ответов:

- `we suspected target [%s] of bot`
- `declare target [%s] innocence.`

---

`//botcheckitem_give_user`

---

`//fakeitem`

---

`//fakeitem_npc`

Форматы ответов:

- `target [%s] had Fakeitem`
- `target [%s] didn't have botcheckitem`

---

`//fakeitem_user`

Форматы ответов:

- `we suspected target [%s] of bot[FakeItem]`
- `declare target [%s] innocence.`

---

`//fakeitemstate`

---

`//cachepingstate [on|off]`

---

`//cachepingtime (ms)`

---

`//npcpingstate [on|off]`

---

`//npcpingtime (ms)`

---

`//pcsearch`

---

`//fishing_event_status`

---

`//pvpmatch`

Варианты синтаксиса:

- `//pvpmatch command ...`
- `//pvpmatch check_count [on/off]`
- `//pvpmatch check_member_count [on/off]`
- `//pvpmatch check_level [on/off]`
- `//pvpmatch check_dist [on/off]`
- `//pvpmatch check_debuff [on/off]`
- `//pvpmatch check_time [on/off]`
- `//pvpmatch check_all [on/off]`

Сообщения:

- `Now checking number of party members on PVPMatchSystem is enabled.`
- `Now checking number of party members on PVPMatchSystem is disabled.`

---

`//set_buildercmd_level BuilderCmd level` - Изменяет в памяти уровень допуска зарегистрированной команды; требуется builder-уровень 1.

Сообщение:

```text
builder cmd level set !!!
```

---

`//delete_skills acquire_type`

---

`//check_imitation`

---

`//c_enter_world`

---

`//pftest  or  //pftest x y z`

---

`//reset_mac [all | mac address(00-00-00-00-00-00)]`

Сообщение:

```text
completed to reset mac
```

---

`//reset_ip [all | ip address(000.000.000.000)]`

Сообщение:

```text
completed to reset ip
```

---

`//reset_user_ui`

---

`//bookmark`

---

`//premium_item`

Варианты синтаксиса:

- `//premium_item [new | del | list | withdraw | get] warehouse_id class_id amount`
- `//premium_item new warehouse_id class_id amount`
- `//premium_item del warehouse_id`
- `//premium_item withdraw warehouse_id amount`

Формат ответа:

```text
warehouseNo[%I64d] item[%d:%I64d] buyer[%s]
```

---

`//no_limit_fly [on / off]`

---

`//inc_bot_count [f / n]`

---

`//see_bot_count`

---

`//see_bot_top10`

---

`//reset_bot_count`

---

`//reset_bot_restrain`

---

`//set_bot_count [count]`

---

`//set_bot_rcount [count]`

---

`//user_pvpmatch [ready/start/end]`

---

`//cleft [options]...`

---

`//blockupset [options]...`

---

`//register_dominion_pledge dominion pledge`

---

`//register_dominion_user dominion user`

---

`//declare_lord dominion`

---

`//cancel_lord dominion`

---

`//show_dominion_registry dominion`

Форматы ответов:

- `Registry For Dominion : %s`
- `%d. %s`

---

`//standby_dominion`

---

`//start_dominion time`

---

`//end_dominion`

---

`//move_ownthing dominion pledge`

---

`//show_ownthing dominion`

Формат ответа:

```text
Residence now/original [%d/%d], Position [%d,%d,%d]
```

---

`//register_dominion`

---

`//show_dominion dominion`

Сообщение:

```text
command accepted.
```

---

`//set_dominion_period time`

---

`//set_dominion_start year mon day hour min`

---

`//get_dominion_start`

Формат ответа:

```text
Next : %d.%d.%d. %d:%d
```

---

`//set_dominion_end year mon day hour min`

---

`//get_dominion_end`

Формат ответа:

```text
Next : %d.%d.%d. %d:%d
```

---

`//dominion_list dominion`

---

`//register_dominion_builder dominion`

---

`//register_one_dominion dominion`

---

`//resurrect rate`

---

`//change_evolution evolution_id`

---

`//scene_play scene_id type`

---

`//scene_play_range scene_id range minZ maxZ`

---

`//scene_play_stop scene_id`

---

`//set_birthday year month day`

---

`//set_damage amount`

---

`//setvotesystem`

Варианты синтаксиса:

- `//setvotesystem [votecount/bonustimelimit/bonuscount] value`
- `//setvotesystem [votecount/bonustimelimit/bonusrate] value`

---

`//showvotesystem`

Формат ответа:

```text
Target VoteCount[%d]/BonusCount[%d]/PlayTimeCount[%d]/BonusTimeLimit[%d]/PlayTime[%d]/InitialTime[%d-%d-%d-%d-%d-%d]
```

---

`//showteleporterinfo`

Форматы ответов:

- `TeleporterName[%s], param[%d, %d, %d, %d], pTeleporter->m_teleporterFlag[%d]`
- `ParamName[%s] ParamValue[%s]`

---

`//attack_test1 count`

---

`//attack_test2 count`

---

`//attack_test1_sec sec`

---

`//attack_test2_sec sec`

---

`//skill_test skill_id skill_level count`

---

`//skill_test2 skill_id skill_level count`

---

`//packet_log command [arg1 ... argN]`

---

`//show_target_pos` - Показывает координаты цели и расстояние до неё; если цель не найдена, использует вашего персонажа.

Форматы ответов:

- `targetPos [%d, %d, %d] dist[%d]`
- `dir[%d] mydir[%d]`

---

`//attack_me`

---

`//attack_me1 agro`

---

`//come_to_me move_type(0:slow, 1:fast)`

---

`//show_item_info on/off`

Сообщения:

- `show_item_info on/off`
- `Currently, you can see Item Info`

---

`//add_residence_skill pledge residence_number`

---

`//remove_residence_skill pledge residence_number`

---

`//bot_block_sec sec`

---

`//bot_block_clear`

---

`//bot_block_add user_acount_id`

---

`//bot_block_remove user_acount_id`

---

`//bot_block_me`

---

`//server_setting`

Формат ответа:

```text
world_id:%d server_type:%d
```

---

`//xmas_event`

Варианты синтаксиса:

- `//xmas_event command [params...]`
- `//xmas_event santa [buffid] [on/off]`
- `//xmas_event satus [buffid]`

---

`//skill_reuse_delay skill_id`

---

`//show_lines_test diameter r g b`

---

`//emblem_test loop_count`

---

`//skill_enchant [info/detail_train/detail_safe/detail_untrain/detail_routechange/train/safe/untrain/route] [skill_id] [skill_level]`

---

`//cubic_skill_delay_show`

---

`//cubic_skill_delay_del secs`

---

`//cubic_skill_delay_reset`

---

`//set_pptp option`

Формат ответа:

```text
PPTP Option : %d
```

---

`//use_skill_infecting skill_id skill_level duration`

---

`//item_amount class_id amount` - Меняет количество найденного предмета в своём инвентаре; новый не создаёт.

---

`//item_amount2 db_id amount`

---

`//item_amount3 class_id amount`

---

`//make_party party_member_count`

---

`//user_in [type] territory_name`

---

`//npc_in territory_name`

---

`//obj_in_area [type] territory_name`

---

`//destroy_item`

---

`//debug_ai event_num`

---

`//debug_ai_r event_num range`

---

`//debug_maker maker_name event_num`

---

`//npc_menu ask replay state count`

---

`//sector_show`

---

`//write_post receiver trade title content itemid1 itemid2 itemid3 trade_money`

---

`//open_received_post dbid`

---

`//open_sent_post dbid`

---

`//change_post_delay waiting_delay reject_delay trade_reject_delay delete_delay`

---

`//get_post_delay`

Формат ответа:

```text
waiting_delay: %d  reject_delay: %d  trade_reject_delay: %d  delete_delay: %d
```

---

`//reject_post dbid`

---

`//receive_post dbid`

---

`//cancel_post dbid`

---

`//delete_received_post`

---

`//delete_sent_post dbid`

---

`//sent_post_list` - Запрашивает список отправленных писем вашего персонажа.

---

`//received_post_list` - Запрашивает список полученных писем вашего персонажа.

---

`//show_pet_item`

Формат ответа:

```text
Pet Item [%d][%d]
```

---

`//cache_test`

---

`//set_event_enable`

---

`//set_event_enable_by_name`

---

`//set_npc_drop_item`

---

`//pos_in_tlm`

Форматы ответов:

- `set_size [%d, (%d ~ %d) (%d ~ %d) (%d ~ %d)]`
- `set_size_fast [%d, (%d ~ %d) (%d ~ %d) (%d ~ %d)]`

---

`//ip_block [on/off/reload/update]`

---

`//goto_raid server_id`

---

`//return_to_origin`

---

`//del_raid_reserver server_id`

---

`//dismiss_mpccroom room_id`

---

`//uc match_type command ...`

---

`//show_shared_bbs`

Сообщения:

- `shared writable bbs can be seen`
- `shared writable bbs hide`

---

`//show_npc_timer`

---

`//set_dir dir`

---

`//return_start_pos`

---

`//show_market_all count`

---

`//show_market_item item_class_id`

---

`//clear_market_all`

---

`//change_move [0 : walk, 1 : run]`

---

`//fix_move_type 0 or 1`

---

`//tel_random_pos minDist maxDist`

---

`//scene_actor type[0,1,2,3]`

---

`//reload_npc_data`

---

`//reload_item_data`

---

`//reload_skill_data`

---

`//reload_exp_data`

---

`//reload_pc_param_data`

---

`//show_skill_info on/off`

Сообщения:

- `show_skill_info on/off`
- `Currently, you can see Skill Info`

---

`//show_move_pos on/off`

Сообщения:

- `show_move_pos on/off`
- `Now, target not show move pos`

---

`//fake_class_id id`

---

`//set_item_period (item_class_id or item_name) period`

---

`//follow type data1 data2`

---

`//set_event_value`

---

`//hallo_event_ranking_time`

---

`//hallo_event_ranking_score`

---

`//show_hallo_top_rankers [daybefore]`

---

`//set_nick nick`

---

`//set_master_name master_name`

---

`//set_attackable on/off`

---

`//drop_item_ic`

---

`//step_expire fieldcycleID step day hour min`

---

`//set_dailyquest_flag quest_id [0 or 1]`

---

`//pick_items`

---

`//debug_npc_api [on/off]`

---

`//debug_maker_api [on/off]`

---

`//debug_maker_api1 maker_name [on/off]`

---

`//show_ai_class`

---

`//show_maker_class`

---

`//desire_clear`

---

`//desire_freeze`

---

`//set_dc_skill`

---

`//skill_info`

Формат ответа:

```text
skill [%s] exist. [%d]
```

---

`//do_nothing_me`

---

`//show_packet`

Сообщения:

- `Now, show_packet on.`
- `Now, you are show_packet off.`

---

`//load_ai [object file name]`

---

`//no_sleep_mode [on / off]`

---

`//create_shuttle x y z`

---

`//set_shuttle id dir speed`

Сообщение:

```text
shuttle setting completed.
```

---

`//delete_shuttle`

---

`//delete_all_shuttle`

---

`//insert_shuttle_node`

---

`//shuttle_info id`

Форматы ответов:

- `[%d] speed : %d dir : %d node count : %d`
- `node no %d. [%d, %d, %d] door name [%s] wait time [%d]`

---

`//shuttle_add_outer_door id nodeindex door`

---

`//shuttle_add_inner_door const_id door_id x y z`

---

`//dbsecurity [on / off]`

---

`//dbsecurity_penalty [1:log/2:kick/3:block account]`

---

`//navit_point_get`

---

`//navit_point_set [point]`

---

`//navit_time_set [second]`

---

`//navit_reset_time_get`

---

`//navit_reset_time_set [hh] [mm]`

---

`//reset_skill_reuse_time [hhmm]` - Сбрасывает текущие задержки навыков выбранного игрока и записывает заданное время HHMM.

Формат ответа:

```text
reset_skill_reuse_time [%02d:%02d]
```

---

`//set_birthday_gift [0 or 1]`

---

`//GM_say [dist] [message], (dist <= 16384)`

---

`//setpremium`

---

`//add_gamepoint`

---

`//sub_gamepoint`

---

`//set_product_buyable`

---

`//set_product_dayofweek`

---

`//set_product_timeofday`

---

`//set_product_startsale`

---

`//set_product_endsale`

---

`//set_product_stock`

---

`//calc_next_all_manor`

---

`//calc_manor_forced type (1:start(20:00), 2:end(04:30))`

---

`//set_country`

---

`//setblessday`

---

`//setblessoff`

---

`//setblesstime`

---

`//eventdebuginfo`

---

`//event_ranking_time`

---

`//event_ranking_score`

---

`//set_minigame_score`

---

`//set_create_date`

---

`//set_agathion_energy`

---

`//set_item_amount_per_server`

---

`//set_broadcast_pick_item [itemId] [msg]` - Записывает числовые itemId и msg в параметры уведомления о подборе предмета.

---

`//talk_npc`

---

`//reset_event_data`

---

`//set_event_data_period`

---

`//test_debug`

---

`//agathion_daily_skill_reset reset_hour reset_minute`

---

`//set_daily_reset_time reset_type_name hhmm`

Формат ответа:

```text
Current PC Cafe Daily Point Reset Time = %s
```

---

`//reset_daily_pccafe_point`
