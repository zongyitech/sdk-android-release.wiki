# Android 集成流程 
## 1.Android Studio环境下：  
在build.gradle文件中，添加如下依赖即可：  
`dependencies {  
    compile 'com.tencent.mm.opensdk:wechat-sdk-android-without-mta:+'  
}`  
## 2.在AndroidManifest.xml中添加  
`       <!-- 微信登录 -->  
        <activity  
            android:name="com.yiru.jxdl.at.wxapi.WXEntryActivity"  
            android:exported="true"  
            android:label="@string/app_name"  
            android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />  
         <!-- 微信支付 -->
        <activity
            android:name="com.yiru.jxdl.at.wxapi.WXPayEntryActivity"
            android:exported="true"
            android:label="@string/app_name"
            android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />`  
  添加权限  
`<uses-permission android:name="android.permission.INTERNET" />  
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>  
<uses-permission android:name="android.permission.READ_PHONE_STATE"/>  
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>`  


