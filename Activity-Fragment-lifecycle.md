今天写了一个简单的demo，内容是关于Activity和Fragment。
一：Activity
1.它是四大组件之一，主要用于和用户交互，是可见的。
2.一个应用的程序可以有多个Activity组成。
3.Activity有多个状态，本质上存在三个状态：resumed,paused,stoppde.
resumed:我们直接能看的界面。
paused:已经不可见，但是还是alive.
stopped: 不可见，还是alive，在内存中。
4.生命周期：onCreate():用于一些静态设置，创建视图，数据绑定列表等等。
onStart()：启动Activity
onResume():activity is running,用于数据刷新。
onPause:activity处于暂停状态。
onStop:activity处于停止状态。
onDestroy:activity处于销毁状态 not alive不在内存中。
onReatart:当activity重新唤醒的时候回调用该方法。
二：Fragment:
1.是依附于activity，与activity有着密切的联系（生命周期）。
2.创建方法：with UI(只看了这一种) 和without UI
在demo中有体现。
生命周期与activity结合来说：fragment中系统先一次调用onAttach()连接activity)在调用onCreate()创建fragment,
其次调用onCreateView()初始化fragment界面。接着activity中的onCreate（）调用，然后时fragment中的onActivityCreated(),见名知意。然后时fragment和activity中的onStart()分别被调用。接着activity和fragment的onResume被调用。
当暂停时fragment的onpause()被调用，接着activity的onpause()被调用，随后activity onStop被调用，然后fragment的
onStop() onDestroy() onDestory()被调用，最后activity的onDestory()被调用。