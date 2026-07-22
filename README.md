# CP-Template
#include <bits/stdc++.h>
 using namespace std;
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
//#include<debug.h>
using namespace __gnu_pbds;
  
#define pb push_back 
#define ll long long int
 #define vll vector<ll> 
#define vvll vector<vector<ll>>
 #define vs vector<string> 
#define vp vector<pair<ll,ll>> 
#define endl '\n' 
#define f(i,a) for( ll i=0;i<a;i++)
#define fl(i,a,b) for( ll i=a;i<b;i++)
#define fr(i,a,b) for( ll i=a-1;i>=b;i--)
#define fa(v) for (auto &it : (v))
 #define all(a) (a).begin(),(a).end() 
#define ff first 
#define ss second 
#define in(v,n) for(int i=0;i<n;i++) cin>>v[i];
#define out(v) for (auto &it : (v)) cout<<it<<" ";
#define yes cout<<"YES"<<endl
#define no cout<<"NO"<<endl
#define oset tree<int, null_type,less<int>, rb_tree_tag,tree_order_statistics_node_update>
struct UnionFind {
	int n;
	vector<int> rank;
	vector<int> parent;
    vector<int> Size;
	// store other info as required
	UnionFind(int n) {
		rank.resize(n);
		fill(rank.begin(), rank.end(), 0);
		parent.resize(n);
		for (int i = 0; i < n; i++) {
			parent[i] = i;
		}
         Size.resize(n, 1);
	}
	int get(int a) {
		return parent[a] = (parent[a] == a ? a : get(parent[a]));
	}
	void merge(int a, int b) {
		a = get(a);
		b = get(b);
		if (a == b) {
			return;
		}
		if (rank[a] == rank[b]) {
			rank[a]++;
		}
		if (rank[a] > rank[b]) {
			parent[b] = a;
		} else {
			parent[a] = b;
		}
	}
     void merges(int i, int j) {
      
        // Find the representatives (or the root nodes) for
        // the set that includes i
        int irep = get(i);
 
        // And do the same for the set that includes j
        int jrep = get(j);
 
        // Elements are in the same set, no need to unite
        // anything.
        if (irep == jrep)
            return;
 
        // Get the size of i’s tree
        int isize = Size[irep];
 
        // Get the size of j’s tree
        int jsize = Size[jrep];
 
        // If i’s size is less than j’s size
        if (isize < jsize) {
          
            // Then move i under j
            parent[irep] = jrep;
 
            // Increment j's size by i's size
            Size[jrep] += Size[irep];
        }
        // Else if j’s size is less than i’s size
        else {
            // Then move j under i
            parent[jrep] = irep;
 
            // Increment i's size by j's size
            Size[irep] += Size[jrep];
        }}
};
/*vvll adj;
vp v;
ll p=1;
void dfs(ll node,ll z,ll par){
fa(adj[node]){
    if(it==par){
        continue;
    }
    if(z){
        if(adj[node].size()==2 && p==1){
           // cout<<node<<" ";
p=0;
v.pb({it,node});
dfs(it,1,node);
continue;
        }
        v.pb({node,it});
        dfs(it,0,node);
    }
    else{
         if(adj[node].size()==2 && p==1){
           //  cout<<node<<" "<<z<<" ";
p=0;
 v.pb({node,it});
        dfs(it,0,node);
continue;
        }
         v.pb({it,node});
        dfs(it,1,node);
    }
}
}*/
/*
class UnionFind {
    vector<int> Parent;
    vector<int> Size;
public:
    UnionFind(int n) {      
        Parent.resize(n);
        for (int i = 0; i < n; i++) {
            Parent[i] = i;
        }
 
        // Initialize Size array with 1s
        Size.resize(n, 1);
    }
 
    // Function to find the representative (or the root
    // node) for the set that includes i
    int find(int i) {
        int root = Parent[i];
      
        if (Parent[root] != root) {
            return Parent[i] = find(root);
        }
      
        return root;
    }
 
    // Unites the set that includes i and the set that
    // includes j by size
    void unionBySize(int i, int j) {
      
        // Find the representatives (or the root nodes) for
        // the set that includes i
        int irep = find(i);
 
        // And do the same for the set that includes j
        int jrep = find(j);
 
        // Elements are in the same set, no need to unite
        // anything.
        if (irep == jrep)
            return;
 
        // Get the size of i’s tree
        int isize = Size[irep];
 
        // Get the size of j’s tree
        int jsize = Size[jrep];
 
        // If i’s size is less than j’s size
        if (isize < jsize) {
          
            // Then move i under j
            Parent[irep] = jrep;
 
            // Increment j's size by i's size
            Size[jrep] += Size[irep];
        }
        // Else if j’s size is less than i’s size
        else {
            // Then move j under i
            Parent[jrep] = irep;
 
            // Increment i's size by j's size
            Size[irep] += Size[jrep];
        }
    }
};
 
*/
/*vector<int> sieve(int n) {
    
    // creation of boolean array
    vector<bool> prime(n + 1, true);
    for (int p = 2; p * p <= n; p++) {
        if (prime[p] == true) {
            
            // marking as false
            for (int i = p * p; i <= n; i += p)
                prime[i] = false;
        }
    }
    
    vector<int> res;
    for (int p = 2; p <= n; p++){
        if (prime[p]){ 
            res.push_back(p);
        }
    }
    return res;
}*/
const ll MOD = 1e9+7;
const ll INF = 1e18;
const double PI = 3.141592653589793238462;
 
