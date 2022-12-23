テンプレ

    #include <bits/stdc++.h>
    using namespace std;

    #define ll long long
    #define rep(i, n) for (ll i = 0; i < n; ++i)
    #define rep_up(i, a, n) for (ll i = a; i < n; ++i)
    #define rep_down(i, a, n) for (ll i = a; i >= n; --i)

    #define all(v) v.begin(), v.end()
    #define vvll vector< vector<ll> >
    #define vll vector<ll>
    #define pqll priority_queue<ll>
    #define pqllg priority_queue<ll, vector<ll>, greater<ll>>

    template <class T>
    using V = vector<T>;

    constexpr ll INF = (1ll << 60);
    constexpr ll mod = 998244353;

    template <typename T>
    inline bool chmax(T &a, T b)
    {
        if (a < b)
        {
            a = b;
            return 1;
        }
        return 0;
    }

    #pragma GCC target("avx2")
    #pragma GCC optimize("O3")
    #pragma GCC optimize("unroll-loops")

    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    random_device seed_gen;
    mt19937 engine(seed_gen());

    cout << fixed << setprecision(16);