# 🌳 Trees - Complete Guide

## Overview

**Tree** is a hierarchical data structure with nodes connected by edges, with one root node.

**Key Idea:** Parent-child relationships, hierarchical organization.

---

## 📚 Tree Terminology

- **Root:** Top node (no parent)
- **Parent:** Node with children
- **Child:** Node below parent
- **Leaf:** Node with no children
- **Height:** Longest path from node to leaf
- **Depth:** Distance from root to node
- **Level:** Depth + 1

---

## Binary Tree

### Structure

```cpp
struct TreeNode {
    int data;
    TreeNode* left;
    TreeNode* right;

    TreeNode(int val) : data(val), left(nullptr), right(nullptr) {}
};
```

---

## Tree Traversals ⭐⭐⭐⭐⭐

### 1. Inorder (Left, Root, Right)

```cpp
void inorder(TreeNode* root) {
    if (root == nullptr) return;

    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

// Iterative using stack
void inorderIterative(TreeNode* root) {
    stack<TreeNode*> st;
    TreeNode* curr = root;

    while (curr != nullptr || !st.empty()) {
        while (curr != nullptr) {
            st.push(curr);
            curr = curr->left;
        }

        curr = st.top();
        st.pop();
        cout << curr->data << " ";

        curr = curr->right;
    }
}
```

**Use:** BST gives sorted order

---

### 2. Preorder (Root, Left, Right)

```cpp
void preorder(TreeNode* root) {
    if (root == nullptr) return;

    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

// Iterative
void preorderIterative(TreeNode* root) {
    if (root == nullptr) return;

    stack<TreeNode*> st;
    st.push(root);

    while (!st.empty()) {
        TreeNode* node = st.top();
        st.pop();
        cout << node->data << " ";

        // Push right first (stack is LIFO)
        if (node->right) st.push(node->right);
        if (node->left) st.push(node->left);
    }
}
```

**Use:** Create copy of tree

---

### 3. Postorder (Left, Right, Root)

```cpp
void postorder(TreeNode* root) {
    if (root == nullptr) return;

    postorder(root->left);
    postorder(root->right);
    cout << root->data << " ";
}
```

**Use:** Delete tree (children first)

---

### 4. Level Order (BFS) ⭐⭐⭐⭐⭐

```cpp
#include <queue>

void levelOrder(TreeNode* root) {
    if (root == nullptr) return;

    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();

        cout << node->data << " ";

        if (node->left) q.push(node->left);
        if (node->right) q.push(node->right);
    }
}

// Level order with levels separated
vector<vector<int>> levelOrderLevels(TreeNode* root) {
    vector<vector<int>> result;
    if (root == nullptr) return result;

    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        int levelSize = q.size();
        vector<int> level;

        for (int i = 0; i < levelSize; i++) {
            TreeNode* node = q.front();
            q.pop();

            level.push_back(node->data);

            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }

        result.push_back(level);
    }

    return result;
}
```

---

## Binary Search Tree (BST)

**Property:** Left subtree < Root < Right subtree

### Operations

