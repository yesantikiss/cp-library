---
data:
  attributes:
    PROBLEM: https://judge.yosupo.jp/problem/unionfind
    links:
    - https://judge.yosupo.jp/problem/unionfind
  dependencies:
  - files:
    - filename: potential_dsu.hpp
      icon: LIBRARY_ALL_AC
      path: ds/potential_dsu.hpp
      title: "\u30DD\u30C6\u30F3\u30B7\u30E3\u30EB\u4ED8\u304D Union-Find"
    type: Depends on
  - files: []
    type: Required by
  - files: []
    type: Verified with
  dependsOn:
  - ds/potential_dsu.hpp
  embedded:
  - code: "// competitive-verifier: PROBLEM https://judge.yosupo.jp/problem/unionfind\n\
      \n#include <iostream>\n\n#include \"ds/potential_dsu.hpp\"\n\nint main() {\n\
      \    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\n    int\
      \ n, q;\n    std::cin >> n >> q;\n\n    yesantikiss::potential_dsu<int> dsu(n);\n\
      \    while (q--) {\n        int type, u, v;\n        std::cin >> type >> u >>\
      \ v;\n        if (type == 0) {\n            dsu.merge(u, v, 0);\n        } else\
      \ {\n            std::cout << dsu.same(u, v) << '\\n';\n        }\n    }\n}\n"
    name: default
  - code: "#line 1 \"verify/unionfind.test.cpp\"\n// competitive-verifier: PROBLEM\
      \ https://judge.yosupo.jp/problem/unionfind\n\n#include <iostream>\n\n#line\
      \ 2 \"ds/potential_dsu.hpp\"\n\n#include <algorithm>\n#include <vector>\n\n\
      namespace yesantikiss {\n    // ACL dsu \u98A8 + \u30DD\u30C6\u30F3\u30B7\u30E3\
      \u30EB(\u5DEE\u5206)\u7BA1\u7406\n    // \u53C2\u8003: https://github.com/drken1215/algorithm/blob/master/DataStructureBasic/weighted_union_find.cpp\
      \ (CC0)\n    // \u7D04\u675F: merge(a,b,w) \u306F pot[b] - pot[a] = w \u3092\
      \u8FFD\u52A0\u3059\u308B\n    //      diff(a,b)    \u306F pot[b] - pot[a] \u3092\
      \u8FD4\u3059\uFF08\u540C\u4E00\u6210\u5206\u306E\u3068\u304D\u306E\u307F\u547C\
      \u3076\uFF09\n    template <class T>\n    struct potential_dsu {\n        int\
      \ n;\n        std::vector<int> parent_or_size; // root: -size, else: parent\n\
      \        std::vector<T> diff_weight;      // diff_weight[v] = pot[v] - pot[parent[v]]\
      \ (root\u306F0)\n    \n        potential_dsu() : n(0) {}\n        explicit potential_dsu(int\
      \ n_) { init(n_); }\n    \n        void init(int n_) {\n            n = n_;\n\
      \            parent_or_size.assign(n, -1);\n            diff_weight.assign(n,\
      \ T{}); // 0\n        }\n    \n        // leader \u3092\u6C42\u3081\u3064\u3064\
      \u3001diff_weight \u3092 root \u57FA\u6E96\u306B\u7573\u307F\u8FBC\u3080\n \
      \       int leader(int a) {\n            if (parent_or_size[a] < 0) return a;\n\
      \            int p = parent_or_size[a];\n            int r = leader(p);\n  \
      \          diff_weight[a] += diff_weight[p];\n            parent_or_size[a]\
      \ = r;\n            return r;\n        }\n    \n        bool same(int a, int\
      \ b) { return leader(a) == leader(b); }\n    \n        int size(int a) { return\
      \ -parent_or_size[leader(a)]; }\n    \n        // pot[a] - pot[leader(a)]\n\
      \        T potential(int a) {\n            leader(a);\n            return diff_weight[a];\n\
      \        }\n    \n        // pot[b] - pot[a]\n        T diff(int a, int b) {\n\
      \            // \u547C\u3073\u51FA\u3057\u5074\u3067 same(a,b) \u3092\u4FDD\u8A3C\
      \uFF08ACL dsu \u3068\u540C\u69D8\u306B\u672A\u5B9A\u7FA9\u6271\u3044\uFF09\n\
      \            return potential(b) - potential(a);\n        }\n    \n        //\
      \ pot[b] - pot[a] = w \u3092\u8FFD\u52A0\u3057\u3066\u30DE\u30FC\u30B8\uFF08\
      ACL dsu \u3068\u540C\u3058\u304F leader \u3092\u8FD4\u3059\uFF09\n        int\
      \ merge(int a, int b, T w) {\n            w += potential(a);\n            w\
      \ -= potential(b);\n            int x = leader(a), y = leader(b);\n        \
      \    if (x == y) return x;\n    \n            // union by size (ACL dsu \u98A8\
      )\n            if (-parent_or_size[x] < -parent_or_size[y]) {\n            \
      \    std::swap(x, y);\n                w = -w;\n            }\n    \n      \
      \      parent_or_size[x] += parent_or_size[y];\n            parent_or_size[y]\
      \ = x;\n            diff_weight[y] = w; // pot[y] - pot[x] = w\n           \
      \ return x;\n        }\n    \n        std::vector<std::vector<int>> groups()\
      \ {\n            std::vector<int> leader_buf(n), group_size(n);\n          \
      \  for (int i = 0; i < n; i++) {\n                leader_buf[i] = leader(i);\n\
      \                group_size[leader_buf[i]]++;\n            }\n            std::vector<std::vector<int>>\
      \ result(n);\n            for (int i = 0; i < n; i++) result[i].reserve(group_size[i]);\n\
      \            for (int i = 0; i < n; i++) result[leader_buf[i]].push_back(i);\n\
      \            result.erase(std::remove_if(result.begin(), result.end(),\n   \
      \                                [](const auto& v) { return v.empty(); }),\n\
      \                         result.end());\n            return result;\n     \
      \   }\n    };\n}\n#line 6 \"verify/unionfind.test.cpp\"\n\nint main() {\n  \
      \  std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\n    int\
      \ n, q;\n    std::cin >> n >> q;\n\n    yesantikiss::potential_dsu<int> dsu(n);\n\
      \    while (q--) {\n        int type, u, v;\n        std::cin >> type >> u >>\
      \ v;\n        if (type == 0) {\n            dsu.merge(u, v, 0);\n        } else\
      \ {\n            std::cout << dsu.same(u, v) << '\\n';\n        }\n    }\n}\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/unionfind.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 0.002333601000003682
    environment: g++
    memory: 3.588
    name: example_00
    status: AC
  - elapsed: 0.0322776929999975
    environment: g++
    memory: 4.432
    name: max_random_00
    status: AC
  - elapsed: 0.03331521199999088
    environment: g++
    memory: 4.704
    name: max_random_01
    status: AC
  - elapsed: 0.029832819999995763
    environment: g++
    memory: 3.94
    name: max_random_02
    status: AC
  - elapsed: 0.026273468999988836
    environment: g++
    memory: 5.04
    name: path_00
    status: AC
  - elapsed: 0.026943454999980077
    environment: g++
    memory: 5.092
    name: path_01
    status: AC
  - elapsed: 0.026641255999976465
    environment: g++
    memory: 4.916
    name: path_02
    status: AC
  - elapsed: 0.02718255299998873
    environment: g++
    memory: 4.964
    name: path_03
    status: AC
  - elapsed: 0.023795204999998987
    environment: g++
    memory: 4.452
    name: random_00
    status: AC
  - elapsed: 0.024426250000004757
    environment: g++
    memory: 4.708
    name: random_01
    status: AC
  - elapsed: 0.018867139000008137
    environment: g++
    memory: 3.936
    name: random_02
    status: AC
  - elapsed: 0.006097447000001921
    environment: g++
    memory: 4.72
    name: random_03
    status: AC
  - elapsed: 0.014987101000002667
    environment: g++
    memory: 3.744
    name: random_04
    status: AC
  - elapsed: 0.02173371999998608
    environment: g++
    memory: 3.888
    name: random_05
    status: AC
  - elapsed: 0.018324616000001015
    environment: g++
    memory: 4.96
    name: random_06
    status: AC
  - elapsed: 0.00364133200000083
    environment: g++
    memory: 4.192
    name: random_07
    status: AC
  - elapsed: 0.007955999000017755
    environment: g++
    memory: 3.688
    name: random_08
    status: AC
  - elapsed: 0.03057093199998917
    environment: g++
    memory: 4.324
    name: random_09
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/unionfind.test.cpp
layout: document
---
