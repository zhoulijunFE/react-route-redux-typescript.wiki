## 项目结构规划
   docs                                # 项目文档
   tests                               # 其他测试文件
   mock                                # mock server/data
   node_modules                        
   src                                 # 项目源码
    |-- module                         # 项目模块(只有一个模块,这层目录可以省略)
    |   |-- components                 # 组件组件
    |   |   |-- *.tsx
    |   |-- actions                    # 项目action
    |   |   |-- actionType.ts
    |   |   |-- action.ts         
    |   |-- reducers                   # 项目reducer
    |   |   |-- index.ts
    |   |-- containers                 # 项目view 
    |   |   |-- *.tsx
    |   |-- service                    # 项目service
    |   |   |-- *.ts
    |   |-- css                        # 项目css
    |   |   |-- *.scss
    |   |   |-- index.ts
    |   |-- locale                     # 国际化文件
    |   |-- route.ts                   # 模块入口路由定义(按需加载)
    |   |-- index.tsx                  # 模块入口引入文件
    |   |-- routes.ts                  # 模块入口子路由定义
    |-- public                         # 项目静态资源公共目录
    |   |-- css                        # 公共CSS目录
    |   |   |-- common.scss
    |   |-- img                        # 公共图片目录
    |   |   |-- xx.png
    |-- util                           # 公共util目录
    |   |-- *.ts
    index.html                         # 访问的入口
    entry.tsx                          # js入口文件
    |-- App.tsx                        # 初始化redux store\国际化
    webpack.config.js                  # 公共配置
    webpack.dev.js                     # 开发配置
    webpack.release.js                 # 发布配置
    package.json                        
    READNE.md

   http://div.io/topic/1782

## 基础基本结构生成
   https://github.com/StevenIseki/react-router-webpack-example
   https://github.com/xiaoyann/webpack-react-redux-es6-boilerplate