## 環境
- Minecraft : 1.7.10
- Forge : Build 1558 / 1614

※ CF : CurseForge  
※ JUF : 非公式日本ユーザーフォーラム

## 軽量化系
| Mod名         | DL         | 前提Mod               | 解説   | Comment                                                                                                                                |
| ------------- | :--------: | --------------------- | :----: | -------                                                                                                                                |
| Better FPS    | [CF][101]  |                       |        | 本体で使われる三角関数の計算方法を置き換える <br> Fastcraftと併用可能                                                                  |
| Entity LagFix | [CF][102]  |                       |        | エンティティのカウント・操作等を行うコマンドの追加                                                                                     |
| FastCraft     | [CF][103]  |                       |        | 画面描画の改善を行い、FPSの向上を図る <br> 不具合の出るModが少ない                                                                     |
| FastLeafDecay | [CF][104]  |                       |        | 木の葉の消失速度を変更できる <br> 一部の特殊な木（TC4等）には効果が無い                                                                |
| FixVanilla    | [JUF][106] |                       |        | 本体のセーブ間隔（デフォルトで30秒おき）を変更できる <br> 5分（300秒）程度が推奨値                                                     |
| Stackie       | [CF][105]  | [LunatriusCore][2001] |        | ドロップ状態のエンティティ（アイテム、経験値オーブ等）をスタックする <br> 画面に表示されるエンティティ数が減るため、描画負荷が軽減する |

## GUI改善
| Mod名               | DL        | 前提Mod               | 解説   | Comment                                                                                                                                  |
| ------------------- | :-------: | --------------------- | :----: | -------                                                                                                                                  |
| Better Achievements | [CF][201] |                       |        | 実績画面で画面の切替をタブ形式で選択できるようになる                                                                                     |
| Colorblind Helper   | [CF][202] |                       |        | アイテムにキャプションを設定することができる <br> 例）鉄インゴットに"Fe"と表示させるなど                                                 |
| InGame Info XML     | [CF][203] | [LunatriusCore][2001] |        | GUIに様々な情報を表示できるようになる <br> カスタマイズ性が高く、連携Modの情報も表示可能                                                 |
| Unicode Font Fixer  | [CF][204] |                       |        | フォントに2Byte文字（日本語など）設定している際の表示欠け等を修正する <br> GUI表示がLarge以外で文字が潰れてしまう現象（HQM等）も修正する |

## 視覚効果改善
| Mod名       | DL        | 前提Mod | 解説   | Comment                                                                                                            |
| ----------- | :-------: | ------- | :----: | -------                                                                                                            |
| Clean View  | [CF][301] |         |        | 主観視点でポーションエフェクト（もやもや）を消去する <br> 効果自体には影響しない                                   |
| FogNerf     | [CF][302] |         |        | 高所・距離・水中・奈落の霧を除去する <br> それぞれON/OFFが可能                                                     |
| Fov Control | [CF][303] |         |        | ダッシュ時等のFOV変化を個別設定できるようになる                                                                    |
| NoNausea    | [CF][304] |         |        | 吐き気の効果を受けた際の画面揺れを消去する <br> 代わりに移動操作の逆転（左移動で右に進む等）を設定できるようになる |

## インベントリ操作
| Mod名           | DL        | 前提Mod | 解説   | Comment                                                                                                                              |
| --------------- | :-------: | ------- | :----: | -------                                                                                                                              |
| Crafting Tweaks | [CF][401] |         |        | 作業台の画面で様々な操作を1クリックorキーで行えるようになる <br> 独自の作業台を持つModへの対応も多い                                 |
| Dual Hotbar     | [CF][402] |         |        | ホットバーを2列分表示し、インベントリ画面を経由せずに使用できるようにする <br> ホットバーをカスタマイズする他Modと競合する可能性有り |
| Mouse Tweaks    | [CF][403] |         |        | マウスの左/右クリックとホイールスクロールに便利な操作を追加する <br> インベントリの整理・作業台へのアイテム設置等が楽になる          |
| Quick Hotbar    | [CF][404] |         |        | ホットバーとインベントリのアイテムを行/列単位で入れ替えることができるようになる <br> 細かくコンフィグで設定可                        |
| TrashSlot       | [CF][405] |         |        | インベントリ画面にゴミ箱スロットを追加する <br> 位置はマウスドラッグで変更可能で、競合するModも少ない                                |

## 一括破壊系
| Mod名       | DL         | 前提Mod | 解説   | Comment |
| ----------- | :--------: | ------- | :----: | ------- |
| VeinMiner   | [CF][501]  |         |        |         |
| McAssistant | [JUF][502] |         |        |         |

## コマンド拡張
| Mod名        | DL         | 前提Mod | 解説   | Comment |
| ------------ | :--------: | ------- | :----: | ------- |
| KeyToCommand | [JUF][600] |         |        |         |
| HelpFixer    | [CF][601]  |         |        |         |

## 鉱石辞書
| Mod名      | DL         | 前提Mod | 解説   | Comment |
| ---------- | :--------: | ------- | :----: | ------- |
| Auto Unify | [JUF][701] |         |        |         |

