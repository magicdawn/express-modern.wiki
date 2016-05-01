Welcome to the express-modern wiki!

现在为了 `router.param('user', (req, res, next, user)=>{ ... })` 这种也是四个参数, 但不是 err 的情况
在运行时进行 typeof 判断, 不是很好

写了分开的 `modern` & `modern.err` 在 [modern-and-modernErr](https://github.com/magicdawn/express-modern/tree/modern-and-modernErr) 分支, 还未发布, 对使用者来说变化有点大。先放着吧。