## 项目结构规划
  ```
   docs                                 # 项目文档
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
    tsconfig.js                        # ts配置文件
    package.json                        
    READNE.md
```
-   http://div.ioopic/1782

## 基本代码结构生成
   -  https://github.com/StevenIseki/react-router-webpack-example
   -  https://github.com/xiaoyann/webpack-react-redux-es6-boilerplate
   -  https://facebook.github.io/react/docs/installation.html#creating-a-new-application

## redux引入, 结合react
   ![image](http://facebook.github.io/flux/img/flux-simple-f8-diagram-with-client-action-1300w.png) 

-   action(异步action, 添加thunk-middleware中间件)
```
const requestRegister = () => ({
         type: actionType.REQUEST_REGISTER
      })

      const receiveRegister = (register: object) => ({
         type: actionType.RECEIVE_REGISTER,
         register
      })
```
   - dipatch()
```
export const fetchRegister = (opts?:object) => (dispatch:any, getState:Function) => {
         dispatch(requestRegister())
         return service.register(opts).then(data => {
              dispatch(receiveRegister(data))
         }, data => {
         dispatch(receiveRegister(data))
      })
}
```
   - reducer
```
const register = (state = {}, action:any) => {
         switch (action.type) {
           case actionType.RECEIVE_REGISTER:
             return action.register
           default:
             return state
         }
     }
```
   - redux结合react
     ```
       - 将 react 组件连接到 Redux 并且让它能够 dispatch actions 以及从 Redux store 读取到 state
       - 引入react-redux提供的 Provider，并且在渲染之前将根组件包装进 <Provider>
       ```
          <Provider store={store}>
             <App/>
          </Provider>
       ``` 
       - react-redux 提供的 connect() 方法将包装好的组件连接到Redux
         - mapStateToProps: 把当前 Redux store state 映射到展示组件的 props 中(代替store.subscribe())
         - mapDispatchToProps: 方法接收 dispatch() 方法并返回期望注入到展示组件的 props 中的回调方法
         ```
           const mapStateToProps = (state:any, ownProps:any) => {
             const { register } = state;
             return {
               register
             }
           }
           export default connect(
              mapStateToProps
           )(App);
         ```
         
       - 引入React Redux
     ```
     ```
        this.props.dispatch(fetchRegister());
     ```
   - redux详细讲解
     -  http://cn.redux.js.org/docs/basics/DataFlow.html
## typescript引入
   - ts实现例子
     - https://github.com/Microsoft/TypeScript-React-Conversion-Guide
     - https://github.com/Microsoft/TypeScript-React-Starter
   - tsconfig.js基本配置(webpack ts-loader读取)
     ```
      {
        "compilerOptions": {
        "outDir": "./dist/", 
        "sourceMap": true,
        "noImplicitAny": true, //支持:any
        "module": "commonjs", //模块编译支持commonjs(node写法)
        "target": "es5",  //被编译es5
        "jsx": "react",
        "lib": ["es2017", "dom"] //ts编译库
      },
      "include": [
        "./src/**/*",
        "./custom.d.ts"
      ]
     }
     ```
   - typescrip详细讲解
     - https://www.typescriptlang.org/docs

## react-router引入
   - 模块化路由按需加载
   - react-router详细讲解

## promise、fetch引入
   - promise
   - fetch
   - promise详细讲解

## webpack
   - 编译ts、tsx
   - 编译js、jsx
   - 编译scss、css
   - 合并 js、css
   - 分离css、js bundle
     - webpack css: ExtractTextWebpackPlugin
     - webpack js: CommonsChunkPlugin
     - 代码动态分离：require.ensure()
   - 压缩 js、css
   - md5 js、css
   - html template 动态生成
   - 环境变量featureFlag定义、替换
   - 支持开发、测试、发布打包区分
   - 支持开发、测试、发布 静态资源前缀路径配置
   - 支持静态资源打包copy: https://fakefish.github.io/react-webpack-cookbook/Running-a-workflow.html
   - 支持变更热编译,浏览器自动刷新
   - webpack详细讲解

## mock server模拟
   - 支持本地访问， ip可访问