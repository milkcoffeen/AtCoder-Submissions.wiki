組み合わせ

    const int MAX = 10010000;
    long long fac[MAX], finv[MAX], inv[MAX];
    // テーブルを作る前処理
    void COMinit()
    {
        fac[0] = fac[1] = 1;
        finv[0] = finv[1] = 1;
        inv[1] = 1;
        for (ll i = 2; i < MAX; i++)
        {
            fac[i] = fac[i - 1] * i % mod;
            inv[i] = mod - inv[mod % i] * (mod / i) % mod;
            finv[i] = finv[i - 1] * inv[i] % mod;
        }
    }

    // 二項係数計算
    long long COM(ll n, ll k)
    {
        if (n < k)
            return 0;
        if (n < 0 || k < 0)
            return 0;
        return fac[n] * (finv[k] * finv[n - k] % mod) % mod;
    }

約数系

    vector<ll> enum_div(ll n)
    { //約数全列挙
        vector<ll> ret;
        for (ll i = 1; i * i <= n; ++i)
        {
            if (n % i == 0)
            {
                ret.push_back(i);
                if (i * i != n)
                {
                    ret.push_back(n / i);
                }
            }
        }
        return ret;
    }

    void make_prime(vector<ll> &ret, ll n)
    { //素因数分解
        ll x = n;
        for (ll i = 2; i * i <= x; i++)
        {
            while (n % i == 0)
            {
                n /= i;
                ret.push_back(i);
            }
        }
        if (n != 1)
        {
            ret.push_back(n);
        }
        return;
    }

    vector<bool> prime(1000010, true);
    vector<ll> pri(1000010);
    vector<bool> isprime(int N)
    { //素数判定
        if (N >= 0)
            prime[0] = false;
        if (N >= 1)
            prime[1] = false;
        for (ll i = 2; i * i <= N; i++)
        {
            if (!prime[i])
            {
                continue;
            }
            for (ll j = i * i; j <= N; j += i)
            {
                if (prime[j])
                    pri[j] = i;
                prime[j] = false;
            }
        }
        return prime;
    }

    map<ll,ll> compression(vector<ll> v){
        map<ll,ll> ret;
        ll cnt = 0;
        sort(v.begin(),v.end());
        for(ll i=0; i<v.size(); i++){
            if(!ret.count(v[i])){
                ret[v[i]] = cnt;
                cnt++;
            }
        }
        return ret;
    }