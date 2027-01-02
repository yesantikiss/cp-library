---
data:
  attributes:
    PROBLEM: https://judge.yosupo.jp/problem/many_aplusb_128bit
    links:
    - https://judge.yosupo.jp/problem/many_aplusb_128bit
  dependencies:
  - files:
    - filename: int128.hpp
      icon: LIBRARY_ALL_AC
      path: utils/int128.hpp
      title: "128 bit \u6574\u6570\u306E\u5165\u51FA\u529B"
    type: Depends on
  - files: []
    type: Required by
  - files: []
    type: Verified with
  dependsOn:
  - utils/int128.hpp
  embedded:
  - code: "// competitive-verifier: PROBLEM https://judge.yosupo.jp/problem/many_aplusb_128bit\n\
      \n#include <iostream>\n\n#include \"utils/int128.hpp\"\n\nint main() {\n   \
      \ std::ios::sync_with_stdio(false);\n    std::cin.tie(nullptr);\n\n    int t;\n\
      \    std::cin >> t;\n    while (t--) {\n        yesantikiss::i128 a = 0, b =\
      \ 0;\n        std::cin >> a >> b;\n        std::cout << a + b << '\\n';\n  \
      \  }\n}\n"
    name: default
  - code: "#line 1 \"verify/many_aplusb_128bit.test.cpp\"\n// competitive-verifier:\
      \ PROBLEM https://judge.yosupo.jp/problem/many_aplusb_128bit\n\n#include <iostream>\n\
      \n#line 2 \"utils/int128.hpp\"\n\n#include <ios>\n#include <istream>\n#include\
      \ <ostream>\n#include <string>\n\nnamespace yesantikiss {\n    using i128 =\
      \ __int128;\n    using u128 = unsigned __int128;\n    using int128 = __int128;\n\
      \n    namespace int128_detail {\n        inline std::string to_string(u128 value)\
      \ {\n            char digits[39];\n            int size = 0;\n            do\
      \ {\n                digits[size++] =\n                    static_cast<char>('0'\
      \ + static_cast<int>(value % 10));\n                value /= 10;\n         \
      \   } while (value != 0);\n\n            std::string result;\n            result.reserve(static_cast<std::size_t>(size));\n\
      \            while (size > 0) result.push_back(digits[--size]);\n          \
      \  return result;\n        }\n\n        inline bool parse_magnitude(\n     \
      \       const std::string& token, std::size_t first, u128 limit,\n         \
      \   u128& result) {\n            if (first == token.size()) return false;\n\n\
      \            u128 value = 0;\n            for (std::size_t i = first; i < token.size();\
      \ ++i) {\n                char c = token[i];\n                if (c < '0' ||\
      \ c > '9') return false;\n                u128 digit = static_cast<unsigned>(c\
      \ - '0');\n                if (digit > limit || value > (limit - digit) / 10)\
      \ {\n                    return false;\n                }\n                value\
      \ = value * 10 + digit;\n            }\n            result = value;\n      \
      \      return true;\n        }\n    }\n}\n\ninline std::ostream& operator<<(std::ostream&\
      \ os, yesantikiss::i128 value) {\n    yesantikiss::u128 magnitude = static_cast<yesantikiss::u128>(value);\n\
      \    if (value < 0) {\n        magnitude = yesantikiss::u128(0) - magnitude;\n\
      \    }\n    std::string result =\n        yesantikiss::int128_detail::to_string(magnitude);\n\
      \    if (value < 0) result.insert(result.begin(), '-');\n    return os << result;\n\
      }\n\ninline std::ostream& operator<<(std::ostream& os, yesantikiss::u128 value)\
      \ {\n    return os << yesantikiss::int128_detail::to_string(value);\n}\n\ninline\
      \ std::istream& operator>>(std::istream& is, yesantikiss::i128& value) {\n \
      \   std::string token;\n    if (!(is >> token)) return is;\n\n    std::size_t\
      \ first = 0;\n    bool negative = false;\n    if (token[first] == '+' || token[first]\
      \ == '-') {\n        negative = token[first] == '-';\n        ++first;\n   \
      \ }\n\n    constexpr yesantikiss::u128 min_magnitude =\n        yesantikiss::u128(1)\
      \ << 127;\n    constexpr yesantikiss::u128 max_magnitude = min_magnitude - 1;\n\
      \    yesantikiss::u128 magnitude;\n    if (!yesantikiss::int128_detail::parse_magnitude(\n\
      \            token, first,\n            negative ? min_magnitude : max_magnitude,\
      \ magnitude)) {\n        is.setstate(std::ios::failbit);\n        return is;\n\
      \    }\n\n    if (!negative) {\n        value = static_cast<yesantikiss::i128>(magnitude);\n\
      \    } else if (magnitude == min_magnitude) {\n        value = -static_cast<yesantikiss::i128>(magnitude\
      \ - 1) - 1;\n    } else {\n        value = -static_cast<yesantikiss::i128>(magnitude);\n\
      \    }\n    return is;\n}\n\ninline std::istream& operator>>(std::istream& is,\
      \ yesantikiss::u128& value) {\n    std::string token;\n    if (!(is >> token))\
      \ return is;\n\n    std::size_t first = 0;\n    if (token[first] == '+') ++first;\n\
      \    if (first == token.size() || token[first] == '-') {\n        is.setstate(std::ios::failbit);\n\
      \        return is;\n    }\n\n    constexpr yesantikiss::u128 max_value = ~yesantikiss::u128(0);\n\
      \    yesantikiss::u128 parsed;\n    if (!yesantikiss::int128_detail::parse_magnitude(\n\
      \            token, first, max_value, parsed)) {\n        is.setstate(std::ios::failbit);\n\
      \        return is;\n    }\n    value = parsed;\n    return is;\n}\n#line 6\
      \ \"verify/many_aplusb_128bit.test.cpp\"\n\nint main() {\n    std::ios::sync_with_stdio(false);\n\
      \    std::cin.tie(nullptr);\n\n    int t;\n    std::cin >> t;\n    while (t--)\
      \ {\n        yesantikiss::i128 a = 0, b = 0;\n        std::cin >> a >> b;\n\
      \        std::cout << a + b << '\\n';\n    }\n}\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/many_aplusb_128bit.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 0.41439951600000313
    environment: g++
    memory: 3.58
    name: all_max_abs_00
    status: AC
  - elapsed: 0.04713247000000109
    environment: g++
    memory: 3.552
    name: all_zero_00
    status: AC
  - elapsed: 0.4241100739999979
    environment: g++
    memory: 3.568
    name: carry_up_00
    status: AC
  - elapsed: 0.34291475500000246
    environment: g++
    memory: 3.632
    name: digit_random_00
    status: AC
  - elapsed: 0.3455011040000002
    environment: g++
    memory: 3.58
    name: digit_random_01
    status: AC
  - elapsed: 0.002944409999997788
    environment: g++
    memory: 3.572
    name: example_00
    status: AC
  - elapsed: 0.44854884000000084
    environment: g++
    memory: 3.6
    name: max_random_00
    status: AC
  - elapsed: 0.47459468999999643
    environment: g++
    memory: 3.664
    name: max_random_01
    status: AC
  - elapsed: 0.33714538799999616
    environment: g++
    memory: 3.728
    name: random_00
    status: AC
  - elapsed: 0.44550875800000256
    environment: g++
    memory: 3.544
    name: random_01
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/many_aplusb_128bit.test.cpp
layout: document
---