```cpp
class BST {
private:
    TreeNode* root;

    TreeNode* insertHelper(TreeNode* node, int val) {
        if (node == nullptr) {
            return new TreeNode(val);
        }

        if (val < node->data) {
            node->left = insertHelper(node->left, val);
        } else if (val > node->data) {
            node->right = insertHelper(node->right, val);
        }

        return node;
    }

    TreeNode* searchHelper(TreeNode* node, int key) {
        if (node == nullptr || node->data == key) {
            return node;
        }

        if (key < node->data) {
            return searchHelper(node->left, key);
        }

        return searchHelper(node->right, key);
    }

    TreeNode* findMin(TreeNode* node) {
        while (node->left != nullptr) {
            node = node->left;
        }
        return node;
    }

    TreeNode* deleteHelper(TreeNode* node, int key) {
        if (node == nullptr) return nullptr;

        if (key < node->data) {
            node->left = deleteHelper(node->left, key);
        } else if (key > node->data) {
            node->right = deleteHelper(node->right, key);
        } else {
            // Node to delete found

            // Case 1: Leaf node
            if (node->left == nullptr && node->right == nullptr) {
                delete node;
                return nullptr;
            }

            // Case 2: One child
            if (node->left == nullptr) {
                TreeNode* temp = node->right;
                delete node;
                return temp;
            }
            if (node->right == nullptr) {
                TreeNode* temp = node->left;
                delete node;
                return temp;
            }

            // Case 3: Two children
            TreeNode* temp = findMin(node->right);
            node->data = temp->data;
            node->right = deleteHelper(node->right, temp->data);
        }

        return node;
    }

public:
    BST() : root(nullptr) {}

    void insert(int val) {
        root = insertHelper(root, val);
    }

    bool search(int key) {
        return searchHelper(root, key) != nullptr;
    }

    void deleteNode(int key) {
        root = deleteHelper(root, key);
    }
};
```

**Time Complexity:**

- Average: O(log n)
- Worst: O(n) - skewed tree

---

## Classic Problems

### 1. Height of Binary Tree ⭐⭐⭐⭐⭐

```cpp
int height(TreeNode* root) {
    if (root == nullptr) return 0;

    int leftHeight = height(root->left);
    int rightHeight = height(root->right);

    return 1 + max(leftHeight, rightHeight);
}
```

---

### 2. Diameter of Binary Tree ⭐⭐⭐⭐⭐

```cpp
int diameterHelper(TreeNode* root, int& diameter) {
    if (root == nullptr) return 0;

    int leftHeight = diameterHelper(root->left, diameter);
    int rightHeight = diameterHelper(root->right, diameter);

    // Update diameter
    diameter = max(diameter, leftHeight + rightHeight);

    return 1 + max(leftHeight, rightHeight);
}

int diameter(TreeNode* root) {
    int diameter = 0;
    diameterHelper(root, diameter);
    return diameter;
}
```

---

### 3. Check if Balanced ⭐⭐⭐⭐⭐

```python
def isBalanced(root):
    def checkHeight(node):
        if not node:
            return 0

        leftHeight = checkHeight(node.left)
        if leftHeight == -1:
            return -1

        rightHeight = checkHeight(node.right)
        if rightHeight == -1:
            return -1

        if abs(leftHeight - rightHeight) > 1:
            return -1

        return 1 + max(leftHeight, rightHeight)

    return checkHeight(root) != -1
```

---

### 4. Lowest Common Ancestor (BST) ⭐⭐⭐⭐⭐

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (root == nullptr) return nullptr;

    // Both in left subtree
    if (p->data < root->data && q->data < root->data) {
        return lowestCommonAncestor(root->left, p, q);
    }

    // Both in right subtree
    if (p->data > root->data && q->data > root->data) {
        return lowestCommonAncestor(root->right, p, q);
    }

    // Split point
    return root;
}
```

---

### 5. Path Sum ⭐⭐⭐⭐⭐

```cpp
bool hasPathSum(TreeNode* root, int targetSum) {
    if (root == nullptr) return false;

    // Leaf node
    if (root->left == nullptr && root->right == nullptr) {
        return targetSum == root->data;
    }

    int remaining = targetSum - root->data;

    return hasPathSum(root->left, remaining) ||
           hasPathSum(root->right, remaining);
}
```

---

### 6. Validate BST ⭐⭐⭐⭐⭐

```java
public boolean isValidBST(TreeNode root) {
    return validate(root, null, null);
}

