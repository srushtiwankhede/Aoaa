# Aoaa
                                                                                    INSERTION SORT
#include <stdio.h>

int main() {
    int n, a[100], i, j, k;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter %d integers:\n", n);
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);

    // Insertion Sort
    for(i = 1; i < n; i++) {
        k = a[i];
        j = i - 1;

        while(j >= 0 && a[j] > k) {
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = k;
    }

    printf("Sorted array:\n");
    for(i = 0; i < n; i++)
        printf("%d ", a[i]);

    return 0;
}
                                                                                SELECTION SORT

#include <stdio.h>
void selectionSort(int a[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int min = i;
        for (int j = i + 1; j < n; j++)
            if (a[j] < a[min]) min = j;
        if (min != i) {
            int t = a[i];
            a[i] = a[min];
            a[min] = t;
        }
    }
}
void printArray(int a[], int n) {
    for (int i = 0; i < n; i++) printf("%d ", a[i]);
    printf("\n");
}
int main() {
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);
    printf("Original array: ");
    printArray(arr, n);
    selectionSort(arr, n);
    printf("Sorted array: ");
    printArray(arr, n);
    return 0;
}
                                 OR 
#include <stdio.h>

void selectionSort(int a[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int min = i;
        for (int j = i + 1; j < n; j++)
            if (a[j] < a[min]) 
                min = j;
        if (min != i) {
            int t = a[i];
            a[i] = a[min];
            a[min] = t;
        }
    }
}

void printArray(int a[], int n) {
    for (int i = 0; i < n; i++)
        printf("%d ", a[i]);
    printf("\n");
}

