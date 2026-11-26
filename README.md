## List of Experiments

1. Dynamic Memory Allocation using malloc()
2. Dynamic Memory Allocation using calloc()
3. Array of Structures, Passing Structures to Function & Structure Pointers
4. Linear Search
5. Binary Search
6. Bubble Sort, Selection Sort & Insertion Sort
7. Quick Sort
8. Stack using Array
9. Linear Queue using Array
10. Binary Search Tree – Inorder, Preorder & Postorder
11. Graph – Depth First Search (DFS) & Breadth First Search (BFS)

---

## Experiment 1: Dynamic Memory Allocation using malloc()

### Program

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int n, i, *p;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    p = (int*)malloc(n * sizeof(int));

    if(p == NULL)
    {
        printf("Memory not allocated");
        return 0;
    }

    printf("Enter elements:\n");
    for(i = 0; i < n; i++)
        scanf("%d", &p[i]);

    printf("Elements are:\n");
    for(i = 0; i < n; i++)
        printf("%d ", p[i]);

    free(p);
    return 0;
}
```

### Output

```text
Enter number of elements: 3
Enter elements:
10 20 30
Elements are:
10 20 30
```

---

## Experiment 2: Dynamic Memory Allocation using calloc()

### Program

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int n, i, *p;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    p = (int*)calloc(n, sizeof(int));

    if(p == NULL)
    {
        printf("Memory not allocated");
        return 0;
    }

    printf("Enter elements:\n");
    for(i = 0; i < n; i++)
        scanf("%d", &p[i]);

    printf("Elements are:\n");
    for(i = 0; i < n; i++)
        printf("%d ", p[i]);

    free(p);
    return 0;
}
```

### Output

```text
Enter number of elements: 3
Enter elements:
5 10 15
Elements are:
5 10 15
```

---

## Experiment 3: Array of Structures, Passing Structures to Function & Structure Pointers

### Program

```c
#include <stdio.h>

struct Student
{
    int roll;
    char name[20];
    float marks;
};

void display(struct Student s)
{
    printf("\nRoll No: %d", s.roll);
    printf("\nName: %s", s.name);
    printf("\nMarks: %.2f", s.marks);
}

int main()
{
    struct Student s[2];
    struct Student *p;
    int i;

    for(i = 0; i < 2; i++)
    {
        printf("Enter roll, name and marks:\n");
        scanf("%d %19s %f",
              &s[i].roll, s[i].name, &s[i].marks);
    }

    p = s;

    for(i = 0; i < 2; i++)
        display(*(p+i));

    return 0;
}
```

### Output

```text
Enter roll, name and marks:
1 Om 85
Enter roll, name and marks:
2 Raj 90

Roll No: 1
Name: Om
Marks: 85.00
Roll No: 2
Name: Raj
Marks: 90.00
```

---

## Experiment 4: Linear Search

### Program

```c
#include <stdio.h>

int main()
{
    int a[50], n, key, i, found = 0;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter array elements:\n");
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Enter element to search: ");
    scanf("%d", &key);

    for(i = 0; i < n; i++)
    {
        if(a[i] == key)
        {
            printf("Element found at position %d", i+1);
            found = 1;
            break;
        }
    }

    if(found == 0)
        printf("Element not found");

    return 0;
}
```

### Output

```text
Enter number of elements: 5
Enter array elements:
10 20 30 40 50
Enter element to search: 30
Element found at position 3
```

---

## Experiment 5: Binary Search

### Program

```c
#include <stdio.h>

int main()
{
    int a[50], n, key, low, high, mid, i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter sorted array elements:\n");
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Enter element to search: ");
    scanf("%d", &key);

    low = 0;
    high = n - 1;

    while(low <= high)
    {
        mid = (low + high) / 2;

        if(a[mid] == key)
        {
            printf("Element found at position %d", mid+1);
            return 0;
        }
        else if(key < a[mid])
            high = mid - 1;
        else
            low = mid + 1;
    }

    printf("Element not found");

    return 0;
}
```

### Output

```text
Enter number of elements: 5
Enter sorted array elements:
10 20 30 40 50
Enter element to search: 40
Element found at position 4
```

---

## Experiment 6: Bubble Sort, Selection Sort & Insertion Sort

### Program

