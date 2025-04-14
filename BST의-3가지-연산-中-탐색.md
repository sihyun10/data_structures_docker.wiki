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

<br>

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