int main() {
    int n;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    int arr[n];

    printf("Enter %d elements:\n", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    printf("Original array: ");
    printArray(arr, n);

    selectionSort(arr, n);

    printf("Sorted array: ");
    printArray(arr, n);

    return 0;
}


                                                                                       QUICK SORT

#include <stdio.h>

void quicksort(int a[], int f, int l) {
    if (f < l) {
        int i = f, j = l, p = a[f], t;
        while (i < j) {
            while (a[i] <= p && i < l) i++;
            while (a[j] > p) j--;
            if (i < j) { t = a[i]; a[i] = a[j]; a[j] = t; }
        }
        a[f] = a[j]; a[j] = p;
        quicksort(a, f, j - 1);
        quicksort(a, j + 1, l);
    }
}

int main() {
    int n; printf("Enter n: "); scanf("%d", &n);
    int a[n]; for(int i=0;i<n;i++) scanf("%d",&a[i]);
    quicksort(a,0,n-1);
    for(int i=0;i<n;i++) printf("%d ",a[i]);
}
                                                                                        MERGE SORT
  #include <stdio.h>

void merge(int a[], int l, int m, int r) {
    int i = l, j = m + 1, k = 0, temp[r - l + 1];
    while (i <= m && j <= r)
        temp[k++] = (a[i] < a[j]) ? a[i++] : a[j++];
    while (i <= m) temp[k++] = a[i++];
    while (j <= r) temp[k++] = a[j++];
    for (i = l, k = 0; i <= r; i++, k++) a[i] = temp[k];
}

void mergeSort(int a[], int l, int r) {
    if (l < r) {
        int m = (l + r) / 2;
        mergeSort(a, l, m);
        mergeSort(a, m + 1, r);
        merge(a, l, m, r);
    }
}

int main() {
    int n;
    printf("Enter number of elements: ");
    scanf("%d", &n);
    int a[n];
    printf("Enter elements: ");
    for (int i = 0; i < n; i++) scanf("%d", &a[i]);
    mergeSort(a, 0, n - 1);
    printf("Sorted array: ");
    for (int i = 0; i < n; i++) printf("%d ", a[i]);
    return 0;
}

                                                                                        BINARY SEARCHHH


#include <stdio.h>
int binarySearch(int arr[], int l, int r, int x)
{
    if (r >= l)
    {
        int mid = l + (r - l) / 2;

        if (arr[mid] == x)
            return mid;
        if (arr[mid] > x)
            return binarySearch(arr, l, mid - 1, x);

        return binarySearch(arr, mid + 1, r, x);
    }
    return -1;
}
int main()
{
    int arr[50], i, n, x;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    printf("Enter the numbers in ascending order:\n");
    for (i = 0; i < n; i++)
        scanf("%d", &arr[i]);

    printf("Enter the number to be found: ");
    scanf("%d", &x);

    int result = binarySearch(arr, 0, n - 1, x);

    if (result == -1)
        printf("Element is not present in array\n");
    else
        printf("Element is present at index %d\n", result);

    return 0;
}

                                                                                              KNAPSACK PROBLEM

#include <stdio.h>
void knapsack(int n, float weight[], float profit[], float capacity) {
    float x[20], tp = 0;
    int i, j;
    float u;
    u = capacity;
    for (i = 0; i < n; i++)
        x[i] = 0.0;

    for (i = 0; i < n; i++) {
        if (weight[i] > u)
            break;
        else {
            x[i] = 1.0;
            tp = tp + profit[i];
            u = u - weight[i];
        }
    }
    if (i < n) {
        x[i] = u / weight[i];
        tp = tp + (x[i] * profit[i]);
    }
    printf("\nThe result vector is: ");
    for (i = 0; i < n; i++)
        printf("%f\t", x[i]);
    printf("\nMaximum profit is: %f", tp);
}
int main() {
    float weight[20], profit[20], capacity;
    int num, i, j;
    float ratio[20], temp;
    printf("\nEnter the number of objects: ");
    scanf("%d", &num);
    printf("\nEnter the weights and profits of each object: ");
for (i = 0; i < num; i++) {
        scanf("%f %f", &weight[i], &profit[i]);
    }
    printf("\nEnter the capacity of knapsack: ");
    scanf("%f", &capacity);
    for (i = 0; i < num; i++) {
        ratio[i] = profit[i] / weight[i];
    }
    for (i = 0; i < num; i++) {
        for (j = i + 1; j < num; j++) {
            if (ratio[i] < ratio[j]) {
                temp = ratio[j];
                ratio[j] = ratio[i];
                ratio[i] = temp;
                temp = weight[j];
                weight[j] = weight[i];
                weight[i] = temp;

                temp = profit[j];
                profit[j] = profit[i];
                profit[i] = temp;
            }
        }
    }
    knapsack(num, weight, profit, capacity);
    return 0;
}

                                                                                          KRUSKAL ALGORITHM      


#include <stdio.h>
#include <stdlib.h>
int i, j, k, a, b, u, v, n, ne = 1;
int min, mincost = 0, cost[9][9], parent[9];
int find(int);
int uni(int, int);
void main() {
    printf("\n\n\tImplementation of Kruskal's algorithm\n\n");
    printf("\nEnter the number of vertices: ");
    scanf("%d", &n);
    printf("\nEnter the cost adjacency matrix:\n");
    for (i = 1; i <= n; i++) {
        for (j = 1; j <= n; j++) {
            scanf("%d", &cost[i][j]);
            if (cost[i][j] == 0)
                cost[i][j] = 999;
        }
    }
    printf("\nThe edges of Minimum Cost Spanning Tree are:\n\n");
    while (ne < n) {
        for (i = 1, min = 999; i <= n; i++) {
            for (j = 1; j <= n; j++) {
                if (cost[i][j] < min) {
                    min = cost[i][j];
                    a = u = i;
                    b = v = j;
                }
            }
        }
u = find(u);
v = find(v);
if (uni(u,v))
{
    printf("\n%d edge (%d,%d) = %d\n", ne++, a, b, min);
    mincost += min;
}
cost[a][b] = cost[b][a] = 999;
}
printf("\n\tMinimum cost = %d\n", mincost);
}
int find(int i)
{
    while (parent[i])
        i = parent[i];
    return i;
}
int uni(int i, int j)
{
    if (i != j)
    {
        parent[j] = i;
        return 1;
    }
    return 0;
}

                                                                                             BELLMAN FORD
#include <stdio.h>
#include <limits.h>

int main() {
    int V, E;
    printf("Enter number of vertices: ");
    scanf("%d", &V);
    printf("Enter number of edges: ");
    scanf("%d", &E);

    int u[E], v[E], w[E];
    printf("Enter each edge in the format: u v weight\n");
    for (int i = 0; i < E; i++) {
        scanf("%d %d %d", &u[i], &v[i], &w[i]);
    }

    int source;
    printf("Enter source vertex: ");
    scanf("%d", &source);

    if (source < 0 || source >= V) {
        printf("Invalid source vertex!\n");
        return 1;
    }

    int dist[V];
    for (int i = 0; i < V; i++) {
        dist[i] = INT_MAX;
    }
    dist[source] = 0;

    for (int i = 1; i <= V - 1; i++) {
        for (int j = 0; j < E; j++) {
            if (dist[u[j]] != INT_MAX && dist[u[j]] + w[j] < dist[v[j]]) {
                dist[v[j]] = dist[u[j]] + w[j];
            }
        }
    }

    int negative_cycle = 0;
    for (int j = 0; j < E; j++) {
        if (dist[u[j]] != INT_MAX && dist[u[j]] + w[j] < dist[v[j]]) {
            negative_cycle = 1;
            break;
        }
    }

    if (negative_cycle) {
        printf("Graph contains a negative weight cycle\n");
    } else {
        printf("No negative weight cycle found.\n");
        printf("Vertex\tDistance from Source\n");
        for (int i = 0; i < V; i++) {
            if (dist[i] == INT_MAX)
                printf("%d\tInfinity\n", i);
            else
                printf("%d\t%d\n", i, dist[i]);
        }
    }

    return 0;
}


                                                                                           LONGEST COMMON SUBSEQUENCE

#include <stdio.h>
#include <string.h>
void longest_common_subsequence_algorithm();
void print_sequence(int a, int b);
int a, b, c, d;
int temp[30][30];
char first_sequence[30], second_sequence[30], longest_sequence[30][30];
int main() {
    printf("\nEnter the First String:\t");
    scanf("%s", first_sequence);

    printf("\nEnter the Second String:\t");
    scanf("%s", second_sequence);

    printf("\nLongest Common Subsequence:\t");
    longest_common_subsequence_algorithm();
    print_sequence(c, d);
    printf("\n");
    return 0;
}
void longest_common_subsequence_algorithm() {
    c = strlen(first_sequence);
    d = strlen(second_sequence);
    for (a = 0; a <= c; a++) temp[a][0] = 0;
    for (a = 0; a <= d; a++) temp[0][a] = 0;
    for (a = 1; a <= c; a++) {
        for (b = 1; b <= d; b++) {
            if (first_sequence[a - 1] == second_sequence[b - 1]) {
                temp[a][b] = temp[a - 1][b - 1] + 1;
                longest_sequence[a][b] = 'c';
            } else if (temp[a - 1][b] >= temp[a][b - 1]) {
                temp[a][b] = temp[a - 1][b];
                longest_sequence[a][b] = 'u';
            } else {
                temp[a][b] = temp[a][b - 1];
                longest_sequence[a][b] = 'l';
            }
        }
    }
}
void print_sequence(int a, int b) {
    if (a == 0 || b == 0) return;
    if (longest_sequence[a][b] == 'c') {
        print_sequence(a - 1, b - 1);
        printf("%c", first_sequence[a - 1]);
    } else if (longest_sequence[a][b] == 'u') {
        print_sequence(a - 1, b);
    } else {
        print_sequence(a, b - 1);
    }
}



                                                                                      N QUEENS
#include <stdio.h>
#include <stdlib.h>

int board[20], count = 0;

void print(int n);
int place(int row, int column);
void queen(int row, int n);

int main() {
    int n;
    printf(" - N Queens Problem Using Backtracking - ");
    printf("\n\nEnter number of Queens: ");
    scanf("%d", &n);

    queen(1, n);

    if (count == 0)
        printf("\n\nNo solutions exist for %d queens.\n", n);

    return 0;
}

void print(int n) {
    int i, j;
    printf("\n\nSolution %d:\n\n", ++count);

    for (i = 1; i <= n; ++i)
        printf("\t%d", i);

    for (i = 1; i <= n; ++i) {
        printf("\n\n%d", i);
        for (j = 1; j <= n; ++j) {
            if (board[i] == j)
                printf("\tQ");
            else
                printf("\t-");
        }
    }
    printf("\n");
}

int place(int row, int column) {
    int i;
    for (i = 1; i <= row - 1; ++i) {
        if (board[i] == column)
            return 0;
        else if (abs(board[i] - column) == abs(i - row))
            return 0;
    }
    return 1;
}

void queen(int row, int n) {
    int column;
    for (column = 1; column <= n; ++column) {
        if (place(row, column)) {
            board[row] = column;
            if (row == n)
                print(n);
            else
                queen(row + 1, n);
        }
    }
}





                                                                                        NAIVE MATCHING

#include <stdio.h>
#include <string.h>
void naiveStringMatch(char text[], char pattern[]) {
    int n = strlen(text);
    int m = strlen(pattern);
    printf("\nText: %s\n", text);
    printf("Pattern: %s\n\n", pattern);
    int found = 0;
    for (int i = 0; i <= n - m; i++) {
        int j;
        for (j = 0; j < m; j++) {
            if (text[i + j] != pattern[j]) {
                break;
            }
        }
        if (j == m) {
            printf("Pattern found at index %d\n", i);
            found = 1;
        }
    }
    if (!found) {
        printf("Pattern not found in the text.\n");
    }
}
int main() {
    char text[100], pattern[50];
    printf("Enter the text: ");
    fgets(text, sizeof(text), stdin);
    text[strcspn(text, "\n")] = 0; // Corrected: remove newline character
    printf("Enter the pattern to search: ");
    fgets(pattern, sizeof(pattern), stdin);
    pattern[strcspn(pattern, "\n")] = 0; // Remove newline character
    naiveStringMatch(text, pattern);  
    return 0;
}

                                                                                      RABIN CARP

#include <stdio.h>
#include <string.h>

#define PRIME 101

int hash(char str[], int len) {
    int h = 0;
    for (int i = 0; i < len; i++) {
        h += str[i];
    }
    return h;
}

int main() {
    char text[100], pattern[50];
    int n, m;

    printf("Enter the text: ");
    fgets(text, sizeof(text), stdin);
    text[strcspn(text, "\n")] = '\0';

    printf("Enter the pattern to search: ");
    fgets(pattern, sizeof(pattern), stdin);
    pattern[strcspn(pattern, "\n")] = '\0';

    n = strlen(text);
    m = strlen(pattern);

    int patternHash = hash(pattern, m);
    int currentHash = hash(text, m);

    for (int i = 0; i <= n - m; i++) {
        if (currentHash == patternHash) {
            int match = 1;
            for (int j = 0; j < m; j++) {
                if (text[i + j] != pattern[j]) {
                    match = 0;
                    break;
                }
            }
            if (match) {
                printf("Pattern found at index %d\n", i);
            }
        }

        if (i < n - m) {
            currentHash = currentHash - text[i] + text[i + m];
        }
    }

    return 0;
}
