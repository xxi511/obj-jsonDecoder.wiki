This is NSObject category
It is easy to use    
    json01Model *_json01Model = [[json01Model alloc]init];
    [_json01Model setValueByDic:dic];

What you need to do
1. if you have custom object, contain in response model    
please alloc it at init
@implementation json01Model
- (instancetype)init{
    
    if (self = [super init])
        _glossary = [[glossary alloc]init];
    return self;
}
@end