---
data:
  attributes:
    PROBLEM: https://judge.yosupo.jp/problem/lca
    links:
    - https://judge.yosupo.jp/problem/lca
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
  - code: "// competitive-verifier: PROBLEM https://judge.yosupo.jp/problem/lca\n\n\
      #include <iostream>\n#include <vector>\n\n#include \"tree/lca_binary_lifting.hpp\"\
      \n\nint main() {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\
      \n    int n, q;\n    std::cin >> n >> q;\n    std::vector<std::vector<int>>\
      \ graph(n);\n    for (int v = 1; v < n; ++v) {\n        int parent;\n      \
      \  std::cin >> parent;\n        graph[parent].push_back(v);\n        graph[v].push_back(parent);\n\
      \    }\n\n    yesantikiss::BinaryLiftingLCA lca(graph);\n    while (q--) {\n\
      \        int u, v;\n        std::cin >> u >> v;\n        std::cout << lca.lca(u,\
      \ v) << '\\n';\n    }\n}\n"
    name: default
  - code: "#line 1 \"verify/lca_binary_lifting.test.cpp\"\n// competitive-verifier:\
      \ PROBLEM https://judge.yosupo.jp/problem/lca\n\n#include <iostream>\n#include\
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
      \    }\n            }\n        }\n    };\n}\n#line 7 \"verify/lca_binary_lifting.test.cpp\"\
      \n\nint main() {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\
      \n    int n, q;\n    std::cin >> n >> q;\n    std::vector<std::vector<int>>\
      \ graph(n);\n    for (int v = 1; v < n; ++v) {\n        int parent;\n      \
      \  std::cin >> parent;\n        graph[parent].push_back(v);\n        graph[v].push_back(parent);\n\
      \    }\n\n    yesantikiss::BinaryLiftingLCA lca(graph);\n    while (q--) {\n\
      \        int u, v;\n        std::cin >> u >> v;\n        std::cout << lca.lca(u,\
      \ v) << '\\n';\n    }\n}\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/lca_binary_lifting.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 0.7854034720000129
    environment: g++
    memory: 76.06
    name: almost_line_00
    status: AC
  - elapsed: 0.7659227169999951
    environment: g++
    memory: 76.056
    name: almost_line_01
    status: AC
  - elapsed: 0.5531636750000075
    environment: g++
    memory: 75.932
    name: binary_00
    status: AC
  - elapsed: 0.5156283939999753
    environment: g++
    memory: 75.928
    name: binary_01
    status: AC
  - elapsed: 0.5120768829999918
    environment: g++
    memory: 75.932
    name: binary_02
    status: AC
  - elapsed: 0.0025161970000056044
    environment: g++
    memory: 3.516
    name: example_00
    status: AC
  - elapsed: 0.4201729880000187
    environment: g++
    memory: 60.428
    name: line_00
    status: AC
  - elapsed: 0.45430307199998765
    environment: g++
    memory: 70.696
    name: line_01
    status: AC
  - elapsed: 0.12396175899999662
    environment: g++
    memory: 10.576
    name: line_02
    status: AC
  - elapsed: 0.10161344200000144
    environment: g++
    memory: 65.972
    name: line_03
    status: AC
  - elapsed: 0.11063691500001482
    environment: g++
    memory: 44.564
    name: line_04
    status: AC
  - elapsed: 0.5880721110000025
    environment: g++
    memory: 75.928
    name: max_line_00
    status: AC
  - elapsed: 0.5152817169999935
    environment: g++
    memory: 75.928
    name: max_line_01
    status: AC
  - elapsed: 0.4876554800000008
    environment: g++
    memory: 75.924
    name: max_line_02
    status: AC
  - elapsed: 0.48281530099998804
    environment: g++
    memory: 76.424
    name: max_random_00
    status: AC
  - elapsed: 0.5430390650000163
    environment: g++
    memory: 76.436
    name: max_random_01
    status: AC
  - elapsed: 0.5328972140000019
    environment: g++
    memory: 76.46
    name: max_random_02
    status: AC
  - elapsed: 0.7968164030000082
    environment: g++
    memory: 75.904
    name: path_graph_root_centroid_00
    status: AC
  - elapsed: 0.8092134690000137
    environment: g++
    memory: 75.92
    name: path_graph_root_centroid_01
    status: AC
  - elapsed: 0.8166581199999996
    environment: g++
    memory: 75.776
    name: path_graph_root_centroid_02
    status: AC
  - elapsed: 0.44842348600002424
    environment: g++
    memory: 60.808
    name: random_00
    status: AC
  - elapsed: 0.8091249679999919
    environment: g++
    memory: 71.232
    name: random_01
    status: AC
  - elapsed: 0.1403645210000093
    environment: g++
    memory: 10.72
    name: random_02
    status: AC
  - elapsed: 0.1969430480000085
    environment: g++
    memory: 66.4
    name: random_03
    status: AC
  - elapsed: 0.1546978519999982
    environment: g++
    memory: 44.868
    name: random_04
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/lca_binary_lifting.test.cpp
layout: document
---
