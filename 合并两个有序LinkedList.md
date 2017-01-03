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
    private static Link merge(Link link1,Link link2){

        Link link = null;
        if (link1==null) {
            return link2;
        }
        if(link2==null){
            return link1;
        }
        if(link1.data<link2.data){
            link=link1;
            link.next=merge(link1.next,link2);
        }else {
            link=link2;
            link.next=merge(link1,link2.next);
        }

        return link;
    }
```

#### 非递归
```java
    private static Link merge(Link link1, Link link2) {
        if (link1 == null) {
            return link2;
        }
        if (link2 == null) {
            return link1;
        }

        Link head ;
        Link link ;

        if(link1.data<link2.data){
            head=link1;
            link=link1;
            link1=link1.next;
        }else {
            head=link2;
            link=link2;
            link2=link2.next;
        }

        while (link1!=null&&link2!=null){
            if(link1.data<link2.data){
                link=link1;
                link1=link1.next;
            }else {
                link=link2;
                link2=link2.next;
            }
        }
        if(link1!=null){
            link.next=link1;
        }
        if(link2!=null){
            link.next=link2;
        }

        return head;
    }
```