private boolean validate(TreeNode node, Integer min, Integer max) {
    if (node == null) return true;

    if ((min != null && node.val <= min) ||
        (max != null && node.val >= max)) {
        return false;
    }

    return validate(node.left, min, node.val) &&
           validate(node.right, node.val, max);
}
```

---

### 7. Symmetric Tree ⭐⭐⭐⭐⭐

```cpp
bool isMirror(TreeNode* left, TreeNode* right) {
    if (left == nullptr && right == nullptr) return true;
    if (left == nullptr || right == nullptr) return false;

    return (left->data == right->data) &&
           isMirror(left->left, right->right) &&
           isMirror(left->right, right->left);
}

bool isSymmetric(TreeNode* root) {
    if (root == nullptr) return true;
    return isMirror(root->left, root->right);
}
```

---

### 8. Invert Binary Tree ⭐⭐⭐⭐⭐

```python
def invertTree(root):
    if not root:
        return None

    # Swap children
    root.left, root.right = root.right, root.left

    # Recurse
    invertTree(root.left)
    invertTree(root.right)

    return root
```

---

### 9. Right Side View ⭐⭐⭐⭐⭐

```cpp
vector<int> rightSideView(TreeNode* root) {
    vector<int> result;
    if (root == nullptr) return result;

    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        int levelSize = q.size();

        for (int i = 0; i < levelSize; i++) {
            TreeNode* node = q.front();
            q.pop();

            // Last node of level
            if (i == levelSize - 1) {
                result.push_back(node->data);
            }

            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }

    return result;
}
```

---

### 10. Serialize and Deserialize ⭐⭐⭐⭐⭐

```cpp
class Codec {
public:
    string serialize(TreeNode* root) {
        if (root == nullptr) return "null";

        return to_string(root->data) + "," +
               serialize(root->left) + "," +
               serialize(root->right);
    }

    TreeNode* deserialize(string data) {
        queue<string> nodes;
        stringstream ss(data);
        string item;

        while (getline(ss, item, ',')) {
            nodes.push(item);
        }

        return deserializeHelper(nodes);
    }

private:
    TreeNode* deserializeHelper(queue<string>& nodes) {
        string val = nodes.front();
        nodes.pop();

        if (val == "null") return nullptr;

        TreeNode* root = new TreeNode(stoi(val));
        root->left = deserializeHelper(nodes);
        root->right = deserializeHelper(nodes);

        return root;
    }
};
```

---

## TCS NQT Problems

### Problem 1: Count Nodes in Complete Tree ⭐⭐⭐⭐⭐

```cpp
int countNodes(TreeNode* root) {
    if (root == nullptr) return 0;

    int leftHeight = 0, rightHeight = 0;
    TreeNode* left = root;
    TreeNode* right = root;

    while (left) {
        leftHeight++;
        left = left->left;
    }

    while (right) {
        rightHeight++;
        right = right->right;
    }

    if (leftHeight == rightHeight) {
        return (1 << leftHeight) - 1;  // 2^h - 1
    }

    return 1 + countNodes(root->left) + countNodes(root->right);
}
```

---

### Problem 2: Kth Smallest in BST ⭐⭐⭐⭐⭐

```python
def kthSmallest(root, k):
    result = []

    def inorder(node):
        if not node or len(result) >= k:
            return

        inorder(node.left)
        result.append(node.data)
        inorder(node.right)

    inorder(root)
    return result[k-1] if k <= len(result) else -1
```

---

### Problem 3: Binary Tree from Inorder and Preorder ⭐⭐⭐⭐⭐

```cpp
TreeNode* buildTree(vector<int>& preorder, vector<int>& inorder) {
    unordered_map<int, int> inorderMap;

    for (int i = 0; i < inorder.size(); i++) {
        inorderMap[inorder[i]] = i;
    }

    return buildHelper(preorder, 0, preorder.size() - 1,
                      inorder, 0, inorder.size() - 1,
                      inorderMap);
}

