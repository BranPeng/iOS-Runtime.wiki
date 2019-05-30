### 背景

之前一篇文章《iOS关联对象》详细介绍了如何通过关联对象添加属性，本篇文章将介绍如何通过runtime的`class_addProperty`或`class_addIvar`动态添加属性，并且带领大家看看这两个方法底层是如何实现的。

**class_addProperty添加属性**

对于已经存在的类我们用`class_addProperty`方法来添加属性，而对于动态创建的类我们通过`class_addIvar`添加属性，  
它会改变一个已有类的内存布局，一般是通过`objc_allocateClassPair`动态创建一个class，才能调用`class_addIvar`创建Ivar，最后通过`objc_registerClassPair`注册class。

```
对于已经存在的类，class_addIvar是不能够添加属性的
```

首先我们声明了一个`Person`类

```
@interface Person : NSObject
@property (nonatomic,copy)NSString *name;
@end
```

然后我们通过`class_addProperty`动态添加属性

```
id getter(id object,SEL _cmd1){
    NSString *key = NSStringFromSelector(_cmd1);
    return objc_getAssociatedObject(object, (__bridge const void * _Nonnull)(key));
}
void setter(id object,SEL _cmd1,id newValue){
    NSString *key = NSStringFromSelector(_cmd1);
    key = [[key substringWithRange:NSMakeRange(3, key.length-4)] lowercaseString];
    objc_setAssociatedObject(object, (__bridge const void * _Nonnull)(key), newValue, OBJC_ASSOCIATION_RETAIN);
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        objc_property_attribute_t type = { "T", [[NSString stringWithFormat:@"@\"%@\"",NSStringFromClass([NSString class])] UTF8String] }; //type
        objc_property_attribute_t ownership0 = { "C", "" }; // C = copy
        objc_property_attribute_t ownership = { "N", "" }; //N = nonatomic
        objc_property_attribute_t backingivar  = { "V", [[NSString stringWithFormat:@"_%@", @"sex"] UTF8String] };  //variable name
        objc_property_attribute_t attrs[] = { type, ownership0, ownership,backingivar};//这个数组一定要按照此顺序才行
        BOOL add = class_addProperty([Person class], "sex", attrs, 4);
        if (add) {
            NSLog(@"添加成功\n");
        }else{
            NSLog(@"添加失败\n");
        }

        class_addMethod([Person class], NSSelectorFromString(@"sex"), (IMP)getter, "@@:");
        class_addMethod([Person class], NSSelectorFromString(@"setSex:"), (IMP)setter, "v@:@");

        unsigned int count;
        objc_property_t *properties =class_copyPropertyList([Person class], &count);
        for (int i = 0; i < count; i++) {
            objc_property_t property = properties[i];
            NSLog(@"名字:%s--属性:%s\n",property_getName(property),property_getAttributes(property));
        }

        Person *person = [Person new];
        person.name = @"FlyOceanFish";
        [person setValue:@"男" forKey:@"sex"];
        NSLog(@"name:%@",person.name);
        NSLog(@"sex:%@",[person valueForKey:@"sex"]);
    }
    return 0;
}
```

[Demo地址]()

这里要注意几点:
    * attrs属性设置的数组一定是此顺序
    此属性设置是参照原有属性的打印格式进行设置的，name是原先有的，sex是后来动态添加的,如下：