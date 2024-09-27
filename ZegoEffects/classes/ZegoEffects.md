[**zego-effects-reactnative**](../../README.md) • **Docs**

***

[zego-effects-reactnative](../../modules.md) / [ZegoEffects](../README.md) / ZegoEffects

# Class: ZegoEffects

ZegoEffects 类提供了即构科技的 AI 美颜 SDK 在 React Native 平台上的封装。
该类包含了一系列方法，用于实现美颜、滤镜、动态挂件、风格妆容等效果。
通过调用此类中的方法，开发者可以在应用中集成和使用即构科技的美颜功能。

## Constructors

### new ZegoEffects()

> **new ZegoEffects**(`license`): [`ZegoEffects`](ZegoEffects.md)

创建 Effects 实例

在调用其他函数前需要先创建并初始化 Effects 实例；SDK 暂只支持一个 ZegoEffects 实例，
重复创建后一个会覆盖前一个实例。

#### Parameters

• **license**: `string`

鉴权证书文件

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:64

## Methods

### destroy()

> **destroy**(): `Promise`\<`void`\>

销毁 effects 对象

用于释放 SDK 使用的资源。

#### Returns

`Promise`\<`void`\>

#### Defined in

ZegoEffects.ts:75

***

### enableBigEyes()

> **enableBigEyes**(`enable`): [`ZegoEffects`](ZegoEffects.md)

使用后眼睛会变大。

#### Parameters

• **enable**: `boolean`

是否开启大眼功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:484

***

### enableBlusher()

> **enableBlusher**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启腮红资源，开发者可调用 setBlusherParam 进行设置腮红参数，当设置对应腮红资源时，会自动启动腮红功能。
注意: 与风格妆功能互斥，设置腮红资源后会使风格妆效果失效。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:191

***

### enableCheekboneSlimming()

> **enableCheekboneSlimming**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启瘦颧骨功能。

#### Parameters

• **enable**: `boolean`

是否开启瘦颧骨功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:616

***

### enableChromaKey()

> **enableChromaKey**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启绿幕分割。

#### Parameters

• **enable**: `boolean`

是否开启绿幕分割

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:682

***

### enableChromaKeyBackground()

> **enableChromaKeyBackground**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启绿幕分割自定义背景。

#### Parameters

• **enable**: `boolean`

是否开启

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:716

***

### enableChromaKeyBackgroundBlur()

> **enableChromaKeyBackgroundBlur**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启绿幕分割背景模糊。

#### Parameters

• **enable**: `boolean`

是否开启

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:727

***

### enableChromaKeyBackgroundMosaic()

> **enableChromaKeyBackgroundMosaic**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启绿幕背景马赛克。

#### Parameters

• **enable**: `boolean`

是否开启

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:738

***

### enableColoredcontacts()

> **enableColoredcontacts**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启美瞳资源，开发者可调用 setColoredcontactsParam 进行设置美瞳参数，当设置对应美瞳资源时，会自动启动美瞳功能。
注意: 与风格妆功能互斥，设置美瞳资源后会使风格妆效果失效。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:291

***

### enableDarkCirclesRemoving()

> **enableDarkCirclesRemoving**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启去除黑眼圈功能。

#### Parameters

• **enable**: `boolean`

是否开启去除黑眼圈功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:550

***

### enableEyelashes()

> **enableEyelashes**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启眼睫毛资源，开发者可调用 setEyelashesParam 进行设置眼睫毛参数，当设置对应眼睫毛资源时，会自动启动眼睫毛功能。
注意: 与风格妆功能互斥，设置眼睫毛资源后会使风格妆效果失效。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:231

***

### enableEyeliner()

> **enableEyeliner**(`enable`): [`ZegoEffects`](ZegoEffects.md)

设置眼线资源，开发者可调用 setEyelinerParam 进行设置眼线参数，当设置对应眼线资源时，会自动启动眼线功能。
注意: 与风格妆功能互斥，设置眼线资源后会使风格妆效果失效。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:211

***

### enableEyesBrightening()

