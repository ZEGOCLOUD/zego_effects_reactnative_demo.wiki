[**zego-effects-reactnative**](../../README.md) • **Docs**

***

[zego-effects-reactnative](../../modules.md) / [ZegoEffectsDefines](../README.md) / ZegoEffectsChromaKeyParam

# Class: ZegoEffectsChromaKeyParam

## Constructors

### new ZegoEffectsChromaKeyParam()

> **new ZegoEffectsChromaKeyParam**(): [`ZegoEffectsChromaKeyParam`](ZegoEffectsChromaKeyParam.md)

#### Returns

[`ZegoEffectsChromaKeyParam`](ZegoEffectsChromaKeyParam.md)

## Properties

### borderSize

> **borderSize**: `number` = `1`

更新边缘像素采样半径，borderSize 越大边缘颜色过度越平缓，速度也越慢，背景和前景交接处的像素经常会有残留绿色，取附近像素平均值作为新的像素值，来去除残留，范围 [0~100]，默认 1

#### Defined in

ZegoEffectsDefines.ts:470

***

### keyColor

> **keyColor**: `number` = `0x00FF00`

更新要替换的颜色，格式：BGR，范围 [0,0xFFFFFF]，默认 0x00FF00

#### Defined in

ZegoEffectsDefines.ts:465

***

### opacity

> **opacity**: `number` = `100`

更新透明度，范围 [0~100]，默认 100 (不透明)

#### Defined in

ZegoEffectsDefines.ts:460

***

### similarity

> **similarity**: `number` = `67`

更新颜色容差，容差越大，被替换的范围越大，范围 [0~100] ，默认 67

#### Defined in

ZegoEffectsDefines.ts:450

***

### smoothness

> **smoothness**: `number` = `80`

更新边缘平滑指数，越大越平滑，但渲染也会越慢，范围 [0~100] ，默认 80

#### Defined in

ZegoEffectsDefines.ts:455