```c
#include <stdio.h>

int main()
{
    int a[50], b[50], c[50], d[50];
    int n, i, j, temp, min, key;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter array elements:\n");
    for(i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
        b[i] = c[i] = d[i] = a[i];
    }

    // Bubble Sort
    for(i = 0; i < n-1; i++)
    {
        for(j = 0; j < n-i-1; j++)
        {
            if(b[j] > b[j+1])
            {
                temp = b[j];
                b[j] = b[j+1];
                b[j+1] = temp;
            }
        }
    }

    // Selection Sort
    for(i = 0; i < n-1; i++)
    {
        min = i;

        for(j = i+1; j < n; j++)
        {
            if(c[j] < c[min])
                min = j;
        }

        temp = c[i];
        c[i] = c[min];
        c[min] = temp;
    }

    // Insertion Sort
    for(i = 1; i < n; i++)
    {
        key = d[i];
        j = i-1;

        while(j >= 0 && d[j] > key)
        {
            d[j+1] = d[j];
            j--;
        }

        d[j+1] = key;
    }

    printf("\nBubble Sort: ");
    for(i = 0; i < n; i++)
        printf("%d ", b[i]);

    printf("\nSelection Sort: ");
    for(i = 0; i < n; i++)
        printf("%d ", c[i]);

    printf("\nInsertion Sort: ");
    for(i = 0; i < n; i++)
        printf("%d ", d[i]);

    return 0;
}
```

### Output

```text
Enter number of elements: 5
Enter array elements:
5 3 4 1 2

Bubble Sort: 1 2 3 4 5
Selection Sort: 1 2 3 4 5
Insertion Sort: 1 2 3 4 5
```

---

## Experiment 7: Quick Sort

### Program

```c
#include <stdio.h>

void quicksort(int a[], int low, int high)
{
    int i, j, pivot, temp;

    if(low < high)
    {
        pivot = a[low];
        i = low;
        j = high;

        while(i < j)
        {
            while(a[i] <= pivot && i < high)
                i++;

            while(a[j] > pivot)
                j--;

            if(i < j)
            {
                temp = a[i];
                a[i] = a[j];
                a[j] = temp;
            }
        }

        temp = a[low];
        a[low] = a[j];
        a[j] = temp;

        quicksort(a, low, j-1);
        quicksort(a, j+1, high);
    }
}

int main()
{
    int a[50], n, i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter array elements:\n");
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);

    quicksort(a, 0, n-1);

    printf("Sorted array:\n");
    for(i = 0; i < n; i++)
        printf("%d ", a[i]);

    return 0;
}
```

### Output

```text
Enter number of elements: 5
Enter array elements:
5 2 8 1 3
Sorted array:
1 2 3 5 8
```

---

## Experiment 8: Stack using Array

### Program

```c
#include <stdio.h>
#define MAX 5

int stack[MAX];
int top = -1;

void push()
{
    int x;

    if(top == MAX-1)
        printf("Stack Overflow\n");
    else
    {
        printf("Enter element: ");
        scanf("%d", &x);
        stack[++top] = x;
    }
}

void pop()
{
    if(top == -1)
        printf("Stack Underflow\n");
    else
        printf("Deleted element: %d\n", stack[top--]);
}

void display()
{
    int i;

    if(top == -1)
        printf("Stack is empty\n");
    else
    {
        for(i = top; i >= 0; i--)
            printf("%d\n", stack[i]);
    }
}

int main()
{
    int ch;

    do
    {
        printf("\n1.Push 2.Pop 3.Display 4.Exit");
        printf("\nEnter choice: ");
        scanf("%d", &ch);

        switch(ch)
        {
            case 1: push(); break;
            case 2: pop(); break;
            case 3: display(); break;
            case 4: printf("Exit"); break;
            default: printf("Invalid choice");
        }

    } while(ch != 4);

    return 0;
}
```

### Output

```text
1.Push 2.Pop 3.Display 4.Exit
Enter choice: 1
Enter element: 10

Enter choice: 1
Enter element: 20

Enter choice: 3
20
10
```

---

## Experiment 9A: Linear Queue using Array

### Program

