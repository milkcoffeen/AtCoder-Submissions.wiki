Union Find

    struct UnionFind {
        vector<ll> par,size;

        UnionFind(ll N) : par(N) { //最初はすべてが根であるとして初期化
            size.resize(N,1);
            for(ll i=0;i<N;i++) par[i] = i;
        }

        ll root(ll x){ //データxの木の根を再帰で得る
            if (par[x] == x) return x;
            return par[x] = root(par[x]);
        }

        void unite(ll x, ll y){ //xとyの木を併合
            ll rx = root(x);
            ll ry = root(y);
            if(rx == ry) return; //同じ木にあるときはそのまま
            if(size[rx]>size[ry]){
                par[ry]=rx;
                size[rx] += size[ry];
            }else{
                par[rx] = ry;
                size[ry] += size[rx];
            }
            return;
        }

        bool same(ll x, ll y){ //2つのデータx,yが属する木が同じならtrue
            ll rx = root(x);
            ll ry = root(y);
            return rx == ry;
        }

        ll treesize(ll x){return size[root(x)];}
    };

重み付きUnion Find

    template<class Abel> struct UnionFind {
        vector<int> par;
        vector<int> rank;
        vector<Abel> diff_weight;

        UnionFind(int n = 1, Abel SUM_UNITY = 0) {
            init(n, SUM_UNITY);
        }

        void init(int n = 1, Abel SUM_UNITY = 0) {
            par.resize(n); rank.resize(n); diff_weight.resize(n);
            for (int i = 0; i < n; ++i) par[i] = i, rank[i] = 0, diff_weight[i] = SUM_UNITY;
        }

        int root(int x) {
            if (par[x] == x) {
                return x;
            }
            else {
                int r = root(par[x]);
                diff_weight[x] += diff_weight[par[x]];
                return par[x] = r;
            }
        }

        Abel weight(int x) {
            root(x);
            return diff_weight[x];
        }

        bool issame(int x, int y) {
            return root(x) == root(y);
        }

        bool merge(int x, int y, Abel w) {
            w += weight(x); w -= weight(y);
            x = root(x); y = root(y);
            if (x == y) return false;
            if (rank[x] < rank[y]) swap(x, y), w = -w;
            if (rank[x] == rank[y]) ++rank[x];
            par[y] = x;
            diff_weight[y] = w;
            return true;
        }

        Abel diff(int x, int y) {
            return weight(y) - weight(x);
        }
    };

BIT

    /* BIT: RAQ対応BIT
        初期値は a_1 = a_2 = ... = a_n = 0
        ・add(l,r,x): [l,r) に x を加算する
        ・sum(i): a_1 + a_2 + ... + a_i を計算する
        ・query(l,r): [l,r) の区間和を取得
        ・lower_bound(w): a_1 + a_2 + ... + a_x >= w となるような最小の x を求める(ただし a_i >= 0)
        計算量は全て O(logn)
    */
    template <typename T>
    struct BIT {
        int n;             // 要素数
        vector<T> bit[2];  // データの格納先
        BIT(int n_) { init(n_); }
        void init(int n_) {
            n = n_ + 1;
            for (int p = 0; p < 2; p++) bit[p].assign(n, 0);
        }

        void add_sub(int p, int i, T x) {
            for (int idx = i; idx < n; idx += (idx & -idx)) {
                bit[p][idx] += x;
            }
        }
        void add(int l, int r, T x) {  // [l,r) に加算
            add_sub(0, l, -x * (l - 1));
            add_sub(0, r, x * (r - 1));
            add_sub(1, l, x);
            add_sub(1, r, -x);
        }

        T sum_sub(int p, int i) {
            T s(0);
            for (int idx = i; idx > 0; idx -= (idx & -idx)) {
                s += bit[p][idx];
            }
            return s;
        }
        T sum(int i) { return sum_sub(0, i) + sum_sub(1, i) * i; }

        // [l,r) の区間和を取得
        T query(int l, int r) { return sum(r - 1) - sum(l - 1); }

        int lower_bound(T w) { // a_1 + a_2 + ... + a_x >= w となるような最小の x を求める(ただし a_i >= 0)
            if (w <= 0) {
                return 0;
            } else {
                int x = 0, r = 1;
                while (r < n) r = r << 1;
                for (int len = r; len > 0; len = len >> 1) { // 長さlenは1段下るごとに半分に
                    if (x + len < n && bit[x + len] < w) { // 採用するとき
                        w -= bit[x + len];
                        x += len;
                    }
                }
                return x + 1;
            }
        }
    };

