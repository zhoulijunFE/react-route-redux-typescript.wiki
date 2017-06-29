## 项目结构规划
   docs                                # 项目文档
   tests                               # 其他测试文件
   mock                                # mock server/data
   node_modules                        
   src                                 # 项目源码
    |-- components                     # 组件目录
    |   |-- *.tsx
    |-- actions
    |   |-- actionType.ts
    |   |-- action.ts         
    |-- reducers 
    |   |-- index.js
    |-- container
    |   |-- *.tsx
    |-- style
    |   |-- css                       # 公共CSS目录
    |   |   |-- common.scss
    |   |-- img                       # 公共图片目录
    |   |   |-- xx.png
    webpack.config.js                 # 公共配置
    webpack.dev.js                    # 开发配置
    webpack.release.js                # 发布配置
    package.json                        
    READNE.md

   http://div.io/topic/1782

## 基础基本结构生成
   https://github.com/StevenIseki/react-router-webpack-example
   https://github.com/xiaoyann/webpack-react-redux-es6-boilerplate
