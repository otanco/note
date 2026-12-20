# レッスン 10  -  AoT (Atom of Thought)  -  これで腑に落ちた

## どのような問いに答えているのか？

**「制御性を損なわずに計画をスケールさせるにはどうすればよいか？」**

複雑なタスクには、依存関係を持つ多くのアクションが必要となる。並列に実行できるアクションもあれば、待機しなければならないものもある。AoT (Atom of Thought) は依存関係グラフを構築し、複雑なワークフローの安全かつ効率的な実行を可能にする。

## 作成するもの

以下の機能を備えたAoTシステム：
- ノードと依存関係からなる依存関係グラフを作成する
- 実行前にグラフ構造を検証する
- 依存関係に従ってアクションを実行する
- 独立したアクションの並列実行を可能にする

## 新たに導入される概念

### 1. アトミックプランニング

**アトミックプランニング**とは、各ノードがアトミックなアクションとなる依存関係グラフとして計画を作成することを指す。ノードは他のノードに依存することができ、これにより明示的な実行順序が定まる。

これは、レッスン08の計画とレッスン09のアトミックアクションを自然に組み合わせ、さらに依存関係の追跡機能を加えたものである。

### 2. 依存関係の解決

**依存関係の解決**により、正しい実行順序が決定される。依存関係のないアクションは即座に実行できる。依存関係のあるアクションは、その依存関係が完了するまで待機する。

これにより、順序制約を遵守しつつ、独立したアクションを並列に実行することが可能になる。

### 3. 検証済み実行

**検証済み実行**とは、実行前にグラフ構造を確認することを指す。すべての依存関係は有効か？循環依存はないか？必要なノードはすべて揃っているか？

検証により、実行開始前に構造上のエラーを検出できる。

## コード

`agent/planner.py` を参照し、`create_aot_graph()` 関数を確認してほしい：

```python
def create_aot_graph(llm: LocalLLM, goal: str) -> dict | None:
    """
    Generate an AoT execution graph.
    
    Used in: Lesson 10
    
    Args:
        llm: The language model to use
        goal: The goal to achieve
        
    Returns:
        AoT graph with nodes and dependencies, or None if generation failed
    """
    from shared.utils import extract_json_from_text
    
    prompt = f"""Create an execution graph to achieve the goal. Respond with ONLY valid JSON.

CRITICAL INSTRUCTIONS:
1. Respond with ONLY valid JSON
2. No explanations, no markdown, no other text
3. Start your response with {{ and end with }}

Required JSON format:
{{
  "nodes": [
    {{"id": "1", "action": "action_name", "depends_on": []}},
    {{"id": "2", "action": "action_name", "depends_on": ["1"]}}
  ]
}}

Each node must have:
- "id": unique identifier (string)
- "action": what to do (string)
- "depends_on": list of node IDs that must complete first (list of strings)

Goal: {goal}

Response (JSON only):"""
    
    for attempt in range(3):
        response = llm.generate(prompt, temperature=0.0)
        graph = extract_json_from_text(response)
        
        if graph and "nodes" in graph and isinstance(graph["nodes"], list):
            # Validate node structure
            node_ids = set()
            for node in graph["nodes"]:
                if "id" not in node or "action" not in node or "depends_on" not in node:
                    break
                node_ids.add(node["id"])
            else:
                # All nodes valid, check dependencies reference valid nodes
                for node in graph["nodes"]:
                    for dep in node.get("depends_on", []):
                        if dep not in node_ids:
                            break
                    else:
                        continue
                    break
                else:
                    return graph
    
    return None
```

また、`agent/agent.py` では：

```python
def create_aot_plan(self, goal: str) -> dict | None:
    """
    Generate an AoT execution graph.
    
    Lesson 10 version.
    
    Args:
        goal: The goal to achieve
        
    Returns:
        AoT graph with atomic nodes and dependencies
    """
    return create_aot_graph(self.llm, goal)

def execute_aot_plan(self, graph: dict) -> list:
    """
    Execute an AoT graph respecting dependencies.
    
    Args:
        graph: AoT graph
        
    Returns:
        List of execution results
    """
    def execute_action(action: str):
        # Placeholder for actual action execution
        return f"Executed: {action}"
    
    return execute_graph(graph, execute_action)
```

