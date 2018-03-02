# CKEditor Template Tokens

*R7.UserHtml* supports CKEditor template tokens via DNN Tokens API.

The `[CKEditor:TemplateName]` tokens will be replaced with the content of the corresponding template from [CKEditor XML template file](https://github.com/w8tcha/dnnckeditor/wiki/Add-Custom-Template).

## Nested templates

Each referenced template could also contain `[CKEditor:TemplateName]` tokens, which will be replaced with referenced template content. Currently only two template levels are supported: root template and its direct children.

If you want to preserve common tokens such as `[User:DisplayName]` until final replace, you should escape them with the `[Final]` tag, so `[User:DisplayName]` will become `[Final]User:DisplayName[/Final]`.