TreeNode* buildHelper(vector<int>& preorder, int preStart, int preEnd,
                     vector<int>& inorder, int inStart, int inEnd,
                     unordered_map<int, int>& inorderMap) {
    if (preStart > preEnd || inStart > inEnd) {
        return nullptr;
    }

    TreeNode* root = new TreeNode(preorder[preStart]);
    int inRoot = inorderMap[root->data];
    int numsLeft = inRoot - inStart;

    root->left = buildHelper(preorder, preStart + 1, preStart + numsLeft,
                            inorder, inStart, inRoot - 1, inorderMap);
    root->right = buildHelper(preorder, preStart + numsLeft + 1, preEnd,
                             inorder, inRoot + 1, inEnd, inorderMap);

    return root;
}
```

---

## Types of Binary Trees

| Type         | Property                                        |
| ------------ | ----------------------------------------------- |
| **Full**     | Every node has 0 or 2 children                  |
| **Complete** | All levels filled except last (left-filled)     |
| **Perfect**  | All internal nodes have 2 children, same height |
| **Balanced** | Height difference ≤ 1 for all nodes             |
| **BST**      | Left < Root < Right                             |

---

## Advanced Tree Concepts

### 1. Self-Balancing Trees

```cpp
// AVL Tree - maintains height balance
class AVLNode {
public:
    int data, height;
    AVLNode *left, *right;
};

int getHeight(AVLNode* node) {
    return node ? node->height : 0;
}

int getBalance(AVLNode* node) {
    return node ? getHeight(node->left) - getHeight(node->right) : 0;
}

AVLNode* rotateRight(AVLNode* y) {
    AVLNode* x = y->left;
    AVLNode* T2 = x->right;

    x->right = y;
    y->left = T2;

    y->height = 1 + max(getHeight(y->left), getHeight(y->right));
    x->height = 1 + max(getHeight(x->left), getHeight(x->right));

    return x;
}

AVLNode* rotateLeft(AVLNode* x) {
    // Similar to rotateRight
    // ... rotation logic
    return x;
}
```

### 2. Segment Tree for Range Queries

```cpp
class SegmentTree {
private:
    vector<int> tree;
    int n;

    void build(vector<int>& arr, int node, int start, int end) {
        if (start == end) {
            tree[node] = arr[start];
        } else {
            int mid = (start + end) / 2;
            build(arr, 2*node, start, mid);
            build(arr, 2*node+1, mid+1, end);
            tree[node] = tree[2*node] + tree[2*node+1];
        }
    }

public:
    SegmentTree(vector<int>& arr) {
        n = arr.size();
        tree.resize(4*n);
        build(arr, 1, 0, n-1);
    }
};
```

### 3. Trie Data Structure

```cpp
struct TrieNode {
    unordered_map<char, TrieNode*> children;
    bool isEndOfWord;
};

class Trie {
public:
    TrieNode* root;

    Trie() {
        root = new TrieNode();
    }

    void insert(string word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children[c]) {
                node->children[c] = new TrieNode();
            }
            node = node->children[c];
        }
        node->isEndOfWord = true;
    }

    bool search(string word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children.count(c)) return false;
            node = node->children[c];
        }
        return node->isEndOfWord;
    }
};
```

---

## 20 Practice Problems with Solutions

### **Level 1: Basic (Problems 1-5)**

#### Problem 1: Maximum Depth of Binary Tree ⭐⭐⭐⭐

```cpp
int maxDepth(TreeNode* root) {
    if (!root) return 0;
    return 1 + max(maxDepth(root->left), maxDepth(root->right));
}

// Time: O(n), Space: O(h) where h is height
```

---

#### Problem 2: Same Tree ⭐⭐⭐⭐

```cpp
bool isSameTree(TreeNode* p, TreeNode* q) {
    if (!p && !q) return true;
    if (!p || !q) return false;
    if (p->val != q->val) return false;

    return isSameTree(p->left, q->left) && isSameTree(p->right, q->right);
}

