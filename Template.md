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

powなど

    ll mypow(ll a, ll n)
    {
        ll ret = 1;
        if (n == 0)
            return 1;
        if (a == 0)
            return 0;
        rep(i, n)
        {
            if (ret > (ll)(9e18 + 10) / a)
                return -1;
            ret *= a;
        }
        return ret;
    }
    long long modpow(long long a, long long n, long long mod)
    {
        long long res = 1;
        while (n > 0)
        {
            if (n & 1)
                res = res * a % mod;
            a = a * a % mod;
            n >>= 1;
        }
        return res;
    }
    long long modinv(long long a, long long m)
    {
        long long b = m, u = 1, v = 0;
        while (b)
        {
            long long t = a / b;
            a -= t * b;
            swap(a, b);
            u -= t * v;
            swap(u, v);
        }
        u %= m;
        if (u < 0)
            u += m;
        return u;
    }

その他

    #pragma GCC target("avx2")
    #pragma GCC optimize("O3")
    #pragma GCC optimize("unroll-loops")

    cout << fixed << setprecision(16);