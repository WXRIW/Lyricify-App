# Lyricify 账户

Lyricify 账户是您获取、标记、上传歌词时的必要凭证。只有当您有 Lyricify 账户，且状态正常时，才可以进行上传歌词等服务器操作。

## 注册 Lyricify 账户
Lyricify 账户与您在 Lyricify 上登录的 Spotify 账号相关联。您首次在 Lyricify 上登录 Spotify 账号时，Lyricify 会自动注册关联的 Lyricify 账户。  
在您完成 Spotify 账号授权后，若提示 `你是第 n 位 Lyricify 用户` 则说明您的 Spotify 账号已成功在 Lyricify 服务器上完成注册和关联。可正常使用。  
若在完成 Spotify 账号授权后提示 `在 Lyricify 服务器上注册失败。服务器端的功能可能会被限制。重新登录可能会解决此问题`，这说明 Lyricify 账户注册失败，或本次关联失败。若您在之前没有使用过 Lyricify 4，或之前使用过，但没有显示 `你是第 n 位 Lyricify 用户`，则说明 Lyricify 账户注册失败。您可以尝试以下方式：  
1. 如果您在使用代理，可关闭后再试。
2. 如果您在使用代理，可调整分流后再试。Lyricify 的主服务器在境外，域名为 `api.lyricify.app`。
3. 更换网络环境，确保可以访问 `api.lyricify.app`，您可以通过访问 `https://api.lyricify.app/app/connection-test` 来测试，返回 OK 说明连接正常。

注意：以上所说的重试指的是关闭 Lyricify 并重新打开。你也可以尝试在 Lyricify 上登出，并重新授权登录。

## Lyricify 账户被限制
对于违反 Lyricify 歌词库规定的 Lyricify 账户，当用户发现举报或由管理组成员发现后，将做限制处理。  
如果您的 Lyricify 账户被限制了，不要慌张，与 Lyricify 管理组成员取得联系后即可申请解除限制。我们会告诉您导致被限制的原因和具体曲目。您在重新学习 Lyricify 歌词库规定后，我们就会解封您的账号。  
有关 Lyricify 歌词库的具体规则，可点击[此处](https://github.com/WXRIW/Lyricify-App/blob/main/docs/Lyricify%204/README.md#lyricify-%E6%AD%8C%E8%AF%8D%E5%BA%93)查看。

### 如何联系 Lyricify 以解除限制
- 通过 [QQ 群组](https://qm.qq.com/q/TEj2v8gvK2)
- 通过 [Telegram 群组](https://t.me/lyricify)
- 通过 [GitHub Issues](https://github.com/WXRIW/Lyricify-App/issues) 反馈 (不推荐)
- 通过[邮件](mailto:wxriw@foxmail.com)。注意，请以 `Lyricify 账户解除限制` 为邮件标题

## 账户的一般限制
为了保护 Lyricify 歌词库及服务器，Lyricify 账户在完成注册后的 24 小时内，只有访问 Lyricify 歌词库的权限，并不具有将歌词上传至 Lyricify 歌词库的权限。若提示 `你的上传请求被拒绝` 且账户注册时间在 24 小时内，则需耐心等待。  
如果您在上传时遇到 `部分上传失败，请稍后再试`，则说明您短时间内上传次数过多，建议等待 2-3 小时后再试。