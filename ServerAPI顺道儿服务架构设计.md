## ServerAPI顺道儿服务架构设计

### 基本框架
ServerAPI项目采用Django作为基本的框架。并且基于Django设计顺道儿的架构。

### 设计思想
我们的后台架构应该在保证基本功能可以实现的同时争取做到服务稳定，响应速度快，易于改动和扩展。从数据库到前端显示层的关系应该保证低耦合。同时，我们的架构应该能够保证配置、协同开发、单元测试、自动化测试、部署的顺利进行。

### 架构设计
未做优化前，Django框架的结构如下：
```
serverapi
    - serverapi  
        - __init__.py  
        - urls.py  
        - settings.py  
    - *(apps)  
        - __init__.py  
        - models.py  
        - tests.py  
        - views.py (controller layer)  
    - *(etc)  
```
urls.py 负责接收HTTP请求，各app模块的views.py负责接收urls.py的转发并做业务逻辑处理，相当于controller。models.py是与数据库对应进行ORM，views.py可以通过models.py进行数据的CURD，并构建返回结果。  
Django的好处不仅在于MVC结构，Django提供的一站式服务可以让开发人员以更少的代码量进行开发，使注意力更加集中于业务领域。  
但是单纯的MVC已经不能够完美支撑顺道儿的业务需求。我们需要一个更加灵活，可用性高、扩展性强的架构。

架构优化后：  
1. 增加了Business层。Business层负责对model层进行包装：包括扩展model，提供和对应model相关的逻辑方法。必要时view.py**可以**不直接调用model，通过business更加方便的构造数据。
2. 增加test层。负责单元测试，和TDD的进行。  
3. 扩展view.py。之前每个模块只有一个view.py，使之代码量过于繁多复杂。扩展后取消view.py，变成每个模块里有多个资源(比如member模块，包含member_views.py、member_browse_record.py、member_ship_info.py等每个.py对应一个资源)。这样也更加符合Restful风格  
4. 增加中间件。  
5. 增加自动化测试、部署脚本空间。  
  
```
serverapi
    - serverapi  
        - __init__.py      # 初始化  
        - urls.py          # 转发请求
        - settings.py      # 设置
    - middleware           # 中间件
    - business             # 数据Business层
        - modules(模块名)
            - *.py
    - *(apps)              # 模块
        - __init__.py      
        - models.py        # 原始数据层
        - tests.py        
        - modules          # 资源层
            - *.py         # 具体资源
    - test
    - *(etc)
    - *.sh/*.py            # 自动化内容
```

### 开发流程  
如果添加一条api的话。可以遵循以下流程：  
1. 在*(apps)/modules中新建资源  
2. 在models中配置数据   
3. 执行migrations和make migrate命令进行数据库同步操作  
4. 配置资源，添加api_get方法或api_post方法  
5. 在urls.py中添加规则  
6. 验证以上配置是否生效  
7. 在bussiness层定义数据逻辑操作(可选)、在资源中进行调用相应操作，生成json数据并返回  