# 微博链接反查昵称和粉丝数

从微博链接 `https://weibo.com/{uid}/{mid}` 批量获取昵称和粉丝数时：

1. 不能只请求 PC 页面或 m.weibo.cn 页面，匿名请求通常返回 `Sina Visitor System`。
2. 先调用 `https://passport.weibo.com/visitor/genvisitor` 获取 `tid`，再调用 `https://passport.weibo.com/visitor/visitor?a=incarnate...` 换取访客 Cookie：`SUB`、`SUBP`。
3. 用带 Cookie 的 opener 请求 `https://weibo.com/ajax/statuses/show?id={mid}`，从 `user.screen_name` 获取该链接对应昵称。
4. 粉丝数不要用 `https://weibo.com/ajax/profile/detail?uid={uid}` 里的 `followers.total_number`，这个字段可能返回 0，不是展示粉丝数。
5. 正确粉丝数字段在 `https://weibo.com/ajax/profile/info?uid={uid}` 的 `data.user.followers_count` 或 `followers_count_str`。
6. 本次验证样例：
   - 一分钟都市哦：`https://weibo.com/7984404024/5310359331406845`，粉丝数 105。
   - 兔子在打扮啊：`https://weibo.com/7984550586/5310359407952464`，粉丝数 101。
   - 清歌窑：`https://weibo.com/7997103549/5310359462217459`，粉丝数 102。
