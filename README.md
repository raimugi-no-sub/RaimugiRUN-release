# RaimugiRUN

**日本語** | [English](#english)

## ◎ゲームキャッチ

マイクラサーバーの一角で、大量のゾンビの出現が確認された。支給されるブキをうまく扱い、ノルマを達成して侵攻を食い止めよう！

## ページジャンプ

- [ゲームの主な流れ](#ゲームの主な流れ)
- [支給されるブキ一覧](#支給されるブキ一覧)
- [特殊なウェーブ](#特殊なウェーブ)
- [ランクシステムとむぎp](#ランクシステムとむぎp)
- [付随する機能と詳細な仕様](#付随する機能と詳細な仕様)
- [設定（運営者向け）](#設定運営者向け)
- [現在のバグ](#現在のバグ)

## ゲームの主な流れ

### 1. マッチングに参加

- `/raimugirun menu` からメニューを開き、「マッチングに参加」を選びます。
- または、ミニゲームサーバーの初期リスにある参加用コマンドブロックを使います。
- マッチ開始から 60 秒経過するか、4 人集まるとゲームが始まります。

### 2. ステージ紹介とブキ支給

ステージ紹介の後、プレイヤーにブキが支給されます。ブキごとの特殊仕様は[ブキ一覧](#支給されるブキ一覧)を参照してください。

### 3. WAVE に挑戦

準備カウントの後に WAVE が始まります。敵はステージに設定された約 4 か所の湧きポイントから、群れでランダムに出現します。群れは数秒から数十秒の間隔でスポーンします。

敵を倒すと、インベントリに「金麦」が入ります。金麦はスタックできません。ステージ内の決まった位置にある納品カゴ（装飾された樽）へ納品してください。納品すると、画面右側の納品合計が増えます。

- 納品ノルマを達成すると、その WAVE をクリアします。
- ノルマに届かないと失敗となり、`WORKS OVER` が表示されます。
- 3 WAVE を乗り切るとバイト完了です。

WAVE ごとに一定確率で特殊 WAVE が発生します。内容は[特殊なウェーブ](#特殊なウェーブ)を参照してください。

### 4. ゲーム終了

ゲーム終了後、プレイヤーは元いた位置へ帰還します。

## 支給されるブキ一覧

レア武器以外は「支給ブキ・〇〇」という名前で配布されます。表では「〇〇」の部分をブキ名として記載しています。

### 剣

このゲームで最も普遍的なブキです。

- **特殊効果:** なし
- **使い方:** 範囲ダメージの倍率が高いため、クリティカル狙いより範囲ダメージを活用すると敵を効率よく処理できます。

### 槍

- 左クリックで素早く前方へ移動します。
- 右クリック長押しで前方に攻撃判定を出し続けます。
- **特殊効果:** 攻撃がヒットすると一定確率で会心が発生します。会心は通常の 2 倍のダメージを与え、満腹度と HP を最大まで回復します。
- **使い方:** 継続して攻撃できる右クリック長押しが有効です。左クリックは主に敵に囲まれたときの離脱に使います。

### 弓

無限エンチャント付きで、矢の弾数に制限はありません。

- **特殊効果:** 一定以上引き絞って撃つと矢が爆発し、爆発範囲内の敵にダメージを与えます。
- **使い方:** 群れに爆発を当てると複数の敵を同時に攻撃できます。範囲攻撃役がいると攻略が安定します。

### クロスボウ

無限・拡散付きです。

- **特殊効果:** 発射した矢がすべて爆発します。
- **使い方:** 拡散した 3 本の矢が爆発するため、範囲攻撃と足止めに向いています。装填中は隙ができるため注意してください。

### メイス

ウィンドバースト I とともに配布されます。

- **特殊効果:** 攻撃した敵だけでなく、周囲の敵にも範囲ダメージを与えます。
- **使い方:** 敵が密集しているほど範囲制圧に強く、火力も高いブキです。近づいて戦う必要があり、天井が低いステージでは扱いにくくなります。

### トライデント

- **特殊効果:** 水や雨がなくても激流を使用できます。発動中は一定範囲内の敵にダメージを与え、範囲内のエンティティを吹き飛ばします。発動中は無敵です。
- **使い方:** 攻撃力と移動力を兼ね備えています。吹き飛ばしは他プレイヤーにも影響するため、味方の位置に注意してください。

### ★らいむぎ印のブキ

通常の抽選でそれぞれ低確率で支給される特殊ブキです。高い攻撃力や攻撃範囲を持ちますが、扱いに慣れが必要です。専用の矢は配布されません。

#### モータースピアー

ネザライトの槍に激流のような突進機能を加えたブキです。

- 右クリックを押し続けると、向いている方向へ前進します。
- 突進中は前方の近距離にいる敵へ継続して攻撃し、少しノックバックさせます。
- 槍をメインハンドから外すか、右クリックを離すと突進が止まります。
- **使い方:** 敵の群れへ正面から突っ込む攻撃・移動用ブキです。通常の槍のような無敵効果はありません。

#### ガトリング構想

スニーク中に右クリックを 1 回押すと射撃モードに入り、矢を自動発射します。

- 発射するごとに発射間隔が 1 tick ずつ短くなり、最大で 1 tick 間隔（毎秒 20 発）になります。
- スニークを解除するか、ブキをメインハンドから外すと射撃モードが終了します。
- 最大レートでの単体火力が強力です。一方、射撃中はスニーク移動になるため移動が遅くなり、金麦をこまめに納品しないとインベントリがいっぱいになりやすくなります。

#### カクサン構想

右クリック 1 回で 10 本の矢を前方へ拡散発射します。長押しでも一定間隔で連続発射します。

- 敵の群れに向けて撃つ範囲制圧型です。
- 連打でも発射できますが、長押しで連続発射することもできます。
- 敵に近づきすぎると、攻撃後の無敵時間により複数の矢が当たりにくくなることがあります。

## 特殊なウェーブ

通常の WAVE では、一定確率で次の特殊 WAVE が発生します。

### ラッシュ

一定時間ごとにランダムなプレイヤーへ「ヒカリバエ」が付きます。黄色いエフェクトが目印です。対象プレイヤーはステージ内のゾンビから狙われます。

| 敵 | 特徴 |
|---|---|
| 雑魚 | 体力はハート 0.5。攻撃力は低い一方、通常の約 5 倍の数が出現し、移動速度が速い敵です。 |
| 金ゾンビ | ジャック・オ・ランタンと黄色い革防具を装備。体力はハート 3〜4.5 程度で、撃破すると金麦を 2 個入手できます。 |

数で押してくる WAVE です。雑魚を減らして金ゾンビを処理し、金麦を集めることが攻略のポイントです。

### 暗闇

プレイヤーに暗闇が継続して付与されます。ゾンビは移動速度が非常に遅くなる代わりに、攻撃力が高くなります。視界が悪い中で前線が崩れると、納品カゴ付近に敵が集まりやすいため慎重に立ち回りましょう。

### 略奪者襲来（レイド）

通常より少ない数のピリジャーが出現します。体力はハート 10 で、撃破すると金麦を 4 個入手できます。納品量を伸ばしやすい WAVE ですが、金麦でインベントリが埋まらないようこまめに納品してください。防具の消耗にも注意が必要です。

### ちびゾンビ襲来

体力が少なく数の多い「雑魚」と、段階的に姿を変える「リーダー」が出現します。

- **雑魚:** 体力はハート 0.5。通常の約 3 倍の数が出現します。
- **リーダー:** 金のチェストプレートを装備し、常時発光します。出現時は通常の 2.5 倍の大きさ、体力はハート 0.5、移動速度は通常の半分です。
- リーダーの体力を削り切るたびにサイズが 0.1 下がり、体力がハート 0.5 増え、移動速度が上がります。通常サイズの半分まで縮小すると最終段階です。
- 縮小 1 段階ごとに金麦を 2〜3 個、最終段階の撃破で 4 個入手できます。

雑魚を処理して戦いやすい状況を作り、リーダーを段階的に削りましょう。範囲攻撃役が雑魚を、近接役がリーダーを担当すると戦いやすくなります。

### EX WAVE（ボス）

WAVE 3 のクリア後、低確率で「狂乱のエヴォーカー」が出現します。制限時間内に倒すとボス討伐成功です。時間切れでも WAVE 3 をクリア済みのためバイト完了扱いになり、通常のクリア報酬を受け取れます。ボスを倒すとボス討伐報酬が適用されます。

## ランクシステムとむぎP

ゲーム結果に応じて、プレイヤーごとの EXP が変動します。

| 結果 | EXP |
|---|---:|
| ゲームクリア | +20 |
| WAVE 1 で失敗 | -20 |
| WAVE 2 で失敗 | -10 |
| WAVE 3 で失敗 | -2 |

### ランク

ランクの順序は次のとおりです。

`かけだし` → `はんにんまえ` → `いちにんまえ` → `じゅくれん` → `たつじん` → `たつじん+1` → `たつじん+2` → `たつじん+3` → `でんせつ`

- かけだし〜たつじん+3 は EXP 100 で次のランクへ昇格します。
- EXP が 0 を下回ると、ランクが 1 段階下がります。
- でんせつの EXP 上限は 999 です。上限に達すると転生できます。
- 初期リスからランク表へ移動すると、全プレイヤーのランクを確認できます。

### 転生

でんせつランクで EXP 999 に達すると、メニューに転生ボタンが表示されます。転生するとランクと EXP が「かけだし 0」に戻り、ランク表の名前に水色の星が付きます。転生回数に応じてゲーム難易度が上がります。

### むぎP

ゲームをクリアするとむぎPを獲得できます。むぎPは、次のゲームで使うバフや、報酬交換所のアイテム購入に利用できます。獲得量はゲーム難易度や結果などによって変わります。

### 難易度の変化

参加者の平均ランクを基準にゲーム難易度が調整されます。ランクが高いほど、ノルマや敵の出現数、敵の出現間隔、攻撃力が上がり、クリア時のむぎPも増えます。でんせつ帯では敵がさらに強くなる一方、プレイヤーの体力や攻撃力なども強化されます。

## 付随する機能と詳細な仕様

### らみらんメニュー

`/raimugirun menu` から開きます。

| ボタン | 内容 |
|---|---|
| ステータス | 転生回数、ランク、EXP、むぎPを確認します。 |
| バフショップ | むぎPで次のゲームに使うバフを購入します。体力や移動能力などを強化できます。 |
| 報酬交換所 | むぎPで独自エンチャントなどの報酬を購入します。 |
| むぎPを譲渡 | オンラインの別プレイヤーへ、所持むぎPの一部または全額を送ります。 |
| マッチングに参加 | ゲームのマッチングへ参加します。 |
| 転生 | でんせつ EXP 999 のときに表示されます。実行前に確認画面があります。 |

#### むぎPの譲渡方法

1. メインメニューの「むぎPを譲渡」を選びます。
2. 一覧から譲渡先のプレイヤーを選びます。譲渡相手はオンラインである必要があります。
3. `1`、`10`、`100`、`500`、`1000` むぎPのいずれか、または「全額を譲渡」を選びます。

所持むぎPが選択額に足りない場合は譲渡できません。自分自身への譲渡もできません。譲渡が完了すると、送った側と受け取った側の両方に通知されます。

### 湧き上限

ステージ上に同時に存在できる敵の数には上限があります。上限はランクや WAVE 数に応じて変わります。上限を超えて敵が残っている間は新しい敵がスポーンしないため、ノルマの進行が遅れることがあります。

### コマンド

| コマンド | 内容 |
|---|---|
| `/raimugirun menu` | メニューを開きます。 |
| `/raimugirun join [セレクター]` | 自分または指定プレイヤーをマッチングに参加させます。 |
| `/raimugirun leave [セレクター]` | 自分または指定プレイヤーをマッチングから退出させます。 |

### 設定（運営者向け）

設定ファイルは `plugins/RaimugiRUN/config.yml` です。YAML のインデントにはスペースを使用してください。設定変更後はサーバーを再起動してください。

| 設定 | 説明 |
|---|---|
| `rooms.<部屋ID>.stage-id` | 通常モードでその部屋が抽選するステージ ID の一覧です。 |
| `stages.<ステージID>` | ステージ名、視点、プレイヤー開始位置、終了位置、敵湧き位置です。 |
| `proxy-match.enabled` | Velocity Matcher からの参加要求連携を有効にします。 |
| `rank-displays` | ランク表示のワールドと座標です。 |
| `contest` | バイトチームコンテストを有効にします。 |
| `contest-stages.<部屋ID>` | コンテスト時に部屋ごとに固定使用するステージ ID です。 |
| `contest-special-waves` | コンテスト WAVE 1〜3 の特殊 WAVE を順番に指定します。 |
| `contest-weapons` | コンテストの参加枠 1〜4 に配布するブキを順番に指定します。 |
| `ranking-display` | コンテストランキング表示位置です。 |
| `custom.enable`, `custom.bounce` | カスタム難易度の有効化と倍率です。 |

特殊 WAVE の値は `NONE`, `RUSH`, `DARKNESS`, `RAIDER_INVASION`, `CHASE` です。ブキの値は `TRIDENT`, `CROSSBOW`, `MACE`, `BOW`, `SPEAR`, `RAMI_MOTOR_SPEAR`, `SWORD`, `RAMI_KAKUSAN`, `RAMI_GATLING` です。コンテスト用に指定したステージ ID は `stages` に定義してください。

## 現在のバグ

特に発生していません。

[ページジャンプへ戻る](#ページジャンプ)

---

## English

[日本語](#raimugirun)

## ◎Game premise

A horde of zombies has appeared in one corner of the Minecraft server. Use your assigned weapons well, meet the quota, and stop the invasion!

## Quick links

- [Game flow](#game-flow)
- [Assigned weapons](#assigned-weapons)
- [Special waves](#special-waves)
- [Ranks and Mugi Points](#ranks-and-mugi-points)
- [Menu and game details](#additional-features-and-game-details)
- [Configuration for server operators](#configuration-for-server-operators)
- [Known bugs](#known-bugs)

## Game flow

### 1. Join matchmaking

- Run `/raimugirun menu` and choose **Join Matchmaking**.
- You can also use the join command block at the mini-game server's initial spawn.
- A match starts after 60 seconds or when 4 players have joined.

### 2. Stage introduction and weapon assignment

After the stage introduction, each player receives a weapon. See [Assigned weapons](#assigned-weapons) for their special behavior.

### 3. Survive the waves

After the preparation countdown, a wave begins. Groups of enemies spawn at random from the stage's configured spawn points, roughly four locations. Groups appear at intervals ranging from a few seconds to several dozen seconds.

Defeating enemies gives you **Golden Wheat** in your inventory. It does not stack. Deliver it to the delivery basket, a decorated barrel at a fixed location in the stage. The delivered total on the right side of the screen increases with each delivery.

- Meet the quota to clear the wave.
- If the quota is missed, the wave fails and `WORKS OVER` appears.
- Clear all 3 waves to complete the shift.

Special waves can occur at a set probability. See [Special waves](#special-waves).

### 4. Return

When the game ends, players return to their previous location.

## Assigned weapons

Weapons other than the rare ones are named `支給ブキ・<weapon>`. The descriptions below use the part after that prefix.

### Sword

The most standard weapon in the game.

- **Special effect:** None.
- **Tip:** Its area damage multiplier is high, so area damage can clear enemies more efficiently than focusing on critical hits.

### Spear

- Left-click to quickly dash forward.
- Hold right-click to keep an attack hitbox in front of you.
- **Special effect:** A hit has a chance to become a critical strike. It deals twice the normal damage and restores hunger and health to full.
- **Tip:** Use the sustained right-click attack for damage. Left-click is mainly useful for escaping when surrounded.

### Bow

The bow has Infinity, so its arrow supply is unlimited.

- **Special effect:** A sufficiently charged shot explodes and damages enemies in the blast radius.
- **Tip:** Explosions can hit groups of enemies at once, making a good bow user valuable to the team.

### Crossbow

The crossbow has Infinity and Multishot.

- **Special effect:** Every fired arrow explodes.
- **Tip:** Its three Multishot arrows create several explosions and provide strong area control. Take care while reloading.

### Mace

The mace is supplied with Wind Burst I.

- **Special effect:** Hitting one enemy also deals area damage to nearby enemies.
- **Tip:** It is powerful against clustered enemies and has high damage, but requires close combat. Low ceilings can make it difficult to use.

### Trident

- **Special effect:** Riptide can be used without water or rain. While active, it damages nearby enemies, knocks entities away, and makes the user invulnerable.
- **Tip:** It combines damage and mobility. Its knockback also affects teammates, so watch where they are.

### ★ Raimugi weapons

These special weapons each have a low chance of being assigned in the normal weapon draw. They have very high damage or range and can take practice to use. They do not come with arrows.

#### Gatling Concept

While sneaking, press right-click once to enter firing mode and automatically fire arrows.

- The firing interval shortens by 1 tick after each shot, down to 1 tick between shots (20 shots per second).
- Firing mode ends when you stop sneaking or remove the weapon from your main hand.
- It has powerful single-target damage at maximum rate. Sneaking slows movement, and frequent kills can fill your inventory with Golden Wheat unless you deliver often.

#### Motor Spear

A Netherite Spear fitted with a powered forward charge.

- Hold right-click to move forward in the direction you are facing.
- While charging, it repeatedly hits nearby enemies in front of you and knocks them back slightly.
- The charge stops when you release right-click or stop holding the spear in your main hand.
- **Tip:** Use it to drive through a group of enemies. It does not grant the invulnerability of the regular Trident.

#### Spread Concept

Each right-click fires 10 arrows in a spread. Holding right-click also fires repeatedly at intervals.

- This weapon excels at controlling groups of enemies.
- You can click repeatedly or hold right-click for continuous fire.
- At very close range, post-hit invulnerability can make it harder for multiple arrows to damage the same enemy.

## Special waves

During normal play, one of these special waves can occur at a set probability.

### Rush

At intervals, a random player is marked by **Glowflies**, visible as yellow particles. Zombies across the stage target that player.

| Enemy | Details |
|---|---|
| Small fry | 0.5 hearts of health and low damage, but around 5 times the normal spawn count and very high movement speed. |
| Gold zombie | Wears a jack-o'-lantern and yellow leather armor. It has about 3–4.5 hearts and drops 2 Golden Wheat when defeated. |

This wave overwhelms the team with numbers. Thin out the small fry and take down gold zombies to collect Golden Wheat.

### Darkness

Players are continuously affected by darkness. Zombies move very slowly but deal much more damage. If the frontline breaks, enemies can gather near the delivery basket, so move carefully.

### Raider Invasion (Raid)

Around one third of the usual number of pillagers spawn. Each has 10 hearts and drops 4 Golden Wheat when defeated. This is a good wave for deliveries, but keep delivering so Golden Wheat does not fill your inventory. Watch your armor durability as well.

### Tiny Zombie Invasion

Small fry with little health spawn alongside leaders that change size and stats in stages.

- **Small fry:** 0.5 hearts and around 3 times the normal spawn count.
- **Leader:** Glows and wears a golden chestplate. It starts at 2.5 times normal size, 0.5 hearts, and half normal movement speed.
- Each time its health is depleted, it shrinks by 0.1, gains 0.5 hearts, and moves faster. This continues until it reaches half its normal size.
- Each shrink stage drops 2–3 Golden Wheat. Defeating the final stage drops 4.

Clear small fry to make room, then work down the leader's stages. Area-damage players can handle the small fry while close-range players focus on the leader.

### EX Wave (Boss)

After clearing Wave 3, the **Frenzied Evoker** can appear at a low probability. Defeating it within the time limit counts as a boss victory. If time runs out, Wave 3 has already been cleared, so the shift still counts as complete and grants the normal clear reward. Defeating the boss grants the boss reward.

## Ranks and Mugi Points

EXP changes based on the game result.

| Result | EXP |
|---|---:|
| Clear the game | +20 |
| Fail on Wave 1 | -20 |
| Fail on Wave 2 | -10 |
| Fail on Wave 3 | -2 |

### Ranks

`Rookie` → `Novice` → `Full-fledged` → `Skilled` → `Expert` → `Expert+1` → `Expert+2` → `Expert+3` → `Legend`

- Ranks from Rookie through Expert+3 advance at 100 EXP.
- Falling below 0 EXP lowers your rank by one tier.
- Legend has an EXP cap of 999. Rebirth becomes available at the cap.
- The rank board near the initial spawn shows every player's current rank.

### Rebirth

At Legend with 999 EXP, a rebirth button appears in the menu. Rebirthing resets you to Rookie at 0 EXP and adds a cyan star next to your name on the rank board. Each rebirth raises the game difficulty.

### Mugi Points

Clearing a game earns Mugi Points. Spend them on buffs for your next game or items in the reward exchange. The amount depends on factors such as game difficulty and result.

### Difficulty scaling

The average rank of the players sets the game's difficulty. Higher ranks increase quotas, enemy counts, spawn frequency, and enemy damage, and also increase clear rewards. At Legend, enemies become stronger while player health and damage are also boosted.

## Additional features and game details

### RaimugiRUN menu

Open it with `/raimugirun menu`.

| Button | Description |
|---|---|
| Status | View rebirth count, rank, EXP, and Mugi Points. |
| Buff Shop | Spend Mugi Points on buffs for the next game, such as extra health or mobility. |
| Reward Exchange | Spend Mugi Points on custom enchantments and other rewards. |
| Transfer Mugi Points | Send some or all of your Mugi Points to another online player. |
| Join Matchmaking | Enter matchmaking. |
| Rebirth | Appears at Legend with 999 EXP and opens a confirmation screen. |

#### Transfer Mugi Points

1. Select **Transfer Mugi Points** in the main menu.
2. Choose a recipient from the player list. The recipient must be online.
3. Choose `1`, `10`, `100`, `500`, or `1000` points, or select **Transfer all**.

You cannot transfer more points than you have or send points to yourself. Both players receive a confirmation message when the transfer succeeds.

### Spawn cap

The number of enemies that can exist in a stage at once is capped. The cap changes with rank and wave. When the cap is reached, new enemies stop spawning until existing enemies are cleared, which can slow quota progress.

### Commands

| Command | Description |
|---|---|
| `/raimugirun menu` | Open the menu. |
| `/raimugirun join [selector]` | Join matchmaking as yourself or selected players. |
| `/raimugirun leave [selector]` | Leave matchmaking as yourself or selected players. |

### Configuration for server operators

The file is `plugins/RaimugiRUN/config.yml`. Use spaces for YAML indentation and restart the server after editing.

| Setting | Description |
|---|---|
| `rooms.<room-id>.stage-id` | Stage IDs that the room can randomly select in normal mode. |
| `stages.<stage-id>` | Stage name, view location, player spawn, end location, and enemy spawn points. |
| `proxy-match.enabled` | Enables join requests from Velocity Matcher. |
| `rank-displays` | World and coordinates for rank displays. |
| `contest` | Enables Team Contest mode. |
| `contest-stages.<room-id>` | Fixed stage ID for each room during Contest mode. |
| `contest-special-waves` | Special waves for Contest Waves 1–3, in order. |
| `contest-weapons` | Weapons assigned to Contest player slots 1–4, in order. |
| `ranking-display` | Contest leaderboard location. |
| `custom.enable`, `custom.bounce` | Enables custom difficulty and sets its multiplier. |

Special wave values: `NONE`, `RUSH`, `DARKNESS`, `RAIDER_INVASION`, `CHASE`. Weapon values: `TRIDENT`, `CROSSBOW`, `MACE`, `BOW`, `SPEAR`, `RAMI_MOTOR_SPEAR`, `SWORD`, `RAMI_KAKUSAN`, `RAMI_GATLING`. Define every Contest stage ID under `stages`.

## Known bugs

No known issues at this time.

[Back to quick links](#quick-links)
