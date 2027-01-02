---
data:
  attributes:
    PROBLEM: https://onlinejudge.u-aizu.ac.jp/problems/CGL_1_C
    links:
    - https://onlinejudge.u-aizu.ac.jp/problems/CGL_1_C
  dependencies:
  - files:
    - filename: core.hpp
      icon: LIBRARY_ALL_AC
      path: geometry/core.hpp
      title: "\u5E7E\u4F55\u306E\u57FA\u672C\u578B\u3068\u8AA4\u5DEE\u5224\u5B9A"
    - filename: line.hpp
      icon: LIBRARY_ALL_AC
      path: geometry/line.hpp
      title: "\u76F4\u7DDA\u3068\u70B9\u306E\u4F4D\u7F6E\u95A2\u4FC2"
    - filename: point.hpp
      icon: LIBRARY_ALL_AC
      path: geometry/point.hpp
      title: "\u4E8C\u6B21\u5143\u306E\u70B9\u30FB\u30D9\u30AF\u30C8\u30EB"
    type: Depends on
  - files: []
    type: Required by
  - files: []
    type: Verified with
  dependsOn:
  - geometry/core.hpp
  - geometry/line.hpp
  - geometry/point.hpp
  embedded:
  - code: "// competitive-verifier: PROBLEM https://onlinejudge.u-aizu.ac.jp/problems/CGL_1_C\n\
      \n#include <iostream>\n\n#include \"geometry/line.hpp\"\n\nint main() {\n  \
      \  using namespace yesantikiss;\n\n    std::ios::sync_with_stdio(false);\n \
      \   std::cin.tie(nullptr);\n\n    Line line;\n    std::cin >> line.a >> line.b;\n\
      \n    int q;\n    std::cin >> q;\n\n    while (q--) {\n        Point point;\n\
      \        std::cin >> point;\n\n        switch (point_position(line, point))\
      \ {\n            case PointPosition::counter_clockwise:\n                std::cout\
      \ << \"COUNTER_CLOCKWISE\\n\";\n                break;\n            case PointPosition::clockwise:\n\
      \                std::cout << \"CLOCKWISE\\n\";\n                break;\n  \
      \          case PointPosition::online_back:\n                std::cout << \"\
      ONLINE_BACK\\n\";\n                break;\n            case PointPosition::online_front:\n\
      \                std::cout << \"ONLINE_FRONT\\n\";\n                break;\n\
      \            case PointPosition::on_segment:\n                std::cout << \"\
      ON_SEGMENT\\n\";\n                break;\n        }\n    }\n}\n"
    name: default
  - code: "#line 1 \"verify/cgl_1_c.test.cpp\"\n// competitive-verifier: PROBLEM https://onlinejudge.u-aizu.ac.jp/problems/CGL_1_C\n\
      \n#include <iostream>\n\n#line 2 \"geometry/line.hpp\"\n\n#include <cassert>\n\
      \n#line 2 \"geometry/point.hpp\"\n\n#include <istream>\n#include <ostream>\n\
      \n#line 2 \"geometry/core.hpp\"\n\n#include <cmath>\n\nnamespace yesantikiss\
      \ {\n    using Real = long double;\n\n    inline constexpr Real EPS = 1e-10L;\n\
      \n    inline int sign(Real x) {\n        if (x > EPS) return 1;\n        if\
      \ (x < -EPS) return -1;\n        return 0;\n    }\n\n    inline bool almost_equal(Real\
      \ a, Real b) {\n        return sign(a - b) == 0;\n    }\n}\n#line 7 \"geometry/point.hpp\"\
      \n\nnamespace yesantikiss {\n    struct Point {\n        Real x = 0;\n     \
      \   Real y = 0;\n\n        Point() = default;\n        Point(Real x, Real y)\
      \ : x(x), y(y) {}\n\n        Point& operator+=(const Point& other) {\n     \
      \       x += other.x;\n            y += other.y;\n            return *this;\n\
      \        }\n\n        Point& operator-=(const Point& other) {\n            x\
      \ -= other.x;\n            y -= other.y;\n            return *this;\n      \
      \  }\n\n        Point& operator*=(Real scalar) {\n            x *= scalar;\n\
      \            y *= scalar;\n            return *this;\n        }\n\n        Point&\
      \ operator/=(Real scalar) {\n            x /= scalar;\n            y /= scalar;\n\
      \            return *this;\n        }\n\n        Point operator+() const {\n\
      \            return *this;\n        }\n\n        Point operator-() const {\n\
      \            return {-x, -y};\n        }\n\n        friend Point operator+(Point\
      \ lhs, const Point& rhs) {\n            lhs += rhs;\n            return lhs;\n\
      \        }\n\n        friend Point operator-(Point lhs, const Point& rhs) {\n\
      \            lhs -= rhs;\n            return lhs;\n        }\n\n        friend\
      \ Point operator*(Point point, Real scalar) {\n            point *= scalar;\n\
      \            return point;\n        }\n\n        friend Point operator*(Real\
      \ scalar, Point point) {\n            point *= scalar;\n            return point;\n\
      \        }\n\n        friend Point operator/(Point point, Real scalar) {\n \
      \           point /= scalar;\n            return point;\n        }\n\n     \
      \   friend bool operator==(const Point& lhs, const Point& rhs) {\n         \
      \   return lhs.x == rhs.x && lhs.y == rhs.y;\n        }\n\n        friend bool\
      \ operator!=(const Point& lhs, const Point& rhs) {\n            return !(lhs\
      \ == rhs);\n        }\n\n        friend std::istream& operator>>(std::istream&\
      \ input, Point& point) {\n            return input >> point.x >> point.y;\n\
      \        }\n\n        friend std::ostream& operator<<(std::ostream& output,\
      \ const Point& point) {\n            return output << point.x << ' ' << point.y;\n\
      \        }\n    };\n\n    inline Real dot(const Point& a, const Point& b) {\n\
      \        return a.x * b.x + a.y * b.y;\n    }\n\n    inline Real cross(const\
      \ Point& a, const Point& b) {\n        return a.x * b.y - a.y * b.x;\n    }\n\
      \n    inline Real norm_squared(const Point& point) {\n        return dot(point,\
      \ point);\n    }\n\n    inline Real norm(const Point& point) {\n        return\
      \ std::sqrt(norm_squared(point));\n    }\n\n    inline Real distance(const Point&\
      \ a, const Point& b) {\n        return norm(a - b);\n    }\n\n    inline bool\
      \ almost_equal(const Point& a, const Point& b) {\n        return almost_equal(a.x,\
      \ b.x) && almost_equal(a.y, b.y);\n    }\n}\n#line 6 \"geometry/line.hpp\"\n\
      \nnamespace yesantikiss {\n    struct Line {\n        Point a;\n        Point\
      \ b;\n    };\n\n    enum class PointPosition {\n        counter_clockwise,\n\
      \        clockwise,\n        online_back,\n        online_front,\n        on_segment,\n\
      \    };\n\n    inline Point projection(const Line& line, const Point& point)\
      \ {\n        const Point direction = line.b - line.a;\n        const Real denominator\
      \ = norm_squared(direction);\n        assert(denominator > 0);\n        return\
      \ line.a + direction * (dot(point - line.a, direction) / denominator);\n   \
      \ }\n\n    inline Point reflection(const Line& line, const Point& point) {\n\
      \        return point + (projection(line, point) - point) * 2;\n    }\n\n  \
      \  inline PointPosition point_position(\n        const Point& a,\n        const\
      \ Point& b,\n        const Point& point\n    ) {\n        const Point direction\
      \ = b - a;\n        const Point relative = point - a;\n\n        const int side\
      \ = sign(cross(direction, relative));\n        if (side > 0) return PointPosition::counter_clockwise;\n\
      \        if (side < 0) return PointPosition::clockwise;\n        if (sign(dot(direction,\
      \ relative)) < 0) {\n            return PointPosition::online_back;\n      \
      \  }\n        if (sign(norm_squared(relative) - norm_squared(direction)) > 0)\
      \ {\n            return PointPosition::online_front;\n        }\n        return\
      \ PointPosition::on_segment;\n    }\n\n    inline PointPosition point_position(const\
      \ Line& line, const Point& point) {\n        return point_position(line.a, line.b,\
      \ point);\n    }\n}\n#line 6 \"verify/cgl_1_c.test.cpp\"\n\nint main() {\n \
      \   using namespace yesantikiss;\n\n    std::ios::sync_with_stdio(false);\n\
      \    std::cin.tie(nullptr);\n\n    Line line;\n    std::cin >> line.a >> line.b;\n\
      \n    int q;\n    std::cin >> q;\n\n    while (q--) {\n        Point point;\n\
      \        std::cin >> point;\n\n        switch (point_position(line, point))\
      \ {\n            case PointPosition::counter_clockwise:\n                std::cout\
      \ << \"COUNTER_CLOCKWISE\\n\";\n                break;\n            case PointPosition::clockwise:\n\
      \                std::cout << \"CLOCKWISE\\n\";\n                break;\n  \
      \          case PointPosition::online_back:\n                std::cout << \"\
      ONLINE_BACK\\n\";\n                break;\n            case PointPosition::online_front:\n\
      \                std::cout << \"ONLINE_FRONT\\n\";\n                break;\n\
      \            case PointPosition::on_segment:\n                std::cout << \"\
      ON_SEGMENT\\n\";\n                break;\n        }\n    }\n}\n"
    name: bundled
  isFailed: false
  isVerificationFile: true
  path: verify/cgl_1_c.test.cpp
  pathExtension: cpp
  requiredBy: []
  testcases:
  - elapsed: 0.0024084970000046724
    environment: g++
    memory: 3.88
    name: 00_int_00
    status: AC
  - elapsed: 0.0021169700000029934
    environment: g++
    memory: 3.88
    name: 00_int_01
    status: AC
  - elapsed: 0.0019506179999950746
    environment: g++
    memory: 3.8
    name: 00_int_02
    status: AC
  - elapsed: 0.0018356389999780731
    environment: g++
    memory: 3.928
    name: 00_int_03
    status: AC
  - elapsed: 0.001749377999999524
    environment: g++
    memory: 3.788
    name: 00_int_04
    status: AC
  - elapsed: 0.0018025099999761096
    environment: g++
    memory: 3.744
    name: 00_int_05
    status: AC
  - elapsed: 0.0018117290000247976
    environment: g++
    memory: 3.896
    name: 01_real_00
    status: AC
  - elapsed: 0.0018148620000033588
    environment: g++
    memory: 3.904
    name: 01_real_01
    status: AC
  - elapsed: 0.0017696339999986321
    environment: g++
    memory: 3.832
    name: 02_online_00
    status: AC
  - elapsed: 0.0017694699999992736
    environment: g++
    memory: 3.792
    name: 02_online_01
    status: AC
  - elapsed: 0.0017884080000101221
    environment: g++
    memory: 3.744
    name: 02_online_02
    status: AC
  - elapsed: 0.0017803339999886703
    environment: g++
    memory: 3.832
    name: 02_online_03
    status: AC
  - elapsed: 0.0017625659999964682
    environment: g++
    memory: 3.832
    name: 03_horizontal_00
    status: AC
  - elapsed: 0.0017656299999941893
    environment: g++
    memory: 3.744
    name: 03_horizontal_01
    status: AC
  - elapsed: 0.0017995320000068205
    environment: g++
    memory: 3.904
    name: 04_vertical_00
    status: AC
  - elapsed: 0.0017612190000022565
    environment: g++
    memory: 3.736
    name: 04_vertical_01
    status: AC
  - elapsed: 0.0017620629999726134
    environment: g++
    memory: 3.752
    name: 05_rand_00
    status: AC
  - elapsed: 0.0018074980000051255
    environment: g++
    memory: 3.72
    name: 05_rand_01
    status: AC
  - elapsed: 0.0017906650000156787
    environment: g++
    memory: 3.744
    name: 05_rand_02
    status: AC
  - elapsed: 0.0019298840000203654
    environment: g++
    memory: 3.896
    name: 05_rand_03
    status: AC
  - elapsed: 0.0020527599999979884
    environment: g++
    memory: 3.852
    name: 05_rand_04
    status: AC
  - elapsed: 0.0019893479999950614
    environment: g++
    memory: 3.888
    name: 05_rand_05
    status: AC
  - elapsed: 0.001958313999978145
    environment: g++
    memory: 3.856
    name: 05_rand_06
    status: AC
  - elapsed: 0.002010740999992322
    environment: g++
    memory: 3.832
    name: 05_rand_07
    status: AC
  - elapsed: 0.001990755999997873
    environment: g++
    memory: 3.92
    name: 05_rand_08
    status: AC
  - elapsed: 0.0020051319999936368
    environment: g++
    memory: 3.872
    name: 05_rand_09
    status: AC
  - elapsed: 0.0020843650000017533
    environment: g++
    memory: 3.888
    name: 05_rand_10
    status: AC
  - elapsed: 0.0020189280000124654
    environment: g++
    memory: 3.928
    name: 05_rand_11
    status: AC
  - elapsed: 0.0020083100000078957
    environment: g++
    memory: 3.872
    name: 06_online_00
    status: AC
  - elapsed: 0.002029929999991964
    environment: g++
    memory: 3.928
    name: 06_online_01
    status: AC
  - elapsed: 0.001804908000025307
    environment: g++
    memory: 3.928
    name: 07_extreme_00
    status: AC
  - elapsed: 0.001729471999993848
    environment: g++
    memory: 3.768
    name: 07_extreme_01
    status: AC
  timestamp: '2027-01-02 05:53:15+00:00'
  verificationStatus: TEST_ACCEPTED
  verifiedWith: []
documentation_of: verify/cgl_1_c.test.cpp
layout: document
---
