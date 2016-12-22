## UIColor 扩展:

根据16进制 RGB 色值的 string 生成 UIColor
```objc
+ [UIColor colorWithString:(NSString *)optionString]
```

### 基本用法

* 纯色  
    * #RRGGBB
```objc 
UIColor *_color = [UIColor colorWithString:@"#ECB1AC"]; 
```

* 带 alpha 值
    * #RRGGBBAA
    * #RRGGBB^f
```objc 
UIColor *_color = [UIColor colorWithString:@"#ECB1AC80"]; 
// or
UIColor *_color = [UIColor colorWithString:@"#ECB1AC^0.5"]; 
```

### 渐变色

通用格式：w(%f->%f),h(%f->%f) | #RRGGBBAA(%f):#RRGGBBAA(%f): ...

可以包含或省去空格

* 水平渐变
```objc 
// 宽度为355；最左侧RGB色值为 ECB1AC，透明度0.0；最右侧色值为 ECB1AC，透明度1.0
UIColor *_color = [UIColor colorWithString:@"w(355) | #ECB1AC^0.0(0.0) : #ECB1AC^1.0(1.0)"];
// or 使用 RRGGBBAA 形式
UIColor *_color = [UIColor colorWithString:@"w(355) | #ECB1AC00(0.0) : #ECB1ACFF(1.0)"];
// or 不填颜色后圆括号中的位置参数，默认为从 0.0 到 1.0
UIColor *_color = [UIColor colorWithString:@"w(355) | #ECB1AC^0.0 : #ECB1AC^1.0"]; 
```

* 水平渐变，反向
```objc
// 宽度为355；最右侧RGB色值为 ECB1AC，透明度0.0；最左侧色值为 ECB1AC，透明度1.0
UIColor *_color = [UIColor colorWithString:@"w(355.0->0.0) | #ECB1AC^0.0 : #ECB1AC^1.0"];
```

* 水平渐变，多种颜色渐变
```objc
// 宽度为355；最左侧RGB色值ECB1AC，透明度0.0；中间色值ECB1AC，透明度1.0；最右侧色值为 ECB1AC，透明度0.0
// 每个色值后不填百分比位置，则等分各个色值的位置
UIColor *_color = [UIColor colorWithString:@"w(355) | #ECB1AC^0.0 : #ECB1AC^1.0 : #ECB1AC^0.0"]；
```

* 水平渐变，多种颜色不等间距渐变
```objc
// 宽度355; 最左侧RGB色值ECB1AC;从左到右70%位置的色值FFFFFF;最右侧RGB色值ECB1AC
UIColor *_color = [UIColor colorWithString:@"w(355) | #ECB1AC(0.0) : #FFFFFF(0.7) : #ECB1AC(1.0)"];
// or 省略两端的位置
UIColor *_color = [UIColor colorWithString:@"w(355) | #ECB1AC : #FFFFFF(0.7) : #ECB1AC"];
```

* 垂直渐变
```objc
// 高度140; 最顶端色值#ECB1AC，透明度0; 最底端色值ECB1AC，透明度1
UIColor *_color = [UIColor colorWithString:@"h(140) | #ECB1AC^0.0 : #ECB1AC^1.0"];
```

* 斜向渐变（点到点渐变）
```objc
// 从 (0, 0) 到 (355, 140) 的渐变。
// (0, 0) 处色值 FFFFFF
// 50%位置，即 (177.5, 70) 处色值FF00000，透明度0.5
// 终点 (355, 140) 处色值 ECB1AC
UIColor *_color = [UIColor colorWithString:@"w(355),h(140) | #FFFFFF : #FF0000(0.5) : #ECB1AC"];
// or
UIColor *_color = [UIColor colorWithString:@"w(0->355),h(0->140) | #FFFFFF : #FF0000(0.5) : #ECB1AC"];
```

```objc
// 从 (0, 140) 到 (355, 0) 的渐变。
// 起点 (0, 140) 处色值 FFFFFF
// 50%位置，即 (177.5, 70) 处色值FF00000，透明度0.5
// 终点 (355, 0) 处色值 ECB1AC
UIColor *_color = [UIColor colorWithString:@"w(0->355),h(140->0) | #FFFFFF : #FF0000(0.5) : #ECB1AC"];
// or
UIColor *_color = [UIColor colorWithString:@"w(355),h(140->0) | #FFFFFF : #FF0000(0.5) : #ECB1AC"];
```

![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_1.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_2.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_3.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_4.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_5.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_6.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_7.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_8.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_9.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_10.png)
![](https://raw.githubusercontent.com/fminorwang/CJUIKit/master/resources/color/color_eg_11.png)