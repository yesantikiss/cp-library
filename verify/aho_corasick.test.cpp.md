---
data:
  attributes:
    PROBLEM: https://judge.yosupo.jp/problem/aho_corasick
    links:
    - https://judge.yosupo.jp/problem/aho_corasick
  dependencies:
  - files:
    - filename: aho_corasick.hpp
      icon: LIBRARY_ALL_AC
      path: string/aho_corasick.hpp
      title: Aho-Corasick automaton
    type: Depends on
  - files: []
    type: Required by
  - files: []
    type: Verified with
  dependsOn:
  - string/aho_corasick.hpp
  embedded:
  - code: "// competitive-verifier: PROBLEM https://judge.yosupo.jp/problem/aho_corasick\n\
      \n#include <iostream>\n#include <string>\n#include <vector>\n\n#include \"string/aho_corasick.hpp\"\
      \n\nint main() {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\
      \n    int n;\n    std::cin >> n;\n\n    yesantikiss::AhoCorasick<> aho;\n  \
      \  std::vector<int> terminal(n);\n    for (int& vertex : terminal) {\n     \
      \   std::string s;\n        std::cin >> s;\n        vertex = aho.add(s);\n \
      \   }\n    aho.build();\n\n    std::cout << aho.size() << '\\n';\n    for (int\
      \ vertex = 1; vertex < aho.size(); ++vertex) {\n        std::cout << aho.parent(vertex)\
      \ << ' ' << aho.link(vertex) << '\\n';\n    }\n    for (int i = 0; i < n; ++i)\
      \ {\n        if (i != 0) std::cout << ' ';\n        std::cout << terminal[i];\n\
      \    }\n    std::cout << '\\n';\n}\n"
    name: default
  - code: "#line 1 \"verify/aho_corasick.test.cpp\"\n// competitive-verifier: PROBLEM\
      \ https://judge.yosupo.jp/problem/aho_corasick\n\n#include <iostream>\n#include\
      \ <string>\n#include <vector>\n\n#line 2 \"string/aho_corasick.hpp\"\n\n#include\
      \ <array>\n#include <cassert>\n#include <queue>\n#line 8 \"string/aho_corasick.hpp\"\
      \n\nnamespace yesantikiss {\n    template<int SIGMA = 26, char BASE = 'a'>\n\
      \    struct AhoCorasick {\n        struct Node {\n            std::array<int,\
      \ SIGMA> nxt;\n            int link = 0;\n            int parent = -1;\n   \
      \         int pch = -1;\n    \n            Node(int parent = -1, int pch = -1)\n\
      \                : parent(parent), pch(pch) {\n                nxt.fill(-1);\n\
      \            }\n        };\n    \n        std::vector<Node> nodes;\n       \
      \ std::vector<int> order;\n    \n        AhoCorasick() {\n            nodes.emplace_back();\n\
      \        }\n    \n        int enc(char ch) const {\n            return ch -\
      \ BASE;\n        }\n    \n        int add(const std::string& s) {\n        \
      \    int v = 0;\n            for (char ch : s) {\n                int c = enc(ch);\n\
      \                assert(0 <= c && c < SIGMA);\n    \n                if (nodes[v].nxt[c]\
      \ == -1) {\n                    nodes[v].nxt[c] = (int)nodes.size();\n     \
      \               nodes.emplace_back(v, c);\n                }\n             \
      \   v = nodes[v].nxt[c];\n            }\n            return v;\n        }\n\
      \    \n        void build() {\n            std::queue<int> q;\n            order.clear();\n\
      \            order.push_back(0);\n    \n            for (int c = 0; c < SIGMA;\
      \ c++) {\n                int u = nodes[0].nxt[c];\n                if (u ==\
      \ -1) {\n                    nodes[0].nxt[c] = 0;\n                } else {\n\
      \                    nodes[u].link = 0;\n                    q.push(u);\n  \
      \              }\n            }\n    \n            while (!q.empty()) {\n  \
      \              int v = q.front();\n                q.pop();\n              \
      \  order.push_back(v);\n    \n                for (int c = 0; c < SIGMA; c++)\
      \ {\n                    int u = nodes[v].nxt[c];\n    \n                  \
      \  if (u == -1) {\n                        nodes[v].nxt[c] = nodes[nodes[v].link].nxt[c];\n\
      \                    } else {\n                        nodes[u].link = nodes[nodes[v].link].nxt[c];\n\
      \                        q.push(u);\n                    }\n               \
      \ }\n            }\n        }\n    \n        int move(int v, int c) const {\n\
      \            return nodes[v].nxt[c];\n        }\n    \n        int move(int\
      \ v, char ch) const {\n            return move(v, enc(ch));\n        }\n   \
      \ \n        int link(int v) const {\n            return nodes[v].link;\n   \
      \     }\n    \n        int parent(int v) const {\n            return nodes[v].parent;\n\
      \        }\n    \n        int size() const {\n            return (int)nodes.size();\n\
      \        }\n    };\n}\n#line 8 \"verify/aho_corasick.test.cpp\"\n\nint main()\
      \ {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\n \
      \   int n;\n    std::cin >> n;\n\n    yesantikiss::AhoCorasick<> aho;\n    std::vector<int>\
      \ terminal(n);\n    for (int& vertex : terminal) {\n        std::string s;\n\
      \        std::cin >> s;\n        vertex = aho.add(s);\n    }\n    aho.build();\n\
      \n    std::cout << aho.size() << '\\n';\n    for (int vertex = 1; vertex < aho.size();\
      \ ++vertex) {\n        std::cout << aho.parent(vertex) << ' ' << aho.link(vertex)\
      \ << '\\n';\n    }\n    for (int i = 0; i < n; ++i) {\n        if (i != 0) std::cout\
      \ << ' ';\n        std::cout << terminal[i];\n    }\n    std::cout << '\\n';\n\
      }\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/aho_corasick.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 0.1538086350000043
    environment: g++
    memory: 124.776
    name: almost_single_00
    status: AC
  - elapsed: 0.1717582179999937
    environment: g++
    memory: 124.768
    name: almost_single_01
    status: AC
  - elapsed: 0.16585120300000256
    environment: g++
    memory: 124.852
    name: almost_single_02
    status: AC
  - elapsed: 0.13927634400000954
    environment: g++
    memory: 122.352
    name: almost_single_03
    status: AC
  - elapsed: 0.14975479400000324
    environment: g++
    memory: 124.748
    name: almost_single_04
    status: AC
  - elapsed: 0.16620714899998745
    environment: g++
    memory: 124.772
    name: almost_single_05
    status: AC
  - elapsed: 0.15508169999999666
    environment: g++
    memory: 122.632
    name: almost_single_06
    status: AC
  - elapsed: 0.12527074799999127
    environment: g++
    memory: 122.412
    name: almost_single_07
    status: AC
  - elapsed: 0.0068086429999993925
    environment: g++
    memory: 3.98
    name: bfs_00
    status: AC
  - elapsed: 0.031730409999994436
    environment: g++
    memory: 18.692
    name: bfs_01
    status: AC
  - elapsed: 0.0541329109999964
    environment: g++
    memory: 33.756
    name: bfs_02
    status: AC
  - elapsed: 0.0822330790000052
    environment: g++
    memory: 36.18
    name: bfs_03
    status: AC
  - elapsed: 0.0017157699999899023
    environment: g++
    memory: 3.624
    name: example_00
    status: AC
  - elapsed: 0.0015879919999974845
    environment: g++
    memory: 3.556
    name: example_01
    status: AC
  - elapsed: 0.001564981000001353
    environment: g++
    memory: 3.596
    name: example_02
    status: AC
  - elapsed: 0.001556166000000303
    environment: g++
    memory: 3.564
    name: example_03
    status: AC
  - elapsed: 0.17351140600000292
    environment: g++
    memory: 124.768
    name: fibonacci_00
    status: AC
  - elapsed: 0.1698641589999994
    environment: g++
    memory: 124.768
    name: fibonacci_01
    status: AC
  - elapsed: 0.17561569199999383
    environment: g++
    memory: 124.736
    name: fibonacci_02
    status: AC
  - elapsed: 0.17266884600000765
    environment: g++
    memory: 123.008
    name: fibonacci_03
    status: AC
  - elapsed: 0.17232648800001016
    environment: g++
    memory: 124.776
    name: fibonacci_04
    status: AC
  - elapsed: 0.17164374200000054
    environment: g++
    memory: 124.796
    name: fibonacci_05
    status: AC
  - elapsed: 0.159219400000012
    environment: g++
    memory: 124.724
    name: fibonacci_06
    status: AC
  - elapsed: 0.1720830019999937
    environment: g++
    memory: 122.312
    name: fibonacci_07
    status: AC
  - elapsed: 0.16575539999999478
    environment: g++
    memory: 124.776
    name: fibonacci_08
    status: AC
  - elapsed: 0.17407624499999486
    environment: g++
    memory: 124.816
    name: fibonacci_09
    status: AC
  - elapsed: 0.1634705580000002
    environment: g++
    memory: 124.636
    name: fibonacci_10
    status: AC
  - elapsed: 0.16994366600000888
    environment: g++
    memory: 122.348
    name: fibonacci_11
    status: AC
  - elapsed: 0.17259527800000285
    environment: g++
    memory: 124.724
    name: fibonacci_12
    status: AC
  - elapsed: 0.16756630199999734
    environment: g++
    memory: 124.74
    name: fibonacci_13
    status: AC
  - elapsed: 0.16912376999999879
    environment: g++
    memory: 124.696
    name: fibonacci_14
    status: AC
  - elapsed: 0.17831546499999718
    environment: g++
    memory: 122.608
    name: fibonacci_15
    status: AC
  - elapsed: 0.04260666599999752
    environment: g++
    memory: 7.404
    name: random_00
    status: AC
  - elapsed: 0.03777499599999601
    environment: g++
    memory: 6.096
    name: random_01
    status: AC
  - elapsed: 0.14023326400000258
    environment: g++
    memory: 66.48
    name: random_02
    status: AC
  - elapsed: 0.20916379799999163
    environment: g++
    memory: 122.376
    name: random_03
    status: AC
  - elapsed: 0.16680947999999773
    environment: g++
    memory: 124.768
    name: random_04
    status: AC
  - elapsed: 0.16182049200000392
    environment: g++
    memory: 124.78
    name: random_05
    status: AC
  - elapsed: 0.16435118600000465
    environment: g++
    memory: 124.7
    name: random_06
    status: AC
  - elapsed: 0.1865220389999962
    environment: g++
    memory: 124.796
    name: random_07
    status: AC
  - elapsed: 0.04681869099999858
    environment: g++
    memory: 7.264
    name: random_08
    status: AC
  - elapsed: 0.03417885300000023
    environment: g++
    memory: 6.096
    name: random_09
    status: AC
  - elapsed: 0.06342237699999487
    environment: g++
    memory: 33.972
    name: random_10
    status: AC
  - elapsed: 0.24036726399999964
    environment: g++
    memory: 122.428
    name: random_11
    status: AC
  - elapsed: 0.1608407129999989
    environment: g++
    memory: 124.744
    name: random_12
    status: AC
  - elapsed: 0.17364299999999844
    environment: g++
    memory: 124.748
    name: random_13
    status: AC
  - elapsed: 0.179662062999995
    environment: g++
    memory: 124.74
    name: random_14
    status: AC
  - elapsed: 0.18094074399999727
    environment: g++
    memory: 124.672
    name: random_15
    status: AC
  - elapsed: 0.04275131800000054
    environment: g++
    memory: 7.392
    name: random_16
    status: AC
  - elapsed: 0.03945591400000126
    environment: g++
    memory: 6.2
    name: random_17
    status: AC
  - elapsed: 0.014642815000001974
    environment: g++
    memory: 4.584
    name: random_18
    status: AC
  - elapsed: 0.2237172110000074
    environment: g++
    memory: 122.42
    name: random_19
    status: AC
  - elapsed: 0.16360310400000344
    environment: g++
    memory: 124.776
    name: random_20
    status: AC
  - elapsed: 0.16169186999999852
    environment: g++
    memory: 124.7
    name: random_21
    status: AC
  - elapsed: 0.17100067500000193
    environment: g++
    memory: 124.696
    name: random_22
    status: AC
  - elapsed: 0.19411282299999755
    environment: g++
    memory: 124.78
    name: random_23
    status: AC
  - elapsed: 0.16701542199999153
    environment: g++
    memory: 124.78
    name: short_period_00
    status: AC
  - elapsed: 0.11325826499999891
    environment: g++
    memory: 123.468
    name: short_period_01
    status: AC
  - elapsed: 0.13775432399999943
    environment: g++
    memory: 123.404
    name: short_period_02
    status: AC
  - elapsed: 0.028449246999997513
    environment: g++
    memory: 18.424
    name: short_period_03
    status: AC
  - elapsed: 0.16778772899999694
    environment: g++
    memory: 124.776
    name: short_period_04
    status: AC
  - elapsed: 0.1651863060000096
    environment: g++
    memory: 124.8
    name: short_period_05
    status: AC
  - elapsed: 0.07565012000000593
    environment: g++
    memory: 63.196
    name: short_period_06
    status: AC
  - elapsed: 0.033371931000004906
    environment: g++
    memory: 18.416
    name: short_period_07
    status: AC
  - elapsed: 0.16861293199998784
    environment: g++
    memory: 124.78
    name: short_period_08
    status: AC
  - elapsed: 0.1654124179999883
    environment: g++
    memory: 124.816
    name: short_period_09
    status: AC
  - elapsed: 0.09281821000000434
    environment: g++
    memory: 64.308
    name: short_period_10
    status: AC
  - elapsed: 0.06544259999999724
    environment: g++
    memory: 63.008
    name: short_period_11
    status: AC
  - elapsed: 0.16128905399999383
    environment: g++
    memory: 124.78
    name: short_period_12
    status: AC
  - elapsed: 0.1669573830000104
    environment: g++
    memory: 124.748
    name: short_period_13
    status: AC
  - elapsed: 0.16072975800000222
    environment: g++
    memory: 123.508
    name: short_period_14
    status: AC
  - elapsed: 0.1476771920000033
    environment: g++
    memory: 122.28
    name: short_period_15
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/aho_corasick.test.cpp
layout: document
---
