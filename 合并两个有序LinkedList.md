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
