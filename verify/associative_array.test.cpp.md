---
data:
  attributes:
    PROBLEM: https://judge.yosupo.jp/problem/associative_array
    links:
    - https://judge.yosupo.jp/problem/associative_array
  dependencies:
  - files:
    - filename: hash.hpp
      icon: LIBRARY_ALL_AC
      path: utils/hash.hpp
      title: "\u4E71\u6570\u5316\u30CF\u30C3\u30B7\u30E5\u30B3\u30F3\u30C6\u30CA"
    type: Depends on
  - files: []
    type: Required by
  - files: []
    type: Verified with
  dependsOn:
  - utils/hash.hpp
  embedded:
  - code: "// competitive-verifier: PROBLEM https://judge.yosupo.jp/problem/associative_array\n\
      \n#include <cstdint>\n#include <iostream>\n\n#include \"utils/hash.hpp\"\n\n\
      int main() {\n    std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\
      \n    int q;\n    std::cin >> q;\n\n    yesantikiss::umap<std::uint64_t, std::uint64_t>\
      \ values;\n    values.reserve(q);\n\n    while (q--) {\n        int type;\n\
      \        std::uint64_t key;\n        std::cin >> type >> key;\n\n        if\
      \ (type == 0) {\n            std::uint64_t value;\n            std::cin >> value;\n\
      \            values[key] = value;\n        } else {\n            auto it = values.find(key);\n\
      \            std::cout << (it == values.end() ? 0 : it->second) << '\\n';\n\
      \        }\n    }\n}\n"
    name: default
  - code: "#line 1 \"verify/associative_array.test.cpp\"\n// competitive-verifier:\
      \ PROBLEM https://judge.yosupo.jp/problem/associative_array\n\n#include <cstdint>\n\
      #include <iostream>\n\n#line 2 \"utils/hash.hpp\"\n\n#include <chrono>\n#include\
      \ <cstddef>\n#line 6 \"utils/hash.hpp\"\n#include <functional>\n#include <memory>\n\
      #include <unordered_map>\n#include <unordered_set>\n#include <utility>\n\nnamespace\
      \ yesantikiss {\n    namespace hash_detail {\n        inline std::uint64_t splitmix64(std::uint64_t\
      \ x) {\n            x += 0x9e3779b97f4a7c15ULL;\n            x = (x ^ (x >>\
      \ 30)) * 0xbf58476d1ce4e5b9ULL;\n            x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;\n\
      \            return x ^ (x >> 31);\n        }\n\n        inline std::uint64_t\
      \ random_seed() {\n            static const std::uint64_t seed =\n         \
      \       static_cast<std::uint64_t>(\n                    std::chrono::steady_clock::now()\n\
      \                        .time_since_epoch()\n                        .count());\n\
      \            return seed;\n        }\n    }\n\n    struct custom_hash {\n  \
      \      template<class T>\n        std::size_t operator()(const T& value) const\
      \ {\n            return static_cast<std::size_t>(hash_detail::splitmix64(\n\
      \                static_cast<std::uint64_t>(std::hash<T>{}(value)) +\n     \
      \           hash_detail::random_seed()));\n        }\n\n        template<class\
      \ T, class U>\n        std::size_t operator()(const std::pair<T, U>& value)\
      \ const {\n            std::uint64_t first =\n                static_cast<std::uint64_t>((*this)(value.first));\n\
      \            std::uint64_t second =\n                static_cast<std::uint64_t>((*this)(value.second));\n\
      \            return static_cast<std::size_t>(hash_detail::splitmix64(\n    \
      \            first ^ (second + 0x9e3779b97f4a7c15ULL +\n                   \
      \      (first << 6) + (first >> 2))));\n        }\n    };\n\n    template<\n\
      \        class Key,\n        class T,\n        class Hash = custom_hash,\n \
      \       class KeyEqual = std::equal_to<Key>,\n        class Allocator = std::allocator<std::pair<const\
      \ Key, T>>>\n    using umap =\n        std::unordered_map<Key, T, Hash, KeyEqual,\
      \ Allocator>;\n\n    template<\n        class Key,\n        class Hash = custom_hash,\n\
      \        class KeyEqual = std::equal_to<Key>,\n        class Allocator = std::allocator<Key>>\n\
      \    using uset =\n        std::unordered_set<Key, Hash, KeyEqual, Allocator>;\n\
      }\n#line 7 \"verify/associative_array.test.cpp\"\n\nint main() {\n    std::ios::sync_with_stdio(false);\n\
      \    std::cin.tie(nullptr);\n\n    int q;\n    std::cin >> q;\n\n    yesantikiss::umap<std::uint64_t,\
      \ std::uint64_t> values;\n    values.reserve(q);\n\n    while (q--) {\n    \
      \    int type;\n        std::uint64_t key;\n        std::cin >> type >> key;\n\
      \n        if (type == 0) {\n            std::uint64_t value;\n            std::cin\
      \ >> value;\n            values[key] = value;\n        } else {\n          \
      \  auto it = values.find(key);\n            std::cout << (it == values.end()\
      \ ? 0 : it->second) << '\\n';\n        }\n    }\n}\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/associative_array.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 0.20944331199999056
    environment: g++
    memory: 35.136
    name: 2_powers_00
    status: AC
  - elapsed: 0.12570373099998733
    environment: g++
    memory: 21.104
    name: c_sharp_killer_00
    status: AC
  - elapsed: 0.0017405670000130158
    environment: g++
    memory: 3.552
    name: example_00
    status: AC
  - elapsed: 0.20331286399999726
    environment: g++
    memory: 24.884
    name: many_0set_00
    status: AC
  - elapsed: 0.05348122199998784
    environment: g++
    memory: 6.736
    name: many_0set_sparse_00
    status: AC
  - elapsed: 0.303721644999996
    environment: g++
    memory: 58.216
    name: max_many_updates_00
    status: AC
  - elapsed: 0.2377571289999878
    environment: g++
    memory: 24.928
    name: max_random_00
    status: AC
  - elapsed: 0.23246772400000282
    environment: g++
    memory: 26.088
    name: max_random_01
    status: AC
  - elapsed: 0.23216965999998251
    environment: g++
    memory: 27.476
    name: max_random_02
    status: AC
  - elapsed: 0.14871641299998828
    environment: g++
    memory: 21.08
    name: py_killer_00
    status: AC
  - elapsed: 0.14706337600000552
    environment: g++
    memory: 21.092
    name: py_killer_01
    status: AC
  - elapsed: 0.07734660799999915
    environment: g++
    memory: 13.908
    name: random_00
    status: AC
  - elapsed: 0.09325154100000077
    environment: g++
    memory: 15.588
    name: random_01
    status: AC
  - elapsed: 0.12366757800000983
    environment: g++
    memory: 19.816
    name: random_02
    status: AC
  - elapsed: 0.057320609000015565
    environment: g++
    memory: 6.724
    name: sparse_keys_00
    status: AC
  - elapsed: 0.06602595499998642
    environment: g++
    memory: 7.232
    name: sparse_keys_01
    status: AC
  - elapsed: 0.18260659399999213
    environment: g++
    memory: 35.132
    name: unordered_map_killer_00
    status: AC
  - elapsed: 0.19690347700000643
    environment: g++
    memory: 35.164
    name: unordered_map_killer_01
    status: AC
  - elapsed: 0.18018513100000177
    environment: g++
    memory: 35.172
    name: unordered_map_killer_02
    status: AC
  - elapsed: 0.17843255599998997
    environment: g++
    memory: 35.14
    name: unordered_map_killer_03
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/associative_array.test.cpp
layout: document
---
