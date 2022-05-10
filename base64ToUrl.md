# Namespace: base64ToUrl

## Table of contents

### Functions

- [decode](../wiki/base64ToUrl#decode-1)
- [encode](../wiki/base64ToUrl#encode-1)
- [escape](../wiki/base64ToUrl#escape-1)
- [unescape](../wiki/base64ToUrl#unescape-1)

## Functions

### decode

▸ **decode**(`base64`, `encoding?`): `string`

将 base64 格式字符串转换为普通字符串

**`example`**
 ```js
// return 'Node.js is awesome.'
decode('Tm9kZS5qcyBpcyBhd2Vzb21lLg==')
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `base64` | `string` | `undefined` | base64 格式字符串 |
| `encoding` | `BufferEncoding` | `'utf-8'` | node 环境可指定编码类型 |

#### Returns

`string`

#### Defined in

tool/base64-url.ts:34

___

### encode

▸ **encode**(`str`, `encoding?`): `string`

将字符串转换为 base64 字符串

参考：[base64-url](https://github.com/joaquimserafim/base64-url)

**`example`**
```js
// return 'Tm9kZS5qcyBpcyBhd2Vzb21lLg=='
encode('Node.js is awesome.')
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `str` | `string` | `undefined` | - |
| `encoding` | `BufferEncoding` | `'utf-8'` | node 环境可指定编码类型 |

#### Returns

`string`

#### Defined in

tool/base64-url.ts:14

___

### escape

▸ **escape**(`base64`): `string`

将 base64 格式字符串转换为 base64-url 格式字符串

**`example`**
 ```js
// return 'This-is_goingto-escape'
escape('This+is/goingto+escape==')
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `base64` | `string` | base64 格式字符串 |

#### Returns

`string`

#### Defined in

tool/base64-url.ts:53

___

### unescape

▸ **unescape**(`base64URL`): `string`

将 base64-url 格式字符串转换为 base64 格式字符串

**`example`**
 ```js
// return 'This+is/goingto+escape=='
unescape('This-is_goingto-escape')
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `base64URL` | `string` | base64-url 格式字符串 |

#### Returns

`string`

#### Defined in

tool/base64-url.ts:67
