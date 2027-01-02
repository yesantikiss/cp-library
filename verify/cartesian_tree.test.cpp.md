---
data:
  attributes:
    PROBLEM: https://judge.yosupo.jp/problem/cartesian_tree
    links:
    - https://judge.yosupo.jp/problem/cartesian_tree
  dependencies:
  - files:
    - filename: cartesian_tree.hpp
      icon: LIBRARY_ALL_AC
      path: ds/cartesian_tree.hpp
      title: Cartesian Tree
    type: Depends on
  - files: []
    type: Required by
  - files: []
    type: Verified with
  dependsOn:
  - ds/cartesian_tree.hpp
  embedded:
  - code: "// competitive-verifier: PROBLEM https://judge.yosupo.jp/problem/cartesian_tree\n\
      \n#include <iostream>\n#include <vector>\n\n#include \"ds/cartesian_tree.hpp\"\
      \n\nint main() {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\
      \n    int n;\n    std::cin >> n;\n    std::vector<int> values(n);\n    for (int&\
      \ value : values) std::cin >> value;\n\n    yesantikiss::CartesianTree<int>\
      \ tree(values);\n    tree.par[tree.root] = tree.root;\n    for (int i = 0; i\
      \ < n; ++i) {\n        if (i != 0) std::cout << ' ';\n        std::cout << tree.par[i];\n\
      \    }\n    std::cout << '\\n';\n}\n"
    name: default
  - code: "#line 1 \"verify/cartesian_tree.test.cpp\"\n// competitive-verifier: PROBLEM\
      \ https://judge.yosupo.jp/problem/cartesian_tree\n\n#include <iostream>\n#include\
      \ <vector>\n\n#line 2 \"ds/cartesian_tree.hpp\"\n\n#include <functional>\n#line\
      \ 5 \"ds/cartesian_tree.hpp\"\n\nnamespace yesantikiss {\n    template <class\
      \ T, class Compare = std::less<T>>\n    struct CartesianTree {\n        int\
      \ n = 0;\n        std::vector<T> a;\n        std::vector<int> par, left, right;\n\
      \        int root = -1;\n        Compare comp;\n    \n        CartesianTree()\
      \ {}\n    \n        CartesianTree(const std::vector<T>& _a, Compare _comp =\
      \ Compare())\n            : n((int)_a.size()),\n              a(_a),\n     \
      \         par(n, -1),\n              left(n, -1),\n              right(n, -1),\n\
      \              root(-1),\n              comp(_comp) {\n            build();\n\
      \        }\n    \n        // comp(a[i], a[j]) == true \u306A\u3089 i \u306E\u65B9\
      \u304C j \u3088\u308A\u4E0A\u306B\u6765\u308B\n        // less<T>    : min Cartesian\
      \ Tree\n        // greater<T> : max Cartesian Tree\n        void build() {\n\
      \            std::vector<int> st;\n            st.reserve(n);\n    \n      \
      \      for (int i = 0; i < n; i++) {\n                int last = -1;\n    \n\
      \                while (!st.empty() && comp(a[i], a[st.back()])) {\n       \
      \             last = st.back();\n                    st.pop_back();\n      \
      \          }\n    \n                if (!st.empty()) {\n                   \
      \ par[i] = st.back();\n                    right[st.back()] = i;\n         \
      \       }\n    \n                if (last != -1) {\n                    par[last]\
      \ = i;\n                    left[i] = last;\n                }\n    \n     \
      \           st.push_back(i);\n            }\n    \n            for (int i =\
      \ 0; i < n; i++) {\n                if (par[i] == -1) {\n                  \
      \  root = i;\n                    break;\n                }\n            }\n\
      \        }\n    };\n}\n#line 7 \"verify/cartesian_tree.test.cpp\"\n\nint main()\
      \ {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\n \
      \   int n;\n    std::cin >> n;\n    std::vector<int> values(n);\n    for (int&\
      \ value : values) std::cin >> value;\n\n    yesantikiss::CartesianTree<int>\
      \ tree(values);\n    tree.par[tree.root] = tree.root;\n    for (int i = 0; i\
      \ < n; ++i) {\n        if (i != 0) std::cout << ' ';\n        std::cout << tree.par[i];\n\
      \    }\n    std::cout << '\\n';\n}\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/cartesian_tree.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 0.0751606150000157
    environment: g++
    memory: 23.016
    name: almost-decreasing_00
    status: AC
  - elapsed: 0.0357028940000248
    environment: g++
    memory: 12.52
    name: almost-decreasing_01
    status: AC
  - elapsed: 0.07561892500001477
    environment: g++
    memory: 26.852
    name: almost-increasing_00
    status: AC
  - elapsed: 0.03575317000002087
    environment: g++
    memory: 14.18
    name: almost-increasing_01
    status: AC
  - elapsed: 0.07483471799997687
    environment: g++
    memory: 22.976
    name: decreasing_00
    status: AC
  - elapsed: 0.03447830100000715
    environment: g++
    memory: 12.468
    name: decreasing_01
    status: AC
  - elapsed: 0.0016530049999801122
    environment: g++
    memory: 3.52
    name: example_00
    status: AC
  - elapsed: 0.0015645069999834504
    environment: g++
    memory: 3.576
    name: example_01
    status: AC
  - elapsed: 0.07488498200001459
    environment: g++
    memory: 26.824
    name: increasing_00
    status: AC
  - elapsed: 0.035269682999995666
    environment: g++
    memory: 14.136
    name: increasing_01
    status: AC
  - elapsed: 0.08160296100001574
    environment: g++
    memory: 22.96
    name: random_00
    status: AC
  - elapsed: 0.039104003000005605
    environment: g++
    memory: 12.468
    name: random_01
    status: AC
  - elapsed: 0.04772727399998189
    environment: g++
    memory: 14.768
    name: random_02
    status: AC
  - elapsed: 0.03663061999998263
    environment: g++
    memory: 11.876
    name: random_03
    status: AC
  - elapsed: 0.06657288499999936
    environment: g++
    memory: 19.176
    name: random_04
    status: AC
  - elapsed: 0.0016070570000010775
    environment: g++
    memory: 3.576
    name: small_00
    status: AC
  - elapsed: 0.0015746779999972205
    environment: g++
    memory: 3.624
    name: small_01
    status: AC
  - elapsed: 0.0015447520000009263
    environment: g++
    memory: 3.588
    name: small_02
    status: AC
  - elapsed: 0.0015451589999884163
    environment: g++
    memory: 3.576
    name: small_03
    status: AC
  - elapsed: 0.0016069269999832159
    environment: g++
    memory: 3.552
    name: small_04
    status: AC
  - elapsed: 0.0015493900000080885
    environment: g++
    memory: 3.576
    name: small_05
    status: AC
  - elapsed: 0.0015037560000052963
    environment: g++
    memory: 3.576
    name: small_06
    status: AC
  - elapsed: 0.0015689249999866206
    environment: g++
    memory: 3.608
    name: small_07
    status: AC
  - elapsed: 0.0015560620000201197
    environment: g++
    memory: 3.576
    name: small_08
    status: AC
  - elapsed: 0.0015036439999960294
    environment: g++
    memory: 3.532
    name: small_09
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/cartesian_tree.test.cpp
layout: document
---
