#include <bits/stdc++.h>
using namespace std;

int main() {
    long long a, b;
    while (cin >> a >> b) {
        cout << a << ' ' << b << ' ';
        if (a > b) {
            swap(a, b);
        }
        long long ans = 0;
        for (long long i=a; i<=b; i++) {
            long long count = 1, n = i;
            while (n != 1) {
                if (n % 2 == 0) {
                    n /= 2;
                } else {
                    n = n * 3 + 1;
                }
                count++;
            }
            if (ans < count) {
                ans = count;
            }
        }
        cout << ans << endl;
    }
    return 0;
}
