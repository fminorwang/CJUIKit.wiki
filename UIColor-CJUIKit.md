## UIColor 扩展:

根据16进制 RGB 色值的 string 生成 UIColor
```objc
+ [UIColor colorWithString:(NSString *)optionString]
```

### 基本用法

* 纯色

格式：#RRGGBB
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

格式：w(%f->%f),h(%f->%f) | #RRGGBBAA(%f):#RRGGBBAA(%f): ...

