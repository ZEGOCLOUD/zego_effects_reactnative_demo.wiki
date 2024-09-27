# zego-effects-reactnative
即构科技AI美颜SDK(ZegoEffects) 的 React Native版本

* [English](README.md)

* [API](https://zego-effects-reactnative-lmyx4ofq9-iazraels-projects.vercel.app/)

## 开始使用

首先，通过yarn添加SDK到你的项目中：

```shell
$ yarn add zego-effects-reactnative
```

## 使用说明

**下载并导入资源到项目**

从SDK下载网站下载最新版本的Effects SDK（iOS下载链接：[https://doc-zh.zego.im/article/15898](https://doc-zh.zego.im/article/15898)，Android下载链接：[https://doc-zh.zego.im/article/15899](https://doc-zh.zego.im/article/15899)）。解压后，将 `Resources` 和 `Models` 文件夹导入到你的项目中。

注意：你只需要将资源和模型添加到你的项目中；`zego-effects-reactnative`会自动下载SDK本身。

* **iOS**：将 `Resources` 和 `Models` 文件夹添加到你的Xcode项目中，并在组设置中选择创建文件夹选项。假设你的项目名为 `example` ，并且你将所有资源放在 `Assets` 文件夹中，导入后你的项目目录结构应该如下所示：

```
ios
├── example
│   ├── AppDelegate.h
│   ├── AppDelegate.mm
│   ├── Images.xcassets
├── Assets
│   ├── Models
│   │   ├── FaceDetectionModel.model
│   │   └── SegmentationModel.model
│   └── Resources
│       ├── ColorfulStyleResources
│       ├── CommonResources.bundle
│       ├── FaceWhiteningResources.bundle
│       ├── MakeupResources
│       ├── PendantResources.bundle
│       ├── RosyResources.bundle
│       └── TeethWhiteningResources.bundle
│
```

* **Android**：将 `Resources` 和 `Models` 文件夹添加到你的Android项目的 `assets` 目录中。通常，资源应该放置在 `android/app/src/main/assets` 目录中，所以导入后你的项目目录结构应该如下所示：

```
android/app/src/main
├── AndroidManifest.xml
├── assets
│   ├── Models
│   │   ├── FaceDetectionModel.model
│   │   └── SegmentationModel.model
│   └── Resources
│       ├── ColorfulStyleResources
│       ├── CommonResources.bundle
│       ├── FaceWhiteningResources.bundle
│       ├── MakeupResources
│       ├── PendantResources.bundle
│       ├── RosyResources.bundle
│       └── TeethWhiteningResources.bundle
├── java
└── res
```

**代码调用**

```javascript
import ZegoEffects from 'zego-effects-reactnative';

/*
 * 初始化美颜效果SDK。
 * 此方法应在创建Express实例后调用。
 */
async function initEffects() {
  // 为Express和Effects启用自定义视频处理
  // engine是ExpressEngine的一个实例
  await engine.enableCustomVideoProcessing(true, {}, ZegoPublishChannel.Main);

  // 记录Effects SDK的版本
  console.log(`Effects version=${await ZegoEffects.getVersion()}`);

  // 从SDK获取认证信息
  const authInfo: string = await ZegoEffects.getAuthInfo(appSign);

  // 从即构服务器获取许可证，详见：https://doc-zh.zego.im/article/12199
  const license: string = await getLicenseFromZegoServer(appID, authInfo);

  // 使用获取的许可证创建Effects实例
  const effects = new ZegoEffects(license);

  // 监听错误事件并处理
  effects.on('error', (errorCode: number, desc: string) => {
    // 记录错误信息以供调试
    console.error(`Error code: ${errorCode}, Description: ${desc}`);
  });

  // 为Express启用自定义处理器，为Effects启用图像处理
  effects.enableImageProcessing(true);

  // 启用并配置磨皮效果以获得更好的美化效果
  effects.enableSmooth(true);
  effects.setSmoothParam({ intensity: 100 });

  // 启用瘦脸效果以创建更小的脸部外观
  effects.enableFaceLifting(true);
  effects.setFaceLiftingParam({ intensity: 100 });

  // 这里可以添加其他效果或配置的额外步骤
  // 例如：
  // effects.enableWhitening(true);
  // effects.setWhiteningParam({ intensity: 50 });

  // 确保所有效果都已正确启用和配置
  console.log('美颜效果初始化成功。');
}
```
