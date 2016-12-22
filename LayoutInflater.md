LayoutInflater的inflate的三个参数（int resource, ViewGroup root,boolean attachToRoot）不同情况

 * 如果root为null，不管attachToRoot为何值都不起作用
 * 如果root不为null，attachToRoot为false，只会对最外层的layout进行相应的LayoutParams设置
 * 如果root不为null，attachToRoot为true，则会对该layout添加一个父布局也就是root
 * 对于两个参数的方法，如果不设置attachToRoot，如果root不为null，attachToRoot参数默认为true
