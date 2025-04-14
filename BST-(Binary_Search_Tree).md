### BST란? (Binary Search Tree) 

모든 원소는 유일한 key 값을 갖는다 (중복 없음)  

왼쪽 서브 트리의 모든 원소들은 루트(root)의 키보다 작은 값을 갖는다  
오른쪽 서브 트리의 모든 원소들은 루트(root)의 키보다 큰 값을 갖는다  
즉 **왼쪽 서브트리 < 루트 < 오른쪽 서브트리** 순서이다.  

왼쪽 서브트리, 오른쪽 서브트리 둘 다 이진 탐색트리이다  

```
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13
```

### BST의 특징  

- 중위 순회(`Inorder Traversal`)를 수행하면 정렬(오름차순)된 값이 나온다   
- **[시간복잡도]** 균형 상태 : `O(logN)`, 불균형 상태 : 최대 `O(N)`  

---

### BST 구조체  

```c
// 이진 탐색 트리 노드 1개를 나타내는 구조
typedef struct _bstnode {
  int item;
  struct _bstnode *left;
  struct _bstnode *right;
} BSTNode; 
```

- item : 이 노드가 가지는 정수 데이터
- left : 왼쪽 자식 노드의 주소
- right : 오른쪽 자식 노드의 주소

<br>

#### Q. 왜 left, right는 자기참조(self-reference) 구조체일까?  

이진트리에서 노드가 다른 노드를 가리켜야 하는데, 왜 자기 자신을 가리키는 포인터를 써야하는지 궁금했다.   

트리는 노드들끼리 연결되어 계층 구조를 만들어야한다.  
```
// 10은 루트(root) 노드  
// 10의 왼쪽 자식 : 5 (root->left = 주소_5)
// 10의 오른쪽 자식 : 15 (root->right = 주소_15)

      10
     /  \
    5   15
```

노드끼리 서로 주소로 연결되어야 트리 구조를 형성할 수 있다.  

트리 구조는 재귀적인 구조이다.  
```
        10
       /  
      5
```
5를 혼자 보면 "루트 노드"가 될 수 있다  

트리는 이렇게 작은 트리들이 계속 연결된 구조이기 때문에, 자식들도 똑같이 BST Node니까 "각 노드가 자신의 자식 노드를 가리켜야한다"  
그래서 자기 자신을 참조하는 포인터를 사용해 자식 노드를 연결한다  


즉 정리하자면  
left, right는 자식 노드와 연결하는 통로이며,  
그걸 통해 노드끼리 연결되어 트리 구조가 만들어지는 것이다

---

### BST의 3가지 연산 中 삽입 (`insertBSTNode()` 함수)      

재귀적으로 알맞은 위치로 찾아가 새 노드를 붙여준다  

```c
//main() 함수 일부분 - 삽입 함수 호출 부분
case 1:  
  printf("Input an integer that you want to insert into the Binary Search Tree: ");
  scanf("%d", &i);
  insertBSTNode(&root, i);
  break;

//insertBSTNode() 함수
void insertBSTNode(BSTNode **node, int value){
  if (*node == NULL)
  {
    *node = malloc(sizeof(BSTNode));

    if (*node != NULL) {
      (*node)->item = value;
      (*node)->left = NULL;
      (*node)->right = NULL;
    }
  }
  else
  {
    if (value < (*node)->item)
    {
      insertBSTNode(&((*node)->left), value);
    }
    else if (value > (*node)->item)
    {
      insertBSTNode(&((*node)->right), value);
    }
    else
      return; //중복은 삽입 X
  }
}
```

<br>

```c
void insertBSTNode(BSTNode **node, int value)
```

- **node : 포인터를 수정하려면 이중 포인터가 필요  
- value : 삽입할 값

<br>

[작동 순서]  
ex) 10,5,15 삽입  

1. root == NULL 인 경우, `insertBSTNode(&root, 10)`  
  새로운 노드를 만들어서 root에 연결한다

2. `insertBSTNode(&root, 5)`  
  5 < 10 이므로 "왼쪽"으로 이동 -> Left가 NULL  
  left에 새 노드 연결됨  

3. `insertBSTNode(&root, 15)`  
  15 > 10 이므로 "오른쪽"으로 이동 -> Right가 NULL  
  right에 새 노드 연결됨  

- value < node->item : 왼쪽 서브트리로 이동 (재귀)  
- value > node->item : 오른쪽 서브트리로 이동 (재귀)

<br>

Q. 그럼 만약 이 상태에서 "7"을 추가하면 어떻게 작동할까?  
```
insertBSTNode(&root, 7)
```

```
    10
   /  \
  5    15
```

- 7 < 10 (root) : 왼쪽(5)로 재귀
- 7 > 5 : 오른쪽(NULL)로 재귀
- NULL이므로 여기에 새 노드 생성함

```
    10
   /  \
  5    15
   \
    7
``` 

---

### BST의 3가지 연산 中 탐색 (`searchBSTNode()` 함수)  

- `value == node->item` 찾는 값이 현재 노드의 값과 같다면 찾음!
- `value < node->item` 찾는 값이 작으면 왼쪽 서브트리로 탐색함
- `value > node->item` 찾는 값이 크면 오른쪽 서브트리로 탐색함

```c
BSTNode* searchBSTNode(BSTNode* node, int value) {
  if (node == NULL) {
    return NULL; // 트리가 비어있음 or 못 찾음
  }

  if (value == node->item) {
    return node;
  }

  if (value < node->item) {
    return searchBSTNode(node->left, value); // 왼쪽 서브트리 탐색
  } else {
    return searchBSTNode(node->right, value); // 오른쪽 서브트리 탐색
  }
}
```

[동작 과정]  

현재 트리 상태가 아래와 같다고 가정하자.  
```
        10
       /  \
      5    15
     / \
    3   7
```

이때, 7을 이 트리에서 검색한다면 어떻게 될까?  

- 루트 노드 10에서부터 시작됨  
  - 10(root) > 7 : 왼쪽 서브트리(5)로 이동
- 왼쪽 자식 노드 5로 이동
  - 5(왼쪽 자식 노드) < 7 : 오른쪽 자식 노드(7)로 이동
- 오른쪽 자식 노드 7에 도달함. 값 7 일치!

```
// 값 7 찾은 과정
10 -> 5 -> 7
```