// Time: O(min(m,n)), Space: O(min(h1,h2))
```

---

#### Problem 3: Minimum Depth of Binary Tree ⭐⭐⭐⭐

```cpp
int minDepth(TreeNode* root) {
    if (!root) return 0;
    if (!root->left) return 1 + minDepth(root->right);
    if (!root->right) return 1 + minDepth(root->left);

    return 1 + min(minDepth(root->left), minDepth(root->right));
}

// Time: O(n), Space: O(h)
```

---

#### Problem 4: Invert Binary Tree ⭐⭐⭐⭐

```cpp
TreeNode* invertTree(TreeNode* root) {
    if (!root) return nullptr;

    swap(root->left, root->right);
    invertTree(root->left);
    invertTree(root->right);

    return root;
}

// Time: O(n), Space: O(h)
```

---

#### Problem 5: Binary Tree Level Order Traversal ⭐⭐⭐⭐⭐

```cpp
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> result;
    if (!root) return result;

    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        int size = q.size();
        vector<int> level;

        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front();
            q.pop();

            level.push_back(node->val);
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }

        result.push_back(level);
    }

    return result;
}

// Time: O(n), Space: O(w) where w is max width
```

---

### **Level 2: Intermediate (Problems 6-13)**

#### Problem 6: Diameter of Binary Tree ⭐⭐⭐⭐⭐

```cpp
int maxDiam = 0;

int diameterHelper(TreeNode* root) {
    if (!root) return 0;

    int leftHeight = diameterHelper(root->left);
    int rightHeight = diameterHelper(root->right);

    maxDiam = max(maxDiam, leftHeight + rightHeight);

    return 1 + max(leftHeight, rightHeight);
}

int diameterOfBinaryTree(TreeNode* root) {
    diameterHelper(root);
    return maxDiam;
}

// Time: O(n), Space: O(h)
```

---

#### Problem 7: Path Sum ⭐⭐⭐⭐⭐

```cpp
bool hasPathSum(TreeNode* root, int sum, int currentSum = 0) {
    if (!root) return currentSum == sum;

    currentSum += root->val;

    if (!root->left && !root->right) {
        return currentSum == sum;
    }

    return hasPathSum(root->left, sum, currentSum) ||
           hasPathSum(root->right, sum, currentSum);
}

// Time: O(n), Space: O(h)
```

---

#### Problem 8: Lowest Common Ancestor ⭐⭐⭐⭐⭐

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root) return nullptr;

    if (root == p || root == q) return root;

    TreeNode* left = lowestCommonAncestor(root->left, p, q);
    TreeNode* right = lowestCommonAncestor(root->right, p, q);

    if (left && right) return root;
    return left ? left : right;
}

// Time: O(n), Space: O(h)
```

---

#### Problem 9: Validate Binary Search Tree ⭐⭐⭐⭐⭐

```cpp
bool isValidBST(TreeNode* root, TreeNode* minNode = NULL, TreeNode* maxNode = NULL) {
    if (!root) return true;

    if ((minNode && root->val <= minNode->val) ||
        (maxNode && root->val >= maxNode->val)) {
        return false;
    }

    return isValidBST(root->left, minNode, root) &&
           isValidBST(root->right, root, maxNode);
}

// Time: O(n), Space: O(h)
```

---

#### Problem 10: Serialize and Deserialize Binary Tree ⭐⭐⭐⭐⭐

```cpp
string serialize(TreeNode* root) {
    if (!root) return "null,";

    return to_string(root->val) + "," +
           serialize(root->left) +
           serialize(root->right);
}

TreeNode* deserialize(string& data, int& idx) {
    if (data[idx] == 'n') {
        while (idx < data.length() && data[idx] != ',') idx++;
        idx++;
        return nullptr;
    }

    int num = 0;
    while (idx < data.length() && data[idx] != ',') {
        num = num * 10 + (data[idx] - '0');
        idx++;
    }
    idx++;

    TreeNode* root = new TreeNode(num);
    root->left = deserialize(data, idx);
    root->right = deserialize(data, idx);

    return root;
}

// Time: O(n), Space: O(h)
```

