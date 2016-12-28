#### 递归实现
```c++
struct Node  
{  
 Node* next;  
 int value;  
};  
Node* Merge(Node* head1, Node* head2)  
{  
    Node* res;  
    if(head1 == NULL) return head2;  
    if(head2 == NULL) return head1;  
    if(head1->value < head2->value)  
    {  
        res = head1;  
        res->next = Merge(head1->next, head2);  
    }  
    else  
    {  
        res = head2;  
        res->next = Merge(head1, head2->next);  
    }  
    return res;  
} 
```
