# 和IOT模板的区别
1. 项目结构不一样，IOT的模板项目结构层级过多，使用比较麻烦，[vue-webpack-weex](https://github.com/MZ-FE/vue-webpack-weex)的项目结构则将原来的src/widgets/xxx下的结构直接放到src下。
2. 版本更新的webpack，更加简洁的webpack配置文件。
3. 自动化生成entry目录，只需要在src/views目录下创建一个文件夹，并且在该文件夹下创建一个index.vue即可自动生成一个指向该index.vue的entry文件。（如果有多层目录会转成：`dir1_dir2[...].js`）
4. 如果有多层目录，比如：view/dir1/dir2/dir3/index.vue，entry文件会转成dir1_dir2_dir3.js
5. 支持vuex，使用vuex来进行全局状态管理可以让开发更加高效，项目更加简洁强壮。
6. 在vuex的基础上编写好一些通用的业务代码，比如deviceInfo、deviceDetail数据获取、埋点相关的方法。
7. `package.json`的version字段和打包构建流程生成的版本同步，插件版本全局变量为`PLUGIN_VERSION`

# 快速上手

## 1. 创建项目

* 可以通过脚手架创建

```bash
# 安装脚手架
npm install -g mz-fe-cli

# 创建项目（选择该模板）
mz init
```

* 国内网络环境直接通过脚手架创建可能会有点慢，可以在项目首页下载源码，不过这样的话需要自己手动修改`package.json`的`name`和`version`

## 2. 项目配置
主要需要设置的是项目根目录下的`.env`文件，主要是修改`PLUGIN_TYPE` 和 `SN8_OR_A0_LIST`，另外几项配置主要用于作为埋点通用参数，[埋点相关](https://github.com/MZ-FE/vue-webpack-weex/wiki#1-%E5%9F%8B%E7%82%B9)。
还有一些在开发中可能要多次修改并查看修改结果的配置放在：`/src/config/index.js`。
如果写在`.env`文件的话并使用webpack设置全局变量的话，每次修改就需要重启；写在`/src/config/index.js`则不需要重启。

插件版本全局变量为`PLUGIN_VERSION`

## 3. 项目启动

进入第1步创建的项目目录。配置好之后可以安装依赖然后启动项目。

```
# 先保证项目是一个git仓库
git init

# 安装依赖
pnpm i

# 启动dev服务，会监听文件修改并实时变化
pnpm dev
```

由于项目用到husky来挂载git hook，而husky的安装依赖git仓库，如果没有先`git init`再`pnpm i`，就会导致husky安装失败。
`pnpm dev`后等待片刻后项目即可启动完成，如果最后输出包含：`0 errors`字段说明已经启动完成并且打包成功

## 4. 项目加载到美居
最方便的方法是使用`pnpm push`将文件通过adb push(推送到IOS需要在Linux系统)的方式推送到美居对应的文件目录，不过需要开启手机的USB调试并且和电脑进行认证才能使用adb。
如果没办法开启USB调试的话只能将dist文件夹下的文件夹复制到：`Android/data/com.midea.ai.appliances/files/MideaHome`文件夹下。

## 5. 版本管理
项目采用husky来实现git hook，并且建议使用`commitizen`来规范commit信息，可以通过`pnpm cz`或者`npx cz`来使用`commitizen`。
如果需要发版的话可以使用`standard-version`工具，简单的发版只需要使用：`pnpm release`，如果需要自定义，比如自定义版本号、自定义后缀的话可以查看：[standard-version](https://github.com/conventional-changelog/standard-version)官网

## 6. 插件构建
```bash
# 将清空 ./entry ./dist ./release 等输出目录
pnpm clean:all

# 将清空各输出目录，并构建输出到 ./dist
pnpm build

# 将清空各输出目录，并构建输出到 ./dist，同时将输出内容压缩为 .zip 文件到 ./release
pnpm build:zip

# 将清空各输出目录，重新构建输出，同时基于 webpack-bundle-analyzer 生成分析报告
pnpm build:analyze
```

# 目录结构
项目的目录结构如下：
```
├───.husky                      // git钩子相关目录
│   └───_                  
├───build                       // 构建脚本和一些辅助工具
├───public                       // 静态资源文件，会被复制到dist
└───src       
    ├───assets                  // 资源目录
    ├───common                  // 一些静态数据存放的目录
    ├───components              // 组件
    ├───css                     // 样式文件
    ├───js                      // 美居服务和weex使用的一些js方法
    ├───mixins                  // 混入的js存放目录，base.js需要混入到每个页面的父组件
    ├───store                   // 全局状态管理
    ├───util                    // 通常放业务无关的工具库
    └───views                   // 页面目录，建议一个weex页面做一个目录，平铺在views目录下
        ├───weex
        └───welcome
```

# 使用细节
## 1. 埋点
已经实现好一些埋点相关的操作方法（比如src/mixins/base.js里的viewappear方法），埋点相关信息需要在`.env`里配置，每个插件页都需要在里面添加`PAGE_XXX=XXX`，用来标注每个插件页名称，命名规则是：`scr/views/fooBar/index.vue`对应`.env`里的`PAGE_FOO_BAR`。

## 2. entry生成规则
entry自动生成的代码在`build/makeEntryFile.js`，比如生成entry文件的模板也在里面，可以按需修改。

## 3. 控制无loading
为了提升用户体验，以后的插件都统一做成控制时无loading弹窗，流程：用户控制设备->commit改变deviceDetail、下发操作：luaControl/modelControl->设置定时器->等待`receiveMessage`全局事件->通过`updateDeviceDetail`更新deviceDetail。在receiveMessage全局事件里调用updateDeviceDetail默认添加了4s的防抖。案例可以参考风扇灯插件：[t0x13_fanlamp](http://git.midea.com/MideaIntelligentLighting/MSmart/t0x13_fanlamp)

## 4. npm安装失败
因为babel-loader的peerDependence并不包含webpack@5，所以使用npm安装可能会导致出错，安装时可以加上`–legacy-peer-deps`参数，解决错误。

## 5. 使用esnext的一些方法
目前项目的babel能够转译es2015-es2018和一部分的es2019语法，如果需要在当前的全局变量注入一些新的esnext语法，可以使用core-js垫片，将有需要的方法注入原型当中，使用方法如下：

```js
// 以es2022的Array.at方法为例
import 'core-js/stable/array/at'
const arr = [1,2,3]
const lastItem = arr.at(-1)
```

目前来说加入core-js只能向原型注入一些方法，如果是语法层面就不支持了，比如`let a = null; a ??= 1`

[babel7分支](https://github.com/MZ-FE/vue-webpack-weex/tree/babel-7)支持babel7，可以转译包括es2022和stage1-4的一些语法，但是dolphin-weex-ui包还在使用`module.exports = xxx`这些commonjs写法，会导致运行时出错，目前还在和组件库负责人进行沟通。