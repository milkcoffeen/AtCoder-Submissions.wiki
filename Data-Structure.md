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