`void BFS01(V<V<P>> &G, vll &dist, ll s){
    ll N=G.size();
    rep(i,N){
        dist[i]=INF;
    }
    dist[s] = 0;
    deque<ll> que;
    que.push_back(s);
    while(que.size()){
        ll i = que.front(); que.pop_front();
        for(auto [j, c] : G[i]){
            ll d = dist[i] + c;
            if(d < dist[j]){
                dist[j] = d;
                if(c){
                    que.push_back(j);
                }else{
                    que.push_front(j);
                }
            }
        }
    }
}`