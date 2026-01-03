Given a linked list containing n head nodes where every node in the linked list contains two pointers:
(i) next points to the next node in the list.
(ii) bottom points to a sub-linked list where the current node is the head.
Each of the sub-linked lists nodes and the head nodes are sorted in ascending order based on their data. Flatten the linked list such that all the nodes appear in a single level while maintaining the sorted order.

Note:
1. ↓ represents the bottom pointer and → represents the next pointer.
2. The flattened list will be printed using the bottom pointer instead of the next pointer.

Examples:
```
Input:

Output: 5 -> 7 -> 8 -> 10 -> 19 -> 20 -> 22 -> 28 -> 40 -> 45.
Explanation: 
Bottom pointer of 5 is pointing to 7.
Bottom pointer of 7 is pointing to 8.
Bottom pointer of 10 is pointing to 20 and so on.
So, after flattening the linked list the sorted list will be 
5 -> 7 -> 8 -> 10 -> 19 -> 20 -> 22 -> 28 -> 40 -> 45.
```
```
Input:

Output: 5 -> 7 -> 8 -> 10 -> 19 -> 22 -> 28 -> 30 -> 50
Explanation:
Bottom pointer of 5 is pointing to 7.
Bottom pointer of 7 is pointing to 8.
Bottom pointer of 8 is pointing to 30 and so on.
So, after flattening the linked list the sorted list will be 
5 -> 7 -> 8 -> 10 -> 19 -> 22 -> 28 -> 30 -> 50.
```
Constraints:
0 ≤ n ≤ 100
1 ≤ number of nodes in sub-linked list(mi) ≤ 50
1 ≤ node->data ≤ 104

```cpp

/*
class Node {
public:
    int data;
    Node* next;
    Node* bottom;

    Node(int x) {
        data = x;
        next = NULL;
        bottom = NULL;
    }
};
*/

class Solution {
  public:
    Node *flatten(Node *root) {
        if(root->next==NULL){
            return root;
        }
        
        vector<Node*>v;
        Node*temp = root;
        Node*tnext=NULL;
        
        while(temp){
            tnext= temp->next;
            temp->next=NULL;
            v.push_back(temp);
            temp=tnext;
        }
        
        Node*pre1 = NULL;
        Node*pre2 = NULL;
        Node*curr1 = NULL;
        Node*curr2 = NULL;
        
        for(int i=1;i<v.size();i++){
            
            curr1 = v[0];
            curr2 = v[i];
            
            while(curr1 && curr2){
                
                if(curr1->data<=curr2->data){
                    pre1=curr1;
                    curr1=curr1->bottom;
                }
                else {
                    pre2=curr2;
                    curr2=curr2->bottom;
                    
                    pre2->bottom=curr1;
                    pre1->bottom=pre2;
                    
                    pre1=pre1->bottom;
                    pre2=NULL;
                }
            }
            
            if(curr1==NULL){
                pre1->bottom=curr2;
            }
            
        }
        
        return v[0];
    }
};
```