```c
#include <stdio.h>
#define MAX 5

int queue[MAX];
int front = -1, rear = -1;

void insert()
{
    int x;

    if(rear == MAX-1)
        printf("Queue Overflow\n");
    else
    {
        printf("Enter element: ");
        scanf("%d", &x);

        if(front == -1)
            front = 0;

        queue[++rear] = x;
    }
}

void delete()
{
    if(front == -1 || front > rear)
        printf("Queue Underflow\n");
    else
    {
        printf("Deleted element: %d\n", queue[front]);
        front++;

        if(front > rear)
            front = rear = -1;
    }
}

void display()
{
    int i;

    if(front == -1)
        printf("Queue is empty\n");
    else
    {
        for(i = front; i <= rear; i++)
            printf("%d ", queue[i]);
    }
}

int main()
{
    int ch;

    do
    {
        printf("\n1.Insert 2.Delete 3.Display 4.Exit");
        printf("\nEnter choice: ");
        scanf("%d", &ch);

        switch(ch)
        {
            case 1: insert(); break;
            case 2: delete(); break;
            case 3: display(); break;
            case 4: printf("Exit"); break;
            default: printf("Invalid choice");
        }

    } while(ch != 4);

    return 0;
}
```

### Output

```text
1.Insert 2.Delete 3.Display 4.Exit
Enter choice: 1
Enter element: 10

Enter choice: 1
Enter element: 20

Enter choice: 3
10 20
```

---

## Experiment 12: Binary Search Tree – Inorder, Preorder & Postorder

### Program

```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
    int data;
    struct node *left, *right;
};

struct node* create(int value)
{
    struct node *newnode;

    newnode = (struct node*)malloc(sizeof(struct node));

    newnode->data = value;
    newnode->left = NULL;
    newnode->right = NULL;

    return newnode;
}

struct node* insert(struct node *root, int value)
{
    if(root == NULL)
        return create(value);

    if(value < root->data)
        root->left = insert(root->left, value);
    else if(value > root->data)
        root->right = insert(root->right, value);

    return root;
}

void inorder(struct node *root)
{
    if(root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

void preorder(struct node *root)
{
    if(root != NULL)
    {
        printf("%d ", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(struct node *root)
{
    if(root != NULL)
    {
        postorder(root->left);
        postorder(root->right);
        printf("%d ", root->data);
    }
}

int main()
{
    struct node *root = NULL;
    int n, i, x;

    printf("Enter number of nodes: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        printf("Enter value: ");
        scanf("%d", &x);
        root = insert(root, x);
    }

    printf("\nInorder: ");
    inorder(root);

    printf("\nPreorder: ");
    preorder(root);

    printf("\nPostorder: ");
    postorder(root);

    return 0;
}
```

### Output

```text
Enter number of nodes: 5
Enter value: 50
Enter value: 30
Enter value: 70
Enter value: 20
Enter value: 40

Inorder: 20 30 40 50 70
Preorder: 50 30 20 40 70
Postorder: 20 40 30 70 50
```

---

## Experiment 13: Graph – Depth First Search (DFS) & Breadth First Search (BFS)

### Program

```c
#include <stdio.h>

int a[10][10], visited[10], n;

void DFS(int v)
{
    int i;

    printf("%d ", v);
    visited[v] = 1;

    for(i = 0; i < n; i++)
    {
        if(a[v][i] == 1 && visited[i] == 0)
            DFS(i);
    }
}

void BFS(int v)
{
    int q[10], front = 0, rear = 0;
    int i;

    for(i = 0; i < n; i++)
        visited[i] = 0;

    q[rear++] = v;
    visited[v] = 1;

    while(front < rear)
    {
        v = q[front++];
        printf("%d ", v);

        for(i = 0; i < n; i++)
        {
            if(a[v][i] == 1 && visited[i] == 0)
            {
                q[rear++] = i;
                visited[i] = 1;
            }
        }
    }
}

int main()
{
    int i, j, start;

    printf("Enter number of vertices: ");
    scanf("%d", &n);

    printf("Enter adjacency matrix:\n");

    for(i = 0; i < n; i++)
    {
        for(j = 0; j < n; j++)
            scanf("%d", &a[i][j]);
    }

    printf("Enter starting vertex (0 to %d): ", n-1);
    scanf("%d", &start);

    for(i = 0; i < n; i++)
        visited[i] = 0;

    printf("DFS: ");
    DFS(start);

    printf("\nBFS: ");
    BFS(start);

    return 0;
}
```

### Output

```text
Enter number of vertices: 4
Enter adjacency matrix:
0 1 1 0
1 0 0 1
1 0 0 1
0 1 1 0

Enter starting vertex (0 to 3): 0
DFS: 0 1 3 2
BFS: 0 1 2 3
```

---

