# API的基础使用

#### ZHTableViewDataSource

```objective-c
@property (nonatomic, assign) NSUInteger sectionNumber; //section的数量
```

这个属性获取多个种`section`只读

```objective-c
/*!
 *  @brief 添加分组
 *
 *  @param group 分组对象
 */
- (void)addTableViewGroup:(ZHTableViewGroup *)group;
```

添加`ZHTableViewGroup`对象到`ZHTableViewDataSource`对象里面 一个`ZHTableViewGroup`对应`UITableView`的一个`section`

`group`对象必须存在，不然内部因为判断导致崩溃

```objective-c
/*!
 *  @brief 根据索引查询所在的组
 *
 *  @param index 索引位置
 *
 *  @return 所在的组
 */
- (ZHTableViewGroup *)groupWithIndex:(NSUInteger)index;
```

根据`section`的索引获取托管的`ZHTableViewGroup`如果索引超出数据范围 会返回nil

```objective-c
/*!
 *  @brief 清除托管的数据
 */
- (void)clearData;
```

清除托管的数据，可以用于重新组织cell,比如之前隐藏的cell因为某一种情况展示出来