> **enableEyesBrightening**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启亮眼功能，开发者可以调用 setEyesBrighteningParam 来设置亮眼参数。

#### Parameters

• **enable**: `boolean`

是否开启亮眼功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:440

***

### enableEyeshadow()

> **enableEyeshadow**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启眼影资源，开发者可调用 setEyeshadowParam 进行设置眼影参数，当设置对应眼影资源时，会自动启动眼影功能。
注意: 与风格妆功能互斥，设置眼影资源后会使风格妆效果失效。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:251

***

### enableFaceLifting()

> **enableFaceLifting**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启瘦脸功能，使脸部更苗条，下巴更瘦。

#### Parameters

• **enable**: `boolean`

是否开启瘦脸功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:781

***

### enableFaceShortening()

> **enableFaceShortening**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启小脸功能。

#### Parameters

• **enable**: `boolean`

是否开启小脸功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:638

***

### enableFilter()

> **enableFilter**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启风格妆资源，开发者可调用 setFilterParam 进行设置滤镜参数，当设置对应滤镜源时，会自动启动美妆滤镜功能。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:330

***

### enableForeheadShortening()

> **enableForeheadShortening**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启缩小额头高度功能。

#### Parameters

• **enable**: `boolean`

是否开启缩小额头高度功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:572

***

### enableImageProcessing()

> **enableImageProcessing**(`enable`): `Promise`\<`void`\>

开启图像处理

注意：必须在使用摄像头采集前调用该接口开启图像处理，初始化引擎环境，
如果没有初始化引擎环境，会导致美颜失效。

#### Parameters

• **enable**: `boolean`

是否开启图像处理

#### Returns

`Promise`\<`void`\>

#### Defined in

ZegoEffects.ts:107

***

### enableLipstick()

> **enableLipstick**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启口红资源，开发者可调用 setLipstickParam 进行设置口红参数，当设置对应口红资源时，会自动启动口红功能。
注意: 与风格妆功能互斥，设置口红资源后会使风格妆效果失效。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:271

***

### enableLongChin()

> **enableLongChin**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启长下巴功能，可调用 setLongChinParam 接口设置长下巴参数。

#### Parameters

• **enable**: `boolean`

是否开启长下巴功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:462

***

### enableMakeup()

> **enableMakeup**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启风格妆资源，开发者可调用 setMakeupParam 进行设置风格妆参数，当设置对应风格妆资源时，会自动启动风格妆功能。
注意: 与挂件，腮红，眼线，眼睫毛，眼影，口红，美瞳功能互斥，设置风格妆资源后会使挂件，腮红，眼线，眼睫毛，眼影，口红，美瞳效果失效。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:311

***

### enableMandibleSlimming()

> **enableMandibleSlimming**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启瘦下颌骨功能。

#### Parameters

• **enable**: `boolean`

是否开启瘦下颌骨功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:594

***

### enableNoseLengthening()

> **enableNoseLengthening**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启长鼻功能。

#### Parameters

• **enable**: `boolean`

是否开启长鼻功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:660

***

### enableNoseNarrowing()

> **enableNoseNarrowing**(`enable`): [`ZegoEffects`](ZegoEffects.md)

启用瘦鼻子功能，可调用 setNoseNarrowingParam 接口设置参数。

#### Parameters

• **enable**: `boolean`

是否启用瘦鼻子功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:792

***

### enablePortraitSegmentation()

> **enablePortraitSegmentation**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启 ai 人像分割，启动后 SDK 引擎会把人像进行抠图并把背景alpha通道改成 0，
开发者可以通过使用透明的背景来达到在背景播放视频的目的。
开发者还可以通过 enablePortraitSegmentationBackground、enablePortraitSegmentationBackgroundMosaic、enablePortraitSegmentationBackgroundBlur 接口来设置自定义背景或马赛克背景或高斯模糊背景。
该功能适用于在背景播放视频或在背景播放ppt等业务场景。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:352

***

### enablePortraitSegmentationBackground()

