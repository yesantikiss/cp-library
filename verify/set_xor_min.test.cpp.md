---
data:
  attributes:
    PROBLEM: https://judge.yosupo.jp/problem/set_xor_min
    links:
    - https://judge.yosupo.jp/problem/set_xor_min
  dependencies:
  - files:
    - filename: binary_trie.hpp
      icon: LIBRARY_ALL_AC
      path: ds/binary_trie.hpp
      title: Binary Trie
    type: Depends on
  - files: []
    type: Required by
  - files: []
    type: Verified with
  dependsOn:
  - ds/binary_trie.hpp
  embedded:
  - code: "// competitive-verifier: PROBLEM https://judge.yosupo.jp/problem/set_xor_min\n\
      \n#include <iostream>\n\n#include \"ds/binary_trie.hpp\"\n\nint main() {\n \
      \   std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\n    int\
      \ q;\n    std::cin >> q;\n\n    yesantikiss::BinaryTrie<30> values;\n    while\
      \ (q--) {\n        int type;\n        unsigned long long x;\n        std::cin\
      \ >> type >> x;\n\n        if (type == 0) {\n            if (!values.contains(x))\
      \ values.insert(x);\n        } else if (type == 1) {\n            values.erase(x);\n\
      \        } else {\n            std::cout << values.min_element(x) << '\\n';\n\
      \        }\n    }\n}\n"
    name: default
  - code: "#line 1 \"verify/set_xor_min.test.cpp\"\n// competitive-verifier: PROBLEM\
      \ https://judge.yosupo.jp/problem/set_xor_min\n\n#include <iostream>\n\n#line\
      \ 2 \"ds/binary_trie.hpp\"\n\n#include <cassert>\n#include <vector>\n\nnamespace\
      \ yesantikiss {\n    template<int B>\n    struct BinaryTrie {\n        static_assert(0\
      \ < B && B <= 63);\n        using ull = unsigned long long;\n    \n        struct\
      \ Node {\n            int ch[2];\n            long long cnt; // subtree size\
      \ (with multiplicity)\n            long long end; // exact value count at leaf\n\
      \            Node() : ch{-1, -1}, cnt(0), end(0) {}\n        };\n    \n    \
      \    std::vector<Node> tr;\n        BinaryTrie() { tr.emplace_back(); }\n  \
      \  \n        long long size() const { return tr[0].cnt; }\n        bool empty()\
      \ const { return size() == 0; }\n    \n        void insert(ull x) { add_raw(x,\
      \ +1); }\n    \n        // erase one occurrence; returns false if not present\n\
      \        bool erase(ull x) {\n            if (count_raw(x) == 0) return false;\n\
      \            add_raw(x, -1);\n            return true;\n        }\n    \n  \
      \      // count/contains in {v xor T} multiset (T=0 => normal)\n        long\
      \ long count(ull v, ull T = 0) const { return count_raw(v ^ T); }\n        bool\
      \ contains(ull v, ull T = 0) const { return count(v, T) > 0; }\n    \n     \
      \   // kth (0-index) in sorted {x xor T}\n        ull kth(long long k, ull T\
      \ = 0) const {\n            assert(0 <= k && k < size());\n            int v\
      \ = 0;\n            ull y = 0;\n    \n            for (int b = B - 1; b >= 0;\
      \ --b) {\n                int tb = (T >> b) & 1ULL;\n                int pref\
      \ = tb;      // ybit=0 needs xbit=tb\n                int other = tb ^ 1;\n\
      \    \n                int vp = tr[v].ch[pref];\n                long long cnt_pref\
      \ = (vp == -1 ? 0 : tr[vp].cnt);\n    \n                if (k < cnt_pref) {\n\
      \                    v = vp; // ybit=0\n                    assert(v != -1);\n\
      \                } else {\n                    k -= cnt_pref;\n            \
      \        v = tr[v].ch[other]; // ybit=1\n                    assert(v != -1);\n\
      \                    y |= (1ULL << b);\n                }\n            }\n \
      \           return y;\n        }\n    \n        // number of elements y in {x\
      \ xor T} with y < r (r may be >= 2^B)\n        long long count_less(ull r, ull\
      \ T = 0) const {\n            if ((r >> B) != 0) return size();\n          \
      \  int v = 0;\n            long long res = 0;\n            for (int b = B -\
      \ 1; b >= 0; --b) {\n                int tb = (T >> b) & 1ULL;\n           \
      \     int rb = (r >> b) & 1ULL;\n                if (rb == 1) {\n          \
      \          int vz = tr[v].ch[tb]; // ybit=0 subtree is entirely < r\n      \
      \              if (vz != -1) res += tr[vz].cnt;\n                    v = tr[v].ch[tb\
      \ ^ 1];\n                } else {\n                    v = tr[v].ch[tb];\n \
      \               }\n                if (v == -1) return res;\n            }\n\
      \            return res;\n        }\n    \n        // number of elements y in\
      \ {x xor T} with l <= y < r (0 if l >= r)\n        long long count_range(ull\
      \ l, ull r, ull T = 0) const {\n            if (l >= r) return 0;\n        \
      \    return count_less(r, T) - count_less(l, T);\n        }\n    \n        ull\
      \ min_element(ull T = 0) const {\n            assert(!empty());\n          \
      \  return kth(0, T);\n        }\n    \n        ull max_element(ull T = 0) const\
      \ {\n            assert(!empty());\n            return kth(size() - 1, T);\n\
      \        }\n    \n    private:\n        void add_raw(ull x, long long delta)\
      \ {\n            int v = 0;\n            tr[v].cnt += delta;\n            for\
      \ (int b = B - 1; b >= 0; --b) {\n                int bit = (x >> b) & 1ULL;\n\
      \                if (tr[v].ch[bit] == -1) {\n                    tr[v].ch[bit]\
      \ = (int)tr.size();\n                    tr.emplace_back();\n              \
      \  }\n                v = tr[v].ch[bit];\n                tr[v].cnt += delta;\n\
      \            }\n            tr[v].end += delta;\n        }\n    \n        long\
      \ long count_raw(ull x) const {\n            int v = 0;\n            for (int\
      \ b = B - 1; b >= 0; --b) {\n                int bit = (x >> b) & 1ULL;\n  \
      \              v = tr[v].ch[bit];\n                if (v == -1) return 0;\n\
      \            }\n            return tr[v].end;\n        }\n    };\n    \n   \
      \ // usage example:\n    // using BT = BinaryTrie<30>; // for [0, 1e9]\n   \
      \ \n}\n#line 6 \"verify/set_xor_min.test.cpp\"\n\nint main() {\n    std::ios::sync_with_stdio(false);\n\
      \    std::cin.tie(nullptr);\n\n    int q;\n    std::cin >> q;\n\n    yesantikiss::BinaryTrie<30>\
      \ values;\n    while (q--) {\n        int type;\n        unsigned long long\
      \ x;\n        std::cin >> type >> x;\n\n        if (type == 0) {\n         \
      \   if (!values.contains(x)) values.insert(x);\n        } else if (type == 1)\
      \ {\n            values.erase(x);\n        } else {\n            std::cout <<\
      \ values.min_element(x) << '\\n';\n        }\n    }\n}\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/set_xor_min.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 0.34590008099999636
    environment: g++
    memory: 200.164
    name: almost_all_insert_00
    status: AC
  - elapsed: 0.13149643900000285
    environment: g++
    memory: 3.728
    name: almost_all_query_00
    status: AC
  - elapsed: 0.06840844499998866
    environment: g++
    memory: 3.552
    name: almost_all_query_close_00
    status: AC
  - elapsed: 0.0020590180000112923
    environment: g++
    memory: 3.568
    name: ans_big_00
    status: AC
  - elapsed: 0.0017102420000014718
    environment: g++
    memory: 3.592
    name: example_00
    status: AC
  - elapsed: 0.28559309199999916
    environment: g++
    memory: 101.8
    name: max_ans_small_00
    status: AC
  - elapsed: 0.16780575499998918
    environment: g++
    memory: 52.824
    name: max_random_00
    status: AC
  - elapsed: 0.18333622299999774
    environment: g++
    memory: 52.82
    name: max_random_01
    status: AC
  - elapsed: 0.17484867000000293
    environment: g++
    memory: 52.832
    name: max_random_02
    status: AC
  - elapsed: 0.13762561900000492
    environment: g++
    memory: 52.8
    name: random_00
    status: AC
  - elapsed: 0.16250706600000342
    environment: g++
    memory: 52.812
    name: random_01
    status: AC
  - elapsed: 0.017470165999995402
    environment: g++
    memory: 9.82
    name: random_02
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/set_xor_min.test.cpp
layout: document
---
