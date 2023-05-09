### Api Doc

> Header 部分通用参数 `{token:"用户扫码登录后token"}` 用于用户认证。

统一数据返回结构说明
<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Desc</th>
    </tr>
    <tr>
        <td>isSuccessful</td>
        <td>bool</td>
        <td>true - 操作成功 | false - 操作失败</td>
    </tr>
    <tr>
        <td>data</td>
        <td>object</td>
        <td>操作成功时候，业务数据部分</td>
    </tr>
    <tr>
        <td>problem</td>
        <td>string</td>
        <td>操作失败时，提供Error Info</td>
    </tr>
</table>

#### 下载模版
URL:  `/DownloadTemplate` \
请求方式：`GET` \
返回参数：`template.xlsx` 模版文件

#### 获取模型列表
URL:  `/GetModels` \
请求方式：`GET` \
返回参数：`data type is array`
<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Desc</th>
    </tr>
    <tr>
        <td>id</td>
        <td>string</td>
        <td>模型Key</td>
    </tr>
    <tr>
        <td>model</td>
        <td>string</td>
        <td>模型类型</td>
    </tr>
    <tr>
        <td>status</td>
        <td>string</td>
        <td>状态信息 - ["succeeded","failed","..."], 只有 succeeded 可用</td>
    </tr>
    <tr>
        <td>finetuneModel</td>
        <td>string</td>
        <td>模型名称</td>
    </tr>
    <tr>
        <td>createdAt</td>
        <td>long</td>
    </tr>
    <tr>
        <td>updateAt</td>
        <td>long</td>
    </tr>
</table>


#### 模型测试
URL:  `/Invoke` \
请求方式：`POST` \
请求参数：
<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Desc</th>
    </tr>
    <tr>
        <td>maxTokens</td>
        <td>int</td>
        <td>最大长度</td>
    </tr>
    <tr>
        <td>stops</td>
        <td>array string</td>
        <td>停止词</td>
    </tr>
    <tr>
        <td>model</td>
        <td>string</td>
        <td>选择模型 => finetuneModel</td>
    </tr>
    <tr>
        <td>temperature</td>
        <td>float</td>
        <td>温度</td>
    </tr>
    <tr>
        <td>input</td>
        <td>string</td>
        <td>用户输入信息</td>
    </tr>
</table>

返回参数：`data type is string` 输出的补全信息


#### 创建模型
URL:  `/Create` \
请求方式：`POST` \
请求参数：
<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Desc</th>
    </tr>
    <tr>
        <td>file</td>
        <td></td>
        <td>上传数据集</td>
    </tr>
    <tr>
        <td>suffix</td>
        <td>string</td>
        <td>模型名称后缀</td>
    </tr>
    <tr>
        <td>model</td>
        <td>string</td>
        <td>选择模型 => finetuneModel</td>
    </tr>
    <tr>
        <td>promptEndTag</td>
        <td>string</td>
        <td>提示结束标记</td>
    </tr>
    <tr>
        <td>completionEndTag</td>
        <td>string</td>
        <td>完成结束标记</td>
    </tr>
</table>

返回参数：`data type is string` 创建的模型Id