注意点：
- **グラフ構造** - ID、アクション、依存関係を持つノード
- **検証** - すべての依存関係が有効なノードを参照しているかを確認する
- **依存関係の解決** - execute_graph 関数が順序付けを処理する
- **拡張性** - 後から並列実行を追加しやすい

## 実行方法

`complete_example.py` を参照し、`lesson_10_aot()` メソッドを確認してほしい：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

graph = agent.create_aot_plan("Research and write article")
print(f"AoT graph: {graph}")

if graph:
    results = agent.execute_aot_plan(graph)
    print(f"Execution results: {results}")
```

![思考の原子グラフ](../diagrams/lesson-10-atom-of-thoght.png)

## レッスン09と比較する

**レッスン09（アトミックアクション）：**

```
Step -> Atomic action: {"action": "...", "inputs": {...}}
```

単一ステップをアトミックアクションに変換。

**レッスン10（AoT）：**

```
Goal -> Graph: {
  nodes: [
    {id: "1", action: "...", depends_on: []},
    {id: "2", action: "...", depends_on: ["1"]}
  ]
}
```

明示的な依存関係を持つ複数のアトミックアクション。

## 重要なポイント

### AoTは不可避である

この時点で、AoTは高度な手法というより、**不可避**なものに感じられる。それは、計画（レッスン08）、アトミックアクション（レッスン09）、そして依存関係の追加という自然な進化の過程だ。個々の要素を理解すれば、グラフ構造も完全に腑に落ちる。

### 高度な推論ではない

AoTはより賢い思考ではなく、**より優れた構造**である：
- 各ノードは検証済みである（レッスン09より）
- 依存関係は明示的である（本レッスンで新規導入）
- 実行は決定論的である（順序を遵守する）
- 失敗は封じ込められている（個々のノードに限定される）

### 構造がスケールを可能にする

依存関係を追加することで、多くのアクションを伴う複雑なワークフローを扱えるようになる。依存関係によって以下が可能になる：
- 独立したアクションの並列実行
- 明確な実行順序
- デバッグの容易化（何が何に依存しているかが明確になる）

### 検証が鍵となる

グラフ構造は実行前に検証する必要がある。循環依存、ノードの欠落、または無効な参照は早期に検出しなければならない。

## よくある問題

**「循環依存」**
- 検証でこれを検出すべきである
- 依存関係が有向非巡回グラフ（DAG）を形成しているか確認する
- 検証にサイクル検出機能の追加を検討する

**「依存関係が存在しないノードを参照している」**
- 検証でこれをチェックする
- 依存関係にあるすべてのノードIDがグラフ内に存在していることを確認する
- より体系的なID生成を検討する

**「実行順序が正しくないようだ」**
- 依存関係が正しく指定されているか確認する
- execute_graphが依存関係を遵守しているか確認する
- 順序を把握するために実行ログの追加を検討する

## 演習問題

1. 異なる依存構造を持つグラフを作成する
2. 循環依存を作成して、検証で検出できるか試す
3. 依存関係がある場合とない場合で、実行順序を比較する
4. 並列実行と逐次実行を試してみる

## 最終的な考察

これで、以下の機能を備えたエージェントを構築できました：
1. LLMと対話する ([レッスン 01](01_basic_llm_chat.md))
2. 一貫した挙動を示す ([レッスン 02](02_system_prompt.md))
3. 検証済みの出力を生成する ([レッスン 03](03_structured_output.md))
4. 意思決定を行う ([レッスン 04](04_decision_making.md))
5. ツールを使用する ([レッスン 05](05_tools.md))
6. ループで動作する ([レッスン 06](06_agent_loop.md))
7. 情報を記憶する ([レッスン 07](07_memory.md))
8. 行動を計画する ([レッスン 08](08_planning.md))
9. 安全に実行する ([レッスン 09](09_atomic_actions.md))
10. 依存関係に応じて拡張する ([レッスン 10](10_atom_of_thought.md))

そして、**すべてがどのように動作するのかを正確に**理解できている。魔法も隠れた推論もない。あるのは構造、検証、そして明示的な実行だけだ。

---

**重要なポイント：** AoTは構造であり、魔法ではない。エージェントはシステムであり、心ではない。依存関係グラフにより、制御性と予測可能性を維持したまま、複雑なワークフローを実現できる。