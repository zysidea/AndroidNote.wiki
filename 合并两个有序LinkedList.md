```java
 private static class Link {

        public Link() {
        }

        public Link(int data, Link next) {
            this.data = data;
            this.next = next;
        }

        public int data;
        public Link next;
    }
```


#### 递归实现
```java
    private static Link merge(Link link1, Link link2) {
        if (link1 == null) {
            return link2;
        }
        if (link2 == null) {
            return link1;
        }

        Link head;
        Link curr;

        if (link1.data < link2.data) {
            head = link1;
            link1 = link1.next;
        } else {
            head = link2;
            link2 = link2.next;
        }
        curr = head;
        while (link1 != null && link2 != null) {
            if (link1.data < link2.data) {
                curr.next = link1;
                link1 = link1.next;
            } else {
                curr.next = link2;
                link2 = link2.next;
            }
            curr=curr.next;
        }
        if (link1 != null) {
            curr.next = link1;
        }
        if (link2 != null) {
            curr.next = link2;
        }
        return head;
    }
```
