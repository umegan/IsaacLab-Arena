# IsaacLab-Arena 環境作成ガイド

## 概要
このガイドでは、IsaacLab-Arenaで新しい環境を作成するためのフローと、役立つヒントを概説します。

## フロー：新しい環境の作成

### 1. アセットの確認 (Identify Assets)
コードを書く前に、必要なアセットがライブラリに存在するか確認してください。
- **背景 (Backgrounds)**: `isaaclab_arena/assets/background_library.py` を確認 (例: `packing_table`, `kitchen`)。
- **オブジェクト (Objects)**: `isaaclab_arena/assets/object_library.py` を確認 (例: `tomato_soup_can`, `brown_box`)。
- **ロボット (Embodiments)**: `isaaclab_arena/embodiments/` を確認 (例: `franka`, `gr1`)。

### 2. 環境ファイルの作成 (Create the Environment File)
`isaaclab_arena/examples/example_environments/` に新しい Python ファイルを作成します。
*命名規則*: `[background]_[task]_environment.py` (例: `packing_table_pick_and_place_environment.py`)。

**構造**:
`ExampleEnvironmentBase` を継承し、以下を実装します：
1.  `name`: 環境の一意な文字列識別子。
2.  `get_env(self, args_cli)`: 
    -   `self.asset_registry.get_asset_by_name()` を使用してアセットをインスタンス化します。
    -   `Pose` を使用してオブジェクトの初期位置を設定します。
    -   これらのアセットを使用して `Scene` を作成します。
    -   `Task` (例: `PickAndPlaceTask`) をインスタンス化します。
    -   `IsaacLabArenaEnvironment` を返します。
3.  `add_cli_args(parser)`: 独自の CLI 引数を追加します (例: `--object` や `--teleop_device`)。

**テンプレート例**:
```python
from isaaclab_arena.examples.example_environments.example_environment_base import ExampleEnvironmentBase

class MyNewEnvironment(ExampleEnvironmentBase):
    name = "my_new_env"

    def get_env(self, args_cli):
        from isaaclab_arena.environments.isaaclab_arena_environment import IsaacLabArenaEnvironment
        from isaaclab_arena.scene.scene import Scene
        from isaaclab_arena.tasks.pick_and_place_task import PickAndPlaceTask
        
        # 1. アセットの取得
        background = self.asset_registry.get_asset_by_name("packing_table")()
        robot = self.asset_registry.get_asset_by_name("franka")(enable_cameras=args_cli.enable_cameras)
        
        # 2. シーンのセットアップ
        scene = Scene(assets=[background, robot])
        
        # 3. 環境を返す
        return IsaacLabArenaEnvironment(
            name=self.name,
            embodiment=robot,
            scene=scene,
            task=PickAndPlaceTask(...),
            teleop_device=None
        )

    @staticmethod
    def add_cli_args(parser):
        parser.add_argument("--object", type=str, default="cube")
```

### 3. CLIへの登録 (Register in CLI)
`isaaclab_arena/examples/example_environments/cli.py` を開きます。
1.  新しいクラスをインポートします。
2.  `ExampleEnvironments` 辞書に追加します。

```python
ExampleEnvironments = {
    ...
    MyNewEnvironment.name: MyNewEnvironment,
}
```

## Tips (ヒント)

*   **レジストリの使用**: クラスを直接インポートするのではなく、必ず `self.asset_registry.get_asset_by_name("name")` を使用してください。これにより、アセットシステムが正しく機能します。
*   **オブジェクト参照 (Object References)**: 背景の特定の部分（例：キッチンの特定の引き出し）と対話する必要がある場合は、`ObjectReference` を使用してください。
    ```python
    destination = ObjectReference(
        name="target_drawer",
        prim_path="{ENV_REGEX_NS}/kitchen/Drawer_01",
        parent_asset=background,
        object_type=ObjectType.RIGID,
    )
    ```
*   **座標系**: `initial_pose` を設定する際、座標は通常ワールド座標系です。テーブルや表面の「原点」がどこにあるかを理解するために、Background アセットの `initial_pose` を確認してください。
*   **CLI 引数**: `add_cli_args` で追加された引数は、`get_env` に `args_cli` 経由で渡されます。これを使用して、環境をパラメータ化（例：オブジェクトを動的に変更）できます。
