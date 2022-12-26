ダブリング

    //Doubling(sz, lim_t): sz個の要素に対して 2^lim_t 回の行き先まで求められる
    //set_next(k,x): k の行き先は x
    //build(): ダブリングテーブルを作成
    //query(k,t): k の 2^t の行き先を返す。

    struct Doubling
    {
        ll LOG;
        vector< vector< ll > > table;
        
        Doubling(ll sz, ll lim_t) : LOG(lim_t)
        {
            table.assign(LOG, vector< ll >(sz, -1));
        }

        void set_next(ll k, ll x)
        {
            table[0][k] = x;
        }

        void build()
        {
            for(ll k = 0; k + 1 < LOG; k++) {
            for(ll i = 0; i < table[k].size(); i++) {
                if(table[k][i] == -1) table[k + 1][i] = -1;
                else table[k + 1][i] = table[k][table[k][i]];
            }
            }
        }

        ll query(ll k, ll t)
        {
            for(ll i = LOG - 1; i >= 0; i--) {
            if((t >> i) & 1) k = table[i][k];
            }
            return k;
        }
    };

<br>
<br>

Grouping DP

    ll dfs(ll S){
        if(dp[S]!=INF) return dp[S];
        ll res=0;
        rep(i,n){
            if(!(S&(1<<i))) continue;
            rep_up(j,i+1,n){
                if(!(S&(1<<j))) continue;
                res+=a[i][j];
            }
        }
        for(int i=(S-1)&S;i>0;i=(i-1)&S){
            chmax(res,dfs(i)+dfs(i^S));
        }
        return dp[S]=res;
    }