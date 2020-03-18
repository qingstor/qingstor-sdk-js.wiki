# 安装 SDK

## 浏览器和 node 环境

使用 npm 安装：

```bash
npm install qingstor-sdk
```

使用 yarn 安装：
```bash
yarn add qingstor-sdk
```

## 微信小程序

如果在小程序环境中使用 SDK，请前往 [release](https://github.com/yunify/qingstor-sdk-js/releases) 页面下载打包好的文件，然后将 `qingstor-sdk-miniprogram.js` 复制到你的项目里，使用时参考如下代码:

```javascript
const sdk = require('./qingstor-sdk-miniprogram.js')

const Config = sdk.Config;
const QingStor =  sdk.QingStor;

const config = new Config({
  access_key_id: 'ACCESS_KEY_ID_EXAMPLE',
  secret_access_key: 'SECRET_ACCESS_KEY_EXAMPLE',
});

const bucket = new QingStor(config).Bucket('your-bucket-name', 'pek3a');
bucket.listObjects().then((response) => {
  console.log(response.data);
}).catch((error) => {
  console.log(error);
});
```

## 使用 Script 标签

你也可以直接使用 script 标签的方式引入 SDK，请前往 [release](https://github.com/yunify/qingstor-sdk-js/releases) 页面下载打包好的 SDK 文件，然后在 HTML 中加上如下格式的 script 标签:

```html
<script src="https://example.com/path/to/qingstor-sdk.js"></script>
<script>
  // reference sdk by a global variable: qingstor_sdk
  console.log(qingstor_sdk.version);
  console.log(qingstor_sdk.QingStor);
  console.log(qingstor_sdk.Config);

  var config = new qingstor_sdk.Config({
    access_key_id: 'ACCESS_KEY_ID_EXAMPLE',
    secret_access_key: 'SECRET_ACCESS_KEY_EXAMPLE',
  });

  var bucket = new QingStor(config).Bucket('your-bucket-name', 'pek3a');
  bucket.listObjects().then((response) => {
    console.log(response.data);
  }).catch((error) => {
    console.log(error);
  });
</script>
```

通过此方式使用 SDK 需要你自己 host SDK 文件，我们建议你在开发时使用未压缩的版本，以方便调试，在生产环境中再使用 `qingstor-sdk.min.js` 版本。
