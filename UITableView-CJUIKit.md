### 下拉刷新与上拉加载更多

* 安装

> pod install CJUIKit

* 使用

调用 UITableView 的如下方法决定是否显示刷新及加载更多控件
```objc
// CJUpdatorStyleNone, 不显示刷新及加载更多
// CJUpdatorStyleRefresh, 只显示刷新
// CJUpdatorStyleLoadmore,  只显示加载更多
// CJUpdatorStyleRefreshAndLoadmore, 两者都显示
- (void)setTableUpdatorStyle:(CJUpdatorStyle)style 
```

*setRefreshBlock* 及 *setLoadMoreBlock* 填写刷新和加载的回调逻辑，回调加载数据完成后需要调用 *finishUpdate* 方法。
```objc
#import <UITableView+CJUpdator.h>  

// ... create table view ...   
[_tableView setTableUpdatorStyle:CJUpdatorStyleRefreshAndLoadmore];    

__weak UITableView *_wss = _tableView;  
[_tableView setRefreshBlock:^{  
    // refresh action ...  
    if ( _wss == nil ) {
        return;
    }
    __strong UITableView *_sss = _wss;  
    [_sss finishUpdate];  
}); 

[_tableView setLoadMoreBlock:^{  
    // loadmore action  
    if ( _wss == nil ) {
        return;
    }
    __strong UITableView *_sss = _wss;  
    [_sss finishUpdate];  
}];  
```

* 默认展示风格
垂直风格：
```objc
[_tableView setRefreshStyle:CJPullUpdatorViewStyleVertical]; 
```
![垂直风格](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/vertical.gif)

水平风格
```objc
[_tableView setRefreshStyle:CJPullUpdatorViewStyleHorizontal]; 
```
![水平风格](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/horizontal.gif)

* 自定义刷新UI

参考代码中的 *TSUpdateAnimationView* (目前只支持刷新的自定义控件)
```objc
TSUpdateAnimationView *_refreshView = [[TSUpdateAnimationView alloc] init];
[_refreshView setFrame:CGRectMake(0, 0, self.view.bounds.size.width, 40.0)];
[_customRefreshTableView setUpdateAnimationView:_refreshView];
```
![自定义](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/custom.gif)