> **enablePortraitSegmentationBackground**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启 ai 人像分割自定义背景，启动后可通过 setPortraitSegmentationBackgroundPath 接口设置自定义背景。
SDK 会将人像抠图，并把人像放在开发者设置的背景图片上。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:361

***

### enablePortraitSegmentationBackgroundBlur()

> **enablePortraitSegmentationBackgroundBlur**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启 ai 人像分割背景模糊，启动后可通过 setPortraitSegmentationBackgroundBlurParam 设置背景模糊参数。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:369

***

### enablePortraitSegmentationBackgroundMosaic()

> **enablePortraitSegmentationBackgroundMosaic**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启 ai 人像分割背景马赛克，启动后可通过 setPortraitSegmentationBackgroundMosaicParam 设置马赛克类型。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:377

***

### enableRosy()

> **enableRosy**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启红润功能，可调用 setRosyParam 接口设置红润参数。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:114

***

### enableSharpen()

> **enableSharpen**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启锐化功能，可调用 setSharpenParam 接口设置锐化参数。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:133

***

### enableSmallMouth()

> **enableSmallMouth**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启小嘴功能，可调用 setSmallMouthParam 接口设置参数。

#### Parameters

• **enable**: `boolean`

是否开启小嘴功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:803

***

### enableSmooth()

> **enableSmooth**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启磨皮功能，可调用 setSmoothParam 接口设置磨皮参数。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:152

***

### enableTeethWhitening()

> **enableTeethWhitening**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启后牙齿会变得更白，可以通过 setTeethWhiteningParam 接口设置一些参数。

#### Parameters

• **enable**: `boolean`

是否开启白牙功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:506

***

### enableWhiten()

> **enableWhiten**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启美白功能，可调用 setWhitenParam 接口设置美白参数。

#### Parameters

• **enable**: `boolean`

#### Returns

[`ZegoEffects`](ZegoEffects.md)

#### Defined in

ZegoEffects.ts:171

***

### enableWrinklesRemoving()

> **enableWrinklesRemoving**(`enable`): [`ZegoEffects`](ZegoEffects.md)

开启去除法令纹功能。

#### Parameters

• **enable**: `boolean`

是否开启去除法令纹功能

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:528

***

### off()

> **off**\<`EventType`\>(`event`, `callback`?): `void`

注销事件处理器

#### Type Parameters

• **EventType** *extends* `"error"`

#### Parameters

• **event**: `EventType`

事件类型，取值范围为 ZegoEffectsEventListener 中定义的事件类型。

• **callback?**: [`ZegoEffectsEventListener`](../../ZegoEffectsEventHandler/interfaces/ZegoEffectsEventListener.md)\[`EventType`\]

事件回调函数。

#### Returns

`void`

#### Defined in

ZegoEffects.ts:95

***

### on()

> **on**\<`EventType`\>(`event`, `callback`): `void`

注册事件处理器

#### Type Parameters

• **EventType** *extends* `"error"`

#### Parameters

• **event**: `EventType`

事件类型，取值范围为 ZegoEffectsEventListener 中定义的事件类型。

• **callback**: [`ZegoEffectsEventListener`](../../ZegoEffectsEventHandler/interfaces/ZegoEffectsEventListener.md)\[`EventType`\]

事件回调函数。

#### Returns

`void`

#### Defined in

ZegoEffects.ts:85

***

### setBigEyesParam()

> **setBigEyesParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置大眼参数

#### Parameters

• **param**: [`ZegoEffectsBigEyesParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsBigEyesParam.md)

大眼参数，类型为 ZegoEffectsBigEyesParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:495

***

### setBlusherParam()

> **setBlusherParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置腮红参数

#### Parameters

• **param**: [`ZegoEffectsBlusherParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsBlusherParam.md)

腮红参数，类型为 ZegoEffectsBlusherParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:202

***

### setCheekboneSlimmingParam()

> **setCheekboneSlimmingParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置瘦颧骨参数

#### Parameters

