#include <stdio.h>
#include <stdlib.h>
int cmp(const void *a, const void *b) { return *(int *)a - *(int *)b; }
int main() {
    int t, r, s[505];
    scanf("%d", &t);
    while (t--) {
        scanf("%d", &r);
        for (int i = 0; i < r; i++) scanf("%d", &s[i]);
        qsort(s, r, sizeof(int), cmp);
        int mid = s[r / 2], ans = 0;
        for (int i = 0; i < r; i++) ans += abs(s[i] - mid);
        printf("%d\n", ans);
    }
    return 0;
}