// --- Bit Manipulation Cheatsheet ---
// __builtin_popcountll(n)       // Counts set bits (1s). Ex: 13 (1101) -> 3
// __builtin_parityll(n)       // Parity of set bits (1=odd, 0=even). Ex: 13 -> 1
// __builtin_clzll(n)          // Counts leading zeros. Undefined for n=0.
// __builtin_ctzll(n)          // Counts trailing zeros. Undefined for n=0.
// __builtin_ffsll(n)          // 1-indexed LSB. Returns 0 if n=0. Ex: 12 (1100) -> 3
// Classic Hacks:
// Check i-th bit: (n & (1LL << i)) != 0
// Set i-th bit:   n |= (1LL << i)
// Clear i-th bit: n &= ~(1LL << i)
// Get LSB value:  n & -n
// Clear LSB:      n &= (n - 1)
 //__builtin_clzll
// ==========================================================================
// =================== FUNCTIONS & DATA STRUCTURES ==========================
// ==========================================================================
 
// --- Math Functions ---
ll gcd(ll a, ll b) { return b == 0 ? a : gcd(b, a % b); }
ll lcm(ll a, ll b) { return (a / gcd(a, b)) * b; }
ll power(ll base, ll exp, ll mod = MOD) {
    ll res = 1; base %= mod;
    while (exp > 0) { if (exp % 2 == 1) res = (res * base) % mod; base = (base * base) % mod; exp /= 2; }
    return res;
}
ll modInverse(ll n, ll mod = MOD) { return power(n, mod - 2, mod); }
 
// --- Modular Arithmetic ---
ll mod_add(ll a, ll b, ll m = MOD) { a = a % m; b = b % m; return (((a + b) % m) + m) % m; }
ll mod_mul(ll a, ll b, ll m = MOD) { a = a % m; b = b % m; return (((a * b) % m) + m) % m; }
ll mod_sub(ll a, ll b, ll m = MOD) { a = a % m; b = b % m; return (((a - b) % m) + m) % m; }
ll mod_div(ll a, ll b, ll m = MOD) { a = a % m; b = b % m; return (mod_mul(a, modInverse(b, m), m)); }
 
// --- Combinatorics ---
vll fact;
void precompute_factorials(int n) {
    fact.resize(n + 1); fact[0] = 1;
    fl(i, 1, n + 1) fact[i] = mod_mul(fact[i - 1], i);
}
ll nCr(int n, int r) {
    if (r < 0 || r > n) return 0;
    return mod_div(fact[n], mod_mul(fact[r], fact[n - r]));
}
ll MAXII=5e5;
set<ll> res;
 
void sieve(int n) {
 //   cout<<n<<" ";
    vector<bool> prime(n+1, true);
    // creation of boolean array
    
    for (int p = 2; p * p <= n; p++) {
        if (prime[p] == true) {
            
            // marking as false
            for (int i = p * p; i <= n; i += p)
                prime[i] = false;
        }
    }
   // ll a=1;
   
   for (int p = 2; p <= n; p++){
        if (prime[p]){
           
           
            res.insert(p);
        }
    }
    
    }
    int t=1;

ll MAXN=200001;
vector<int> spf(200000+2, 1);
 
 void sieve2()
 {
    // stores smallest prime factor for every number
 
    spf[0] = 0;
    for (int i =2; i <=MAXN; i++) {
        if(!res.count(i)){
            continue;
        }
        if (spf[i] == 1) { // if the number is prime ,mark
                           // all its multiples who havent
                           // gotten their spf yet
            for (int j = i; j <= MAXN; j += i) {
                if (spf[j]== 1) // if its smallest prime factor is
                          // 1 means its spf hasnt been
                          // found yet so change it to i
                    spf[j] = i;
            }
        }
    }
}
 
// A O(log n) function returning primefactorization
// by dividing by smallest prime factor at every step
vector<ll> getFactorization(int x)
{
 vll ret;
 ll count=0;
    while (x != 1) {
        count++;
        ret.push_back(spf[x]);
        x = x / spf[x];
    }
    return ret;
}

/* int n, l;
vector<vector<int>> adj;

int timer;
vector<int> tin, tout;
vector<vector<int>> up;
vector<int> level;
void dfs(int v, int p)
{
    tin[v] = ++timer;
    up[v][0] = p;
    level[v]=level[p]+1;
    for (int i = 1; i <= l; ++i)
        up[v][i] = up[up[v][i-1]][i-1];

    for (int u : adj[v]) {
        if (u != p)
            dfs(u, v);
    }

    tout[v] = ++timer;
}

bool is_ancestor(int u, int v)
{
    return tin[u] <= tin[v] && tout[u] >= tout[v];
}

int lca(int u, int v)
{
    if (is_ancestor(u, v))
        return u;
    if (is_ancestor(v, u))
        return v;
    for (int i = l; i >= 0; --i) {
        if (!is_ancestor(up[u][i], v))
            u = up[u][i];
    }
    return up[u][0];
}

void preprocess(int root) {
    tin.resize(n);
    tout.resize(n);
    level.resize(n);
    timer = 0;
    l = ceil(log2(n));
    up.assign(n, vector<int>(l + 1));
   // level[1]=0;
    dfs(root, root);
}
*/
void solve()
{


}
 
 
 int main() {
ios_base::sync_with_stdio(false);
 // disables the sync between ios and stdio
 cin.tie(NULL);
 // unties cin with cout 
cout.tie(NULL); // optional
 //sieve(200001);
 //sieve2();
 precompute_factorials(20);
 //cout<<MOD<<endl;
  cin>>t;
 while(t--){ solve(); }
}
