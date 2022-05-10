# @opd-fe/util

## Table of contents

### Namespaces

- [base64ToUrl](../wiki/base64ToUrl)

### Functions

- [base64ToBlob](../wiki/Exports#base64toblob-1)
- [detectOrientation](../wiki/Exports#detectorientation-1)
- [getRandomInt](../wiki/Exports#getrandomint-1)
- [isAndroid](../wiki/Exports#isandroid-1)
- [isArray](../wiki/Exports#isarray-1)
- [isCBG](../wiki/Exports#iscbg-1)
- [isCC](../wiki/Exports#iscc-1)
- [isDate](../wiki/Exports#isdate-1)
- [isFunction](../wiki/Exports#isfunction-1)
- [isGodlike](../wiki/Exports#isgodlike-1)
- [isIOS](../wiki/Exports#isios-1)
- [isMiniProgram](../wiki/Exports#isminiprogram-1)
- [isNumber](../wiki/Exports#isnumber-1)
- [isObject](../wiki/Exports#isobject-1)
- [isQQ](../wiki/Exports#isqq-1)
- [isString](../wiki/Exports#isstring-1)
- [isUndefined](../wiki/Exports#isundefined-1)
- [isWeixin](../wiki/Exports#isweixin-1)
- [isYixin](../wiki/Exports#isyixin-1)
- [loadScript](../wiki/Exports#loadscript-1)
- [toDate](../wiki/Exports#todate-1)
- [typeOf](../wiki/Exports#typeof-1)
- [useGodlikeJsBridge](../wiki/Exports#usegodlikejsbridge-1)
- [version](../wiki/Exports#version-1)

## Functions

### base64ToBlob

▸ **base64ToBlob**(`base64`, `mimeType`): `Blob`

将 base64 格式字符串转换为 blob

参考1：[base64toblob](https://github.com/miguelmota/base64toblob)

参考2：[Blob from DataURL](https://stackoverflow.com/questions/12168909/blob-from-dataurl)

**`example`**
```js
// return '<div>dom</div>'
base64ToBlob('PGRpdj5kb208L2Rpdj4=', 'text/html').text()
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `base64` | `string` | base64 格式字符串 |
| `mimeType` | `string` | 文件类型 |

#### Returns

`Blob`

#### Defined in

tool/base64-to-blob.ts:16

___

### detectOrientation

▸ **detectOrientation**(): ``"portrait"`` \| ``"landscape"``

检测当前屏幕方向，实现细节请查阅[探讨判断横竖屏的最佳实现](https://aotu.io/notes/2017/01/31/detect-orientation/)

**`example`**
```js
// return 'portrait' or 'landscape'
detectOrientation();
```

#### Returns

``"portrait"`` \| ``"landscape"``

'portrait'表示竖屏，'landscape'表示横屏

#### Defined in

tool/detect-orientation.ts:13

___

### getRandomInt

▸ **getRandomInt**(`minimum`, `maximum?`): `number`

获取随机整数

**`example`**
```js
// return 3
getRandomInt(5);
```

**`example`**
```js
// return 54
getRandomInt(10, 100);
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `minimum` | `number` | 最小值（当第二个参数省略时，该参数表示最大值，同时最小值为0） |
| `maximum?` | `number` | 最大值（可省略） |

#### Returns

`number`

#### Defined in

tool/get-random-int.ts:17

___

### isAndroid

▸ **isAndroid**(): `boolean`

判断是否为 Android 系统

**`example`**
```js
isAndroid();
```

#### Returns

`boolean`

#### Defined in

env/is-android.ts:13

___

### isArray

▸ **isArray**(`obj`): obj is any[]

是否 Array

**`example`**
```js
// return true
isArray([]);
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `any` |

#### Returns

obj is any[]

#### Defined in

tool/is-array.ts:13

___

### isCBG

▸ **isCBG**(): `boolean`

判断是否为藏宝阁客户端

**`example`**
```js
isCBG();
```

#### Returns

`boolean`

#### Defined in

env/is-cbg.ts:13

___

### isCC

▸ **isCC**(): `boolean`

判断是否为 CC 客户端

**`example`**
```js
isCC();
```

#### Returns

`boolean`

#### Defined in

env/is-cc.ts:15

___

### isDate

▸ **isDate**(`obj`): obj is Date

是否 Date

**`example`**
// return true
isDate(new Date());

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `any` |

#### Returns

obj is Date

#### Defined in

tool/is-date.ts:11

___

### isFunction

▸ **isFunction**(`obj`): obj is Function

是否 Function

**`example`**
```js
// return true
isFunction(function() {});
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `any` |

#### Returns

obj is Function

#### Defined in

tool/is-function.ts:13

___

### isGodlike

▸ **isGodlike**(): `boolean`

判断是否为大神客户端

**`example`**
```js
isGodlike();
```

#### Returns

`boolean`

#### Defined in

env/is-godlike.ts:13

___

### isIOS

▸ **isIOS**(): `boolean`

判断是否为 iOS 系统

**`example`**
```js
isIOS();
```

#### Returns

`boolean`

#### Defined in

env/is-ios.ts:13

___

### isMiniProgram

▸ **isMiniProgram**(): `boolean`

判断是否为小程序环境

**`example`**
```js
isMiniProgram();
```

#### Returns

`boolean`

#### Defined in

env/is-mini-program.ts:19

___

### isNumber

▸ **isNumber**(`obj`): obj is number

是否 Number

**`example`**
```js
// return true
isNumber(1);
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `any` |

#### Returns

obj is number

#### Defined in

tool/is-number.ts:14

___

### isObject

▸ **isObject**(`obj`): obj is object

是否 Object

**`example`**
```js
// return true
isObject({});
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `any` |

#### Returns

obj is object

#### Defined in

tool/is-object.ts:14

___

### isQQ

▸ **isQQ**(): `boolean`

判断是否为手机 QQ

**`example`**
```js
isQQ();
```

#### Returns

`boolean`

#### Defined in

env/is-qq.ts:13

___

### isString

▸ **isString**(`obj`): obj is string

是否 string

**`example`**
```js
// return true
isString('string');
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `any` |

#### Returns

obj is string

#### Defined in

tool/is-string.ts:14

___

### isUndefined

▸ **isUndefined**(`obj`): obj is undefined

是否 undefined

**`example`**
```js
// return true
isUndefined();
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `any` |

#### Returns

obj is undefined

#### Defined in

tool/is-undefined.ts:14

___

### isWeixin

▸ **isWeixin**(): `boolean`

判断是否为微信

**`example`**
```js
isWeixin();
```

#### Returns

`boolean`

#### Defined in

env/is-weixin.ts:13

___

### isYixin

▸ **isYixin**(): `boolean`

判断是否为易信

**`example`**
```js
isYixin();
```

#### Returns

`boolean`

#### Defined in

env/is-yixin.ts:13

___

### loadScript

▸ **loadScript**(`src`, `options`, `callback?`): `void`

动态加载脚本

**`example`**
```js
loadScript('https://example.com/foo.js', function(error, script) {
  if (error === null) {
    // do something
  }
});
```

**`example`**
```js
loadScript('https://example.com/bar.js', {async: true, attrs: {crossorigin: 'anonymous'}}, function(error, script) {
  if (error === null) {
    // do something
  }
});
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `string` | 脚本地址 |
| `options` | `Options` | 加载配置项或者回调函数 |
| `callback?` | `Callback` | 脚本加载完成回调函数 |

#### Returns

`void`

#### Defined in

tool/load-script.ts:45

___

### toDate

▸ **toDate**(`val`): `Date`

转换为 Date 对象，对 Safari 进行了兼容

**`example`**
```js
// return new Date('2017/08/08')
toDate('2017-08-08');
```

**`example`**
```js
// return new Date(1599208319397);
toDate(1599208319397);
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `val` | `string` \| `number` \| `Date` | 如果传入的是一个 Date 对象则返回原值 |

#### Returns

`Date`

#### Defined in

tool/to-date.ts:17

___

### typeOf

▸ **typeOf**(`obj`): `string`

获取对象类型

**`example`**
```js
// return 'array'
typeOf([]);
```

**`example`**
```js
// return 'string'
typeOf('');
```

**`example`**
```js
// return 'object'
typeOf({});
```

**`example`**
```js
// return 'number'
typeOf(NaN);
```

**`example`**
```js
// return 'function'
typeOf(function() {});
```

**`example`**
```js
// return 'regexp'
typeOf(/regular_expression/);
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `any` | 对象 |

#### Returns

`string`

- 类型名称(小写)

#### Defined in

tool/type-of.ts:37

___

### useGodlikeJsBridge

▸ **useGodlikeJsBridge**(`callback`): `void`

大神客户端和 WebView 通讯桥接

**`example`**
```js
useGodlikeJsBridge(function(jsBridge) {
  jsBridge.callHandler('handler', { params: {} }, function(data) {
   if (data.code === 200) {
      console.log(data.result);
   } else {
      console.error(data.msg);
   }
  });
});
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | (`jsBridge`: `IWebViewJavascriptBridge`) => `void` | 桥接回调函数 |

#### Returns

`void`

#### Defined in

tool/use-godlike-js-bridge.ts:53

___

### version

▸ **version**(`ver`): `Version`

版本号比较

**`prop`** {Function} gte - 大于等于对比版本号

**`prop`** {Function} gt  - 大于对比版本号

**`prop`** {Function} eq  - 等于对比版本号

**`prop`** {Function} lte - 小于等于对比版本号

**`prop`** {Function} lt  - 小于对比版本号

**`example`**
```js
// return true
version('1.0.1').gte('1.0.1');
```

**`example`**
```js
// return true
version('1.0.1').gt('1.0');
```

**`example`**
```js
// return true
version('1.0.0').eq('1.0');
```

**`example`**
```js
// return true
version('1.0.0').lte('1.0');
```

**`example`**
```js
// return true
version('1').lt('1.0.1');
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ver` | `string` | 版本号 |

#### Returns

`Version`

版本对象，包含三个比较方法

#### Defined in

tool/version.ts:93
