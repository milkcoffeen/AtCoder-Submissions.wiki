Dijkstra(復元付き)

    /* dijkstra(G,s,dis,prev)
        入力：グラフ G, 開始点 s, 距離を格納する dis, 最短経路の前の点を記録するprev
        計算量：O(|E|log|V|)
        副作用：dis, prevが書き換えられる
    */
    struct Edge {
        long long to;
        long long cost;
    };
    using Graph = vector<vector<Edge>>;

    void dijkstra(const Graph &G, ll s, vector<long long> &dis, vector<ll> &prev) {
        ll N = G.size();
        dis.resize(N, INF);
        prev.resize(N, -1); // 初期化
        priority_queue<P, vector<P>, greater<P>> pq; 
        dis[s] = 0;
        pq.emplace(dis[s], s);
        while (!pq.empty()) {
            P p = pq.top();
            pq.pop();
            ll v = p.second;
            if (dis[v] < p.first) {
                continue;
            }
            for (auto &e : G[v]) {
                if (dis[e.to] > dis[v] + e.cost) {
                    dis[e.to] = dis[v] + e.cost;
                    prev[e.to] = v; // 頂点 v を通って e.to にたどり着いた
                    pq.emplace(dis[e.to], e.to);
                }
            }
        }
    }

    /* get_path(prev, t)
        入力：dijkstra で得た prev, ゴール t
        出力： t への最短路のパス
    */
    vector<ll> get_path(const vector<ll> &prev, ll t) {
        vector<ll> path;
        for (ll cur = t; cur != -1; cur = prev[cur]) {
            path.push_back(cur);
        }
        reverse(path.begin(), path.end()); // 逆順なのでひっくり返す
        return path;
    }

Bellman_ford

    struct Edge {
        long long from;
        long long to;
        long long cost;
    };
    using Edges = vector<Edge>;

    /* bellman_ford(Es,s,t,dis)
        入力: 全ての辺Es, 頂点数V, 開始点 s, 最短経路を記録するdis
        出力: 負の閉路が存在するなら ture
        計算量：O(|E||V|)
        副作用：dis が書き換えられる
    */
    bool bellman_ford(const Edges &Es, int V, int s, vector<long long> &dis) {
        dis.resize(V, INF);
        dis[s] = 0;
        int cnt = 0;
        while (cnt < V) {
            bool end = true;
            for (auto e : Es) {
                if (dis[e.from] != INF && dis[e.from] + e.cost < dis[e.to]) {
                    dis[e.to] = dis[e.from] + e.cost;
                    end = false;
                }
            }
            if (end) break;
            cnt++;
        }
        return (cnt == V);
    }

Warshall_floyd

    ll V,E,ans=INF,sum;
    void warshall_floyd(vvll &dist){
        rep(k,V){
            rep(i,V){
                rep(j,V){
                    chmin(dist[i][j],dist[i][k]+dist[k][j]);
                }
            }
        }
    }