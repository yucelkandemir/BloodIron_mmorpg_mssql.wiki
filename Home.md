Welcome to the BloodIron_mmorpg_mssql wiki!

This is a MsSql backup file, it's designed for mmorpg style games, it has a lot of capabilities.

This database fully compatible with MsSql 2014.

Setup;
1. Download the backup file
2. Go to the MsSql Server Management Studio from your start menu
3. Connect your database
4. Right click "Databases" then "Restore Database"
5. Select and add downloaded backup file from "device" section then click Ok.
6. Wait restoring and done.

General Capabilities;
1. Every table has create_date and status, in long term you can disable some of records.
2. For reading, database designed with 5 different name style;
               Statics db_statics_XXXXX
                              Database static datas, example origins, proffessions etc.
               User    db_user_XXXXX
                              User records, user items
               Mobs    db_mobs_XXXXX
                              Mobs datas, drop items etc.
               Link    db_link_XXXXX
                              Link for different tables (one to many)
               Casts   db_casts_XXXXX
                              Casts for each proffession

Capabilities;

1. Users has characters under **db_user_characters** each character has origin, every origin has a name, info and flag. This data goes under **db_statics_origins**

2. Users has proffessions, every proffession has a name and gives how much growth point of each improvement for each level. Fully customizable. **db_statics_proffessions**

3. Users has multible proffessions. you choose. **db_link_characters_proffessions**

4. Users has multible bags, each bag hass diferent slot, two table for this **db_user_bags and db_user_bags_items**

5. Users can select 4 default cast for general use for each character

6. Characters has multible item slot **db_user_characters**

7. Consumables, mounts, craftable and wearable items, bags are under **db_static_items** you can design what you want.

8. Mobs under **db_static_mobs** you can design name, subname, level, hitpoint, mana, epicity level, mobs can be npc and mob can join any origin

Origins has friendly level, some origins can be enemies, friendly or natural.

9. Each mob has drop some items, you can change drop rate for each item, **db_mobs_items**

This database has no stored procedures yet, this is very very begining, i will add and change some things later with feedbacks. Thanks for reading.

