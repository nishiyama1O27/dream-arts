# dream-arts
#!/usr/bin/env python3
"""最長片道きっぷの旅

標準入力から「始点ID, 終点ID, 距離」の行を読み取り、
同じ点を2回通らない最長経路の点IDを1行ずつ出力する。

路線は無向（両方向に移動可能）として扱う。
最長単純経路は一般に全探索が必要な問題なので、
深さ優先探索＋枝刈り（上限評価）で解く。
"""

import sys
from collections import defaultdict

sys.setrecursionlimit(1000000)


def solve() -> None:
    # ---- 入力の読み取り ----
    # 同じ点の組に複数の辺がある場合は、最も長い辺だけを残す
    edge = {}
    nodes = set()
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        parts = [p.strip() for p in line.split(",")]
        if len(parts) != 3:
            continue
        u, v = int(parts[0]), int(parts[1])
        w = float(parts[2])
        nodes.add(u)
        nodes.add(v)
        if u == v:
            continue  # 自己ループは同じ点を2回通ることになるので使えない
        key = (u, v) if u < v else (v, u)
        if key not in edge or w > edge[key]:
            edge[key] = w

    if not nodes:
        return

    # ---- 隣接リスト（距離の大きい順に並べて、良い経路を早く見つける） ----
    adj = defaultdict(list)
    for (u, v), w in edge.items():
        adj[u].append((v, w))
        adj[v].append((u, w))
    for u in adj:
        adj[u].sort(key=lambda x: -x[1])

    # 各点について、接続する辺の最大距離。
    # 未訪問の点は高々1本の辺で経路に入るので、
    # 「現在の距離 + 未訪問点の最大辺の合計」は到達可能な距離の上限になる。
    max_edge = {u: (adj[u][0][1] if adj[u] else 0.0) for u in nodes}
    total_max = sum(max_edge.values())

    best_dist = -1.0
    best_path = []

    # ---- 貪欲法で初期の最良解を作る（枝刈りを効かせるため） ----
    for start in nodes:
        path = [start]
        visited = {start}
        dist = 0.0
        cur = start
        while True:
            nxt = None
            for v, w in adj[cur]:
                if v not in visited:
                    nxt = (v, w)
                    break
            if nxt is None:
                break
            v, w = nxt
            visited.add(v)
            path.append(v)
            dist += w
            cur = v
        if dist > best_dist:
            best_dist = dist
            best_path = list(path)

    # ---- 深さ優先探索＋枝刈り ----
    visited = set()
    path = []

    def dfs(cur: int, dist: float, remaining_max: float) -> None:
        nonlocal best_dist, best_path
        if dist > best_dist:
            best_dist = dist
            best_path = list(path)
        # 上限が現在の最良以下なら、これ以上伸ばしても勝てない
        if dist + remaining_max <= best_dist:
            return
        for v, w in adj[cur]:
            if v not in visited:
                visited.add(v)
                path.append(v)
                dfs(v, dist + w, remaining_max - max_edge[v])
                path.pop()
                visited.remove(v)

    for start in nodes:
        visited.add(start)
        path.append(start)
        dfs(start, 0.0, total_max - max_edge[start])
        path.pop()
        visited.remove(start)

    # ---- 出力（CRLF区切り） ----
    sys.stdout.write("\r\n".join(str(u) for u in best_path))
    if best_path:
        sys.stdout.write("\r\n")


if __name__ == "__main__":
    solve()
