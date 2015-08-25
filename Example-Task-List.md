**Late-Game Task List**, this will level all-DPS-Skill heroes up to level 200, proceed to Lilin, then ascend once Lilin is level 2300

A whole number is the most effecient number for the auto-player as it only has to click once or twice. Precise numbers (like 123) require a few extra clicks which can add a second onto each level making it a bit slower.

    //This can be Idle
    Active

    // Level important Heroes to level 200 and get ALL UPGRADES at the end

    0, 200, -1 //Cid
    1, 200, -1 //Treebeast
    2, 200, -1
    4, 200, -1
    5, 200, -1
    7, 200, -1
    9, 200, -1
    11, 200, -1
    12, 200, -1
    13, 200, -1
    14, 200, -1
    15, 200, -1
    16, 200, -1
    17, 200, -1
    19, 200, -1
    20, 200, -1
    22, 200, -1
    23, 200, -1
    24, 200, -1
    25, 200, -1 //FrostLeaf
    BuyAllUpgrades

    // Start progressing Lilin, do not wait for gold and after levelling, verify Lilin is 100. Same again with 2300.
    31, 1, -1
    31, 10, 0 //On Lilin, Buy 10 levels and 1 upgrade
    31, 25, 1
    31, 50, 2
    31, 100, 3, false, true
    31, 2300, -1, false, true

    // Time to ascend Lilin reached 2300)
    Ascend

0 corresponds to the hero, this would be Cid. 200 Levels and buy all upgrades. Setting to 0, 1, 2 or 3 will allow you to customise what upgrades you want.

    Example:
    0, 25, 1 Buy two upgrades on Cid after levelling her to level 25


**Idle End Game Astraea**

    //This can be Active
    Idle

    // Level important low level heroes and get upgrades

    0, 200, -1 //Cid
    1, 200, -1 //Treebeast
    2, 200, -1
    4, 200, -1
    5, 200, -1
    7, 200, -1
    9, 200, -1
    11, 200, -1
    12, 200, -1
    13, 200, -1
    14, 200, -1
    15, 200, -1
    16, 200, -1
    17, 200, -1
    19, 200, -1
    20, 200, -1
    22, 200, -1
    23, 200, -1
    24, 200, -1
    25, 200, -1
    34, 200, -1 //Astraea, since this script is designed for very end game you can add Ast here to reduce upgrade timing
    BuyAllUpgrades

    //Start Progressing Astraea to Level 2300. Don't wait for gold to buy all levels (false) & verify his level (true)
    34, 2300, -1, false, true

    // Time to ascend Astraea reached 2300)
    Ascend