---

#### Problem 11: Binary Tree Zigzag Level Order ⭐⭐⭐⭐⭐

```cpp
vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
    vector<vector<int>> result;
    if (!root) return result;

    queue<TreeNode*> q;
    q.push(root);
    bool leftToRight = true;

    while (!q.empty()) {
        int size = q.size();
        deque<int> level;

        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front();
            q.pop();

            if (leftToRight) {
                level.push_back(node->val);
            } else {
                level.push_front(node->val);
            }

            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }

        result.push_back(vector<int>(level.begin(), level.end()));
        leftToRight = !leftToRight;
    }

    return result;
}

// Time: O(n), Space: O(w)
```

---

#### Problem 12: Construct Binary Tree from Inorder and Postorder ⭐⭐⭐⭐⭐

```cpp
TreeNode* buildTree(vector<int>& inorder, vector<int>& postorder) {
    unordered_map<int, int> inorderMap;
    for (int i = 0; i < inorder.size(); i++) {
        inorderMap[inorder[i]] = i;
    }

    int postIdx = postorder.size() - 1;

    function<TreeNode*(int, int)> build = [&](int inStart, int inEnd) -> TreeNode* {
        if (inStart > inEnd) return nullptr;

        TreeNode* root = new TreeNode(postorder[postIdx--]);
        int inRoot = inorderMap[root->val];

        root->right = build(inRoot + 1, inEnd);
        root->left = build(inStart, inRoot - 1);

        return root;
    };

    return build(0, inorder.size() - 1);
}

// Time: O(n), Space: O(h)
```

---

#### Problem 13: Sum of Left Leaves ⭐⭐⭐⭐

```cpp
int sumOfLeftLeaves(TreeNode* root) {
    if (!root) return 0;

    int sum = 0;

    if (root->left) {
        if (!root->left->left && !root->left->right) {
            sum += root->left->val;
        } else {
            sum += sumOfLeftLeaves(root->left);
        }
    }

    sum += sumOfLeftLeaves(root->right);

    return sum;
}

// Time: O(n), Space: O(h)
```

---

### **Level 3: Advanced (Problems 14-20)**

#### Problem 14: Recover Binary Search Tree ⭐⭐⭐⭐⭐

```cpp
void recoverTree(TreeNode* root) {
    TreeNode *first = nullptr, *second = nullptr, *prev = nullptr;

    function<void(TreeNode*)> dfs = [&](TreeNode* node) {
        if (!node) return;

        dfs(node->left);

        if (prev && prev->val > node->val) {
            if (!first) first = prev;
            second = node;
        }
        prev = node;

        dfs(node->right);
    };

    dfs(root);
    swap(first->val, second->val);
}

// Time: O(n), Space: O(h)
```

---

#### Problem 15: Binary Tree Maximum Path Sum ⭐⭐⭐⭐⭐

```cpp
int maxPathSum(TreeNode* root) {
    int maxSum = INT_MIN;

    function<int(TreeNode*)> dfs = [&](TreeNode* node) -> int {
        if (!node) return 0;

        int leftMax = max(0, dfs(node->left));
        int rightMax = max(0, dfs(node->right));

        maxSum = max(maxSum, leftMax + node->val + rightMax);

        return node->val + max(leftMax, rightMax);
    };

    dfs(root);
    return maxSum;
}

// Time: O(n), Space: O(h)
```

---

#### Problem 16: All Paths from Root to Leaf ⭐⭐⭐⭐⭐

```cpp
void allPathsHelper(TreeNode* root, string path, vector<string>& result) {
    if (!root) return;

    path += to_string(root->val);

    if (!root->left && !root->right) {
        result.push_back(path);
        return;
    }

    path += "->";
    allPathsHelper(root->left, path, result);
    allPathsHelper(root->right, path, result);
}

vector<string> binaryTreePaths(TreeNode* root) {
    vector<string> result;
    allPathsHelper(root, "", result);
    return result;
}

// Time: O(n), Space: O(h)
```

