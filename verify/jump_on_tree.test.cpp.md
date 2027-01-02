---
data:
  attributes:
    PROBLEM: https://judge.yosupo.jp/problem/jump_on_tree
    links:
    - https://judge.yosupo.jp/problem/jump_on_tree
  dependencies:
  - files:
    - filename: lca_binary_lifting.hpp
      icon: LIBRARY_ALL_AC
      path: tree/lca_binary_lifting.hpp
      title: LCA (Binary Lifting)
    type: Depends on
  - files: []
    type: Required by
  - files: []
    type: Verified with
  dependsOn:
  - tree/lca_binary_lifting.hpp
  embedded:
  - code: "// competitive-verifier: PROBLEM https://judge.yosupo.jp/problem/jump_on_tree\n\
      \n#include <iostream>\n#include <vector>\n\n#include \"tree/lca_binary_lifting.hpp\"\
      \n\nint main() {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\
      \n    int n, q;\n    std::cin >> n >> q;\n    std::vector<std::vector<int>>\
      \ graph(n);\n    for (int i = 0; i + 1 < n; ++i) {\n        int u, v;\n    \
      \    std::cin >> u >> v;\n        graph[u].push_back(v);\n        graph[v].push_back(u);\n\
      \    }\n\n    yesantikiss::BinaryLiftingLCA lca(graph);\n    while (q--) {\n\
      \        int u, v, k;\n        std::cin >> u >> v >> k;\n        std::cout <<\
      \ lca.jump(u, v, k) << '\\n';\n    }\n}\n"
    name: default
  - code: "#line 1 \"verify/jump_on_tree.test.cpp\"\n// competitive-verifier: PROBLEM\
      \ https://judge.yosupo.jp/problem/jump_on_tree\n\n#include <iostream>\n#include\
      \ <vector>\n\n#line 2 \"tree/lca_binary_lifting.hpp\"\n\n#include <algorithm>\n\
      #line 5 \"tree/lca_binary_lifting.hpp\"\n\nnamespace yesantikiss {\n    struct\
      \ BinaryLiftingLCA {\n        int n = 0;\n        int log = 1;\n        std::vector<int>\
      \ depth;\n        std::vector<int> parent;\n        std::vector<int> component;\n\
      \n        BinaryLiftingLCA() = default;\n\n        explicit BinaryLiftingLCA(\n\
      \            const std::vector<std::vector<int>>& graph, int root = 0) {\n \
      \           build(graph, root);\n        }\n\n        void build(const std::vector<std::vector<int>>&\
      \ graph, int root = 0) {\n            init(static_cast<int>(graph.size()));\n\
      \            if (n == 0) return;\n\n            build_component(graph, root,\
      \ 0);\n            build_table();\n        }\n\n        void build_forest(const\
      \ std::vector<std::vector<int>>& graph) {\n            init(static_cast<int>(graph.size()));\n\
      \n            int component_id = 0;\n            for (int root = 0; root < n;\
      \ ++root) {\n                if (parent[root] == -1) {\n                   \
      \ build_component(graph, root, component_id++);\n                }\n       \
      \     }\n            build_table();\n        }\n\n        int kth_ancestor(int\
      \ v, int k) const {\n            if (!contains(v) || k < 0 || parent[v] == -1)\
      \ return -1;\n            k = std::min(k, depth[v]);\n            for (int bit\
      \ = 0; bit < log; ++bit) {\n                if ((k >> bit) & 1) v = up_at(bit,\
      \ v);\n            }\n            return v;\n        }\n\n        int lca(int\
      \ a, int b) const {\n            if (!same_component(a, b)) return -1;\n   \
      \         if (depth[a] < depth[b]) std::swap(a, b);\n\n            a = kth_ancestor(a,\
      \ depth[a] - depth[b]);\n            if (a == b) return a;\n\n            for\
      \ (int bit = log - 1; bit >= 0; --bit) {\n                if (up_at(bit, a)\
      \ != up_at(bit, b)) {\n                    a = up_at(bit, a);\n            \
      \        b = up_at(bit, b);\n                }\n            }\n            return\
      \ parent[a];\n        }\n\n        int dist(int a, int b) const {\n        \
      \    int ancestor = lca(a, b);\n            if (ancestor == -1) return -1;\n\
      \            return depth[a] + depth[b] - 2 * depth[ancestor];\n        }\n\n\
      \        bool is_ancestor(int ancestor, int v) const {\n            return same_component(ancestor,\
      \ v) && lca(ancestor, v) == ancestor;\n        }\n\n        // a -> b \u30D1\
      \u30B9\u4E0A\u3067 a \u3092 0 \u756A\u76EE\u3068\u3059\u308B k \u756A\u76EE\u306E\
      \u9802\u70B9\u3092\u8FD4\u3059\u3002\n        int jump(int a, int b, int k)\
      \ const {\n            int ancestor = lca(a, b);\n            if (ancestor ==\
      \ -1 || k < 0) return -1;\n\n            int up_length = depth[a] - depth[ancestor];\n\
      \            int down_length = depth[b] - depth[ancestor];\n            if (k\
      \ > up_length + down_length) return -1;\n            if (k <= up_length) return\
      \ kth_ancestor(a, k);\n            return kth_ancestor(b, up_length + down_length\
      \ - k);\n        }\n\n    private:\n        std::vector<int> up;\n\n       \
      \ void init(int size) {\n            n = size;\n            log = 1;\n     \
      \       while ((1LL << log) <= std::max(1, n)) ++log;\n            depth.assign(n,\
      \ 0);\n            parent.assign(n, -1);\n            component.assign(n, -1);\n\
      \            up.assign(log * n, 0);\n        }\n\n        bool contains(int\
      \ v) const { return 0 <= v && v < n; }\n\n        bool same_component(int a,\
      \ int b) const {\n            return contains(a) && contains(b) && component[a]\
      \ != -1 &&\n                   component[a] == component[b];\n        }\n\n\
      \        int& up_at(int bit, int v) { return up[bit * n + v]; }\n        int\
      \ up_at(int bit, int v) const { return up[bit * n + v]; }\n\n        void build_component(const\
      \ std::vector<std::vector<int>>& graph,\n                             int root,\
      \ int component_id) {\n            parent[root] = root;\n            depth[root]\
      \ = 0;\n            component[root] = component_id;\n\n            std::vector<int>\
      \ order{root};\n            for (int i = 0; i < static_cast<int>(order.size());\
      \ ++i) {\n                int v = order[i];\n                for (int to : graph[v])\
      \ {\n                    if (parent[to] != -1) continue;\n                 \
      \   parent[to] = v;\n                    depth[to] = depth[v] + 1;\n       \
      \             component[to] = component_id;\n                    order.push_back(to);\n\
      \                }\n            }\n        }\n\n        void build_table() {\n\
      \            for (int v = 0; v < n; ++v) {\n                if (parent[v] !=\
      \ -1) up_at(0, v) = parent[v];\n            }\n            for (int bit = 1;\
      \ bit < log; ++bit) {\n                for (int v = 0; v < n; ++v) {\n     \
      \               if (parent[v] != -1) {\n                        up_at(bit, v)\
      \ = up_at(bit - 1, up_at(bit - 1, v));\n                    }\n            \
      \    }\n            }\n        }\n    };\n}\n#line 7 \"verify/jump_on_tree.test.cpp\"\
      \n\nint main() {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\
      \n    int n, q;\n    std::cin >> n >> q;\n    std::vector<std::vector<int>>\
      \ graph(n);\n    for (int i = 0; i + 1 < n; ++i) {\n        int u, v;\n    \
      \    std::cin >> u >> v;\n        graph[u].push_back(v);\n        graph[v].push_back(u);\n\
      \    }\n\n    yesantikiss::BinaryLiftingLCA lca(graph);\n    while (q--) {\n\
      \        int u, v, k;\n        std::cin >> u >> v >> k;\n        std::cout <<\
      \ lca.jump(u, v, k) << '\\n';\n    }\n}\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/jump_on_tree.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 1.4245187659999914
    environment: g++
    memory: 76.028
    name: almost_line_00
    status: AC
  - elapsed: 1.4650343640000045
    environment: g++
    memory: 76.024
    name: almost_line_01
    status: AC
  - elapsed: 1.639540464999996
    environment: g++
    memory: 76.056
    name: almost_line_02
    status: AC
  - elapsed: 1.486731012000007
    environment: g++
    memory: 75.98
    name: almost_line_03
    status: AC
  - elapsed: 0.6231362259999997
    environment: g++
    memory: 78.508
    name: almost_uni_00
    status: AC
  - elapsed: 0.5718533649999955
    environment: g++
    memory: 78.504
    name: almost_uni_01
    status: AC
  - elapsed: 0.0025604790000102184
    environment: g++
    memory: 3.596
    name: example_00
    status: AC
  - elapsed: 0.9707038029999921
    environment: g++
    memory: 75.912
    name: line_00
    status: AC
  - elapsed: 0.7190854360000003
    environment: g++
    memory: 76.468
    name: max_random_00
    status: AC
  - elapsed: 0.67464471400001
    environment: g++
    memory: 76.42
    name: max_random_01
    status: AC
  - elapsed: 0.5588188409999759
    environment: g++
    memory: 60.86
    name: random_00
    status: AC
  - elapsed: 0.6376017700000034
    environment: g++
    memory: 71.24
    name: random_01
    status: AC
  - elapsed: 0.21689901400000622
    environment: g++
    memory: 10.724
    name: random_02
    status: AC
  - elapsed: 0.6536707960000001
    environment: g++
    memory: 66.452
    name: random_03
    status: AC
  - elapsed: 0.740575892999999
    environment: g++
    memory: 44.868
    name: random_04
    status: AC
  - elapsed: 0.09653555500000266
    environment: g++
    memory: 3.676
    name: small_random_00
    status: AC
  - elapsed: 0.09452284100001407
    environment: g++
    memory: 3.668
    name: small_random_01
    status: AC
  - elapsed: 0.09706542300000365
    environment: g++
    memory: 3.644
    name: small_random_02
    status: AC
  - elapsed: 0.09864048500000422
    environment: g++
    memory: 3.696
    name: small_random_03
    status: AC
  - elapsed: 0.10553908500000375
    environment: g++
    memory: 3.524
    name: small_random_04
    status: AC
  - elapsed: 0.5501600340000152
    environment: g++
    memory: 78.728
    name: uni_00
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/jump_on_tree.test.cpp
layout: document
---
