### 生命周期
* 总体周期：onCreate()->onStart()->onResume()->running->onPause()->onStop()->onDestory()
* 部分可见到返回：onPause()->onResume()->running
* 全部不可见到返回：onPause()->onStop()->onRestart()->onStart()->onResume()->running
* 内存不足到返回：onPause()->onStop()->killed->onCreate()->onStart()->onResume()->running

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

