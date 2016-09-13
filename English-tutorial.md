This is `NSObject` category    
It is easy to use    
     
```objective-c
json01Model *_json01Model = [[json01Model alloc]init]; 
[_json01Model setValueByDic:dic];
```

What you need to do    
If you have custom object contain in response model,please initial it at `init`    
```objective-c 
@implementation json01Model   
- (instancetype)init{  
      if (self = [super init])   
          _glossary = [[glossary alloc]init]; 
      return self;   
}   
@end
```

If you have custom Object Array, please override `- (NSObject *)customClassInArray:(NSString *)arrayName`    
```objective-c
@class menu_json2,menuItem,popup_json2;
@interface json02Model : NSObject
@property (strong, nonatomic) menu_json2 *menu;

- (NSObject *)customClassInArray:(NSString *)arrayName; //override function
@end

@interface menu_json2 : NSObject
@property (strong, nonatomic) NSString *ID;
@property (strong, nonatomic) NSString *value;
@property (strong, nonatomic) popup_json2 *popup;
@end

@interface popup_json2 : NSObject
@property (strong, nonatomic) NSArray<menuItem *> *menuitem; //custom object array
@end

@interface menuItem : NSObject
@property (strong, nonatomic) NSString *value;
@property (strong, nonatomic) NSString *onclick;
@end
```

```objective-c
- (NSObject *)customClassInArray:(NSString *)arrayName{
    
    //This arrayName is from json, and return the custom object contain in array
    if ([arrayName isEqualToString:@"menuitem"])
        return [[menuItem alloc]init];
    else
        return [[NSObject alloc]init];
}
```

usually `- (NSObject *)customClassInArray:(NSString *)arrayName` is just need to override at root object    
but if your json model is like below one, there is a custom object array in custom object which is contain in array    
you need override `- (NSObject *)customClassInArray:(NSString *)arrayName` at customA 
```objective-c
@class customA, customB;
@interface rootObj : NSObject
@property (strong, nonatomic) NSArray<customA *> *customAArray;

//override for customA
- (NSObject *)customClassInArray:(NSString *)arrayName;
@end

@interface customA : NSObject
@property (strong, nonatomic) NSArray<customB *> *customBArray;

//override for customB
- (NSObject *)customClassInArray:(NSString *)arrayName;
@end

@interface customB : NSObject

@end
```