RMQ

    /* RMQ：[0,n-1] について、区間ごとの最小値を管理する構造体
        set(int i, T x), build(): i番目の要素をxにセット。まとめてセグ木を構築する。O(n)
        update(i,x): i 番目の要素を x に更新。O(log(n))
        query(a,b): [a,b) での最小の要素を取得。O(log(n))
        find_rightest(a,b,x): [a,b) で x以下の要素を持つ最右位置を求める。O(log(n))
        find_leftest(a,b,x): [a,b) で x以下の要素を持つ最左位置を求める。O(log(n))
    */
    template <typename T>
    struct RMQ {
        const T e = numeric_limits<T>::max();
        function<T(T, T)> fx = [](T x1, T x2) -> T { return min(x1, x2); };
        int n;
        vector<T> dat;
        RMQ(int n_) : n(), dat(n_ * 4, e) {
            int x = 1;
            while (n_ > x) {
                x *= 2;
            }
            n = x;
        }

        void set(int i, T x) { dat[i + n - 1] = x; }
        void build() {
            for (int k = n - 2; k >= 0; k--) dat[k] = fx(dat[2 * k + 1], dat[2 * k + 2]);
        }

        void update(int i, T x) {
            i += n - 1;
            dat[i] = x;
            while (i > 0) {
                i = (i - 1) / 2;  // parent
                dat[i] = fx(dat[i * 2 + 1], dat[i * 2 + 2]);
            }
        }

        // the minimum element of [a,b)
        T query(int a, int b) { return query_sub(a, b, 0, 0, n); }
        T query_sub(int a, int b, int k, int l, int r) {
            if (r <= a || b <= l) {
                return e;
            } else if (a <= l && r <= b) {
                return dat[k];
            } else {
                T vl = query_sub(a, b, k * 2 + 1, l, (l + r) / 2);
                T vr = query_sub(a, b, k * 2 + 2, (l + r) / 2, r);
                return fx(vl, vr);
            }
        }

        int find_rightest(int a, int b, T x) { return find_rightest_sub(a, b, x, 0, 0, n); }
        int find_leftest(int a, int b, T x) { return find_leftest_sub(a, b, x, 0, 0, n); }
        int find_rightest_sub(int a, int b, T x, int k, int l, int r) {
            if (dat[k] > x || r <= a || b <= l) {  // 自分の値がxより大きい or [a,b)が[l,r)の範囲外ならreturn a-1
                return a - 1;
            } else if (k >= n - 1) {  // 自分が葉ならその位置をreturn
                return (k - (n - 1));
            } else {
                int vr = find_rightest_sub(a, b, x, 2 * k + 2, (l + r) / 2, r);
                if (vr != a - 1) {  // 右の部分木を見て a-1 以外ならreturn
                    return vr;
                } else {  // 左の部分木を見て値をreturn
                    return find_rightest_sub(a, b, x, 2 * k + 1, l, (l + r) / 2);
                }
            }
        }
        int find_leftest_sub(int a, int b, T x, int k, int l, int r) {
            if (dat[k] > x || r <= a || b <= l) {  // 自分の値がxより大きい or [a,b)が[l,r)の範囲外ならreturn b
                return b;
            } else if (k >= n - 1) {  // 自分が葉ならその位置をreturn
                return (k - (n - 1));
            } else {
                int vl = find_leftest_sub(a, b, x, 2 * k + 1, l, (l + r) / 2);
                if (vl != b) {  // 左の部分木を見て b 以外ならreturn
                    return vl;
                } else {  // 右の部分木を見て値をreturn
                    return find_leftest_sub(a, b, x, 2 * k + 2, (l + r) / 2, r);
                }
            }
        }
    };