• **param**: [`ZegoEffectsCheekboneSlimmingParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsCheekboneSlimmingParam.md)

瘦颧骨参数，类型为 ZegoEffectsCheekboneSlimmingParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:627

***

### setChromaKeyBackgroundBlurParam()

> **setChromaKeyBackgroundBlurParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置绿幕背景模糊参数

#### Parameters

• **param**: [`ZegoEffectsBlurParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsBlurParam.md)

背景模糊参数，类型为 ZegoEffectsBlurParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:748

***

### setChromaKeyBackgroundMosaicParam()

> **setChromaKeyBackgroundMosaicParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置绿幕分割背景马赛克参数

#### Parameters

• **param**: [`ZegoEffectsMosaicParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsMosaicParam.md)

马赛克参数，类型为 ZegoEffectsMosaicParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:759

***

### setChromaKeyBackgroundPath()

> **setChromaKeyBackgroundPath**(`imagePath`, `mode`): [`ZegoEffects`](ZegoEffects.md)

设置绿幕自定义背景路径

#### Parameters

• **imagePath**: `string`

图片路径

• **mode**: [`ZegoEffectsScaleMode`](../../ZegoEffectsDefines/enumerations/ZegoEffectsScaleMode.md)

显示的视图模式，类型为 ZegoEffectsScaleMode

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:694

***

### setChromaKeyForegroundPosition()

> **setChromaKeyForegroundPosition**(`rect`): [`ZegoEffects`](ZegoEffects.md)

设置绿幕分割前景位置

#### Parameters

• **rect**: [`ZegoEffectsRect`](../../ZegoEffectsDefines/interfaces/ZegoEffectsRect.md)

前景位置，类型为 ZegoEffectsRect

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:770

***

### setChromaKeyParam()

> **setChromaKeyParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置绿幕分割参数

#### Parameters

• **param**: [`ZegoEffectsChromaKeyParam`](../../ZegoEffectsDefines/classes/ZegoEffectsChromaKeyParam.md)

绿幕分割参数，类型为 ZegoEffectsChromaKeyParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:705

***

### setColoredcontactsParam()

> **setColoredcontactsParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置美瞳参数

#### Parameters

• **param**: [`ZegoEffectsColoredcontactsParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsColoredcontactsParam.md)

美瞳参数，类型为 ZegoEffectsColoredcontactsParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:302

***

### setDarkCirclesRemovingParam()

> **setDarkCirclesRemovingParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置黑眼圈参数

#### Parameters

• **param**: [`ZegoEffectsDarkCirclesRemovingParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsDarkCirclesRemovingParam.md)

黑眼圈参数，类型为 ZegoEffectsDarkCirclesRemovingParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:561

***

### setEyelashesParam()

> **setEyelashesParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置眼睫毛参数

#### Parameters

• **param**: [`ZegoEffectsEyelashesParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsEyelashesParam.md)

眼睫毛参数，类型为 ZegoEffectsEyelashesParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:242

***

### setEyelinerParam()

> **setEyelinerParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置眼线参数

#### Parameters

• **param**: [`ZegoEffectsEyelinerParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsEyelinerParam.md)

眼线参数，类型为 ZegoEffectsEyelinerParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:222

***

### setEyesBrighteningParam()

> **setEyesBrighteningParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置亮眼参数

#### Parameters

• **param**: [`ZegoEffectsEyesBrighteningParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsEyesBrighteningParam.md)

亮眼参数，类型为 ZegoEffectsEyesBrighteningParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:451

***

### setEyeshadowParam()

> **setEyeshadowParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置眼影参数

#### Parameters

• **param**: [`ZegoEffectsEyeshadowParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsEyeshadowParam.md)

眼影参数，类型为 ZegoEffectsEyeshadowParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:262

***

### setFaceLiftingParam()

> **setFaceLiftingParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置瘦脸参数

#### Parameters

• **param**: [`ZegoEffectsFaceLiftingParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsFaceLiftingParam.md)

瘦脸参数，类型为 ZegoEffectsFaceLiftingParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:836

***

### setFaceShorteningParam()

> **setFaceShorteningParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置小脸参数

#### Parameters

• **param**: [`ZegoEffectsFaceShorteningParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsFaceShorteningParam.md)

小脸参数，类型为 ZegoEffectsFaceShorteningParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:649

***

### setFilterParam()

> **setFilterParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置滤镜参数

#### Parameters

• **param**: [`ZegoEffectsFilterParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsFilterParam.md)

滤镜参数，类型为 ZegoEffectsFilterParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:341

***

### setForeheadShorteningParam()

> **setForeheadShorteningParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置缩小额头高度参数

#### Parameters

• **param**: [`ZegoEffectsForeheadShorteningParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsForeheadShorteningParam.md)

缩小额头高度参数，类型为 ZegoEffectsForeheadShorteningParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:583

***

### setLipstickParam()

> **setLipstickParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置口红参数

#### Parameters

• **param**: [`ZegoEffectsLipstickParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsLipstickParam.md)

口红参数，类型为 ZegoEffectsLipstickParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:282

***

### setLongChinParam()

> **setLongChinParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置长下巴参数

#### Parameters

• **param**: [`ZegoEffectsLongChinParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsLongChinParam.md)

长下巴参数，类型为 ZegoEffectsLongChinParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:473

***

### setMakeupParam()

> **setMakeupParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置风格妆参数

#### Parameters

• **param**: [`ZegoEffectsMakeupParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsMakeupParam.md)

风格妆参数，类型为 ZegoEffectsMakeupParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:322

***

### setMandibleSlimmingParam()

> **setMandibleSlimmingParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置瘦下颌骨参数

#### Parameters

• **param**: [`ZegoEffectsMandibleSlimmingParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsMandibleSlimmingParam.md)

瘦下颌骨参数，类型为 ZegoEffectsMandibleSlimmingParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:605

***

### setNoseLengtheningParam()

> **setNoseLengtheningParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置长鼻参数

#### Parameters

• **param**: [`ZegoEffectsNoseLengtheningParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsNoseLengtheningParam.md)

长鼻参数，类型为 ZegoEffectsNoseLengtheningParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:671

***

### setNoseNarrowingParam()

> **setNoseNarrowingParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置瘦鼻参数

#### Parameters

• **param**: [`ZegoEffectsNoseNarrowingParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsNoseNarrowingParam.md)

瘦鼻参数，类型为 ZegoEffectsNoseNarrowingParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:825

***

### setPortraitSegmentationBackgroundBlurParam()

> **setPortraitSegmentationBackgroundBlurParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置 ai 人像分割背景模糊参数

在使用背景模糊时，需要调用 enablePortraitSegmentationBackgroundBlur 启用背景模糊后该接口设置的背景才能生效。

#### Parameters

• **param**: [`ZegoEffectsBlurParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsBlurParam.md)

背景模糊参数，类型为 ZegoEffectsBlurParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:404

***

### setPortraitSegmentationBackgroundMosaicParam()

> **setPortraitSegmentationBackgroundMosaicParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置 ai 人像分割背景马赛克参数

需要调用 enablePortraitSegmentationBackgroundMosaic 启用背景马赛克后该接口设置的背景才能生效。

#### Parameters

• **param**: [`ZegoEffectsMosaicParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsMosaicParam.md)

马赛克参数，类型为 ZegoEffectsMosaicParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:417

***

### setPortraitSegmentationBackgroundPath()

> **setPortraitSegmentationBackgroundPath**(`imagePath`, `mode`): [`ZegoEffects`](ZegoEffects.md)

设置 ai 人像分割自定义背景路径

在使用自定义背景时，需要调用 enablePortraitSegmentationBackground 启用自定义背景后该接口设置的背景才能生效。

#### Parameters

• **imagePath**: `string`

图片路径

• **mode**: [`ZegoEffectsScaleMode`](../../ZegoEffectsDefines/enumerations/ZegoEffectsScaleMode.md) = `ZegoEffectsScaleMode.AspectFill`

显示的视图模式，类型为 ZegoEffectsScaleMode，默认值为 ZegoEffectsScaleMode.AspectFill

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:391

***

### setPortraitSegmentationForegroundPosition()

> **setPortraitSegmentationForegroundPosition**(`rect`): [`ZegoEffects`](ZegoEffects.md)

设置人像分割前景位置

在人像分割使用自定义背景时，可以通过该接口调整前景的位置坐标

#### Parameters

• **rect**: [`ZegoEffectsRect`](../../ZegoEffectsDefines/interfaces/ZegoEffectsRect.md)

前景位置，类型为 ZegoEffectsRect

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:430

***

### setRosyParam()

> **setRosyParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置红润参数

#### Parameters

• **param**: [`ZegoEffectsRosyParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsRosyParam.md)

