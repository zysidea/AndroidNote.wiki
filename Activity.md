### 生命周期
* 总体周期: onCreate()->onStart()->onResume()->running->onPause()->onStop()->onDestory()
* 部分可见到返回: onPause()->onResume()->running
* 全部不可见到返回: onPause()->onStop()->onRestart()->onStart()->onResume()->running
* 内存不足到返回: onPause()->onStop()->killed->onCreate()->onStart()->onResume()->running
onNewIntent()在onRestart()之前调用

### 数据保存和恢复
* `onSaveInstanceState`，在onPause()之前被调用，被调用情况如下
 * 内存不足被杀死
 * 屏幕旋转
 * 点击Home键
* `onRestoreInstanceState`，在onStart()之后被调用

### 焦点
`onWindowFocusChanged`,获得焦点在onResume()之后被调用,失去焦点在onPause()之后被调用，被调用情况如下
* 创建时首次呈现在用户面前
* 当前Activity被其他Activity覆盖
* Home键回到主屏，自身退居后台
* 用户退出当前Activity

### 启动模式
* standard: 默认的模式，每次打开一个Activity都会创建一个实例
* singleTop: 如果要打开的Activity在Task栈顶，不会创建新的实例，会调用`onNewIntent`
* singleTask: 如果在Task中有要打开的Activity,则会清空在该Activity纸上的所有实例，并且调用`onNewIntent`
 * 如果是同一个应用启动singTask的Activity不会新开启一个Task栈，并且在栈顶
 * 如果不在同一个应用中
    * 如果Activity未启动过，刚Activity会位于栈底，是根元素，会启动新的task
    * 如果Activity启动过，则Activity保持原来的位置不变，在栈底或者栈顶，移除掉Activit之上所有的Activity

<img src="http://ofcnzxaa4.bkt.clouddn.com/Github_singletask.png" width="800px" height="400px"/>

* singleInstance: 与singleTask相同，只是系统不会将任何其他 Activity 启动到包含实例的任务中,该 Activity 始终是其任务唯一仅有的成员；由此 Activity启动的任何Activity均在单独的任务中打开。