Lazy Segtree

    /* SegTreeLazy<X,M>(n,fx,fa,fm,ex,em): モノイド(集合X, 二項演算fx,fa,fm, 単位元ex,em)についてサイズnで構築
        set(int i, X x), build(): i番目の要素をxにセット。まとめてセグ木を構築する。O(n)
        update(i,x): i 番目の要素を x に更新。O(log(n))
        query(a,b):  [a,b) 全てにfxを作用させた値を取得。O(log(n))
    */
    template <typename X, typename M>
    struct SegTreeLazy {
        using FX = function<X(X, X)>;
        using FA = function<X(X, M)>;
        using FM = function<M(M, M)>;
        int n;
        FX fx;
        FA fa;
        FM fm;
        const X ex;
        const M em;
        vector<X> dat;
        vector<M> lazy;
        SegTreeLazy(int n_, FX fx_, FA fa_, FM fm_, X ex_, M em_)
            : n(), fx(fx_), fa(fa_), fm(fm_), ex(ex_), em(em_), dat(n_ * 4, ex), lazy(n_ * 4, em) {
            int x = 1;
            while (n_ > x) x *= 2;
            n = x;
        }

        void set(int i, X x) { dat[i + n - 1] = x; }
        void build() {
            for (int k = n - 2; k >= 0; k--) dat[k] = fx(dat[2 * k + 1], dat[2 * k + 2]);
        }

        /* lazy eval */
        void eval(int k) {
            if (lazy[k] == em) return;  // 更新するものが無ければ終了
            if (k < n - 1) {            // 葉でなければ子に伝搬
                lazy[k * 2 + 1] = fm(lazy[k * 2 + 1], lazy[k]);
                lazy[k * 2 + 2] = fm(lazy[k * 2 + 2], lazy[k]);
            }
            // 自身を更新
            dat[k] = fa(dat[k], lazy[k]);
            lazy[k] = em;
        }

        void update(int a, int b, M x, int k, int l, int r) {
            eval(k);
            if (a <= l && r <= b) {  // 完全に内側の時
                lazy[k] = fm(lazy[k], x);
                eval(k);
            } else if (a < r && l < b) {                     // 一部区間が被る時
                update(a, b, x, k * 2 + 1, l, (l + r) / 2);  // 左の子
                update(a, b, x, k * 2 + 2, (l + r) / 2, r);  // 右の子
                dat[k] = fx(dat[k * 2 + 1], dat[k * 2 + 2]);
            }
        }
        void update(int a, int b, M x) { update(a, b, x, 0, 0, n); }

        X query_sub(int a, int b, int k, int l, int r) {
            eval(k);
            if (r <= a || b <= l) {  // 完全に外側の時
                return ex;
            } else if (a <= l && r <= b) {  // 完全に内側の時
                return dat[k];
            } else {  // 一部区間が被る時
                X vl = query_sub(a, b, k * 2 + 1, l, (l + r) / 2);
                X vr = query_sub(a, b, k * 2 + 2, (l + r) / 2, r);
                return fx(vl, vr);
            }
        }
        X query(int a, int b) { return query_sub(a, b, 0, 0, n); }
    };

    int main() {
        ll n;
        cin>>n;
        //最小値を取得する場合
        using X = ll;
        using M = ll;
        auto fx = [](X x1, X x2) -> X { return min(x1, x2); };
        auto fa = [](X x, M m) -> X { return m; };
        auto fm = [](M m1, M m2) -> M { return m2; };
        int ex = numeric_limits<int>::max();
        int em = numeric_limits<int>::max();
        SegTreeLazy<X, M> rmq(n, fx, fa, fm, ex, em);

        rep(i,n){
            rmq.set(i,0);
        }
        rmq.build(); //設置

        rep(i,n){
            ll a,b,x;
            cin>>a>>b>>x;
            rmq.query(a-1,b);
            rmq.update(a,b,x);
        }
        //cout<<ans<<endl;
    }