红润参数，类型为 ZegoEffectsRosyParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:125

***

### setSharpenParam()

> **setSharpenParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置锐化参数

#### Parameters

• **param**: [`ZegoEffectsSharpenParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsSharpenParam.md)

锐化参数，类型为 ZegoEffectsSharpenParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:144

***

### setSmallMouthParam()

> **setSmallMouthParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置小嘴参数

#### Parameters

• **param**: [`ZegoEffectsSmallMouthParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsSmallMouthParam.md)

小嘴参数，类型为 ZegoEffectsSmallMouthParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:814

***

### setSmoothParam()

> **setSmoothParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置磨皮参数

#### Parameters

• **param**: [`ZegoEffectsSmoothParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsSmoothParam.md)

磨皮参数，类型为 ZegoEffectsSmoothParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:163

***

### setTeethWhiteningParam()

> **setTeethWhiteningParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置白牙参数

#### Parameters

• **param**: [`ZegoEffectsTeethWhiteningParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsTeethWhiteningParam.md)

白牙参数，类型为 ZegoEffectsTeethWhiteningParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:517

***

### setWhitenParam()

> **setWhitenParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置美白参数

#### Parameters

• **param**: [`ZegoEffectsWhitenParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsWhitenParam.md)

美白参数，类型为 ZegoEffectsWhitenParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:182

***

### setWrinklesRemovingParam()

> **setWrinklesRemovingParam**(`param`): [`ZegoEffects`](ZegoEffects.md)

设置法令纹参数

#### Parameters

• **param**: [`ZegoEffectsWrinklesRemovingParam`](../../ZegoEffectsDefines/interfaces/ZegoEffectsWrinklesRemovingParam.md)

法令纹参数，类型为 ZegoEffectsWrinklesRemovingParam

#### Returns

[`ZegoEffects`](ZegoEffects.md)

返回 ZegoEffects 实例本身，支持链式调用。

#### Defined in

ZegoEffects.ts:539

***

### getAuthInfo()

> `static` **getAuthInfo**(`appSign`): `Promise`\<`string`\>

获取授权信息

在线鉴权时须向服务器发送授权信息，通过此接口获取。

#### Parameters

• **appSign**: `string`

即构派发的签名

#### Returns

`Promise`\<`string`\>

返回授权信息的字符串。

#### Defined in

ZegoEffects.ts:40

***

### getVersion()

> `static` **getVersion**(): `Promise`\<`string`\>

获取 SDK 版本号

在运行过程中，如果开发者发现与预期情况不符，可将问题与相关日志提交给即构技术人员定位。
即构技术人员可能需要 SDK 的版本信息来辅助定位问题。
开发者也可以收集此信息作为 App 所使用的 SDK 的版本信息，以便统计线上各版本 App 对应的各版本 SDK。

#### Returns

`Promise`\<`string`\>

返回 SDK 版本号的字符串。

#### Defined in

ZegoEffects.ts:28

***

### setAdvancedConfig()

> `static` **setAdvancedConfig**(`config`): `Promise`\<`void`\>

设置 effects 高级配置

#### Parameters

• **config**: `Record`\<`string`, `string`\>

effects 高级配置，类型为 Record<string, string>

#### Returns

`Promise`\<`void`\>

#### Defined in

ZegoEffects.ts:50
