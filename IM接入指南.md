IM消息通知相关功能正在公测中，公测期间免费，如有需求，可联系微信：youzanmin

关于聊天消息IM的所有操作均与ZanIMManager相关，具体如下：

1. 关于初始化。初始化需要调用initZanIM()方法，入参包括Application的引用,和token字符串。因为需要token字符串，而不同的app在获取token的时机又是不同的，我们建议开发者根据自己应用获取token的时机去调用此初始化方法。如果token在本地保存，则可以在应用初始化的时候调用此方法。

2. 获取消息推送。每当有新消息到达，都会发送广播，将全部内容传递出来。广播的IntentFilter中的action为“message”。以下为示例代码：
``` java
registerReceiver(new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = gson.fromJson(intent.getStringExtra("message"), Message.class);
   	String content = message.getContent();
           Toast.makeText(MyApplication.this, content, Toast.LENGTH_SHORT).show();
        
    }
}, new IntentFilter(“message"));
```

3. sdk提供了发送消息的开关。startPush()和stopPush()，当app不需要消息推送的时候，可以调用stopPush()来防止消息误提示，而后再通过startPush()来重新打开推送。sdk中已经默认当用户处于h5的聊天页面时会自动停止消息推送，如有特殊需求请联系我们的开发人员。

4. sdk提供了获取未读数的接口。queryUnreadNum()。开发者通过回调ZanIMManager.UnreadCallback()的方式获取查询的结果。

5. sdk提供了获取连接状态的接口。getConnectState()，返回值为int类型。需要与com.youzan.mobile.zanim.State类中的连接状态常量联合使用。
``` java
switch (ZanIMManager.INSTANCE.getConnectState()) {
    case State.IM_CONNECTED:
        con_state = "IM_CONNECTED";
        break;
    case State.IM_CONNECTING:
        con_state = "IM_CONNECTING";
        break;
    case State.IM_DISCONNECTED:
        con_state = "IM_DISCONNECTED";
        break;
    case State.IM_KICK_OFF:
        con_state = "IM_KICK_OFF";
        break;
    case State.IM_SERVER_INVALID:
        con_state = "IM_SERVER_INVALID";
        break;
}
```

6. sdk也提供了连接状态变更的回调。registerConnectStateChangeListener（）与unRegisterConnectStateChangeListener（）。通过ZanIMManager.OnConnectChangeListerner回调状态的变更。如果不需要的时候请务必解除注册。

7. 为避免有些安卓手机会因为app在后台太久导致长连接被系统关闭，我们考虑在activity的resume的时候进行重连的操作。开发者需要在activity的onResume()方法调用的时候调
