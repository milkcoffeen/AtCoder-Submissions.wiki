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

トポロジカルソート

    //辞書順最小を出力
    vector<ll> topological_sort(vector<vector<ll>>& edge){
        ll n=edge.size();
        vector<ll> res;
        vector<ll> indegree(n,0);
        for(ll i=0;i<n;++i)for(auto to:edge[i]){
            ++indegree[to];
        }
        priority_queue<ll,vector<ll>,greater<ll>> que;
        for(ll i=0;i<n;++i)if(indegree[i]==0)que.push(i);
        while(!que.empty()){
            ll v=que.top();que.pop();
            res.push_back(v);
            for(auto& e:edge[v]){
                if(--indegree[e]==0){
                    que.push(e);
                }
            }
        }
        return res;
    }

LCA

    struct Edge {
        long long to;
    };
    using Graph = vector<vector<Edge>>;

    /* LCA(G, root): 木 G に対する根を root として Lowest Common Ancestor を求める構造体
        query(u,v): u と v の LCA を求める。計算量 O(logn)
        前処理: O(nlogn)時間, O(nlogn)空間
    */
    struct LCA {
        vector<vector<ll>> parent;  // parent[k][u]:= u の 2^k 先の親
        vector<ll> dist;            // root からの距離
        LCA(const Graph &G, ll root = 0) { init(G, root); }

        // 初期化
        void init(const Graph &G, ll root = 0) {
            ll V = G.size();
            ll K = 1;
            while ((1 << K) < V) K++;
            parent.assign(K, vector<ll>(V, -1));
            dist.assign(V, -1);
            dfs(G, root, -1, 0);
            for (ll k = 0; k + 1 < K; k++) {
                for (ll v = 0; v < V; v++) {
                    if (parent[k][v] < 0) {
                        parent[k + 1][v] = -1;
                    } else {
                        parent[k + 1][v] = parent[k][parent[k][v]];
                    }
                }
            }
        }

        // 根からの距離と1つ先の頂点を求める
        void dfs(const Graph &G, ll v, ll p, ll d) {
            parent[0][v] = p;
            dist[v] = d;
            for (auto e : G[v]) {
                if (e.to != p) dfs(G, e.to, v, d + 1);
            }
        }

        ll query(ll u, ll v) {
            if (dist[u] < dist[v]) swap(u, v);  // u の方が深いとする
            ll K = parent.size();
            // LCA までの距離を同じにする
            for (ll k = 0; k < K; k++) {
                if ((dist[u] - dist[v]) >> k & 1) {
                    u = parent[k][u];
                }
            }
            // 二分探索で LCA を求める
            if (u == v) return u;
            for (ll k = K - 1; k >= 0; k--) {
                if (parent[k][u] != parent[k][v]) {
                    u = parent[k][u];
                    v = parent[k][v];
                }
            }
            return parent[0][u];
        }
    };

最大流

    template <class T>
    struct Edge {
        int rev, from, to;  // rev:逆向きの辺の番号
        T cap, original_cap;
        Edge(int r, int f, int t, T c) : rev(r), from(f), to(t), cap(c), original_cap(c) {}
    };

    template <class T>
    struct Graph {
        vector<vector<Edge<T>>> G;
        Graph(int n = 0) : G(n) {}
        vector<Edge<T>>& operator[](int i) { return G[i]; }
        const size_t size() const { return G.size(); }
        Edge<T>& redge(Edge<T> e) {  // 逆向きの辺を返す
            return G[e.to][e.rev];   // 自己ループはないと仮定（あれば G[e.to][e.rev + 1] とする必要がある）
        }
        void add_edge(int from, int to, T cap) {  // 有向辺を加える
            G[from].push_back(Edge<T>((int)G[to].size(), from, to, cap));
            G[to].push_back(Edge<T>((int)G[from].size() - 1, to, from, 0));
        }
    };

    /* FordFulkerson: Ford-Fulkersonのアルゴリズムで最大流を求める構造体
        max_flow(G,s,t) ：グラフGの最大流が求まる
        副作用：G は最大流の残余ネットワークになる
        計算量: O(|f*||E|) (f*:最大流) 
    */
    template <class T>
    struct FordFulkerson {
        const T INF = 1e9;
        vector<int> used;

        FordFulkerson(){};
        T dfs(Graph<T>& G, int v, int t, T f) {  // 増加可能経路を見つけて増加分のフローを返す
            if (v == t) return f;
            used[v] = true;
            for (auto& e : G[v]) {
                if (!used[e.to] && e.cap > 0) {
                    T d = dfs(G, e.to, t, min(f, e.cap));
                    if (d > 0) {
                        e.cap -= d;
                        G.redge(e).cap += d;
                        return d;
                    }
                }
            }
            return 0;
        }
        T max_flow(Graph<T>& G, int s, int t) {
            T flow = 0;
            while (true) {
                used.assign(G.size(), 0);
                T f = dfs(G, s, t, INF);  // f が増加分のフロー
                if (f == 0) {
                    return flow;
                } else {
                    flow += f;
                }
            }
            return 0;
        }
    };

Lowlink

    struct Edge {
        ll to;
    };
    using Graph = vector<vector<Edge>>;

    /* Lowlink: グラフの関節点・橋を列挙する構造体
        作成: O(E+V)
        関節点の集合: vector<int> aps
        橋の集合: vector<P> bridges
    */
    struct LowLink {
        const Graph &G;
        vector<ll> used, ord, low;
        vector<ll> aps;  // articulation points
        vector<P> bridges;

        LowLink(const Graph &G_) : G(G_) {
            used.assign(G.size(), 0);
            ord.assign(G.size(), 0);
            low.assign(G.size(), 0);
            int k = 0;
            for (int i = 0; i < (int)G.size(); i++) {
                if (!used[i]) k = dfs(i, k, -1);
            }
            sort(aps.begin(), aps.end()); // 必要ならソートする
            sort(bridges.begin(), bridges.end()); // 必要ならソートする
        }

        ll dfs(ll id, ll k, ll par) { // id:探索中の頂点, k:dfsで何番目に探索するか, par:idの親
            used[id] = true;
            ord[id] = k++;
            low[id] = ord[id];
            bool is_aps = false;
            int count = 0; // 子の数
            for (auto &e : G[id]) {
                if (!used[e.to]) {
                    count++;
                    k = dfs(e.to, k, id);
                    low[id] = min(low[id], low[e.to]);
                    if (par != -1 && ord[id] <= low[e.to]) is_aps = true; 
                    if (ord[id] < low[e.to]) bridges.emplace_back(min(id, e.to), max(id, e.to)); // 条件を満たすので橋  
                } else if (e.to != par) { // eが後退辺の時
                    low[id] = min(low[id], ord[e.to]);
                }
            }
            if (par == -1 && count >= 2) is_aps = true; 
            if (is_aps) aps.push_back(id);
            return k;
        }
    };