---

#### Problem 17: Vertical Order Traversal ⭐⭐⭐⭐⭐

```cpp
vector<vector<int>> verticalOrder(TreeNode* root) {
    vector<vector<int>> result;
    if (!root) return result;

    map<int, vector<int>> columns;
    queue<pair<TreeNode*, int>> q;
    q.push({root, 0});

    while (!q.empty()) {
        auto [node, col] = q.front();
        q.pop();

        columns[col].push_back(node->val);

        if (node->left) q.push({node->left, col - 1});
        if (node->right) q.push({node->right, col + 1});
    }

    for (auto& p : columns) {
        result.push_back(p.second);
    }

    return result;
}

// Time: O(n log n), Space: O(n)
```

---

#### Problem 18: Balanced Binary Tree ⭐⭐⭐⭐⭐

```cpp
bool isBalanced(TreeNode* root) {
    function<int(TreeNode*)> checkHeight = [&](TreeNode* node) -> int {
        if (!node) return 0;

        int leftHeight = checkHeight(node->left);
        if (leftHeight == -1) return -1;

        int rightHeight = checkHeight(node->right);
        if (rightHeight == -1) return -1;

        if (abs(leftHeight - rightHeight) > 1) return -1;

        return 1 + max(leftHeight, rightHeight);
    };

    return checkHeight(root) != -1;
}

// Time: O(n), Space: O(h)
```

---

#### Problem 19: Distribution of all Subtree Sizes ⭐⭐⭐⭐⭐

```cpp
vector<int> countOfNodes;

int dfs(TreeNode* root) {
    if (!root) return 0;

    int left = dfs(root->left);
    int right = dfs(root->right);
    int total = left + right + 1;

    countOfNodes[total]++;

    return total;
}

vector<int> countSubtreeSizesGreaterThanX(TreeNode* root) {
    countOfNodes.resize(10001, 0);
    dfs(root);
    return countOfNodes;
}

// Time: O(n), Space: O(h)
```

---

#### Problem 20: Pseudo-Palindromic Paths ⭐⭐⭐⭐⭐

```cpp
int pseudoPalindromicPaths(TreeNode* root) {
    int count = 0;

    function<void(TreeNode*, int)> dfs = [&](TreeNode* node, int mask) {
        if (!node) return;

        mask ^= (1 << node->val);

        if (!node->left && !node->right) {
            if (__builtin_popcount(mask) <= 1) {
                count++;
            }
            return;
        }

        dfs(node->left, mask);
        dfs(node->right, mask);
    };

    dfs(root, 0);
    return count;
}

// Time: O(n), Space: O(h)
```

---

## 💡 TCS NQT Tips

1. **Recursion** is natural for trees
2. **Base case:** null node
3. **Level order** uses queue (BFS)
4. **Inorder of BST** gives sorted order
5. **Height vs Depth:** height from bottom, depth from top
6. **Practice problems:** Traversals, height, diameter, LCA
7. **Common mistakes:** Not checking null, wrong recursion

---

## Traversal Summary

| Traversal   | Order          | Use Case           |
| ----------- | -------------- | ------------------ |
| Inorder     | L-Root-R       | BST sorted         |
| Preorder    | Root-L-R       | Copy tree          |
| Postorder   | L-R-Root       | Delete tree        |
| Level Order | Level by level | BFS, shortest path |

---

## Complexity

| Operation | BST (Average) | BST (Worst) |
| --------- | ------------- | ----------- |
| Search    | O(log n)      | O(n)        |
| Insert    | O(log n)      | O(n)        |
| Delete    | O(log n)      | O(n)        |
| Traversal | O(n)          | O(n)        |

---

**Master trees for hierarchical data!** 🌳