## NEI拡張
| Mod名                   | DL        | 前提Mod                | 解説   | Comment |
| ----------------------- | :-------: | ---------------------- | :----: | ------- |
| INpureCore              | [CF][801] | [NotEnoughItems][2003] |        |         |
| Just Enough Calculation | [CF][802] | [NotEnoughItems][2003] |        |         |
| IC2 Nei Crop Plugin     | [CF][803] | [NotEnoughItems][2003] |        |         |
| NEI Addons              | [CF][804] | [NotEnoughItems][2003] |        |         |
| NEI Integration         | [CF][805] | [NotEnoughItems][2003] |        |         |
| NotEnoughResources      | [CF][806] | [NotEnoughItems][2003] |        |         |
| Thaumcraft NEI Plugin   | [CF][807] | [NotEnoughItems][2003] |        |         |

## Waila拡張
| Mod名                | DL             | 前提Mod                           | 解説   | Comment |
| -------------------- | :------------: | --------------------------------- | :----: | ------- |
| Waila Harvestability | [CF][901]      | [Waila][2004]                     |        |         |
| WAILA Plugins        | [CF][902]      | [Waila][2004] & [EnderCore][2002] |        |         |
| Wawla                | [CF][903]      | [Waila][2004]                     |        |         |
| OmniOcular           | [Jenkins][904] | [Waila][2004]                     |        |         |

## その他
| Mod名            | DL          | 前提Mod | 解説   | Comment |
| ---------------- | :---------: | ------- | :----: | ------- |
| Biome Tweaker    | [CF][1001]  |         |        |         |
| Extended Potions | [CF][1002]  |         |        |         |
| Toggler          | [CF][1003]  |         |        |         |
| PickupWidely     | [JUF][1004] |         |        |         |
| SpawnChecker     | [JUF][1005] |         |        |         |

<!-- Link IDs -->

[101]: http://minecraft.curseforge.com/projects/betterfps               "Better FPS"
[102]: http://minecraft.curseforge.com/projects/entity-lagfix-lag-fix   "Entity LagFix"
[103]: http://minecraft.curseforge.com/projects/FastCraft               "FastCraft"
[104]: http://minecraft.curseforge.com/projects/FastLeafDecay           "FastLeafDecay"
[105]: http://minecraft.curseforge.com/projects/stackie                 "Stackie"
[106]: http://forum.minecraftuser.jp/viewtopic.php?f=13&t=6672          "FixVanilla"

[201]: http://minecraft.curseforge.com/projects/betterachievements
[202]: http://minecraft.curseforge.com/projects/colorblindhelper
[203]: http://minecraft.curseforge.com/projects/ingame-info-xml
[204]: http://minecraft.curseforge.com/projects/unicode-font-fixer

[301]: http://minecraft.curseforge.com/projects/cleanview
[302]: http://minecraft.curseforge.com/projects/fognerf
[303]: http://minecraft.curseforge.com/projects/fov-control
[304]: http://minecraft.curseforge.com/projects/nonausea

[401]: http://minecraft.curseforge.com/projects/crafting-tweaks
[402]: http://minecraft.curseforge.com/projects/dual-hotbar
[403]: http://minecraft.curseforge.com/projects/mouse-tweaks
[404]: http://minecraft.curseforge.com/projects/quick-hotbar
[405]: http://minecraft.curseforge.com/projects/trashslot

[501]: http://minecraft.curseforge.com/projects/veinminer
[502]: http://forum.minecraftuser.jp/viewtopic.php?f=13&t=20629         "McAssistant"

[600]: http://minecraft.curseforge.com/projects/helpfixer
[601]: http://forum.minecraftuser.jp/viewtopic.php?f=13&t=27832         "KeyToCommand"

[701]: http://forum.minecraftuser.jp/viewtopic.php?f=13&t=19445         "Auto Unify"
[702]: http://minecraft.curseforge.com/projects/unidict

[801]: http://minecraft.curseforge.com/projects/inpurecore
[802]: http://minecraft.curseforge.com/projects/just-enough-calculation
[803]: http://minecraft.curseforge.com/projects/ic2-nei-crop-plugin
[804]: http://minecraft.curseforge.com/projects/nei-addons
[805]: http://minecraft.curseforge.com/projects/nei-integration
[806]: http://minecraft.curseforge.com/projects/notenoughresources
[807]: http://minecraft.curseforge.com/projects/thaumcraft-nei-plugin

[901]: http://minecraft.curseforge.com/projects/waila-harvestability            "Waila Harvestability"
[902]: http://minecraft.curseforge.com/projects/waila-plugins                   "WAILA Plugins"
[903]: http://minecraft.curseforge.com/projects/wawla-what-are-we-looking-at    "Wawla"
[904]: http://ci.exz.me/job/OO/                                                 "OmniOcular"

[1001]: http://minecraft.curseforge.com/projects/biometweaker
[1002]: http://minecraft.curseforge.com/projects/extended-potions
[1003]: http://minecraft.curseforge.com/projects/toggler
[1004]: http://forum.minecraftuser.jp/viewtopic.php?f=13&t=6874     "PickupWidely"
[1005]: http://forum.minecraftuser.jp/viewtopic.php?f=13&t=3835     "SpawnChecker"

[2001]: http://minecraft.curseforge.com/projects/lunatriuscore
[2002]: http://minecraft.curseforge.com/projects/endercore
[2003]: http://minecraft.curseforge.com/projects/notenoughitems
[2004]: http://minecraft.curseforge.com/projects/waila
