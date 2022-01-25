# Overview
3人麻雀用合法手生成プログラム。  
- [mjlegal](https://github.com/yuugata/mjlegal)

# Requirement
- コーディング規約対応
  * [pep8](https://pep8-ja.readthedocs.io/ja/latest/)
- コードの簡略化
  * mjaiプロトコル依存部の分離など不要な汎用性は排除する。GameStateにもmjai特有の状態(previous action)を入れることになるため。

# Feature
- mjaiプロトコルのクライアント(麻雀ゲーム状態更新)
- 麻雀ゲーム状態保持
- 合法手生成
# Module(BETA)
```
- mjlegal
  * client.py
  * legal.py
  * rule.py
  * state.py
  * tile.py
  * utils.py 
```

# Components(BETA)
| package | class | description |
| --- | --- | --- |
| ~~mjai~~ | ~~MjaiClient~~ | ~~mjaiプロトコルのクライアント(麻雀ゲーム状態更新)~~ |
| ~~mjai~~ | ~~MjaiLegal~~ | ~~合法手をmjai形式で返す~~ | 
| mjlegal.client | Client | 麻雀操作、GameStateの更新 |
| mjlegal.legal | Legal | 合法手生成 |
| mjlegal.rule | Rule | 麻雀ルールの設定情報を保持. プリセットも提供したい(天鳳ルール、雀魂ルール) |
| mjlegal.state | GameState | 麻雀ゲーム状態保持 |
| mjlegal.state | PlayerState | 麻雀player状態保持 |
| ~~mjlegal.state~~ | ~~ActionState~~ | ~~直前のActionをGameStateで保持する必要がある~~ |
| mjlegal.tile  | Tile | 麻雀牌オブジェクト |
| mjlegal.tile | TileUtil | Tile形式の変換 |
| ~~mjlegal.types~~ | ~~Meld~~ | ~~鳴きオブジェクト~~ |
| mjlegal.utils | -(global) | Mahjong機能の再利用可能なラッパ. 旧hand_tool |



# Sample code(BETA)
```python
from mjlegal.mjai import MjaiClient, MjaiLegal

# Mjai protocol client
client = Client()
client.update(mjai_receive_action)

# Get possible actions (pattern1)
legal = Legal()
possible_actions = mjailegal.get_possible_actions(client.game_state)

# A pon action is possible?
# A furo action is possible?
# 

# A reach action is possible?
can_declear_reach = legal.can_declear_reach(client.game_state) 
# True or False

# tiles?
possible_dahai_tiles = legal.dahai_tiles(client.game_state) 
# ['1m', '2m', '7z' ... ]

# Feature 
# iligal reson
furiten_tiles = legal.furiten_tiles
kuikae_tiles = legal.kuikae_tiles

# iligal reason?
try :
  client.receive(action)
expect MjLegalError as e :
  print(e.reason) # -> furiten, noten-reach, kuikae, invalid type etc...
  if e.type == MjLegalError.FURITEN :
    print("furiten")


```

# Plan
以下の順序で進めるのがよいと思われる
1. 外部公開IF(mjai.MjaiClient, mjai.MjaiLegal)だけを整えてTestableにする
2. 既存テストを外部公開IF(mjai.MjaiClient, mjai.MjaiLegal)を使用するように変更する
3. テストを壊さないように内部を改修する

# Release
- v0.0.1, Prototype
- v0.1.0, Beta